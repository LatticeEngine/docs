# ADR-0028 — Package the sandbox and publish releases from tags

- **Date:** 2026-12-29
- **Status:** Accepted

## Context

The CI builds the engine and runs its tests, but nothing leaves it: to see the sandbox, one must install Visual Studio and the Vulkan
SDK, and compile. People who follow the project cannot try it.

The tests also run beside the sources. Nothing checks that `lattice_app.exe` starts on its own, with only the files next to it.

What the sandbox needs to run: its `shaders/` and `assets/` folders, and the C++ runtime of Visual C++, which a machine without
Visual Studio may not have.

## Decision

### 1. The package

- **CMake describes it, and CPack makes it**: `Lattice-<version>-windows-x64.zip`. The version is the one of `project()`.
- It holds `lattice_app.exe`, `shaders/`, `assets/`, a `README.txt` for players, the licenses of what is inside, and **the DLLs of the C++
  runtime**, next to the program: nothing to install.
- It is always made in Release. The same command works on the development machine:
  `cpack --config build/cmake/CPackConfig.cmake -C Release -B build/package`.

### 2. The package is tested

`tests/Package/CheckPackage.ps1` opens the zip in a new folder, starts the sandbox on each API, and waits for the title of the window to
show a number of images per second: it has then drawn for a second. It closes the window, and fails if the program does not stop by
itself, returns another code than 0, or wrote an error in its log. A backend that falls back to another one writes such an error.

The CI does it after the tests, on **every push**, with the software drivers. A package that does not start is seen at once, not on
the day of a release.

### 3. A release

- **A tag `vX.Y.Z` makes one.** `release.yml` first checks that `X.Y.Z` is the version of `CMakeLists.txt`, and that the commit is in `main`.
- It then runs the whole CI again on the tag, and publishes **the zip that this CI has tested**, not another build.
- **The release is a draft**: GitHub writes the list of changes, and a person reads it and presses *Publish*. Before that, nobody
  else sees it.
- Only the job that creates the release may write to the repository.

To release version 0.2.0: change the version in `CMakeLists.txt`, merge into `main`, then `git tag v0.2.0` and `git push origin v0.2.0`.

## Alternatives considered

- **A release for each push to `main`.** Nothing to do by hand, but many releases that nobody chose, and no version that means
  something.
- **An installer (MSI, NSIS).** Needed for a game, not for a demo of 3 MB that can be deleted with its folder.
- **The static C++ runtime (`/MT`)** instead of the DLLs. A single file, but every library must be compiled the same way, GoogleTest too.
- **An option of the sandbox that stops it after some frames**, instead of a script that closes its window. Simpler to test, but
  code in the program only for its test, and the closing of the window would not be tested.
- **Signing the program.** Windows shows a warning for an unknown program without it. A certificate costs money each year: not now,
  and the `README.txt` says what to do.

## Consequences

- Anyone with Windows 10 or 11 can try the engine without compiling it.
- The first test of the real program from end to end: files that are missing from the package, start, drawing, stop.
- The CI is a little longer in Release.
- A file that the sandbox needs outside `shaders/` and `assets/` must be added to the `install()` rules; the test says so if it is
  forgotten.
