# ADR-0017 — HLSL shaders, compiled with DXC at build time

- **Date:** 2026-12-22
- **Status:** Accepted (the single DXC of section 2 superseded in part by
  [ADR-0027](0027-neutral-rhi-and-vulkan.md))

## Context

[ADR-0016](0016-render-hardware-interface.md) gave the engine a D3D12 device, a swap chain and a
clear. Its step 5, the triangle, needs a **vertex shader** and a **pixel shader**, and its step 4
asks for this ADR first: which language, which compiler, and when shaders are compiled.

A shader is a small program that runs on the GPU. The API does not take its source code: it takes
**bytecode**, already compiled, and each API has its own format:

| Backend | Bytecode it accepts |
|---|---|
| Direct3D 12 | **DXIL** (shader model 6.x); the older DXBC (shader model 5.1) |
| Vulkan | **SPIR-V** |
| OpenGL 4.6 | GLSL source, or **SPIR-V** (`GL_ARB_gl_spirv`, core since 4.6) |

Constraints:

- **Three backends, one set of shaders.** The engine must not keep three copies of every shader.
- **The development machine already has the compiler.** The Windows SDK 10.0.26100 installs
  `dxc.exe` (DXC 1.7.2308), which writes DXIL **and** SPIR-V.
- **The GTX 1060** (ADR-0016) runs shader model 6.x through the D3D12 driver.
- **Math conventions** ([ADR-0007](0007-math-conventions.md)): matrices are stored column-major,
  which is HLSL's default packing; clip space follows Direct3D for every backend.
- A shader error found when the application starts is found late, on screen, by someone running
  the program. A shader error found by the build is found at once, with a file and a line.

## Decision

### 1. One language: HLSL

All shaders are written in **HLSL**, HLSL 2021 (`-HV 2021`). The same source is compiled for every
backend. Vulkan-specific details, when they are needed, go in `[[vk::...]]` attributes, which
other backends ignore.

### 2. One compiler: DXC

- **DXC** compiles HLSL to DXIL (D3D12) and, with `-spirv`, to SPIR-V (Vulkan and OpenGL).
- CMake finds `dxc.exe` with `find_program`, in the **newest Windows SDK** first, then in
  `$ENV{VULKAN_SDK}/Bin`. It can be forced with the cache variable `LATTICE_DXC`.
- On Windows, a missing DXC is a **configure error**: the D3D12 backend cannot run without
  shaders.
- **Shader model 6.0** is the baseline (`vs_6_0`, `ps_6_0`, `cs_6_0`). A higher model will be
  chosen by the ADR that needs one of its features (bindless, wave intrinsics...).

### 3. Compiled at build time

- Shaders are compiled **by the build**, not by the application. A CMake function,
  `lattice_add_shaders(<target> FILES ...)` in `cmake/LatticeModule.cmake`, adds one custom
  command per shader and per output format. The target depends on them: editing a `.hlsl` file
  recompiles it on the next build, and **a shader that does not compile fails the build** with
  DXC's message (`file(line,column): error: ...`), which Visual Studio shows in its error list.
- Includes (`#include "Common.hlsli"`) are found with `-I` on the shader's folder, and DXC lists
  them as dependencies, so editing an include recompiles the shaders that use it.
- **Formats:** the D3D12 backend needs DXIL, so only `.dxil` is produced for now. The `.spv`
  output is added with the Vulkan backend (`-spirv -fspv-target-env=vulkan1.3`); OpenGL will reuse
  SPIR-V, with flags decided when that backend comes.

| Configuration | DXC flags |
|---|---|
| Both | `-HV 2021 -WX -Zpc -E main -T <stage>_6_0` |
| Debug | `-Od -Zi -Qembed_debug` (debug info inside the bytecode, for PIX and RenderDoc) |
| Release | `-O3` |

`-WX` turns warnings into errors, like `/W4` for the C++ code. `-Zpc` (column-major packing) is
HLSL's default; it is written anyway, so that the link to ADR-0007 is visible.

### 4. Files and names

- **One file per stage**, named `<Name>.<stage>.hlsl`, with the stage among `vs` (vertex),
  `ps` (pixel) and `cs` (compute). The entry point is always **`main`**. The stage in the file
  name gives the DXC profile: `Triangle.vs.hlsl` is compiled with `-T vs_6_0`.
- Code shared between shaders goes in `.hlsli` files, which are never compiled alone.
- Shaders live in a **`Shaders/` folder of the target that uses them**: `src/Sandbox/Shaders/` for
  the triangle, `src/Runtime/Renderer/Shaders/` once the Renderer module exists, `tests/Shaders/`
  for the tests.
- The compiled files go in a **`shaders/` folder next to the executable**:
  `$<TARGET_FILE_DIR:target>/shaders/Triangle.vs.dxil`. Each executable has its own copy; the
  application finds them without any path setting.

### 5. In the RHI: bytecode, not shader objects

D3D12 has no shader object: the bytecode is given to the pipeline state when it is created.
Vulkan has `VkShaderModule`, but it is only needed while the pipeline is built. So the RHI has
**no shader handle**. A shader is its bytecode, given to the pipeline description of ADR-0016's
step 5.

New in the RHI module, `RHI/Shader.h`:

| Name | Kind | Role |
|---|---|---|
| `ShaderStage` | `enum class` | `Vertex`, `Pixel`, `Compute` |
| `ShaderBytecode` | struct | `stage` and `code` (`std::vector<std::byte>`): one compiled shader, in the format of one backend |
| `loadShader(backend, name, stage)` | function | reads `shaders/<name>.<stage>.<ext>` next to the executable; the extension comes from the backend (`.dxil` for D3D12). Returns `std::optional<ShaderBytecode>`; on failure, logs the full path in category `Renderer` and returns nothing |

`loadShader` needs the executable's directory: Platform gets a function
`platform::executableDirectory()` for it (`GetModuleFileNameW` on Windows).

### 6. Out of scope

- **Resource binding** (constant buffers, textures, root signatures, descriptor sets) gets its own
  ADR, before the first constant buffer. The triangle uses no resource: its D3D12 root signature is
  empty, built in C++ by the backend, with only the `ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` flag.
- **Hot reload** (recompiling a shader while the application runs) is not planned. It would mean
  shipping `dxcompiler.dll` with the application; it may come with an editor.
- **Reflection** (reading from the bytecode which inputs and resources a shader uses) is not
  used: the C++ side describes its input layout by hand, with HLSL semantics (`POSITION`,
  `COLOR`).

### 7. Order of implementation

1. **`lattice_add_shaders`**, and the triangle's two shaders in `src/Sandbox/Shaders/`. Done when
   the build produces `shaders/Triangle.vs.dxil` and `shaders/Triangle.ps.dxil`, and a typing
   error in a shader fails the build.
2. **`platform::executableDirectory()`** and **`rhi::loadShader`**, with tests: a test shader is
   found and starts with the DXIL container's magic (`DXBC`); a missing shader logs an error and
   returns nothing.
3. **The triangle**, ADR-0016 step 5: vertex buffer, empty root signature, pipeline state, draw.

## Alternatives considered

- **GLSL, compiled with glslang.** The language of Vulkan and OpenGL, but D3D12 does not accept
  its output: a translation step (SPIRV-Cross) would be needed, and its HLSL output is hard to
  debug in PIX. Not chosen.
- **Slang.** One language for every backend, with modules and generics, but a younger tool that
  must be downloaded, with less documentation and fewer examples than HLSL. May be reconsidered
  later; Slang reads most HLSL.
- **FXC and shader model 5.1.** FXC is the old compiler: it is deprecated, writes only DXBC, and
  cannot write SPIR-V. Not chosen.
- **Compiling at run time** (`dxcompiler.dll` called by the application). Allows hot reload, but
  errors show up when the application runs, start-up is slower, and the DLL ships with every
  build. Not chosen for now (section 6).
- **Embedding the bytecode in the executable** (generated headers with `unsigned char[]`). No
  files to find at run time, but every shader change relinks the executable, and the bytecode
  of every backend ends up in it. Not chosen.
- **Several entry points per file** (`VSMain` and `PSMain` in one `Triangle.hlsl`). Shorter for
  small shaders, but the stage can no longer be read from the file name, and the CMake function
  would need a list of entry points. Not chosen.

## Consequences

- One source per shader for the three backends. The cost is HLSL-to-SPIR-V's rough edges:
  some HLSL constructs need `[[vk::...]]` attributes, to be found when the Vulkan backend comes.
- A shader error is a build error, with its file and line, like a C++ error.
- The build now depends on DXC. CI needs a Windows SDK (or a Vulkan SDK) with `dxc.exe`.
- The compiled shaders are files next to the executable: running the application from another
  folder still works (the path comes from the executable), but copying only the `.exe` does not.
- The same shader is compiled once per executable that uses it (the sandbox and the tests).
  Acceptable while shaders are few.
- No reflection means the C++ input layout and the HLSL inputs can disagree. The D3D12 debug
  layer reports it when the pipeline state is created.
