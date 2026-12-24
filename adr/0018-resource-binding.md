# ADR-0018 — Resource binding: fixed slots, constants from a linear allocator, reflected root signatures

- **Date:** 2026-12-22
- **Status:** Accepted (root signatures of section 3 and shader container of section 4 superseded in
  part by [ADR-0020](0020-textures.md); persistent constant buffers of section 2 and the container's
  version by [ADR-0021](0021-renderer-and-lighting.md))

## Context

The triangle of [ADR-0016](0016-render-hardware-interface.md) reads only its vertices: its D3D12
root signature is empty ([ADR-0017](0017-shaders.md), section 6). A camera, a transform or a
material needs shaders that read **constants** written by the CPU, and later textures. ADR-0017
left this to its own ADR, to be written before the first constant buffer.

A few D3D12 notions this ADR relies on:

| Notion | What it is |
|---|---|
| **Descriptor** | a small structure (32 to 64 bytes) that describes a resource to the GPU. Kinds: CBV (constant buffer), SRV (read-only texture or buffer), UAV (read-write), sampler, RTV (render target, already used by the swap chain) |
| **Descriptor heap** | an array of descriptors. Shaders read only from a *shader-visible* heap, and only one `CBV_SRV_UAV` heap and one `SAMPLER` heap can be bound at a time |
| **Root signature** | the list of parameters the shaders of a pipeline receive, at most 64 DWORDs. A parameter is a *root constant* (the value itself, 1 DWORD), a *root descriptor* (the GPU address of a buffer, 2 DWORDs) or a *descriptor table* (a range of a descriptor heap, 1 DWORD; needed for textures) |
| **HLSL registers** | `b` for constant buffers, `t` for SRVs, `u` for UAVs, `s` for samplers: `cbuffer Camera : register(b0)` |

The other backends have the same ideas under other names:

| D3D12 | Vulkan | OpenGL |
|---|---|---|
| Root signature | pipeline layout and descriptor set layouts | — (fixed binding points) |
| Descriptor table | descriptor set | — |
| Root descriptor | dynamic uniform buffer with an offset | `glBindBufferRange` |
| Root constants | push constants | uniforms |

Constraints:

- **Three backends** (ADR-0016): the binding model must exist on OpenGL as well as on D3D12 and
  Vulkan.
- **Frames in flight.** While the GPU draws frame N, the CPU prepares frame N+1. Constant data the
  GPU may still read must not be overwritten. The D3D12 device already tracks this with fence
  values, for its deferred destruction (`Pending<Tag>`, `releaseCompleted`).
- **CBV alignment.** The GPU address of a D3D12 constant buffer must be a multiple of 256 bytes,
  and a constant buffer is at most 64 KiB (4096 vectors of 16 bytes).
- Shaders are compiled at build time (ADR-0017). Anything learned from the bytecode can be learned
  by the build too.

How the reference engines do it, which guided each choice below:

- **Unreal**: the RHI binds resources by **slot** per shader stage, with a parameter-struct layer
  above it. Single-frame uniform buffers come from a fast upload allocator recycled per frame;
  multi-frame ones are persistent buffers. Shaders are reflected **when they are compiled**, and
  the result is serialized with the bytecode. The D3D12 backend builds root signatures from the
  resource counts of the shaders, rounded up by tiers ("quantized"), and caches them. Bindless is
  an optional mode added in UE5.
- **Unity**: properties are set by name and turned into slots; per-draw constants are written to a
  ring buffer, per-material constants live in persistent buffers (SRP Batcher).

## Decision

### 1. Fixed slots

The engine binds resources by **slot number**, like Direct3D 11: "constant buffer slot 0 reads
these bytes". Slot N of the constant buffers is register `bN` in HLSL. Only register space 0 is
used.

- This maps directly to OpenGL binding points, to D3D12 root parameters and to Vulkan bindings.
- **Eight constant buffer slots** at most, `b0` to `b7`.
- Textures and samplers will get their own slots (`t`, `s`) in the ADR that adds textures.
- Binding groups (WebGPU style) and bindless are not chosen (see Alternatives). Bindless can be
  added later on top of slots, as Unreal did.

### 2. Constants come from a linear allocator in the RHI

Constant data that changes every frame or every draw (camera, transforms) is **copied by the RHI**
into upload memory it manages. The user never creates a buffer and never handles frames in
flight.

New in `rhi::CommandList`:

| Method | Role |
|---|---|
| `setConstants(slot, data, size)` | copies `size` bytes from `data` at once (the caller's memory can be reused right after the call) and binds them to slot `slot` for the following draws |
| `setConstants(slot, const T& value)` | template helper: `setConstants(slot, &value, sizeof(T))` |

In the D3D12 backend, a **linear allocator** (private to the backend) serves these copies:

- It owns **pages** of 1 MiB: committed buffers in the upload heap, mapped once when created and
  kept mapped.
- An allocation rounds its size up to 256 bytes and moves the page's offset forward. A full page
  is retired, and the next one comes from a free list, or is created.
- A retired page is tagged with the fence value of the frame that used it. It returns to the free
  list when the GPU has passed that value, in `releaseCompleted`, like deferred destruction.
- An allocation larger than 64 KiB is refused with an error: it is the size limit of a D3D12
  constant buffer.

Persistent constant buffers, written once and kept for many frames (materials), are a later
addition: a `BufferUsage::Constant` for `createBuffer`, decided with the materials.

### 3. One root signature per pipeline, built from reflection, by tiers, with a cache

The root signature is not written by hand and not fixed for the whole engine: each pipeline gets
one that fits its shaders.

- **Reflection** gives, for each shader, the constant buffers it reads: their register and their
  size (section 4).
- At pipeline creation, the D3D12 backend takes the vertex and pixel shaders' constant buffers
  together, and computes `n` = highest register used + 1.
- `n` is **rounded up to a tier**: 0, 1, 2, 4 or 8. The root signature of tier `n` has `n` root
  CBVs, `b0` to `b(n-1)`, visible to all stages, root parameter `i` being register `bi`. A
  slot-to-parameter table is therefore not needed: slot `i` is parameter `i`.
- The device keeps a **cache**: one root signature per tier, created the first time a pipeline
  needs it and shared by every pipeline of that tier.
- If two shaders of a pipeline declare the same register with **different sizes**, pipeline
  creation fails with an error.

On the command list:

- Setting a pipeline whose root signature is the one already set keeps the bound constants.
- Setting a pipeline with another root signature sets it and **binds again** every slot the
  command list knows, which stays valid across pipelines.
- `draw` checks that every slot the pipeline's shaders read has been set, and that it was set with
  at least the size the shader reads. If not, it logs an error and skips the draw. An unset root
  CBV would make the GPU read an invalid address.

### 4. Reflection at build time, in a Lattice shader container

Shaders are reflected **by the build**, like in Unreal, and the result travels with the bytecode
in a single file.

- A new tool, **`lattice_shader_tool`**, is built with the engine. `lattice_add_shaders` runs it
  after DXC: `Triangle.vs.hlsl` → DXC → `Triangle.vs.dxil` (intermediate, in the build's
  `shaders.dir`) → `lattice_shader_tool` → `shaders/Triangle.vs.d3d12.shader` next to the
  executable.
- The tool loads `dxcompiler.dll` from the folder of the `dxc.exe` CMake found (`LATTICE_DXC`), and
  reads the reflection DXC leaves in the DXIL container (`IDxcUtils::CreateReflection`, then
  `ID3D12ShaderReflection`). It needs no import library: `DxcCreateInstance` is found with
  `GetProcAddress`.
- The tool **fails the build** when a shader uses something the engine cannot bind yet: a register
  above `b7`, a register space other than 0, or a resource kind other than a constant buffer
  (textures come with their own ADR).

The `.shader` file, little-endian:

| Part | Contents |
|---|---|
| Header | magic `LTSH`, format version (`uint32`, starts at 1), stage (`uint8`), bytecode format (`uint8`: DXIL; SPIR-V later), binding count (`uint16`), bytecode size (`uint32`) |
| Bindings | per binding: kind (`uint8`: constant buffer), slot (`uint8`), reserved (`uint16`), size in bytes (`uint32`) |
| Bytecode | the DXIL container, unchanged |

- Reading and writing this format live in the RHI module (`RHI/ShaderFile.h`), so that the tool
  and `loadShader` share one implementation. The tool links the RHI module.
- A wrong magic or an unknown version is a load error, logged with the file's path. A version
  change means the build must rewrite the files, which it does when the tool changes.
- `rhi::ShaderBytecode` gets a field **`bindings`**, a list of `{kind, slot, size}`, filled by
  `loadShader`.

### 5. Changes to ADR-0017

This ADR **supersedes in part** ADR-0017:

- **Section 4**: the files next to the executable are `shaders/<Name>.<stage>.<backend>.shader`
  (`Triangle.vs.d3d12.shader`), not `.dxil`. The `.dxil` becomes an intermediate build file.
- **Section 5**: `loadShader` reads that container, and `ShaderBytecode` carries the bindings.
- **Section 6**: reflection **is** used, for resources. The vertex input layout is still described
  by hand in C++.

### 6. Out of scope

- Textures, samplers, descriptor heaps and descriptor tables: the ADR that adds textures.
- Persistent constant buffers (section 2).
- Bindless.
- Compute pipelines: they will use the same scheme, with their own cache of compute root
  signatures, when compute shaders are added.

### 7. Order of implementation

1. **`RHI/ShaderFile.h`**: write and read the container, with tests (round trip, wrong magic,
   unknown version, truncated file).
2. **`lattice_shader_tool`** and the change to `lattice_add_shaders`. Done when the build produces
   `Triangle.vs.d3d12.shader`, and a shader using `b8` or a texture fails the build.
3. **`loadShader`** reads `.shader` files and fills `bindings`. Tests with a test shader that
   declares a `cbuffer`.
4. **The linear allocator** in the D3D12 backend, with tests: 256-byte alignment, a new page when
   one is full, pages reused only after their fence value, refusal above 64 KiB.
5. **Root signatures by tier** and their cache, used by `createPipeline`. Tests: two pipelines of
   the same tier share their root signature; two shaders that disagree on a size fail.
6. **`CommandList::setConstants`**, binding again on a root signature change, and the check in
   `draw`. Tests, run with the D3D12 debug layer.
7. **A rotating triangle** in the sandbox: a `cbuffer` at `b0` with a `float4x4` built from the
   Math module, updated every frame with `setConstants`. Done when it turns on screen.

## Alternatives considered

- **Binding groups** (WebGPU, Godot 4, NVRHI). Maps well to Vulkan descriptor sets and D3D12
  tables, but OpenGL would have to emulate it slot by slot, and it adds objects to create and
  manage. Not chosen.
- **Bindless** (all resources in one large heap, indexed by the shader). Small API, but it needs
  shader model 6.6 and Vulkan descriptor indexing, is hard to debug, and does not exist in core
  OpenGL. May come later on top of slots.
- **User-managed constant buffers** (one per frame in flight, rewritten by the user). The user
  would have to handle frame synchronization, which is easy to get wrong. Kept for persistent
  data only, later.
- **Root constants only.** Fastest, but limited to 64 DWORDs on D3D12 and 128 bytes guaranteed on
  Vulkan: a single matrix uses 16 DWORDs. Not chosen as the general mechanism.
- **One global, fixed root signature.** No reflection and no cache, but every pipeline pays for the
  largest layout, and shaders must follow a convention the engine cannot check. Not chosen.
- **Exact root signatures** (one root CBV per register actually used). Simpler than tiers, but
  pipelines rarely share their root signature, so switching pipelines often means binding again.
  Not chosen.
- **Root signatures written in HLSL** (`[RootSignature(...)]`). D3D12 only. Not chosen.
- **Reflection at run time** (`dxcompiler.dll` shipped with the application). Less code, but the
  DLL ships with every build and the work is done at every start. Not chosen.
- **A JSON or binary file next to the `.dxil`.** Two files that can get out of sync, and JSON
  would need a parser in the engine. Not chosen.

## Consequences

- Engine code writes `cmd.setConstants(0, camera)` and never deals with root signatures, descriptor
  heaps, alignment or frames in flight.
- A shader that reads a constant buffer the C++ side never sets is caught at draw time with a
  clear error, instead of a GPU fault.
- The C++ struct and the HLSL `cbuffer` must agree on their layout (HLSL packs into 16-byte
  vectors). The size check catches a struct that is too small, not one with the right size and the
  wrong order; `alignas(16)` and `static_assert` on sizes are the convention.
- The build gains a tool, built before any shader. A clean build compiles it first.
- `dxcompiler.dll` is needed at build time (it is next to `dxc.exe` in the Windows SDK), never at
  run time.
- The `.shader` format is the engine's own: its version must be raised whenever it changes, and
  the shader files of an older build cannot be reused.
- The design is the one the Vulkan backend will need: a pipeline layout per tier, dynamic uniform
  buffers fed by the same kind of allocator.
