# ADR-0004 — In-house logging system

- **Date:** 2026-11-11
- **Status:** Accepted

## Context

From the start, the engine needs a reliable way to trace what it does:
filter by severity, group by subsystem, write to several destinations,
and work from several threads (rendering, asset loading…).

## Decision

Lattice has its own logging system, in the `lattice::logging` namespace
(see [ADR-0005](0005-namespace-and-file-naming.md)):

- **`Logger`**: a singleton (`lattice::Singleton<T>`), also available under the
  short name `lattice::Logger`.
- **Severities (`Level`)**, ordered from least to most severe:
  `Debug < Info < Warn < Error < Critical`. The logger ignores any message below
  its minimum level (`Debug` in Debug builds, `Info` otherwise).
- **Categories (`Category`)**: `Core`, `Renderer`, `Audio`, `Physics`.
- **Sinks**: a `Sink` interface and implementations (only `ConsoleSink` for now),
  owned by the logger through `std::unique_ptr`. New ones are added with `addSink()`.
- **Thread safety**: a mutex protects the logger's state; sinks don't need to
  protect themselves.
- **Repeated messages**: consecutive identical messages (same severity, same
  category, same text) are collapsed into a single `[repeated N times]` line,
  emitted with the next message, on `flush()`, or when the logger is destroyed.
- **API**: the `LATTICE_LOG_DEBUG/INFO/WARN/ERROR/CRITICAL(Category, format, args...)`
  macros, built on `std::format_string`: the format string is checked at compile time.
- **Assertions**: `LATTICE_ASSERT(condition, Category, message)` logs at `Critical`,
  flushes the logger, then breaks into the debugger. It only exists in Debug builds;
  in Release, the condition is not evaluated.

## Alternatives considered

- **An existing library (spdlog…)** — more complete, but Lattice is a learning
  project: writing the logger is part of the exercise.
- **Using `std::cout` directly** — no filtering, no categories, no multiple
  destinations, and output interleaved between threads.
- **A logger passed around as a parameter (dependency injection)** instead of a
  singleton — more testable, but heavy to thread through an entire engine. The
  singleton stays testable thanks to `clearSinks()` / `addSink()`.

## Consequences

- The whole engine logs the same way, through the macros.
- The singleton is global state: tests must restore it (sinks, level).
- Timestamps are in UTC for now.
- `Level::Error` and the other values use PascalCase to avoid the `ERROR` macro
  from `<windows.h>`.
- To come: more sinks (file, editor console), and categories for future modules.
