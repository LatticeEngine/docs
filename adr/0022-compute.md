# ADR-0022 — Compute shaders, storage resources, indirect draws and automatic exposure

- **Date:** 2026-12-25
- **Status:** Accepted (states of the buffers, section 5, and passage between queues, section 7, superseded in part by
  [ADR-0027](0027-neutral-rhi-and-vulkan.md))

## Context

The next step for lighting is shadows, and the method chosen is **virtual shadow maps**: a very large
shadow map cut into pages, of which only those the camera sees are drawn. The GPU finds these pages, and
decides what to draw into them. The RHI can do none of that today:

- a shader can only read: images, and constants the CPU sends;
- the GPU only draws, and only what the CPU asks for, one draw at a time.

This ADR adds what is missing to the RHI. **Shadows themselves are the subject of ADR-0023**: compute
shaders are useful on their own, and one ADR for both would be longer than
[ADR-0021](0021-renderer-and-lighting.md). To prove the design on something visible, the engine gets an
**automatic exposure**.

A few notions this ADR relies on:

| Notion | What it is |
|---|---|
| **Compute shader** | a program the GPU runs outside of drawing, by groups of threads |
| **Storage resource** | a buffer or a texture that shaders can write, not only read (UAV in D3D12) |
| **Indirect draw** | a draw whose numbers (how many indices, which ones) are read from a GPU buffer |
| **Queue** | where command lists are sent; two queues can run at the same time |
| **Async compute** | compute work on a second queue, while the first one draws |

How the reference engines do it:

| Subject | Unreal | Unity |
|---|---|---|
| Compute shaders | `FComputeShaderRHIRef`, dispatched from a render graph pass | `ComputeShader` assets, `CommandBuffer.DispatchCompute` |
| Writable resources | separate views (`FRHIUnorderedAccessView`) | `GraphicsBuffer`, `RenderTexture.enableRandomWrite` |
| Indirect draws | `DrawIndexedPrimitiveIndirect`, and Nanite | `Graphics.RenderMeshIndirect` |
| Async compute | a flag on a render graph pass | `Graphics.ExecuteCommandBufferAsync`, with a `GraphicsFence` |
| Automatic exposure | histogram by default, seen by the player as eye adaptation | HDRP: automatic or histogram; URP: none |

## Decision

### 1. Compute pipelines

| Addition | Role |
|---|---|
| `ComputePipelineDesc { computeShader, name }` | from `loadShader(..., ShaderStage::Compute)` |
| `Device::createComputePipeline` | gives a `ComputePipelineHandle`, a type of its own |
| `CommandList::setComputePipeline(pipeline)` | the program of the following dispatches |
| `CommandList::dispatch(x, y, z)` | runs `x * y * z` groups; the HLSL says how many threads a group has |

- A compute shader is a `<Name>.cs.hlsl` file, compiled by `lattice_add_shaders` like the others
  ([ADR-0017](0017-shaders.md), section 4).
- A list keeps one graphics pipeline and one compute pipeline. Setting one does not change the other.
- `dispatch` checks its bindings like `draw` does: if one is missing, it logs an error and does nothing.

### 2. Storage buffers

`BufferUsage::Storage` is an array of structs or of numbers. Its `stride` is the size of one element.

| In HLSL | In C++ | Slots |
|---|---|---|
| `StructuredBuffer<T>` : read, by any shader | `setBuffer(slot, buffer)` | `t0` to `t15`, shared with the textures |
| `RWStructuredBuffer<T>` : read and written, by compute shaders | `setStorageBuffer(slot, buffer)` | `u0` to `u7` |

- The CPU writes a part of it with **`CommandList::updateBuffer(buffer, offset, data, size)`**. The data is
  copied at once, as for `setConstants`.
- The CPU reads it with **`CommandList::readBuffer(buffer, offset, size)`**, then `Device::takeReadback`, as for a
  texture: it never blocks, and the bytes come a few frames later.
- `updateBuffer` wants the buffer in the `Common` state and leaves it there, so several updates can follow each
  other. `readBuffer` wants it in `CopySource`, or not used yet in the list.
- **Layout rule**: D3D12 packs the members of a struct without gaps. Vulkan and OpenGL align them
  (`std430`): a `float2` on 8 bytes, a `float3` or a `float4` on 16, a struct on its most demanding member, and
  its size is a multiple of that. A struct is therefore accepted only if both give the same bytes: each member
  already starts at the right place, and reserved members fill the gaps. `lattice_shader_tool` refuses the
  others, and names the member.

### 3. Storage textures, and depth read by shaders

- `TextureUsage::Storage`: written by compute shaders as a `RWTexture2D` with
  **`setStorageTexture(slot, texture, level)`**, in the same slots `u0` to `u7`, and read as a `Texture2D`
  with `setTexture`.
- Formats: `RGBA8Unorm`, `RGBA16Float`, and two new ones, **`R32Float`** and **`R32Uint`**. Only the last two can
  be **read** through a `RWTexture2D`: the others are optional on D3D12 feature level 12_0. `R32Uint` also
  accepts atomic operations.
- A **`DepthTarget`** can now be read as a `Texture2D`, in the `ShaderRead` state. Nothing to ask for when it
  is created.

### 4. One set of slots, for drawing and for compute

`setConstants`, `setTexture`, `setSampler` and the new methods fill the same slots for draws and for
dispatches: a binding made before a `dispatch` is still there for the next `draw`. D3D12 and Vulkan keep two
sets, and their backends copy what is needed; OpenGL has only one.

In D3D12, compute pipelines have their own root signatures, by tiers, with a cache, as planned by
[ADR-0018](0018-resource-binding.md), section 6. The `u` slots are a descriptor table; the ones left empty
get a null descriptor.

The **`.shader` format goes to version 4**: three new kinds of bindings (buffer read, storage buffer,
storage texture), with the stride of the buffers. The `u` slots and the buffers belong to the engine:
`lattice_add_surfaces` refuses a surface that uses them.

### 5. Barriers

`barrier` also accepts a `BufferHandle`. There are two new states:

| State | Meaning | D3D12 | Vulkan | OpenGL |
|---|---|---|---|---|
| `ShaderWrite` | written through a `u` slot | `UNORDERED_ACCESS` | `GENERAL` layout, shader write | `glMemoryBarrier` |
| `IndirectArgument` | read by an indirect draw or dispatch | `INDIRECT_ARGUMENT` | indirect command read | `glMemoryBarrier` |

- `barrier(x, ShaderWrite, ShaderWrite)` makes a dispatch wait for what the previous one wrote.
- `ShaderRead` now covers every kind of shader, not only pixel shaders.
- **A storage buffer is in the `Common` state at the start of each command list**, and its first use needs no
  barrier. Only two uses in the same list do. This is how D3D12 treats buffers; the Vulkan backend
  puts a memory barrier at the start of each list.
- A storage texture is created in the `ShaderRead` state, and keeps its state from one list to the next, as
  a render target does.

### 6. Instances and indirect draws

| Method of `CommandList` | Role |
|---|---|
| `drawIndexed(..., instanceCount, firstInstance)` | draws the same mesh several times |
| `setInstanceBuffer(buffer)` | a second vertex buffer, read once per instance and not once per vertex |
| `dispatchIndirect(arguments, offset)` | the number of groups comes from a buffer |
| `drawIndexedIndirect(arguments, offset, maxDraws, count, countOffset)` | up to `maxDraws` draws, whose numbers come from a buffer, and how many there are from another |

- `VertexAttribute` gets a setting **`perInstance`**. A storage buffer can be used as an instance buffer: a
  compute shader can then write the list of objects to draw.
- `PipelineDesc` gets an **`instanceStride`**, the size of one instance: Vulkan needs it in the pipeline.
- An instance buffer written by a compute shader is read in the `ShaderRead` state.
- `count` is optional: without it, `maxDraws` draws are made. The CPU cannot check numbers that only the GPU knows;
  it checks that the buffers are set and large enough.
- `DrawIndexedArguments` and `DispatchArguments` are the structs to write in the buffers. They have the same
  bytes in D3D12, Vulkan and OpenGL.
- The number of an object reaches the shader **through the instance buffer**, from `firstInstance`. It does not
  go through `SV_InstanceID`: D3D12 does not add `firstInstance` to it, and Vulkan does.

### 7. Two queues

```cpp
// The compute list runs while the first graphics list draws. The second one waits for it on the GPU.
device.submit(*sceneList);
const rhi::SyncPoint computed = device.submit(*computeList);
device.submit(*finalList, { computed });
```

- `createCommandList(QueueType)`: **`Graphics`**, the default, or **`Compute`**. A `Compute` list accepts dispatches,
  copies and barriers. Anything else logs an error and is ignored.
- `submit` returns a **`SyncPoint`**, and accepts those to wait for. **The GPU waits, not the CPU.** Without one,
  nothing orders two lists of different queues.
- A texture goes from one queue to the other in the **`Common`** state, or in `ShaderRead` if both only read
  it. In a compute list, a texture cannot leave the `ShaderRead` state the graphics queue gave it, not even the
  one it is created in: D3D12 counts the pixel shaders in it, which this queue does not know. A graphics list puts
  it in `Common` first. A buffer needs nothing: it is back in `Common` at the end of each list.
- The copies of `createBuffer` and `createTexture` run on the graphics queue. A compute list waits for them by itself.
- A compute list cannot use the `RenderTarget`, `DepthWrite` nor `Present` states.
- A frame ends when **both** queues are done with it: `beginFrame`, `waitIdle` and the deferred destruction wait
  for the two fences.

| Backend | Second queue |
|---|---|
| D3D12 | a `COMPUTE` queue, always there |
| Vulkan | a compute family; without one, the graphics queue |
| OpenGL | none: the lists run one after the other, in the order of `submit`, which must therefore be a correct order |

On some GPUs the driver runs both queues in turn: the result is the same, without the gain. Work only goes to
the compute queue once a measure shows it is faster there.

### 8. Automatic exposure

`Camera` gets a mode. **`Manual` stays the default**: the image is then predictable, and nothing changes for
existing scenes.

| Setting of `Camera` | Default | Role |
|---|---|---|
| `setExposureMode(Manual / Automatic)` | `Manual` | |
| `setExposureLimits(min, max)` | 0 to 16 EV | the exposure never goes past them: a night stays dark |
| `setExposureCompensation(ev)` | 0 | brighter above 0, darker below |
| `setExposureSpeed(toBright, toDark)` | 3 and 1 EV per second | like Unreal: the eye gets used to light faster than to darkness |
| `resetExposure()` | | after a cut: goes straight to the right value |
| `currentExposure()` | | the EV100 used by the last frame |

1. After the scene is drawn, a compute shader counts its pixels by brightness, in a **histogram** of 128
   steps. Pixels where nothing was drawn, found with the depth, do not count: `clearColor` is not a light.
2. The histogram is **read back by the CPU**, two or three frames later. The delay cannot be seen, since the
   exposure moves slowly.
3. The CPU leaves out the darkest 10 % and the brightest 10 %, takes the average, and moves the exposure
   towards it. The first measure is applied at once.

- The steps of the histogram are those of the **scene**, from -8 to 24 EV, a quarter of an EV each, and not those
  of the image: a measure stays right when the exposure has changed since. A pixel of `L` cd/m² is at
  `log2(L * 100 / 12.5)` EV, as on a light meter.
- After `resetExposure()`, or another camera, the measures still on their way are ignored: they show the old view.
- `Renderer::render` takes the time since the last frame, `deltaTime`, for the speed.

The exposure must be known by the CPU anyway: it multiplies the lights before they are sent (ADR-0021,
section 9). Keeping the calculation there also makes it easy to test.

The histogram runs on the **graphics queue**: it is a very short job, and splitting the frame into several
lists would cost more than it gives. The compute queue is proven by its own tests, until ADR-0023 has longer
work for it.

### 9. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0018, section 4** and **ADR-0021, section 6**: the `.shader` format goes to version 4.
- **ADR-0021, section 9**: `ShaderRead` covers every kind of shader.

It **adds** to ADR-0016 a second queue and barriers on buffers, to ADR-0018 the `u` slots, to ADR-0019 the
instances and the depth read by shaders, and to ADR-0021 the automatic exposure.

### 10. Out of scope

- **Shadows**: ADR-0023. What was chosen for them: virtual shadow maps for the three types of lights,
  pages filled by the GPU, edges that get softer with distance, shadows on by default, and less precision
  rather than missing shadows when memory runs out.
- **The choice of the visible objects by the GPU** in the `Renderer`: ADR-0023 too, which needs it.
- Storage resources written by vertex and pixel shaders.
- Raw buffers (`ByteAddressBuffer`), texture arrays, 3D textures.
- A copy queue.
- Bloom, and an exposure measured mostly at the centre of the image.

### 11. Order of implementation

1. **`.shader` version 4**: the new kinds, the layout rule. Tests: round trip, version 3 refused, a struct
   that breaks the rule fails the build.
2. **Compute pipelines and storage buffers**: `dispatch`, `setBuffer`, `setStorageBuffer`, `updateBuffer`,
   `readBuffer`, barriers on buffers. Tests: a shader computes values that the CPU reads back; two dispatches
   in a row; a missing binding; no message from the debug layer.
3. **Storage textures and depth read by shaders**, `R32Float` and `R32Uint`. Tests: an image written by a
   compute shader is drawn; a depth is read back through a shader.
4. **Instances and indirect draws**. Tests: several instances; `firstInstance`; a compute shader that decides
   what is drawn; a count of 0.
5. **The compute queue**: `SyncPoint`, `Compute` lists. Tests: a result passed from one queue to the other, in
   both directions, many times; a resource destroyed while the second queue still uses it.
6. **Automatic exposure**, and the sandbox, which uses it. Tests: the histogram of a known image; the limits;
   the speeds; the background does not count; a reset. Done when turning the lights of the sandbox off and
   on makes the image adapt.

## Alternatives considered

- **Compute and shadows in one ADR.** One discussion, but many steps before the first shadow, and decisions
  about shadows taken before compute has been used. Not chosen.
- **Simple shadow maps first**, in an atlas, then virtual ones. Shadows sooner, and lighter for small GPUs,
  but a second method to write and to keep. Not chosen.
- **One queue only.** Simpler, and enough for the exposure. Two were chosen now: the submission and the
  lifetime of resources depend on it, and changing them later would touch everything.
- **Barriers worked out by the RHI.** Nothing to write, but the backend would have to follow every resource
  across lists and queues, and ADR-0016 already made them the engine's job. A render graph above the RHI, as in
  Unreal and Unity, may come once there are more passes. Not chosen.
- **`SV_InstanceID` for the number of the object.** Shorter, but its value differs between D3D12 and Vulkan
  when `firstInstance` is not 0. Not chosen.
- **Exposure computed entirely on the GPU.** No delay, but the lights would have to be multiplied in the
  shaders, and the result could not be tested in C++. Not chosen.
- **Average brightness instead of a histogram.** Half the code, but a small very bright lamp, or a large dark
  corner, changes the whole image. Not chosen.
- **Automatic exposure by default**, as in Unreal. Nothing to set, but the same light would not always look the
  same, which is confusing while building a scene. Not chosen.

## Consequences

- The GPU can compute, write its own data and decide what it draws: what virtual shadow maps need, and also
  Forward+, particles or bloom.
- The sandbox adapts to its lights, instead of using an exposure chosen for them.
- **No shadow yet** at the end of this ADR.
- Two queues bring a new kind of bug: a missing `SyncPoint` gives a wrong image from time to time, and the
  debug layer does not always see it. Hence the rule of section 7: one queue, unless a measure says otherwise.
- The measured exposure depends on the frame rate and on the GPU: tests of the `Renderer` keep the `Manual` mode.
- OpenGL will not run anything at the same time, and stays the last backend.
- All shaders are rebuilt: `.shader` files of version 3 are refused.
