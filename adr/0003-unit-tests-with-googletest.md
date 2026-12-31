# ADR-0003 — Unit tests with GoogleTest

- **Date:** 2026-11-11
- **Status:** Accepted

## Context

The engine code must be automatically verifiable, especially before every
refactoring. We need a C++ test framework integrated with CMake and CTest.

## Decision

- Tests use **GoogleTest v1.15.2**, fetched at configure time with `FetchContent`
  (no manual installation).
- `gtest_force_shared_crt` is enabled so that MSVC links the same C runtime as the engine;
  gmock is not built.
- The test executables, one per folder since [ADR-0014](0014-engine-modules.md) was changed, link to `GTest::gtest_main` (no `main` to write),
  and `gtest_discover_tests` registers each test individually with CTest.
- The `tests/` tree mirrors `src/`: the logging module's tests live in `tests/Logging/`.
- Tests are enabled by default (`LATTICE_BUILD_TESTS=ON`).

## Alternatives considered

- **doctest** — lighter and faster to compile, but GoogleTest is the most widely
  used framework in the industry, which makes it a better learning subject.
- **Catch2** — also popular; same reasoning.

## Consequences

- The first configure requires network access to download GoogleTest.
- Each test shows up individually in `ctest` and in the IDE's test explorer.
- Tests that touch the logger swap its sinks for a capture sink for the duration
  of the test (the `LoggerTest` fixture), then restore its state.
