# ADR-0002 — C++20 and CMake; library, sandbox and tests split

- **Date:** 2026-11-11
- **Status:** Accepted

## Context

The engine needs a language, a build system, and a target layout that makes it
possible to test the engine code independently of any application.
The main environment is Windows with Visual Studio 2022 (MSVC),
but the code must not lock itself into MSVC.

## Decision

- **Language:** standard C++20, without compiler extensions
  (`CMAKE_CXX_STANDARD 20`, `CMAKE_CXX_EXTENSIONS OFF`).
  We rely in particular on `std::format` and `std::format_string`.
- **Build:** CMake ≥ 3.20.
- **Targets:**
  - `lattice_core` (alias `Lattice::Core`): the engine, as a static library.
    Its include directories are `PUBLIC`: every target that links to it inherits them.
  - `lattice_app`: a "sandbox" application that uses the library.
  - `lattice_tests`: all the unit tests (see [ADR-0003](0003-unit-tests-with-googletest.md)).
- **Warnings:** an interface target, `lattice_warnings`, applied to every Lattice
  target: `/W4 /permissive- /utf-8` with MSVC, `-Wall -Wextra -Wpedantic
  -Wshadow -Wconversion` elsewhere. The `LATTICE_WARNINGS_AS_ERRORS` option turns
  them into errors.
- **Debug:** CMake defines `LATTICE_DEBUG` in the Debug configuration. Engine code
  relies on this define rather than on `_DEBUG` (which is MSVC-specific).
- **Options:** every optional part has its own `LATTICE_BUILD_*` switch.

## Alternatives considered

- **Listing every source in a single `add_executable`** (what Visual Studio
  generates) — the engine cannot be tested without the application,
  and relative includes (`../../include/...`) become unreadable.
- **Premake, Meson, or plain Visual Studio projects** — CMake is the de facto
  standard in C++, supported by every IDE and tool (including clang-uml).

## Consequences

- Tests and future tools link to `Lattice::Core` like any other client.
- Includes are written from the module root: `#include "Logging/Logger.h"`.
- The Visual Studio generator does not produce `compile_commands.json`;
  tools that need it go through a Ninja build
  (see [ADR-0006](0006-generated-documentation.md)).
- A `CMakePresets.json` still needs to be written so options don't have to be retyped.
