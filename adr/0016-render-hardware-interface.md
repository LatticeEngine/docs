# ADR-0016 — An explicit Render Hardware Interface, D3D12 first

- **Date:** 2026-12-18
- **Status:** Accepted (`present`, section 6, superseded in part by
  [ADR-0027](0027-neutral-rhi-and-vulkan.md))

## Context

[ADR-0013](0013-platform-and-main-loop.md) gave the engine a window, input and a main loop, and
left two things to the RHI: the swap chain (*"the window creates no graphics context and no swap
chain: the RHI backend does"*) and the body of `onRender(alpha)`. The sandbox now opens a window
that draws nothing.

The project's plan, since its start, is a renderer that goes through a **RHI** (Render Hardware
Interface, as in Unreal) with three backends, in this order: **Direct3D**, then **Vulkan**, then
**OpenGL**. [ADR-0014](0014-engine-modules.md) already reserved the module names: `RHI`,
`D3D12RHI`, `VulkanRHI`, `OpenGLRHI`, `Renderer`.

Constraints:

- **The development GPU is a GeForce GTX 1060 3 GB** (Pascal). It runs Direct3D 12 at feature
  level 12_1 and Vulkan 1.3, but has **no mesh shaders, no hardware ray tracing, no variable rate
  shading**, and its driver does not offer D3D12 **enhanced barriers**. It has **3 GB of video
  memory**.
- Direct3D 12 and Vulkan are **explicit** APIs: the application records command lists, places the
  barriers between uses of a resource, and makes sure the GPU no longer reads a resource before
  freeing it. OpenGL does all of that in its driver.
- The engine is written for a filmed challenge: each step must end on something visible and
  testable (a cleared screen, then a triangle).

## Decision

### 1. An explicit interface, modelled on D3D12 and Vulkan

The RHI exposes what D3D12 and Vulkan have in common, not what OpenGL has:

- **Command lists** recorded by the engine, then submitted to a **queue**.
- **Barriers** are the engine's job: a command list says when a resource changes from one use to
  another (render target, shader resource, copy destination, present...). The states are those of
  D3D12's classic barriers and Vulkan's image layouts; **enhanced barriers are not used** (not on
  the development GPU).
- **Pipeline states** are built once, up front: shaders, input layout, blend, depth, rasterizer
  and render target formats in one object. No state is set piece by piece at draw time.
- The OpenGL backend will emulate this (barriers become no-ops or `glMemoryBarrier`, a pipeline
  state becomes a set of GL calls). That cost is accepted: OpenGL is the last backend.

**Feature baseline:** what the GTX 1060 supports, so that everything is tested on real hardware.
D3D12 feature level **12_0** minimum, Vulkan **1.3**, OpenGL **4.6**. Mesh shaders, ray tracing
and variable rate shading are not part of the RHI; they may come later as optional features,
queried at run time.

### 2. Resources are typed handles

The engine never holds a pointer to a backend object. A buffer, a texture or a pipeline is a
**handle**: a slot index and a generation, the same idea as `scene::NodeHandle`
([ADR-0012](0012-scene-graph.md)).

```cpp
namespace lattice::rhi {
    BufferHandle   vertices = device.createBuffer(desc);
    TextureHandle  target   = swapChain.currentBackBuffer();
    PipelineHandle pipeline = device.createPipeline(pipelineDesc);
    device.destroy(vertices);   // freed once the GPU is done with it (section 3)
}
```

- Each kind of resource has its own handle type: passing a `BufferHandle` where a texture is
  expected does not compile.
- The **device owns** the objects, in one pool per kind. A handle is 8 bytes, copied freely.
- A stale handle (its resource destroyed, the slot reused) is caught by the generation: an assert
  in debug builds.
- Handles keep bindless open for later: a slot index is what a shader would use to find a resource
  in a descriptor heap.

### 3. Two frames in flight

- The CPU records frame **N + 1** while the GPU draws frame **N**; it never gets more than **2
  frames** ahead. A **fence** per frame tells when the GPU has finished it; at the start of a frame
  the CPU waits on the fence of the frame that used the same slot, two frames earlier.
- Everything that changes every frame exists **once per frame in flight**: command allocators,
  upload memory for constants. With 2 frames, it is doubled, not tripled: this matters with 3 GB.
- **Deferred destruction:** `device.destroy(handle)` does not free the object at once. It goes in
  the destruction queue of the current frame, which is emptied when that frame's fence is reached.
  The engine never has to know whether the GPU still uses a resource.

### 4. Backends: compiled per OS, chosen at launch

- **CMake builds every backend the OS supports**: on Windows, D3D12, Vulkan and OpenGL; on Linux,
  Vulkan and OpenGL. A backend whose SDK is missing (no Vulkan SDK installed) is not built, with a
  message at configure time.
- **The backend is chosen when the application starts**, from `ApplicationDesc` and from the
  command line (`-d3d12`, `-vulkan`, `-opengl`), the command line winning. Default: D3D12 on
  Windows, Vulkan elsewhere. Asking for a backend that was not built, or that fails to start, logs
  an error and falls back to the default.
- The interface is made of **abstract classes** (`rhi::Device`, `rhi::CommandList`,
  `rhi::SwapChain`), one implementation per backend. The cost of a virtual call is paid once per
  command, not per vertex: negligible.

### 5. Modules

| Module | Holds | Depends on |
|---|---|---|
| **RHI** | the interface: `Device`, `CommandList`, `SwapChain`, handles, descriptions, `createDevice(backend, window)` | Core, Platform |
| **D3D12RHI** | the Direct3D 12 backend | RHI |
| **VulkanRHI**, **OpenGLRHI** | the other backends, later | RHI |
| **Engine** | now also creates the device and the swap chain | + RHI |

`createDevice` is the only place that knows the backends: the RHI module links them privately.
Nothing else in the engine includes `<d3d12.h>`.

The swap chain is created by the RHI from `Window::nativeHandle()`, as ADR-0013 planned.

### 6. Application and the frame

`Application` creates the device and the swap chain after the window, and destroys them before it.
`onRender(alpha)` keeps its signature; the frame around it becomes:

1. wait for the fence of the frame slot (section 3), empty its destruction queue;
2. `onRender(alpha)`: the application records its command lists through `device()`;
3. submit, then **present** the swap chain.

On `WindowResized`, the swap chain is resized after waiting for the GPU to be idle. While the
window is minimized, nothing is recorded or presented (as `onRender` already is today).

### 7. Debugging

- In debug builds, the D3D12 backend turns on the **debug layer** and the Vulkan backend the
  **validation layers**. Their messages go to the logger, category `Renderer`.
- Every resource description has an optional **name**, given to the backend object
  (`SetName`, `vkSetDebugUtilsObjectNameEXT`), so that RenderDoc and PIX show it.

### 8. Order of implementation

1. **RHI module**: handles and their pool (with tests), the abstract interface, `createDevice`.
2. **D3D12 device**: adapter choice, device, queue, fence, debug layer. Logs the GPU name.
3. **Swap chain and clear**: the sandbox's window is cleared to a colour every frame, resize and
   minimize work. First visible result.
4. **Shaders**: their own ADR (language, compiler, when they are compiled) before any code.
5. **The triangle**: vertex buffer, pipeline state, draw.

## Alternatives considered

- **A high-level RHI, in the style of D3D11** (the backend places barriers and tracks resource use
  itself). Simpler to write and to use, but it throws away what D3D12 and Vulkan offer, and the
  automatic tracking is the hardest part to make fast. Not chosen.
- **A D3D11 backend first, explicit later.** Quicker to a triangle, but the interface would be
  rewritten when moving to D3D12. Not chosen.
- **Reference-counted pointers to backend objects** (Unreal's `TRefCountPtr<FRHIBuffer>`).
  Familiar, but the last release can happen while the GPU still reads the object, so a deferred
  destruction queue is needed anyway; and pointers say nothing about stale use. Not chosen.
- **`std::unique_ptr` ownership.** Same problem as above, without even shared ownership.
- **Three frames in flight.** Smooths CPU spikes better, at the cost of one more frame of latency
  and one more copy of per-frame memory. Two is the common choice; the constant can change later.
- **One backend chosen at compile time.** No virtual calls, but comparing D3D12 and Vulkan would
  need two builds. Not chosen.

## Consequences

- The engine code is more verbose than with OpenGL: barriers, fences and pipeline states are
  written by hand. In return, nothing happens behind its back, and Vulkan maps onto the same
  interface.
- A missing barrier is a bug the compiler does not see: the debug and validation layers are the
  safety net, and must stay on in debug builds.
- OpenGL will be the awkward backend; its emulation layer is accepted as a cost.
- The handle pools need tests of their own (generation, reuse, stale handles), as `NodeHandle` had.
- Engine now depends on RHI. Tests that create an `Application` will create a D3D12 device: they
  need a GPU, or a way to skip them on a machine without one (CI).
- The 3 GB of video memory is a budget to watch as soon as textures arrive.
