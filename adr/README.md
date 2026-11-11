# Architecture Decision Records

Every significant architecture decision in Lattice is recorded as an ADR:
a short document explaining **the context**, **the decision** and **its consequences**.

## Rules

- One ADR per decision, numbered in order (`0001`, `0002`…). Numbers are never reused.
- An **accepted ADR is never rewritten** in substance. If the decision changes, write a new ADR
  and set the old one's status to "Superseded by ADR-XXXX".
- Start from the [template](template.md).

## Index

| # | Title | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-cpp20-and-cmake.md) | C++20 and CMake; library, sandbox and tests split | Accepted |
| [0003](0003-unit-tests-with-googletest.md) | Unit tests with GoogleTest | Accepted |
| [0004](0004-logging-system.md) | In-house logging system | Accepted |
| [0005](0005-namespace-and-file-naming.md) | Namespace and file naming convention | Accepted |
| [0006](0006-generated-documentation.md) | Generated documentation with Doxygen and clang-uml | Proposed |
