# ADR-0009 — OGRE-style vector types

- **Date:** 2026-12-13
- **Status:** Accepted

## Context

[ADR-0007](0007-math-conventions.md), section 8, described the vector types as one template
per dimension (`Vec2T`, `Vec3T`, `Vec4T`) with free functions (`dot`, `cross`, `length`…)
and non-member operators. The first implementation of `Vec3T` showed the cost of that shape:
every operator was written out by hand for each component, and the same work would have had
to be repeated for `Vec2` and `Vec4`.

The API of OGRE's vectors (OGRE 1.12 and later, `OgreVector.h`) is pleasant to use and avoids
that duplication: a storage base specialised per dimension, holding the named members, and a
single `Vector<dims, T>` template that writes every operation once, as a loop over the
components. Some of its details, however, are not acceptable here:

- `ptr()` returns `&x` and the components are reached through `ptr()[i]`: pointer arithmetic
  across members is undefined behaviour.
- The named members only exist for the `Real` type: `Vector3i` has no `.x`, while integer
  vectors are needed early (window size, texture dimensions).
- The default constructor leaves the components uninitialised.
- `normalise()` silently leaves a zero vector unchanged, hiding bugs far from their cause.

This ADR replaces section 8 of ADR-0007. The mathematical conventions of ADR-0007
(sections 1 to 7) are unchanged.

## Decision

- **Location:** header only, `src/Core/include/Math/Vector.h`, namespace `lattice::math`.
  Scalar helpers (`nearlyEqual`, `defaultEpsilon`) live in `Math/MathsGeneral.h`.
  Tests in `tests/Math/VectorTests.cpp`.
- **Structure (as in OGRE):** two layers.
  - `VecBase<N, T>` only holds the data. It is specialised for N = 2, 3 and 4, **for every
    scalar type** `T`, and declares the named members `x`, `y`, `z`, `w`, indexed access, the
    constants, and what only exists in one dimension (`crossProduct` in 3D).
  - `Vec<N, T>` derives from it and writes every operation **once**, as a loop over the
    components. Vec2, Vec3 and Vec4 share all of that code.
- **Aliases:** `Vec2`, `Vec3`, `Vec4` (`float`), `Vec2d`… (`double`), `Vec2i`… (`int`).
  `T` must be a signed arithmetic type (`NEGATIVE_UNIT_*` would wrap around with unsigned types).
- **Components:** public `x`, `y`, `z` (and `w`) members, initialised to zero. Indexed access
  `v[i]` goes through an `operator[]` with a `switch` (asserted in Debug). Unlike OGRE, there
  is no `ptr()` returning `&x` for pointer arithmetic: indexing across members is undefined
  behaviour, and so is a `union` aliasing the members with an array.
- **Construction:** `Vec3(x, y, z)` (constructors inherited from `VecBase`), `explicit Vec3(s)`
  (every component set to `s`), `Vec4(vec3, w)`. The types are not aggregates.
- **Functions:** member functions, as in OGRE: `dotProduct`, `squaredLength`, `length`,
  `squaredDistance`, `distance`, `normalise`, `normalisedCopy`, `safeNormalisedCopy`,
  `nearlyEqual`, and `crossProduct` (3D only).
- **Operators:** compound assignments and binary operators are members; a hidden friend
  provides `s * v`, so both `s * v` and `v * s` work.
  `v * w` between two vectors is the **component-wise** product, as in GLSL and HLSL;
  the dot product is only available through `dotProduct()`.
- **Division by zero:** not checked for floating-point vectors (IEEE 754 gives infinity or
  NaN, as on the GPU). For integer vectors it is undefined behaviour, caught by
  `LATTICE_ASSERT` in Debug builds.
- **Qualifiers:** `constexpr`, `noexcept` and `[[nodiscard]]` wherever possible.
  `length` and `normalise` cannot be `constexpr` in C++20 (`std::sqrt` is not);
  `squaredLength` can, and is preferred for comparing distances.
- **Length computation:** `length()` is `sqrt(dotProduct(*this))`, written once for every
  dimension, and chosen for speed. It is **not** protected against overflow or underflow
  (see ADR-0007, Consequences). For integer vectors it returns a `double`.
- **Conversions:** no implicit conversions. Between scalar types, an `explicit` constructor
  (`Vec2(windowSize)` from a `Vec2i`); between dimensions, named functions (`v4.xyz()`,
  `v3.xy()`) and `Vec4(v3, w)`.
- **Constants:** static data members, as in OGRE: `Vec3::ZERO`, `UNIT_X` (right), `UNIT_Y`
  (up), `UNIT_Z` (forward, ADR-0007 section 1), `NEGATIVE_UNIT_*`, `UNIT_SCALE`. They are
  declared `static const` in `VecBase` (an incomplete type is allowed there) and defined
  after `Vec`. Their constructors are `constexpr`, so they are constant-initialised (no static
  initialisation order problem), but they cannot be used in a constant expression.
- **Equality:** `operator==` is the **exact**, component-wise comparison.
  Approximate comparison goes through `v.nearlyEqual(w, epsilon)`.
  An epsilon-based `==` would not be transitive (`a ≈ b` and `b ≈ c` do not imply `a ≈ c`),
  which breaks sorting, hashing and containers.
  The default epsilon is absolute (`1e-5`), suited to values close to 1.
- **Normalisation:** `normalise()` normalises in place and returns the previous length, as in
  OGRE. Unlike OGRE, it requires a non-zero vector, checked by `LATTICE_ASSERT` in Debug
  builds: a zero vector there is almost always a bug, best caught at its source. When a zero
  vector is a legitimate case (e.g. the direction of a player standing still), the caller
  uses `safeNormalisedCopy(fallback)` and says so explicitly.
- **Printing:** an `operator<<` (also used by GoogleTest for readable failures) and a
  `std::formatter` specialisation (so vectors can be logged: `LATTICE_LOG_INFO(Core, "{}", v)`;
  the format spec applies to each component, e.g. `{:.2f}`). Output: `Vec3(1, 2, 3)`.

## Alternatives considered

- **Keep ADR-0007, section 8 (one hand-written template per dimension, free functions)** —
  every operator rewritten for each dimension, and three times the code to test.
- **Storage structs plus generic free operators constrained by a concept** — no duplication
  either, but rejected in favour of the OGRE-style member API, more pleasant to use.
- **A single `Vec<N, T>` template without a storage base** — no duplication, but no named
  members (`v[0]` instead of `v.x`).
- **OGRE exactly as is** — its `ptr()` (`&x` used as an array) is undefined behaviour, its
  default constructor leaves the components uninitialised, and its named members only exist
  for the `Real` type (`Vector3i` has no `.x`).
- **`normalise` leaving a zero vector unchanged (OGRE) or returning NaN** — hides bugs far
  from their cause.
- **Aggregates (`Vec3{1, 2, 3}` without constructors), as required by ADR-0007** — with a
  base class, `Vec3(1, 2, 3)` with parentheses would no longer compile (C++20 parenthesised
  aggregate initialisation does not elide the braces of a base).

## Consequences

- Adding an operation means writing it once, in `Vec`; adding a dimension-specific function
  means writing it in one `VecBase` specialisation.
- The matrix and quaternion types ([ADR-0008](0008-matrix-and-quaternion-types.md)) follow
  the same style: member functions, `static const` constants, `normalise` / `normalisedCopy`,
  `nearlyEqual`, an assert plus a `safe…` variant for degenerate inputs.
- `operator[]` costs a `switch`; inside the loops of `Vec`, with `N` known at compile time,
  the optimiser removes it once the loop is unrolled.
- The constants (`Vec3::ZERO`…) cannot be used in a `static_assert` or another constant
  expression.
- Unsigned vectors (`Vec<2, unsigned>`) are not supported; texture and window sizes use `Vec2i`.
- The math headers depend on `LatticeAssert.h` (for `normalise`, indices and integer division).
- Tests check, with `static_assert`, that `sizeof(Vec<N, T>) == N * sizeof(T)` and that the
  types are trivially copyable, so that arrays of vectors can be copied to the GPU.
