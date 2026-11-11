# ADR-0001 — Record architecture decisions

- **Date:** 2026-11-11
- **Status:** Accepted

## Context

Lattice is a learning project built in public over a long period.
Architecture choices pile up, and without a written record we quickly forget
*why* a decision was made, or which alternatives were ruled out.
The videos also need material to explain those choices.

## Decision

Every significant architecture decision is recorded as an ADR
(*Architecture Decision Record*) in the `adr/` folder of this repository,
following the format described in the [README](README.md) and the [template](template.md).

ADRs are written in English. An accepted ADR is never rewritten:
a new decision gets a new ADR that supersedes the old one.

## Alternatives considered

- **Not documenting decisions** — the reasoning gets lost and is impossible to
  revisit later.
- **A single design document updated as we go** — the history is lost: we no
  longer know what was decided when, or why it changed.

## Consequences

- The history of decisions is readable and serves as material for the videos.
- Writing an ADR takes some time: it is reserved for decisions that shape the
  engine, not for implementation details.
