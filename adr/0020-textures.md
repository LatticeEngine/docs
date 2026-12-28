# ADR-0020 — Textures: copies to video memory, separate samplers, linear colours, images and mipmaps

- **Date:** 2026-12-24
- **Status:** Accepted (formats of `readTexture`, section 5, extended by
  [ADR-0021](0021-renderer-and-lighting.md); formats of sampled textures, sections 2 and 9, by
  [ADR-0026](0026-models-and-motifs.md))

## Context

The sandbox draws a cube with one flat colour per face
([ADR-0019](0019-depth-and-indexed-geometry.md)). Drawing an image on it needs parts the engine
does not have:

- **A copy to video memory.** The CPU cannot write a texture in place: its pixels go into an upload
  buffer, then the GPU copies them. Vertex and index buffers skip this today: they stay in an upload
  heap, which a discrete GPU reads across the PCIe bus at every draw.
- **Textures and samplers in shaders.** [ADR-0018](0018-resource-binding.md) fixed the model, slots
  `t` and `s`, and left the rest to this ADR.
- **A colour convention.** Image files store colours in **sRGB**, a curve that gives more values to
  dark tones. Adding or averaging colours, as filtering and lighting do, is only right on **linear**
  values. Today the engine converts nothing.
- **Pixels to put in the texture**: an image file, and its smaller versions (**mipmaps**), without
  which a distant texture shimmers.

The tests have a gap too: they cannot read pixels back, so the cube was checked by eye.

A few D3D12 notions this ADR relies on, in addition to those of ADR-0018:

| Notion | What it is |
|---|---|
| **Default, upload, readback heaps** | video memory; memory the CPU writes and the GPU reads; memory the GPU writes and the CPU reads |
| **SRV** | the descriptor of a texture read by shaders. It cannot be a root parameter: it needs a descriptor table |
| **Sampler** | how a texture is read: filtering between pixels, and what happens outside `[0, 1]` |
| **Shader-visible heap** | the only kind of descriptor heap shaders read. A sampler one holds 2048 descriptors at most |

How the reference engines do it:

| Subject | Unreal | Unity |
|---|---|---|
| Samplers | RHI objects of their own (`FRHISamplerState`), separate from textures | settings of the texture (Filter Mode, Wrap Mode); shaders can also name an inline sampler |
| Colours | linear, with an sRGB flag per texture | Linear or Gamma, per project; HDRP only supports Linear |
| Mipmaps | computed in the editor, when the image is imported | same; `GenerateMips` on the GPU for render textures |
| Reading pixels back | `FRHIGPUTextureReadback`, asynchronous | `AsyncGPUReadback`; `ReadPixels` blocks |

## Decision

### 1. Copies are grouped, and run before the next draws

`createBuffer` and `createTexture` keep their simple form: they take the data and return a handle
usable at once. Behind them, the device:

1. creates the resource in a **default heap**;
2. copies the data into a **staging buffer** (upload heap), so the caller's memory can be reused right
   after the call;
3. records the GPU copy in a command list of its own, the **upload list**.

The upload list is sent by the next `submit`, `endFrame` or `waitIdle`, whichever comes first, and
always **before** the work of that call. A resource created during a frame can therefore be drawn in
that same frame.

- The CPU never waits for a copy. Staging buffers and command allocators are released through the
  fence, like destroyed resources (ADR-0016, section 3).
- One staging buffer per resource, for now. Sharing larger blocks can come later, without any change
  to the API.
- **Vertex and index buffers** use this path. `BufferDesc` does not change.
- `setConstants` does not change: its data is new at every frame, an upload heap suits it.

### 2. Textures read by shaders

`TextureUsage` gets **`Sampled`**, and `TextureDesc` gets **`levels`**:

| New type `TextureLevel` | |
|---|---|
| `data` | the pixels of one level, first row at the top |
| `rowPitch` | bytes from one row to the next; 0: rows follow each other without padding |

- `levels[0]` is the full image, `levels[1]` is half its size, and so on: the width of level `i` is
  `max(1, width >> i)`, and the same for its height. The span's size is the number of mipmaps.
- **One level** is valid (no mipmaps), so is a chain that stops before 1×1. More levels than the size
  allows, or no level at all, is an error.
- The accepted formats are `RGBA8Unorm` and `RGBA8UnormSrgb` (section 4).
- A sampled texture never changes after its creation, and the device leaves it ready to be read: the
  user writes no barrier for it.
- A depth target must have no `levels`.

The RHI never computes mipmaps. It copies the levels it is given: **supplied by the user** or
**generated** (section 6), it makes no difference to it.

Texture coordinate `(0, 0)` is the **top left** corner of the image, on every backend.

### 3. Samplers are objects of their own

`rhi::Device` gets `createSampler(const SamplerDesc&)`, which returns a `SamplerHandle`.

| `SamplerDesc` | Default | Role |
|---|---|---|
| `filter` | `Linear` | between pixels: `Nearest` (sharp) or `Linear` (smooth) |
| `mipFilter` | `Linear` | between two mipmaps: `Nearest` or `Linear` |
| `addressU`, `addressV` | `Repeat` | outside `[0, 1]`: `Repeat`, `Clamp` or `Mirror` |
| `maxAnisotropy` | 1 | from 1 (off) to 16: sharper surfaces seen at a grazing angle; needs `Linear` filters |

- **The same description gives the same handle.** The device keeps the samplers it created, until it is
  destroyed: there is no `destroy(SamplerHandle)`. A game uses a handful of them, and graphics APIs
  limit their number.

New in `rhi::CommandList`:

| Method | Role |
|---|---|
| `setTexture(slot, texture)` | the shaders read `texture` at `register(t<slot>)` |
| `setSampler(slot, sampler)` | the shaders read `sampler` at `register(s<slot>)` |

- **16 texture slots** (`t0` to `t15`) and **8 sampler slots** (`s0` to `s7`).
- As for constants, bindings stay across pipelines and are forgotten by `begin()`.
- `draw` and `drawIndexed` check that every slot the shaders read is set, with a texture that still
  exists. If not, they log an error and skip the draw.

### 4. Colours are linear in shaders, sRGB in images and on screen

- `Format` gets **`RGBA8UnormSrgb`**. The GPU converts it to linear when a shader reads it, before
  filtering, and back to sRGB when a shader writes to it.
- **The back buffer is written as sRGB**: `SwapChain::format()` returns `RGBA8UnormSrgb`. D3D12 does not
  accept this format for the images of a flip-model swap chain: they stay `RGBA8_UNORM`, and only their
  render target view is sRGB.
- **Every colour given to the engine as floats is linear**: `clearColor`, vertex colours, constants.
- Images that hold **colours** are sRGB. Images that hold **data** (normals, roughness) are linear, and
  use `RGBA8Unorm`.
- `Math/Color.h`, new in Core, holds `srgbToLinear` and `linearToSrgb`, to enter a colour picked in an
  image editor.

The current colours of the sandbox will look **lighter**: 0.2 was sent to the screen as it was, and is
now a linear value, shown as about 0.48.

### 5. Reading pixels back, asynchronously

| Method | Role |
|---|---|
| `CommandList::readTexture(texture, level = 0)` | records a copy of one level to a readback heap; returns a `ReadbackHandle` |
| `Device::takeReadback(handle)` | the pixels (format, size, bytes without row padding) once the GPU has made the copy; nothing until then |
| `Device::destroy(ReadbackHandle)` | gives up a copy that is no longer wanted |

- `takeReadback` **never blocks**. When it gives the pixels, it releases the handle.
- Code that can wait, such as a test, calls `submit`, `waitIdle`, then `takeReadback`: no blocking
  version is needed.
- `ResourceState` gets **`CopySource`**, the state a back buffer must be in: `RenderTarget` →
  `CopySource` → `RenderTarget`, inside `onRender`. A `Sampled` texture needs no barrier here either: the
  backend records them around the copy.
- Textures in the two RGBA8 formats can be read, among them the back buffer. The bytes are those stored:
  for an sRGB texture, sRGB values.

### 6. A new module, `Image`

`src/Runtime/Image`, namespace `lattice::image`, depends on Core only. It knows neither the RHI nor the
GPU, so it is tested without either.

| | |
|---|---|
| `Image` | width, height, `ColorSpace` (`Srgb` or `Linear`), and its levels, always 4 × 8 bits per pixel |
| `loadImage(path, colorSpace)` | reads a file into an image of one level; nothing, and an error in the log, if it fails |
| `generateMips(image)` | fills the levels below the first, down to 1×1 |

- **Mipmaps are generated by the CPU.** Each pixel is the average of the pixels it covers in the level
  above, computed on **linear** values for an sRGB image. The result is the same on every backend.
- **Files are decoded by [stb_image](https://github.com/nothings/stb)**: one C file, MIT or public domain,
  copied to `engine/third_party/stb/` and compiled in a single private source of the module. PNG, JPEG,
  TGA and BMP are enabled. The engine opens the file itself and gives stb_image its bytes, which avoids
  trouble with accents in Windows paths.
- stb_image is a **first step**: the engine's own decoders are meant to replace it, much later and in an
  ADR of their own. No header of the module names it, so replacing it will only change that one source.
- stb_image is not hardened against malicious files: it is for the game's own images, not for files
  received from the network.
- **Engine** links both modules, and gets a helper, `createTexture(device, image, name)`, that builds the
  `TextureDesc` of an image.

The two ways to get mipmaps:

```cpp
// Generated.
std::optional<image::Image> crate = image::loadImage("assets/crate.png", image::ColorSpace::Srgb);
image::generateMips(*crate);
rhi::TextureHandle texture = engine::createTexture(device(), *crate, "Crate");

// Supplied: each level made by an artist, or by a tool.
const std::array levels{ rhi::TextureLevel{ level0 }, rhi::TextureLevel{ level1 } };
desc.levels = levels;
rhi::TextureHandle texture = device().createTexture(desc);
```

### 7. In the D3D12 backend

- **Root signatures** (ADR-0018, section 3) keep one root CBV per constant buffer, `bi` being parameter
  `i`. Then come at most two tables: textures, then samplers. Their sizes are rounded up by tiers: 0, 1,
  2, 4, 8 or 16 textures, and 0, 1, 2, 4 or 8 samplers. The cache is keyed by the three tiers.
- **SRVs** are created once, in a heap shaders do not see, with a free list like depth views. Before a
  draw whose textures changed, they are copied side by side into a shader-visible heap, shared between
  the frames in flight: each frame writes to its own part, and starts it again in `beginFrame`.
- **Sampler tables** are kept by combination: the same samplers in the same order reuse the same table.
  Samplers are never destroyed, so a table never goes stale.
- The places of a table that no shader reads are filled with a null view or a default sampler.
- A full heap is an error, and the draw is skipped.

None of this shows in `RHI/`. The other backends have direct equivalents:

| This ADR | Vulkan | OpenGL |
|---|---|---|
| Upload list | staging buffer, `vkCmdCopyBufferToImage` | `glTexSubImage2D`, done by the driver |
| `setTexture`, `setSampler` | sampled image and sampler in a descriptor set | texture and sampler objects bound to a unit (shaders combine the pair) |
| `RGBA8UnormSrgb` | `VK_FORMAT_R8G8B8A8_SRGB` | `GL_SRGB8_ALPHA8`, `GL_FRAMEBUFFER_SRGB` |
| Readback | host-visible buffer and fence | pixel buffer object and `glFenceSync` |

### 8. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0018, section 3**: root signatures also hold tables, and are cached by three tiers.
- **ADR-0018, section 4**: the shader tool accepts `Texture2D` (`t0` to `t15`) and `SamplerState` (`s0` to
  `s7`). Anything else still fails the build, arrays of textures and comparison samplers included. The
  `.shader` format goes to **version 2**, with two new binding kinds; their size is 0.
- **ADR-0019, section 1**: vertex and index buffers move to video memory.

### 9. Out of scope

- Textures the GPU draws into and then reads, and mipmaps generated by the GPU, which they will need.
- Compressed formats (BC1 to BC7), HDR formats, cube maps, texture arrays, volumes.
- Changing the contents of a buffer or a texture after its creation.
- Streaming, a dedicated copy queue, loading on another thread.
- The engine's own image decoders (section 6).
- An asset system: conversion at import, identifiers, sharing the same file between objects.
- Materials, transparency.

### 10. Order of implementation

1. **Readback**: `CopySource`, `readTexture`, `takeReadback`. First, because every later step is tested
   with it. Tests: a cleared back buffer gives the right bytes, nothing is given before the copy is done,
   a handle is taken only once.
2. **Linear colours**: `Math/Color.h`, `RGBA8UnormSrgb`, the back buffer. Tests: a linear clear colour is
   read back as its sRGB value.
3. **Grouped copies**, and buffers in video memory. Tests: a mesh created during a frame is drawn in that
   frame; a buffer destroyed before its copy is sent; no message from the debug layer.
4. **`createTexture` for `Sampled`**, with its levels. Tests: invalid descriptions, row pitch, one level,
   partial and full chains, the contents read back.
5. **Samplers**: `createSampler`. Tests: the same description gives the same handle, invalid anisotropy.
6. **Shader tool and `.shader` version 2**. Tests: round trip, version 1 refused, a shader using `t16` or
   an unsupported resource fails the build.
7. **`setTexture`, `setSampler`**, root signatures and descriptor heaps. Tests, on pixels read back: each
   filter and address mode, the right mipmap, a missing texture or sampler, a full heap.
8. **The `Image` module**: `loadImage`, `generateMips`. Tests without a GPU: each file format, a missing
   or damaged file, odd sizes, an average computed on linear values.
9. **A textured cube in the sandbox**: first a checkerboard made in C++, then a PNG with generated
   mipmaps. Done when the image is upright on every side face, and does not shimmer when the cube is far.

## Alternatives considered

- **A blocking copy in `createTexture`.** The simplest to write, but loading 200 textures would wait for
  the GPU 200 times. Not chosen.
- **A dedicated copy queue.** Copies run while the GPU draws, which suits the streaming of large worlds.
  It needs synchronization between queues and has no OpenGL equivalent. Can come later behind the same
  API.
- **A fixed set of samplers known to every shader.** Nothing to create or bind, and no sampler heap to
  manage, but any new setting means changing the engine. Not chosen.
- **Sampler settings in `TextureDesc`.** Convenient, and close to what Unity shows in its inspector, but
  a texture could not be read in two ways, and it ties two things that D3D12 and Vulkan keep apart. Not
  chosen.
- **Colours left as they are until lighting.** No visible change now, but every colour chosen until then
  would have to be corrected. Not chosen.
- **Mipmaps generated by the GPU.** Much faster, and needed one day for textures the GPU draws. D3D12
  has no function for it: it takes an internal shader, one view and one barrier per level. For images
  loaded from files, the CPU is enough. Not chosen for now.
- **`generateMips` as a flag of `TextureDesc`.** Shorter to use, but it hides a slow computation in the
  RHI, and each backend would have to agree on the result. Not chosen.
- **The engine's own image library**, with one decoder per format behind `loadImage`. No dependency, and
  worth writing one day, but PNG alone means DEFLATE decompression, filters and interlacing, and JPEG is
  harder still. Postponed: textures should not wait for it.
- **libpng or libspng.** Sturdier, but PNG only, and they need zlib. **WIC**, built into Windows, would
  have to be replaced on other systems. Not chosen.
- **A blocking `readTexture`.** Enough for tests and screenshots, but unusable during a game. `waitIdle`
  followed by `takeReadback` gives the same result. Not chosen.

## Consequences

- The engine draws images, and its meshes are read from video memory. On an integrated GPU, which shares
  the system's memory, the gain is small.
- Tests can check real pixels, not only the absence of errors.
- Every colour must be chosen in linear, or converted with `srgbToLinear`. A colour that looks too light
  or too dark is most often a texture with the wrong `ColorSpace`.
- Loading a large image with its mipmaps takes CPU time, on the thread that calls it. Loading in the
  background, or mipmaps computed at build time, will come with the asset system.
- A resource takes twice its size in memory until its copy is done.
- The engine ships its first third-party code. Its licence must be kept with it, and its updates followed
  by hand.
- All shaders are rebuilt: `.shader` files of version 1 are refused.
