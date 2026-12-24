# ADR-0007 — Math conventions

- **Date:** 2026-11-11
- **Status:** Accepted — section 8 superseded by [ADR-0009](0009-ogre-style-vector-types.md); near and far depths of section 5 superseded by [ADR-0019](0019-depth-and-indexed-geometry.md)

## Context

The math library (`lattice::math`) is about to be written. Before the first line of code,
a few conventions must be fixed: once the renderer, the camera and the physics are built
on top of them, they can no longer change without breaking everything.

Lattice will have three rendering backends, in this order: Vulkan, Direct3D 12, then OpenGL.
These APIs do not share the same clip-space conventions:

| API | NDC depth (z) | NDC y axis |
|---|---|---|
| Direct3D 12 | `[0, 1]` | up |
| Vulkan | `[0, 1]` | **down** |
| OpenGL (default) | **`[-1, 1]`** | up |

The math library must not depend on the backend in use.

## Decision

### 1. Coordinate system: left-handed, Y up

- **X** points right, **Y** points up, **Z** points forward (into the screen).
- This is the convention of Direct3D and Unity.

### 2. Column vectors

- Vectors are column vectors: a matrix transforms a vector as `M * v`.
- This is the notation used in math textbooks and the default in GLSL and HLSL (`mul(M, v)`).

### 3. Column-major storage

- Matrices are stored column by column in memory.
- GLSL/SPIR-V and HLSL constant buffers both use column-major packing by default, so
  matrices can be uploaded to all three backends as is, without transposing them.

### 4. Composition order

- Transformations compose **right to left**: `clip = P * V * W * v`
  (world first, then view, then projection).
- Example: `W = T * R * S` scales first, then rotates, then translates.

### 5. Clip space: Direct3D convention for every backend

- The projection matrices produced by `lattice::math` follow Direct3D:
  NDC x and y in `[-1, 1]` with **y up**, depth in **`[0, 1]`**.
- Each backend adapts to it, outside the math library:
  - **Direct3D 12**: nothing to do.
  - **Vulkan**: flip the y axis with a negative viewport height
    (allowed since Vulkan 1.1).
  - **OpenGL**: `glClipControl(GL_LOWER_LEFT, GL_ZERO_TO_ONE)`, which requires
    **OpenGL 4.5** or later.
- Reference left-handed perspective projection, depth `[0, 1]`, column vectors
  (`n` and `f` are the near and far plane distances, `fovY` the vertical field of view):

  ```
  ys = 1 / tan(fovY / 2)        xs = ys / aspect

  | xs  0   0          0             |
  | 0   ys  0          0             |
  | 0   0   f/(f-n)   -n*f/(f-n)     |
  | 0   0   1          0             |
  ```

  A point on the near plane (`z = n`) ends up at depth 0, a point on the far plane
  (`z = f`) at depth 1.

### 6. Angles in radians

- Every angle in the API is in radians.
- A conversion helper from degrees is provided; degrees never appear in function signatures.

### 7. Positive rotations

- With the left-hand rule (left thumb along the axis, fingers curl in the positive direction),
  a positive angle is **clockwise** when looking from the positive end of the axis toward the origin.
- Example: rotating the forward vector `+Z` by +90° around `+Y` gives `+X` (a turn to the right).

### What handedness does and does not change

- The **formulas** for the cross product and for rotation matrices are the standard textbook ones;
  they are the same in left- and right-handed systems. Only their **geometric interpretation**
  changes: `cross(X, Y) = Z`, which here points forward.
- Handedness matters in how the **view** (`lookAt`: the camera looks along `+Z`) and
  **projection** matrices are built, and when converting data from right-handed tools.

### 8. Vector types and API

> **Superseded by [ADR-0009](0009-ogre-style-vector-types.md)** (OGRE-style vector types).
> The text below is kept as it was accepted, for history.

- **Location:** headers only, in `src/Core/include/Math/` (`Vec2.h`, `Vec3.h`, `Vec4.h`),
  namespace `lattice::math`. Tests in `tests/Math/`.
- **Types:** one template per dimension, templated on the scalar type, with aliases:
  `Vec3T<T>` → `Vec3` (`float`), `Vec2i` (`int`)… Integer vectors are needed early
  (window size, texture dimensions).
- **Components:** public `x`, `y`, `z` (and `w`) members, initialised to zero, so the types
  stay aggregates (`Vec3{1, 2, 3}`). Indexed access `v[i]` goes through an `operator[]`
  implemented with a `switch`; no `union` (type punning through a union is undefined
  behaviour in C++), no pointer arithmetic across members.
- **Functions:** `dot`, `cross`, `length`, `lengthSquared`, `normalize`… are free functions
  in `lattice::math`, found through ADL. `cross` exists for 3D vectors only.
- **Operators:** non-member, so that both `s * v` and `v * s` work.
  `v * w` between two vectors is the **component-wise** product, as in GLSL and HLSL;
  the dot product is only available through `dot()`.
- **Qualifiers:** `constexpr`, `noexcept` and `[[nodiscard]]` wherever possible.
  `length` and `normalize` cannot be `constexpr` in C++20 (`std::sqrt` is not);
  `lengthSquared` can, and is preferred for comparing distances.
- **Length computation:** `length(v)` is `sqrt(dot(v, v))`, written once for every vector type
  (generic over the `Vector` concept), and chosen for speed. It is **not** protected against
  overflow or underflow (see Consequences).
- **Conversions:** no implicit conversions between vector types. Named functions do it
  explicitly (e.g. `xyz(v4)`, and building a `Vec4` from a `Vec3` and a `w`), which also
  keeps the types aggregates.
- **Constants:** static member functions, `Vec3::zero()`, `Vec3::one()`, `Vec3::right()`,
  `Vec3::up()`, `Vec3::forward()`…, matching section 1 (`forward()` is `+Z`).
  A `static constexpr Vec3` data member cannot be declared inside `Vec3` itself, because
  the type is still incomplete at that point.
- **Equality:** `operator==` is the **exact**, defaulted member-wise comparison.
  Approximate comparison goes through a separate `nearlyEqual(a, b, epsilon)`.
  An epsilon-based `==` would not be transitive (`a ≈ b` and `b ≈ c` do not imply `a ≈ c`),
  which breaks sorting, hashing and containers.
  The default epsilon is absolute (around `1e-5f`), suited to values close to 1.
- **Normalisation:** `normalize(v)` requires a non-zero vector, checked by `LATTICE_ASSERT`
  in Debug builds: a zero vector there is almost always a bug, best caught at its source.
  When a zero vector is a legitimate case (e.g. the direction of a player standing still),
  the caller uses `safeNormalize(v, fallback)` and says so explicitly.
- **Printing:** every vector type provides `PrintTo` (readable GoogleTest failures) and a
  `std::formatter` specialisation (so vectors can be logged: `LATTICE_LOG_INFO(Core, "{}", v)`).

## Alternatives considered

- **Right-handed (OpenGL, Blender, glTF)** — just as valid, but the first two backends
  (Vulkan, Direct3D 12) and most of the Direct3D-oriented literature fit a left-handed
  setup with depth in `[0, 1]` more naturally.
- **Z up (Unreal)** — convenient for ground-based worlds, but Y up matches the NDC of
  every target API and the conventions of most rendering resources.
- **Row vectors (`v * M`)** — the classic DirectX/D3DX convention; it reverses the
  composition order compared with textbooks and shading languages, and invites mistakes.
- **One projection matrix per backend** — couples the math library to the RHI, and
  every camera computation would have to know which backend is active.
- **OpenGL's `[-1, 1]` depth as the common convention** — wastes depth precision and
  rules out reversed-Z later; two of the three backends would need a correction.
- **Plain `float` structs, no templates** — simpler, but integer vectors would be needed
  soon, and retrofitting a template changes every signature.
- **A single `Vec<N, T>` template** — no duplication, but named components need
  specialisations and compiler errors become hard to read.
- **A `union` to alias `x/y/z` with an array** — common in tutorials, but undefined behaviour.
- **An epsilon-based `operator==`** — convenient in tests, but not transitive.
- **`normalize` returning zero (or NaN) for a zero vector** — hides bugs far from their cause.
- **`std::hypot` for `length`** — avoids overflow and underflow, but is noticeably slower,
  only exists for 2 and 3 arguments (not for `Vec4`), and would replace the single generic
  `length` with one overload per vector type. Not worth it for the coordinate ranges of a game.

## Consequences

- The math library is independent of the rendering backend.
- Each backend has a small, well-identified fix-up at setup time (viewport, clip control).
- The OpenGL backend requires OpenGL 4.5 or later.
- Data from right-handed sources (glTF, Blender…) must be converted when imported
  (typically by flipping the Z axis and the triangle winding order).
- Tests must check the conventions explicitly: `cross(X, Y) == Z`, the direction of a
  positive rotation, near and far planes mapped to depth 0 and 1, and the result of `lookAt`.
- Tests compare floating-point results with `nearlyEqual`, `EXPECT_NEAR` or
  `EXPECT_FLOAT_EQ`, never with an exact `==` after a computation.
- The math headers depend on `LatticeAssert.h` (for `normalize`); acceptable while both
  live in `Core`, to revisit if the math library ever becomes a module of its own.
- An absolute epsilon becomes wrong for large coordinates; a relative tolerance may be
  needed later.
- **Known limit of `length`:** squaring the components overflows a `float` when one of them
  exceeds about `1e19` (`sqrt(3.4e38)`, the largest `float`), and underflows to zero below
  about `1e-19`. `length` then returns infinity, or 0 for a vector that is not zero, and
  `normalize` of such a tiny vector divides by zero (caught by its `LATTICE_ASSERT`).
  Accepted: engine coordinates stay far within these bounds. The tests
  `LengthOverflowsForVeryLargeVectors` and `LengthUnderflowsForVerySmallVectors` pin this
  behaviour down, so that any change to `length` forces this decision to be revisited.
- CPU vector sizes do not always match GPU layouts (a `vec3` often takes 16 bytes under
  std140/std430 rules); data sent to the GPU will need explicit padding.
- Out of scope, to be decided later: texture and window coordinates (origin top-left
  or bottom-left), and reversed-Z.
