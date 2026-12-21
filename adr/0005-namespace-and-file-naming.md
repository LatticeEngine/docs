# ADR-0005 — Namespace and file naming convention

- **Date:** 2026-11-11
- **Status:** Accepted (file locations superseded by [ADR-0014](0014-engine-modules.md))

## Context

Initially, all the code lived in `lattice`, and the logging types carried a prefix
to tell them apart (`LogLevel`, `LogCategory`, `LogSink`): a "hand-made" namespace.
With new modules on the way (platform, rendering…), we need a clear rule, applied
everywhere, that also supports generating diagrams per module.

## Decision

1. **One namespace per module**, under `lattice`: `lattice::logging`, then for example
   `lattice::platform`, `lattice::render`… **Two levels at most.**
2. **No redundant prefixes** in type names: `logging::Level`, not `logging::LogLevel`.
3. **Namespace names must not clash** with the standard library or common functions:
   `logging`, not `log` (which clashes with the `log()` function from `<cmath>`).
4. **Cross-cutting utilities** (`Singleton`, `LATTICE_ASSERT`) stay directly in `lattice`.
5. **Aliases for public entry points**: at the end of the module's header, an alias
   lifts into `lattice` what the rest of the engine commonly uses,
   e.g. `using Logger = logging::Logger;`. Code **outside** the module uses the alias;
   code **inside** the module uses its own names. Only the essentials are lifted,
   otherwise the module's namespace loses its purpose.
6. **Folders mirror namespaces, files mirror classes**:
   `lattice::logging::Logger` → `src/Core/include/Logging/Logger.h`
   and `src/Core/source/Logging/Logger.cpp`. Tests follow the same tree
   (`tests/Logging/`).
7. **Includes are always qualified by their folder**: `#include "Logging/Logger.h"`,
   which allows short file names without collisions.
8. **Macros** are prefixed with `LATTICE_` and accept short names
   (`LATTICE_LOG_INFO(Core, ...)`, `LATTICE_ASSERT(cond, Core, ...)`).
   Since macros ignore namespaces, they refer to types by their fully qualified name
   (`::lattice::logging::...`).

## Alternatives considered

- **Everything in `lattice`, with prefixes** — the starting point; names get longer
  and nothing delimits the modules.
- **A catch-all `core` namespace** — it ends up containing anything and everything.
- **Deep namespaces** (`lattice::core::logging::sinks`) — tedious to write, with no
  real benefit at this scale.
- **`inline namespace`** to make the module visible in `lattice` — it exposes the
  *entire* module, which defeats the purpose of the namespace; it is mostly meant for
  API versioning.

## Consequences

- Two names refer to the same type (`lattice::Logger` and `lattice::logging::Logger`);
  compiler messages, Doxygen and clang-uml always show the fully qualified name.
- clang-uml can generate one diagram per module by filtering on its namespace.
- Every new module must follow the rule from the moment it is created.
