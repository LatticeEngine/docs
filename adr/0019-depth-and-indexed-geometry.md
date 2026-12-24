# ADR-0019 — 3D geometry: index buffers, a depth buffer with reversed-Z, back-face culling

- **Date:** 2026-12-24
- **Status:** Accepted (the upload heap of section 1 superseded by [ADR-0020](0020-textures.md))

## Context

The sandbox draws one flat triangle that turns ([ADR-0018](0018-resource-binding.md), step 7). A 3D
scene needs three things the RHI does not have:

- **Index buffers.** A cube has 36 triangle corners but only 24 different vertices (4 per face, as
  each face has its own colour or normal). Without indices, shared vertices are stored and
  transformed several times.
- **A depth buffer.** Without it, the last triangle drawn covers the others, even when it is
  behind them.
- **Back-face culling.** On a closed object, the triangles facing away are never seen. Skipping
  them saves pixel work.

What exists today:

- `PipelineDesc` fixes the depth and rasterizer states: no depth test, no culling. Its comment says
  they will join the description when they are needed.
- `rhi::Device` cannot create a texture. The only textures are the swap chain's images, which the
  D3D12 swap chain adds to the device's pool itself.
- `Mat4::perspective`, `Mat4::orthographic` and `Mat4::lookAt` exist and are tested, but nothing
  draws with them yet.
- The winding is already decided: a triangle is front-facing when its vertices appear
  **clockwise** ([ADR-0010](0010-geometric-primitives.md)).

One question was left open by [ADR-0007](0007-math-conventions.md): **reversed-Z**. A perspective
projection does not spread depth evenly: with the usual mapping (near plane at 0, far plane at 1),
almost all distances end up close to 1, where a `float` is least precise. Reversed-Z maps the near
plane to 1 and the far plane to 0. Distant objects then land near 0, where a `float` is most
precise, and the two effects compensate each other.

The smallest difference in distance a 32-bit float depth buffer can hold, with the near plane at
0.1 and the far plane at 1000 (rounding in the matrix products adds to it):

| Distance | Usual depth | Reversed-Z |
|---|---|---|
| 500 | about 0.15 | about 0.00002 |

Two surfaces closer than that flicker (*z-fighting*). Unreal and Unity both use reversed-Z on
Direct3D 12 and Vulkan.

## Decision

### 1. Index buffers

- `BufferUsage` gets **`Index`**. The `stride` of the buffer gives the type of the indices: 2 bytes
  (`uint16`) or 4 bytes (`uint32`). Any other stride makes `createBuffer` fail with an error.
- New in `rhi::CommandList`:

| Method | Role |
|---|---|
| `setIndexBuffer(buffer)` | the following indexed draws read their indices from `buffer` |
| `drawIndexed(indexCount, firstIndex = 0, baseVertex = 0)` | draws `indexCount` indices from `firstIndex`; `baseVertex` is added to each index |

- `setVertexBuffer` and `setIndexBuffer` check the usage of the buffer they receive, and log an
  error if it is the wrong one.
- `drawIndexed` makes the same checks as `draw` (ADR-0018, section 3). It also checks that an index
  buffer is set, and that `firstIndex + indexCount` stays inside it. If not, it logs an error and
  skips the draw.

Buffers stay in an upload heap, as today. Moving them to video memory needs a copy, which comes
with the ADR on textures: textures cannot do without it.

### 2. Creating textures: depth targets only

`rhi::Device` gets `createTexture(const TextureDesc&)` and `destroy(TextureHandle)`.

| `TextureDesc` | |
|---|---|
| `usage` | `TextureUsage::DepthTarget`, the only value for now |
| `format` | `Format::D32Float`, new, the only one accepted for a depth target |
| `width`, `height` | in pixels; 0, or more than 16384, is an error |
| `name` | for PIX and RenderDoc, optional |

- Destruction is deferred, as for buffers and pipelines (ADR-0016, section 3).
- The images of the swap chain belong to it: `destroy` refuses them with an error.
- In the D3D12 backend, a texture is a committed resource in a default heap. Its depth-stencil view
  (DSV) comes from a small heap owned by the device, with a free list. A full heap is an error.
- No stencil: no feature needs it yet. A format with stencil can be added later.

Color targets and textures read by shaders will be new values of `TextureUsage`, in later ADRs.

### 3. Depth in the command list

- `ResourceState` gets **`DepthWrite`**. A depth target is created in this state and stays in it:
  the frame needs no barrier for it.
- `setRenderTarget(target, depth = {})` takes an optional depth target. A null handle means no
  depth, which is what existing calls do.
- `clearDepth(texture)` sets the whole texture to the **farthest** depth. It takes no value: with
  reversed-Z this is 0, and the caller should not have to know it.

### 4. Reversed-Z everywhere

- `Mat4::perspective` and `Mat4::orthographic` map the **near plane to depth 1** and the **far plane
  to depth 0**. Their signatures do not change. The perspective matrix becomes:

  ```
  ys = 1 / tan(fovY / 2)        xs = ys / aspect

  | xs  0    0          0            |
  | 0   ys   0          0            |
  | 0   0   -n/(f-n)    n*f/(f-n)    |
  | 0   0    1          0            |
  ```

- The depth test keeps the pixel whose depth is **greater**. The comparison is not a setting of the
  pipeline: a wrong choice would only hide the image.
- `Frustum::fromMatrix` swaps two planes: near is `row 3 - row 2` (`z <= w`), far is `row 2`
  (`0 <= z`).
- The depth range stays `[0, 1]`: Vulkan needs nothing more, and OpenGL needs the `glClipControl`
  call ADR-0007 already requires.

This is done now because nothing draws with these matrices yet. Later, it would touch every
pipeline, every shader that reads depth, and every test that compares depths.

### 5. Pipelines: depth and culling

New in `PipelineDesc`:

| Field | Default | Role |
|---|---|---|
| `depthFormat` | `Unknown` | format of the depth target drawn with; `Unknown`: no depth target |
| `depthTest` | `true` | hide the pixels behind what is already drawn |
| `depthWrite` | `true` | record the depth of the pixels drawn |
| `cullMode` | `CullMode::Back` | `None`, `Back` or `Front` |

- `depthTest` and `depthWrite` are ignored when `depthFormat` is `Unknown`.
- `depthWrite` without `depthTest` makes `createPipeline` fail with an error: D3D12 writes no depth
  when the test is off.
- Front faces are clockwise (ADR-0010) in every backend. This is not a setting.
- `draw` and `drawIndexed` check that the pipeline's `depthFormat` matches the depth target that is
  set, or that there is none on either side. If not, they log an error and skip the draw.

### 6. Application owns the depth buffer

- `Application` creates one depth target the size of the back buffer, and `renderFrame` clears it
  and sets it with the back buffer before `onRender`.
- **One** is enough, not one per frame in flight: the CPU never writes to it, and the GPU runs the
  frames one after the other on the same queue.
- On `WindowResized`, it is created again after the swap chain, whose size it follows. If this
  fails, the error is logged and frames are not drawn until a resize succeeds.
- `Application::depthFormat()` gives its format, for `PipelineDesc::depthFormat`, as
  `swapChain().format()` does for the color.

A pipeline used in `onRender` must therefore set `depthFormat`, even when it does not test depth.

### 7. The camera stays in the application

The sandbox builds its view and projection matrices with `Mat4::lookAt` and `Mat4::perspective`. It
sends them in two constant buffers, split by how often they change:

| Slot | Contents | Set |
|---|---|---|
| `b0` | view-projection matrix | once per frame |
| `b1` | world matrix | once per object |

This is a habit of the sandbox, not a rule of the RHI. A `Camera` component, and who fills these
slots, belong to the ADR on the renderer.

### 8. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0007, section 5**: near is depth 1 and far is depth 0. The rest of the section (y up, range
  `[0, 1]`) stays. Reversed-Z is no longer out of scope.
- **[ADR-0008](0008-matrix-and-quaternion-types.md)**: the depths expected from `perspective` and
  `orthographic`.
- **ADR-0010**: the row that gives the near plane of a frustum.

### 9. Out of scope

- Textures read by shaders, samplers, copies to video memory.
- Stencil, multisampling, blending, wireframe.
- An infinite far plane, which reversed-Z makes easy to add.
- Camera and mesh components, model files, a camera moved with the mouse and keyboard.

### 10. Order of implementation

1. **Reversed-Z in Math and Geometry**: `perspective`, `orthographic`, `Frustum::fromMatrix`, and
   their tests. Done when near gives 1, far gives 0, and every culling test passes.
2. **Index buffers**: `BufferUsage::Index`, `setIndexBuffer`, `drawIndexed`. Tests: both index
   sizes, a wrong stride, a wrong usage, no index buffer, a range past the end.
3. **`createTexture`** for depth targets. Tests: invalid descriptions, deferred destruction, views
   reused after a destruction, refusal to destroy an image of the swap chain.
4. **Depth and culling in pipelines and command lists**. Tests: each cull mode, `depthWrite` without
   `depthTest`, a pipeline and a target that disagree.
5. **The depth buffer in `Application`**, created again on resize.
6. **A cube in the sandbox**, in place of the triangle: 24 vertices, 36 `uint16` indices, one color
   per face, seen in perspective from slightly above. Done when it turns on screen with its hidden
   faces hidden, and keeps its proportions when the window is resized.

The tests of the RHI run with the D3D12 debug layer. They cannot read pixels back yet, so step 6 is
checked by eye.

## Alternatives considered

- **Usual depth (near 0, far 1).** It is what most tutorials show, and needs no change to Math. But
  it flickers at a distance, and changing later costs far more than now. Not chosen.
- **Reversed-Z through the viewport** (`minDepth = 1`, `maxDepth = 0`). The matrices would stay as
  they are, but the depth is computed the usual way first, and the precision is already lost. Not
  chosen.
- **A second function, `perspectiveReversed`.** Both conventions would live side by side, and
  mixing them gives a black or wrong image with no error. Not chosen.
- **A 24-bit depth format (`D24_UNORM_S8_UINT`).** Same size, with stencil, but its precision is
  uniform, so reversed-Z gains nothing. Not chosen.
- **The comparison function in `PipelineDesc`.** More flexible, but nothing needs another one yet.
  Can be added with the first effect that does.
- **A depth buffer owned by the swap chain.** It would be resized with it, but a swap chain only
  holds the images shown on screen, and rendering to a texture will need depth without one. Not
  chosen.
- **A depth buffer created by each game.** `Application` would stay simpler, but every game would
  repeat the same creation and resize code. Not chosen.
- **An index type given to `setIndexBuffer`.** This is how D3D12 and Vulkan do it, but the type
  never changes for a given buffer, and the stride already says it. Not chosen.
- **No culling by default.** A triangle with the wrong winding would still show, but the mistake
  would stay unnoticed and closed objects would cost more. Not chosen.

## Consequences

- The engine can draw 3D objects that hide each other correctly, at short and long range.
- `createTexture`, its handles and its deferred destruction are ready for the ADR on textures.
- Depth reads backwards: **greater means closer**. Every shader that reads depth later (shadows,
  fog, ambient occlusion) must take it into account.
- Code and tutorials written for the usual depth cannot be copied as they are.
- A triangle whose vertices are counter-clockwise disappears. When something is missing on screen,
  `CullMode::None` is the first thing to try.
- Data imported from right-handed tools must have its winding flipped, as ADR-0007 already says.
- The depth buffer takes 4 bytes per pixel: about 8 MB at 1920 × 1080.
- Pipelines written for `Application` must set `depthFormat`. A forgotten one is caught by the
  check in `draw`, with an error in the log at each skipped draw.
