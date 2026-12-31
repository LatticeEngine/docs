# ADR-0014 — Split the engine into modules

- **Date:** 2026-12-18
- **Status:** Accepted (static libraries only, section 5, superseded in part by [ADR-0029](0029-editor.md))

## Context

Since ADR-0002, the engine is one static library, `lattice_core`, built from `src/Core/`. It now
holds logging, asserts, math, geometric primitives, a BVH and a scene graph, and ADR-0013 was
about to add a platform layer to it, then a RHI with three backends.

One library for everything has three problems:

- **Nothing checks the dependencies.** The math could include the scene graph and nothing would
  complain. Over time, everything ends up depending on everything.
- **Some parts must be optional.** The Direct3D backend only builds on Windows; one may want to
  build without Vulkan, or without the tests' needs in a shipping build.
- **"Core" stops meaning anything** when it holds the whole engine.

Unreal splits its engine into **modules** (`Core`, `ApplicationCore`, `Engine`, `RHI`,
`D3D12RHI`, `VulkanRHI`...), each declaring the modules it depends on. Its `Core` module holds
what everything needs: logging, asserts, **math** (`FVector`, `FMatrix`, `FQuat`) and time
(`FPlatformTime`).

ADR-0013, section 1, kept everything in `lattice_core` "for now". This ADR replaces that section,
before the platform layer and the RHI make the move more expensive.

## Decision

### 1. One module = one folder = one CMake library

```
engine/src/
├── CMakeLists.txt              add_subdirectory(Runtime), add_subdirectory(Sandbox)
├── Runtime/
│   ├── CMakeLists.txt          one add_subdirectory per module, in dependency order
│   ├── Core/
│   │   ├── CMakeLists.txt
│   │   ├── include/            LatticeAssert.h, LatticeSingleton.h, Core/, Logging/, Math/
│   │   └── source/             Core/, Logging/
│   ├── Geometry/
│   │   ├── include/Geometry/
│   │   └── source/Geometry/
│   └── Scene/
│       ├── include/Scene/
│       └── source/Scene/
└── Sandbox/
    ├── CMakeLists.txt
    └── main.cpp
```

- Each module is a static library **`lattice_<module>`** (lower case) with an alias
  **`Lattice::<Module>`**, its public headers in `include/`, its sources in `source/`.
- **Include paths do not change**: a module's `include/` holds a folder named after the module
  (`Scene/include/Scene/Node.h`), so code keeps writing `#include "Scene/Node.h"`. Core's root
  headers (`LatticeAssert.h`, `LatticeSingleton.h`) keep their place at the root of its
  `include/`.
- `Runtime/` is the engine that ships with a game, as Unreal's `Runtime`. An `Editor/` and
  `Programs/` (tools) will sit beside it later. `Sandbox/` is the test application.
- Namespaces already match the modules (`lattice::math`, `lattice::geometry`, `lattice::scene`)
  and do not change. ADR-0005's rule for paths becomes:
  `lattice::scene::Node` → `src/Runtime/Scene/include/Scene/Node.h` and
  `src/Runtime/Scene/source/Scene/Node.cpp`.

### 2. Dependencies are declared, and enforced by CMake

- A module only sees the headers of the modules it **links to**: a header of `Scene` cannot
  include a header of `Geometry` unless `Scene` declares `Lattice::Geometry`. The build fails
  otherwise.
- A dependency is `PUBLIC` when the module's headers include the other module's headers (users
  need them too), `PRIVATE` when only its sources do.
- **No cycles.** If two modules need each other, something has to move down.
- Each module is declared with one CMake function, `lattice_add_module()`
  (`engine/cmake/LatticeModule.cmake`): name, sources, headers, public and private dependencies.
  It sets the include directory, C++20, the warnings and the IDE folder, so that every module is
  built the same way.

### 3. The modules

| Module | Holds | Depends on |
|---|---|---|
| **Core** | asserts, singleton, logging, math, time (`Time`, `Clock`, `FixedStepper`) | — |
| **Geometry** | primitives, `Intersection`, `DynamicBVH` | Core |
| **Scene** | `Node`, `Component`, `Transform`, `Scene` | Core |
| **Platform** *(ADR-0013)* | `Window`, `Event`, `Input`, `pumpEvents` | Core |
| **Engine** *(ADR-0013)* | `Application`, the main loop | Core, Scene, Platform |
| **RHI**, **D3D12RHI**, **VulkanRHI**, **OpenGLRHI**, **Renderer** *(later)* | | |

- **Math stays in Core**: every other module needs it.
- **Time goes to Core**, all of it. ADR-0013 put `Clock` in the platform layer, but it only uses
  `std::chrono`, which is portable: it becomes `Core/Clock.h`, `lattice::core::Clock`.
  `FixedStepper` is pure arithmetic on time: `Core/FixedStepper.h`, as ADR-0013 said.
- **A module is created when its first file is**: Platform and Engine do not exist yet, they will
  appear with the steps of ADR-0013 that need them.
- `LATTICE_DEBUG` is defined by Core, publicly: every module that links to it sees it.

### 4. Tests and the sandbox

- ~~**One test executable**, `lattice_tests`, linking every module.~~ **Since December 2026, one test executable per
  folder**: `tests/Math/` gives `lattice_math_tests`, `tests/UI/` gives `lattice_ui_tests`... With 3,000 tests in one
  program, it was hard to see what broke, a crash hid the results of all the others, and any change linked everything again.
  `lattice_tests` is now the target that builds them all, and `tests/RunTests.ps1` shows one line per section.
- The sandbox, `lattice_app`, links only what it uses.

### 5. Static libraries

Every module is a **static** library. Unreal builds modules as DLLs in the editor (to reload code
without restarting) and links them statically in a shipping game. DLLs need exported symbols
(`LATTICE_API` on every public class) and care with templates and singletons: a later ADR, when
the editor or hot reload needs them.

## Alternatives considered

- **Keep one library** — nothing to do now, but the dependencies stay unchecked and the RHI
  backends cannot be optional.
- **Math as its own module** — clean on paper, but every module would depend on it and on Core
  anyway: two modules always used together are one module. Unreal keeps math in Core.
- **Move the headers to `include/lattice/<module>/`** (`#include "lattice/scene/Node.h"`) — the
  usual layout for a library installed on a system, and it avoids clashes with other libraries'
  headers. It would change every include of the project for a problem the engine does not have
  yet; possible later.
- **`file(GLOB)` for the sources** — shorter CMake files, but CMake does not notice a new file
  without a reconfigure, and the list stops saying what the module holds.
- **DLLs from the start** — see section 5.

## Consequences

- Including a header from a module that is not a declared dependency fails to build: the
  architecture is checked at every build.
- Adding a module is a folder and a few lines of CMake; the RHI backends can be built only where
  they make sense.
- Visual Studio shows one project per module, grouped under `Runtime`.
- The paths in ADR-0005, 0007 to 0013 (`src/Core/include/...`) describe the old layout; the files
  are now under `src/Runtime/<Module>/`. Those ADRs are not rewritten (ADR-0001): this one
  supersedes their file locations, and ADR-0013's section 1.
- `ClockTests.cpp` moves from `tests/Platform/` to `tests/Core/`, and `Clock` changes namespace
  before it is written.

## Amendment — 2026-12-18: time headers in `Time/`

Section 3 put the time headers in `Core/` (`Core/Time.h`, `Core/Clock.h`, `Core/FixedStepper.h`).
Inside the Core module that reads `Core/include/Core/...`, a folder that says nothing, while
the other parts of Core already have a folder named after what they hold (`Logging/`, `Math/`).
Time follows them:

- `Time`, `Clock` and `FixedStepper` live in `src/Runtime/Core/include/Time/` and
  `src/Runtime/Core/source/Time/`; code writes `#include "Time/Clock.h"`.
- The namespace does not change: `lattice::core`, not `lattice::time`. ADR-0005's rule "path
  follows namespace" is bent here: inside Core, the folder follows the topic.
- The tests stay in `tests/Core/`, the folder of the module.

## Amendment — 2026-12-18: `Public/` and `Private/`, and private headers

Section 1 says "public headers in `include/`, sources in `source/`", and nothing about headers
that only a module's own sources use. The Win32 window (ADR-0013, step 3) is the first case: a
header that needs `<windows.h>` and must not leave the Platform module. Rather than slip it into
`source/`, every module now says what is public and what is not, as Unreal's `Public/` and
`Private/`, with our `include/` and `source/` kept inside:

```
src/Runtime/Platform/
├── CMakeLists.txt
├── Public/
│   └── include/Platform/            Window.h, Event.h, Input.h ...   the API
└── Private/
    ├── include/Platform/Windows/    Win32EventQueue.h               shared by the sources only
    └── source/Platform/             Input.cpp, Windows/Win32Window.cpp ...
```

- **`Public/include/`** is the module's API: a `PUBLIC` include directory, seen by the module and
  by every module that links to it. Doxygen documents it, and only it.
- **`Private/include/`** holds the headers that several sources of the module share: a `PRIVATE`
  include directory, so another module cannot include them, even by mistake; the boundary is
  held by the build, not by a convention. The folder is optional: `lattice_add_module()` adds it
  only when it exists. Its headers are listed in the module's `HEADERS`, so that they show in the
  IDE.
- **`Private/source/`** holds the `.cpp` files.
- **Include lines do not change**: both include folders keep the folder named after the module,
  so code writes `#include "Platform/Window.h"` and, inside Platform only,
  `#include "Platform/Windows/Win32EventQueue.h"`.
- **A class that only one `.cpp` uses has no header at all**: it lives in that `.cpp`, in an
  anonymous namespace (`Win32Window` in `Win32Window.cpp`, behind `Window::create`).
- A public header never includes a private one, nor a platform header (`<windows.h>`): what it
  exposes must build on every platform.
- ADR-0005's rule for paths becomes `lattice::scene::Node` →
  `src/Runtime/Scene/Public/include/Scene/Node.h` and
  `src/Runtime/Scene/Private/source/Scene/Node.cpp`. Paths written in earlier ADRs
  (`.../include/...`, `.../source/...`) read with `Public/` and `Private/` in front.

Alternatives considered:

- **Private headers in `source/`, beside the `.cpp`** (first version of this amendment): no new
  folder, but `source/` then holds two kinds of files, and nothing in the tree says that
  `include/` is public.
- **`Public/` and `Private/` without `include/` and `source/`** (Unreal's exact layout): one level
  less, but mixes headers and sources in `Private/`.
