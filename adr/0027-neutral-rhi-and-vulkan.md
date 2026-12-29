# ADR-0027 — A neutral RHI, then a Vulkan backend

- **Date:** 2026-12-28
- **Status:** Accepted

## Context

[ADR-0016](0016-render-hardware-interface.md) planned three backends. Only Direct3D 12 exists, and the RHI has grown with it for ten
ADRs: compute, a second queue, indirect draws, compressed textures. An interface with a single implementation takes its shape,
without anyone deciding it. A second backend shows where, and the longer it waits, the more code relies on it.

What Direct3D left in the RHI today:

| Rule of the RHI | Where it comes from |
|---|---|
| A storage buffer is in the `Common` state at the start of each list, and its first use needs no barrier | D3D12 puts buffers back in `COMMON` after each submission, and leaves that state by itself |
| A texture keeps its state from one list to the next, a buffer does not | the same |
| `updateBuffer` wants `Common`, and gives it back | the same |
| `barrier` accepts `ShaderRead` in a compute list, where it means something else | D3D12 has one state for pixel shaders and one for the others; the backend removes a bit |
| A vertex attribute is found by its semantic, `"POSITION"` | the input layout of D3D; Vulkan only knows a number |
| The back buffer is `RGBA8UnormSrgb` | always there in D3D12; many Vulkan drivers only offer blue first |
| The tests of drawing create a `D3D12Device` | there was nothing else |

Facts checked on the development machine:

- **The DXC of the Windows SDK cannot write SPIR-V**: "SPIR-V CodeGen not available", for our 33 engine shaders, with versions
  1.6 and 1.7. [ADR-0017](0017-shaders.md) says it can: it is wrong.
- The GTX 1060 has Vulkan 1.4, and every feature named in this ADR.
- The Vulkan SDK has to be installed again: `VULKAN_SDK` names a folder that no longer exists.

| Notion | What it is |
|---|---|
| **SPIR-V** | the bytecode of Vulkan, as DXIL is the one of D3D12 |
| **Validation layers** | the debug layer of Vulkan, installed with its SDK |
| **Image layout** | how the GPU arranges a texture in memory for a use; a barrier changes it |
| **Descriptor set** | a group of resources given to the shaders at once |
| **Lavapipe** | a Vulkan driver that runs on the CPU, from the Mesa project; what WARP is to D3D12 |

How the reference engines do it. Unity's native code is closed: its column says what its documentation shows.

| Subject | Unreal | Unity |
|---|---|---|
| States | `ERHIAccess`, the same for all; reading from compute and from drawing are two of them (`SRVCompute`, `SRVGraphics`) | hidden, worked out by the engine |
| Vertex attributes | a number, `ATTRIBUTE0` in HLSL | a fixed list: `Position`, `Normal`... |
| Shaders | HLSL, compiled once per API | same |
| Video memory | its own allocator | its own |

What was chosen before this ADR: the whole RHI is made neutral **before** Vulkan is written, our own memory allocator, a software
driver in the CI, and Windows only.

## Decision

## Part 1: a neutral RHI

Only the interface, the D3D12 backend and their users change. **The image must stay the same.**

### 1. The same states for buffers and textures

`Common` disappears, and two states are added:

| State | Meaning | D3D12 | Vulkan |
|---|---|---|---|
| `ShaderRead` | read by shaders of any stage | both `SHADER_RESOURCE` states | `SHADER_READ_ONLY_OPTIMAL`, all shader stages, and vertex attributes for a buffer |
| **`ComputeRead`** | read by compute shaders only | `NON_PIXEL_SHADER_RESOURCE` | the same layout, compute stage only |
| **`CopyDest`** | written by `updateBuffer` | `COPY_DEST` | transfer write |

`Present`, `RenderTarget`, `DepthWrite`, `CopySource`, `ShaderWrite` and `IndirectArgument` keep their meaning.

- **Buffers follow the rule of textures**: a storage buffer is created in `ShaderRead`, and keeps its state from one list to the next.
  Every change of use needs a barrier, the first one of a list too.
- `updateBuffer` wants `CopyDest`, `readBuffer` wants `CopySource`, and neither changes the state. Two updates in a row of the same
  bytes need a barrier from `CopyDest` to `CopyDest`.
- The return of buffers to `COMMON` becomes a secret of the D3D12 backend. It remembers which buffers a list has used, and gives D3D12
  the state it expects.
- **In Debug, the RHI checks the states of the storage buffers itself**, as the RHI validation of Unreal does. D3D12 cannot: the first
  barrier of a list may be missing or wrong, and neither it nor its debug layer says so. Each list notes the state it first needs, and
  the device compares when the list is submitted. An error in the log gives the name of the buffer and both states. The class,
  `BufferStates`, is in the `RHI` module: every backend uses it. Textures do not need it, the debug layers follow them.

### 2. Going from one queue to the other

- A compute list accepts barriers between `ComputeRead`, `ShaderWrite`, `IndirectArgument`, `CopySource` and `CopyDest`. The others are
  logged and ignored, `ShaderRead` included.
- A graphics list puts the resource in one of these states before the compute list takes it, and takes it back from there after. There
  is no state in the middle any more.
- Both queues can read a resource in `ShaderRead` at the same time, without a barrier, as today.

### 3. Vertex attributes have a number

```cpp
constexpr std::array<rhi::VertexAttribute, 2> kLayout{ {
    { .location = 0, .format = rhi::Format::RGB32Float, .offset = offsetof(Vertex, position) },
    { .location = 1, .format = rhi::Format::RGB32Float, .offset = offsetof(Vertex, normal) },
} };
```

```hlsl
struct Input {
    float3 position : ATTRIBUTE0;
    float3 normal   : ATTRIBUTE1;
};
```

- As in Unreal, `location` N is `ATTRIBUTEN` in HLSL. The meaning is in the name of the variable.
- DXC numbers the inputs for Vulkan. **`lattice_shader_tool` refuses a vertex shader whose attributes are not `ATTRIBUTE0`, `1`, `2`...
  in the order of the struct**, so that both numberings are the same. There are at most 16, what every Vulkan GPU accepts.
- Between the vertex and the pixel shader, semantics stay: both APIs already want the same fields in the same order.

### 4. The rest

- **`Format::BGRA8UnormSrgb`**, for the back buffer. The engine already asks `SwapChain::format()`, and `readTexture` accepts it. So does a
  render target, so that the tests need no window; a sampled texture does not.
- **`draw` without a vertex buffer starts at vertex 0**, or logs an error and draws nothing: `SV_VertexID` counts from `firstVertex` in Vulkan, and from 0
  in D3D12.
- **Tests run on every backend.** Those that only use the RHI move from `tests/D3D12RHI` to `tests/RHI`, and take the backend as a
  parameter. So do the ones of `Renderer`, of `AssetManager` and those of `Application` that draw. `tests/Support/DeviceTest.h` creates
  the device, and fails a test on any message of the debug layer or of the validation layers. It is the only place to change for a new
  backend. Those that look inside D3D12 stay where they are; three in shared files are skipped on the other backends.
- **`-d3d12` and `-vulkan` on the command line**, planned by ADR-0016 and never written.

## Part 2: the `VulkanRHI` module

### 5. The SDK, and how Vulkan is loaded

- The **Vulkan SDK** gives the headers, the validation layers and a DXC that writes SPIR-V. Without it, the backend is not built, and
  CMake says so (ADR-0016). The CI fails instead: it must never skip Vulkan in silence.
- **`vulkan-1.dll` is loaded when the device is created**, not linked: it comes with the driver of the graphics card. A machine
  without Vulkan still starts, on D3D12. As in Unreal, the functions are in a table that we write.
- The device needs Vulkan **1.3** and: `scalarBlockLayout`, storage images without a format, `shaderClipDistance`, `shaderDrawParameters`, several indirect draws
  at once (`multiDrawIndirect`) with a count and a first instance, anisotropy, BC textures, constant buffers of 64 KiB. If one is missing, the log names it, and
  `createDevice` falls back.

### 6. Shaders: two compilers, one source

| | D3D12 | Vulkan |
|---|---|---|
| Compiler | DXC of the Windows SDK, `LATTICE_DXC` | DXC of the Vulkan SDK, `LATTICE_DXC_SPIRV` |
| File | `Name.vs.d3d12.shader` | `Name.vs.vulkan.shader` |
| Flags added | none | `-spirv -fspv-target-env=vulkan1.3 -fvk-use-dx-layout -fspv-use-unknown-image-format`, and the shifts below |

- The Windows SDK keeps DXIL: D3D12 wants it signed, and nothing changes for the shaders that work.
- **`-fvk-use-dx-layout`** gives the constants and the structs the same bytes as in D3D12: one C++ struct for both.
- **`-fspv-use-unknown-image-format`**: otherwise DXC guesses the format of a `RWTexture2D` from its type, 4 x 32 bits for a `float4`, and
  our images have 4 x 16.
- **`-fvk-support-nonzero-base-vertex` and `-fvk-support-nonzero-base-instance`** make `SV_VertexID` and `SV_InstanceID` count from 0 at each
  draw, as in D3D12. They ask for `shaderDrawParameters`.
- **In Debug, the SPIR-V is compiled with `-O1 -Zi`**, and the DXIL with `-Od -Zi`. With `-Od`, the SPIR-V keeps resources that the shader
  never reads, and the pipeline does not have them.
- **An `Interlocked...` on a texture needs its format in the shader**: `[[vk::image_format("r32ui")]]`, inside `#ifdef __spirv__` because the
  DXC of the Windows SDK refuses it.
- In HLSL, `b0`, `t0`, `s0` and `u0` are four places. Vulkan has one row of numbers, so each letter is shifted:

| Registers | `b0`–`b7` | `t0`–`t23` | `s0`–`s7` | `u0`–`u7` |
|---|---|---|---|---|
| Bindings | 0–7 | 8–31 | 32–39 | 40–47 |

- `lattice_shader_tool` keeps reading the bindings, their names and their members in the DXIL, and writes them in both files. It checks
  that the SPIR-V uses the same bindings, and stops the build if not. No new library. `ShaderFormat::SPIRV` joins `DXIL`.

### 7. How the RHI maps to Vulkan

| RHI | D3D12 today | Vulkan |
|---|---|---|
| `setRenderTarget` | `OMSetRenderTargets` | dynamic rendering, begun at the first draw or clear and ended by what cannot be inside: a barrier, a dispatch, a copy, another target |
| `barrier` | `ResourceBarrier` | `vkCmdPipelineBarrier2` |
| Viewport | y up | negative height (ADR-0007) |
| Pipeline | root signature by tiers | pipeline layout with one descriptor set, made from the bindings of its shaders; one per pipeline for now, not yet shared by those that read the same things |
| `setConstants` | linear allocator, root CBV | the same allocator, dynamic uniform buffer: only an offset changes |
| `setTexture`, `setBuffer`... | descriptor tables | a new descriptor set at the next draw, only if something changed |
| Frames, `SyncPoint` | fences | one timeline semaphore per queue, which counts as a fence does |
| Compute queue | always there | a family without graphics; without one, the graphics queue |
| `name` | `SetName` | `vkSetDebugUtilsObjectNameEXT` |

- Descriptor sets come from pools that belong to a recording of a command list, and are emptied together when it is recorded again: the
  GPU has then finished the frame it was in.
- Resources are shared by both queue families (`CONCURRENT`): the RHI has no notion of an owner. It can cost some compression on
  render targets with some GPUs, to be measured before doing more.
- **`present` also takes the next image**, so `currentBackBuffer` stays a simple getter. If the window has changed meanwhile, the
  backend makes its images again.

### 8. Our own memory allocator

D3D12 gives each resource its memory. Vulkan lets us do the same, but some drivers stop at 4096 allocations.

- Memory is taken in **blocks of 64 MiB**, one list of blocks per type of memory. A resource takes the first free place that is large
  enough and well aligned. Free places that touch become one.
- Buffers and textures have **separate blocks**: Vulkan asks for a distance between them otherwise.
- A resource larger than half a block has an allocation of its own, as the shadow pool.
- An empty block is given back, except the last one of its type.
- Blocks the CPU writes stay mapped.
- The part that places and frees only handles numbers: its tests need no GPU.

### 9. Debugging and the CI

- In Debug, the **validation layers** are on, and their messages go to the logger. The tests also turn on **synchronization validation**,
  which finds missing barriers: it will check Part 1 as well.
- The CI installs the Vulkan SDK and **lavapipe**, each at a fixed version whose SHA-256 is checked. The tests of drawing run there as
  they do on WARP.
- If lavapipe lacks a feature of section 5, its tests are skipped with the reason, and this ADR is updated.

### 10. Out of scope

- **Linux**: a window, a keyboard and a mouse in `Platform`. It gets its own ADR.
- **OpenGL.** It will need another layout for the constants than `-fvk-use-dx-layout`.
- Vulkan by default on Windows: D3D12 stays the default.
- A cache of pipelines on the disk, a copy queue, bindless, a render graph that writes the barriers.

### 11. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0016, section 6**: `SwapChain::present` also takes the next image.
- **ADR-0017, section 2**: two DXC, since the one of the Windows SDK does not write SPIR-V.
- **ADR-0022, sections 5 and 7**: buffers keep their state, and `Common` disappears.

### 12. Order of implementation

Part 1, where the sandbox and the tests must show the same image after each step:

1. **States**: `ComputeRead`, `CopyDest`, no more `Common`; D3D12 backend, `Renderer`. Tests: a buffer written in one list and read in the
   next; a barrier first in a list; both queues in both directions; a forgotten barrier is an error; nothing from the debug layer.
2. **Attributes by number**: `VertexAttribute`, shaders, `lattice_shader_tool`. Tests: a missing number or a wrong order stops the build.
3. **Tests shared by the backends**, `BGRA8UnormSrgb`, the rule of `draw`, the command line.

Part 2, the Vulkan backend:

4. **SPIR-V**: the second DXC, `.vulkan.shader`, the check of the bindings, the SDK in the CI. Tests: every shader of the engine
   compiles; a file of the wrong format is refused.
5. **Device and swap chain**: loading, choice of the GPU, queues, frames, validation layers, lavapipe in the CI. **A window with a colour.**
6. **Memory and buffers**: allocator, copies, `readBuffer`. Tests: the allocator alone, with thousands of random requests; bytes that come
   back the same.
7. **Pipelines, constants and draws. The first triangle.**
8. **Textures, samplers, depth**: every format, mipmaps, `readTexture`. Tests: those of D3D12, on both.
9. **Compute**: storage resources, instances, indirect draws, then the second queue.
10. **The `Renderer` and the sandbox on Vulkan.** Tests: the same scene drawn by both backends gives the same image, within a small
    tolerance. Frame times of both, in Release, are written here.

Measured at the end of step 10, on the development machine (GTX 1060, 1280 x 720, Release, vertical synchronization turned off for the
measure): the sandbox draws about 117 images per second with D3D12 and 118 with Vulkan, **8.5 ms per image for both**. In the test
that compares the images, no channel of a pixel differs by more than 1 out of 255.

## Alternatives considered

- **Making the RHI neutral step by step, while writing Vulkan.** Each change would answer a problem that was met, not guessed. Not
  chosen: with the interface settled first, the backend is written once. Section 1 may still need a correction at step 9.
- **A Vulkan backend that imitates D3D12.** Nothing to change in the RHI, but it would follow the rules of an API that is not its own, and
  OpenGL after it.
- **Buffers with no state at all**, and one large barrier at the start of each list. Little to write, and cheap in Vulkan, but textures and
  buffers would keep two rules.
- **Semantics kept, and turned into numbers by the tool.** Shaders easier to read, but one more table in the `.shader` files, for names
  that only D3D knows.
- **Vulkan Memory Allocator**, by AMD. Tested by many games, but a large library that hides what this project wants to learn. The
  allocator is behind the backend: it can be replaced without touching the rest.
- **volk**, to load the functions of Vulkan. Small and well known, but one more library for a table.
- **The DXC of the Vulkan SDK for both formats.** One compiler, but a machine without the Vulkan SDK could not build at all.
- **Render passes and framebuffers.** The old way of Vulkan, better on phones, but more objects, and the RHI has nothing like them.
- **Only building Vulkan in the CI.** Faster, but errors would be found only on the machine of the author.

## Consequences

- The RHI says what it means, and two APIs check it. A third one, or a console, has a clearer path.
- Two debug layers read the same frames: some errors of D3D12 may be found by the one of Vulkan.
- **Three steps before the first line of Vulkan**, without anything new on the screen.
- More barriers to write around `updateBuffer`. A forgotten one is an error everywhere, not only where the API complains.
- Every vertex shader changes, those of the tests too.
- Shaders are compiled twice, and shared tests run twice: the build and the CI will be longer.
- Each new feature of the RHI must now be written for both backends.
