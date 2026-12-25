# ADR-0023 — Temporal anti-aliasing and upscaling

- **Date:** 2026-12-25
- **Status:** Accepted

## Context

The edges of objects are jagged: each pixel looks at one point of the scene, and is either inside an object or
outside it. The virtual shadow maps that come next bring a second flaw: their soft edges are averages of a few
random samples per pixel, which leaves some **grain**.

Both have the same remedy: more samples per pixel. Drawing them all in one frame is too slow, above all on the
development machine (Intel Iris Xe). **Temporal anti-aliasing** spreads them over several frames: each one looks
at a slightly different point, and the results are averaged.

This ADR therefore comes **before the shadows, which become ADR-0024**. Where
[ADR-0022](0022-compute.md) says ADR-0023 about shadows, read ADR-0024.

A few notions this ADR relies on:

| Notion | What it is |
|---|---|
| **Jitter** | the image is moved by less than a pixel, differently at each frame |
| **History** | the average of the previous frames |
| **Motion vector** | where the point shown by a pixel was in the previous frame |
| **Ghosting** | the trail an object leaves when the history is wrong and is kept anyway |
| **Upscaling** | the scene is drawn smaller than the window, and the history fills in the details |

How the reference engines do it:

| Subject | Unreal | Unity |
|---|---|---|
| Method | TSR, which upscales; TAA before it | TAA; STP, which upscales (Unity 6) |
| Motion | written with the colours, or in the depth pass (a setting) | a pass for the objects that move, the camera for the others |
| Default | on | off, chosen on each camera |
| Size of the scene | `r.ScreenPercentage` | `renderScale` of the pipeline asset |

## Decision

### 1. Settings of `Camera`

| Setting | Default | Role |
|---|---|---|
| `setAntiAliasing(None / Temporal)` | **`Temporal`** | `None`: each frame stands alone, and the image is predictable |
| `setRenderScale(scale)` | 1 | from 0.5 to 1: the size of the scene, compared to the window, on each side |
| `setSharpness(value)` | 0.3 | from 0 to 1: makes up for the slight blur of the average |
| `resetHistory()` | | after a cut: forgets the previous frames |

- At 1, the scene has the size of the window: this is plain anti-aliasing. At 0.67, it has less than half the
  pixels to light; at 0.5, a quarter.
- `None` ignores the render scale and the sharpness.
- `resetHistory()` and `resetExposure()` stay separate: a cut inside the same room needs only the first one.
- Another active camera, or another size, resets the history without being asked.

### 2. The frame

| | Pass | Size | Writes |
|---|---|---|---|
| 1 | **depth and motion** (new) | scene | depth, `RG16Float` motion |
| 2 | scene | scene | `RGBA16Float` colours |
| 3 | histogram, for the automatic exposure | scene | |
| 4 | **temporal** (new, compute; not with `None`) | scene to window | `RGBA16Float` history |
| 5 | tone mapping, with the **sharpness** | window | the target |
| 6 | **depth of the window** (new) | window | the depth given by the caller |

The passes are the same in both modes, except the fourth: there is one path to test.

### 3. Depth and motion first

- Every object is drawn twice: first its depth and its motion, without lighting, then its colours. The second
  time, only the pixels with **exactly the same depth** are kept: what is hidden is never lit.
- Both vertex shaders must give the same position to the last bit: it is computed by one function, in
  `SurfaceBefore.hlsli`, marked `precise`.
- The motion is the place in the previous image minus the place in this one, in fractions of the image, both
  **without the jitter**.
- `MeshRenderer` keeps the world matrix it was last drawn with, and `Renderer` the previous view and projection. An
  object that was not drawn in the previous frame counts as still: only the camera moves it.
- The background has no motion: it has one colour. A sky will need its own.

The shadows need this depth too, to know which pages the camera sees.

### 4. The depth now belongs to the `Renderer`

The scene can be smaller than the window, so it can no longer be drawn with the depth the caller gives. The
`Renderer` creates its own, and **copies it into `RenderTargets::depth`** at the end, at the size of the window. The
contract of `onRender` stays: what the game draws on top is still hidden by the scene
([ADR-0021](0021-renderer-and-lighting.md), section 10).

- Without a depth given by the caller, nothing is copied, and the scene is still drawn right. The automatic exposure
  then leaves out the background too, as it does with one ([ADR-0022](0022-compute.md), section 8).
- At a small scale, the copied depth is as coarse as the scene, and moves with the jitter: the edges of what is
  drawn on top can shimmer where they meet the scene.
- `Renderer::sceneTexture()` has the size of the scene.

### 5. Jitter

The projection moves by less than one pixel of the scene, along a **Halton sequence** (2, 3), which covers the
pixel evenly. It has 8 places at scale 1, and `8 / scale²` below, so that each pixel of the **window** gets about 8
samples: 18 at 0.67, 32 at 0.5. The culling uses the projection without the jitter.

### 6. The temporal pass

For each pixel of the window, a compute shader:

1. **gathers** the 3 x 3 closest pixels of the scene, weighted by their distance to it, jitter included;
2. finds the **motion**, taken from the closest of them to the camera: the edges of an object follow it;
3. reads the **history** there, with a Catmull-Rom filter, which blurs less than a linear one;
4. **clamps** it to the colours of the 3 x 3 pixels, by their mean and variance, in YCoCg: what is not visible any
   more is forgotten, which prevents ghosting. The mean follows the slope of the colours to the place of the pixel:
   below scale 1, several pixels of the window share the same 3 x 3, and the grid of the scene would show on
   reflections that move;
5. **blends** both. At scale 1, a new frame counts for about a tenth. Below, a pixel of the window that no sample
   fell close to keeps more of its history. The history keeps in its alpha how much it has gathered: after a
   reset, the first frames count for more.

- Very bright pixels are weighted by `1 / (1 + luminance)`: one of them alone would flicker.
- The scene is multiplied by the exposure before it is drawn. The history is therefore multiplied by **the ratio of
  the two exposures** when the automatic one moves; without it, every change of light would look like ghosting.
- Outside the previous image, the history is ignored.
- There are two history textures: one is read while the other is written, then they swap.
- It runs on the graphics queue: the frame waits for its result.

### 7. Textures at a smaller scale

A smaller scene makes the GPU pick smaller mipmaps, whose lost details the history cannot bring back. The samplers of
the materials therefore get a bias of `log2(scale)`: -1 at 0.5. The `Renderer` applies it itself, and surface
shaders do not change. The bias is rounded to a quarter of a level, to keep few samplers.

### 8. What the RHI needs

| Addition | D3D12 | Vulkan | OpenGL |
|---|---|---|---|
| `Format::RG16Float`, for a render target | `R16G16_FLOAT` | `R16G16_SFLOAT` | `GL_RG16F` |
| `PipelineDesc::depthCompare`: `Greater`, the default, or `Equal` | `DepthFunc` | `depthCompareOp` | `glDepthFunc` |
| A pipeline and `setRenderTarget` without a colour target, for a pass that only writes depth | 0 render targets | no colour attachment | `glDrawBuffer(GL_NONE)` |
| `SamplerDesc::mipBias`, from -2 to 2 | `MipLODBias` | `mipLodBias` | `GL_TEXTURE_LOD_BIAS` |
| `Device::samplerDesc`: what a sampler was created from, to make the biased one | kept by the device | the same | the same |

The motion and the colours are written in two passes: the RHI still draws into one colour target at a time.

### 9. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0021, section 9**: the steps between the scene and the target.
- **ADR-0021, section 10**: the depth `onRender` gets is a copy.

### 10. Out of scope

- **Shadows**: ADR-0024. Chosen since ADR-0022: the geometry of all meshes in one large shared buffer, so that one
  indirect draw reaches them all, and pages kept from one frame to the next, as the last step.
- A render scale that changes by itself to keep a frame rate.
- Comparing the depth with the one of the previous frame, if clamping colours proves not to be enough.
- FXAA, SMAA and MSAA; transparent objects and particles; motion blur.
- Animated meshes, whose vertices will need their previous place.

### 11. Order of implementation

1. **RHI**: the four additions of section 8. Tests: a pass that only writes depth; `Equal` keeps only the same
   depth; a motion written then read; a biased sampler reads another level.
2. **Depth first**: the depth of the `Renderer`, drawn before the colours, and its copy. Tests: the same images as
   before; what is drawn on top is hidden by the scene; a target of another size.
3. **Motion**. Tests: the camera moves, an object moves, an object comes back into view, nothing moves.
4. **Temporal pass at scale 1**: jitter, history, clamping, exposure. Tests: a still image converges to an average
   of many samples; an object that leaves no trail; a reset; a change of exposure.
5. **Render scale**: the sizes, the length of the jitter, the bias of the mipmaps. Tests: a still image at 0.5
   comes closer to the one at 1 than a simple enlargement does.
6. **Sharpness and the sandbox**, with keys to compare. Done when edges are smooth, moving objects leave no visible
   trail, and the time of a frame has been measured on the development machine at 1, 0.67 and 0.5.

Existing tests that compare pixels use `None`.

## Alternatives considered

- **TAA without upscaling.** Shorter, and upscaling could have come later. But it changes who owns the depth, the
  jitter and the filter: doing it now avoids writing the pass twice. Not chosen.
- **AMD FSR.** Good quality at once, but a large dependency that talks to D3D12 and Vulkan without going through the
  RHI, and nothing for OpenGL. Not chosen.
- **Motion written with the colours.** The geometry is drawn once, but the RHI needs several targets, surface
  shaders change, and the shadows need a depth pass anyway. Not chosen.
- **Motion from the camera only.** Almost nothing to write, but every object that moves leaves a trail. Not chosen.
- **Off by default**, as in Unity. Nothing changes for existing scenes, but shadows would show their grain until
  someone finds the setting. Not chosen.
- **Shadows first.** What they need is ready, but their grain could not be judged, nor their number of samples
  chosen. Not chosen.

## Consequences

- Edges are smooth, and later effects may use few samples per pixel: shadows first, then reflections.
- A slow GPU can draw at half the size and keep a usable image.
- Vertices are processed twice per frame. In exchange, no hidden pixel is lit.
- Measured on the development machine, before the last correction of section 6 (a few operations per pixel), with the sandbox at 1920 x 1080 in Release, without waiting for the screen. The
  time of a whole frame, three runs in a row (the machine speeds up and slows down by itself):

  | None | Scale 1 | Scale 0.67 | Scale 0.5 |
  |---|---|---|---|
  | 9.0 to 10.3 ms | 12.6 to 16.1 ms | 8.3 to 10.3 ms | 7.0 to 9.0 ms |
- The image depends on the previous frames: comparing screenshots needs `None`, or a still scene.
- Fine moving details, such as fences or thin branches, can still blur or shimmer: every method of this family has
  this limit.
- At scale 0.5, a small bright object that moves fast leaves a few speckles for some frames on what it uncovers, and the
  sharpest reflections keep a faint grid. 0.67 shows much less of both. Comparing the depths (section 10) is the next remedy.
- Four more textures: about 50 MB for a window of 1920 x 1080, at scale 1.
