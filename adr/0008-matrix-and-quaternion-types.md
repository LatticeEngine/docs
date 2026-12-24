# ADR-0008 — Matrix and quaternion types

- **Date:** 2026-12-13
- **Status:** Accepted — depths of `perspective` and `orthographic` superseded by [ADR-0019](0019-depth-and-indexed-geometry.md)

## Context

The vector types exist (`Math/Vector.h`, [ADR-0009](0009-ogre-style-vector-types.md)):
an OGRE-style design, with member functions, `static const` constants and named members.
The renderer, the camera and the scene graph now need matrices (`Mat3`, `Mat4`) and
quaternions (`Quat`).

ADR-0007 already fixes the mathematical conventions, which this ADR does not revisit:
left-handed, Y up (section 1), column vectors `M * v` (section 2), column-major storage
(section 3), right-to-left composition (section 4), Direct3D clip space with depth in `[0, 1]`
(section 5), radians (section 6), and the direction of a positive rotation (section 7).

What remains to decide is the shape of the types: storage, element access, construction,
the operations offered, and the pitfalls specific to matrices (index order, singular matrices)
and to quaternions (component order, double cover, unit length).

The API must stay consistent with the vectors, so that the whole of `lattice::math` reads
the same way.

## Decision

### 1. Files and types

- `src/Core/include/Math/Matrix.h`: `Mat<N, T>`, for N = 3 and 4.
- `src/Core/include/Math/Quaternion.h`: `Quaternion<T>`. The template cannot be called
  `Quat`: a class template and an alias with the same name cannot live in the same namespace.
- Tests: `tests/Math/MatrixTests.cpp` and `tests/Math/QuaternionTests.cpp`.
- Aliases: `Mat3`, `Mat4`, `Quat` (`float`); `Mat3d`, `Mat4d`, `Quatd` (`double`).
- `T` must be a **floating-point** type (`static_assert`): inverses, rotations and
  normalisation make no sense with integers.
- `Mat2` is out of scope until something needs it.

### 2. Matrix storage

- A matrix holds **N columns of type `Vec<N, T>`**, in a private array, column 0 first.
  This is the column-major storage of ADR-0007, section 3, expressed with the existing types.
- There is **no `data()` / `ptr()`** returning a `T*` to walk through the matrix:
  as with the vectors, pointer arithmetic across members is undefined behaviour.
- Upload to the GPU copies the **whole object** (`std::memcpy` of `sizeof(Mat4)` bytes),
  which is allowed because the type is trivially copyable. The tests check, with
  `static_assert`, that `sizeof(Mat<N, T>) == N * N * sizeof(T)`, that the type is
  trivially copyable, and that it is standard-layout.

### 3. Element access

- `m[c]` returns **column `c`** as a `Vec<N, T>&` (and `const&`). An element is therefore
  `m[col][row]`, **as in GLSL and HLSL**. Out-of-range indices are caught by `LATTICE_ASSERT`.
- `m.column(c)` is the same as `m[c]`; `m.row(r)` returns a **copy** of row `r`.
- There is **no `m(row, col)`**: two access syntaxes with opposite index orders would be
  a permanent source of transposition bugs.

### 4. Construction

- The default constructor gives the **identity**, not zero. For vectors, zero is the
  neutral element of the main operation (addition); for matrices, the main operation is
  multiplication, whose neutral element is the identity. A forgotten initialisation then
  produces a harmless transform rather than collapsing everything to the origin.
- Constants, as for the vectors: `Mat3::IDENTITY`, `Mat3::ZERO`, `Mat4::IDENTITY`, `Mat4::ZERO`.
- No constructor taking N × N scalars: whether they are read row by row or column by column
  is ambiguous at the call site. Instead, two named factories:
  `Mat3::fromColumns(c0, c1, c2)` and `Mat3::fromRows(r0, r1, r2)` (same for `Mat4`),
  taking `Vec<N, T>`. `fromRows` lets a matrix copied from a textbook be typed as it is written.
- `explicit Mat4(const Mat3&)`: the 3×3 matrix in the upper-left corner, the rest from the
  identity. Conversely, `Mat4::upperLeft3x3()` returns the `Mat3`.

### 5. Matrix operations

Member functions, as for the vectors; one template written once for N = 3 and 4, with
`requires (N == 4)` on what only exists in 4D.

- `M * M` (and `*=`): matrix product. With column vectors, `(A * B) * v == A * (B * v)`:
  B is applied first (ADR-0007, section 4).
- `M * v` with `v` a `Vec<N, T>`: transforms a column vector.
- On `Mat4` only, two helpers for 3D vectors, so that the `w` is never forgotten:
  - `transformPoint(Vec3)`: `w = 1`, so the translation applies.
  - `transformDirection(Vec3)`: `w = 0`, so the translation does not apply.
  
  Both are for **affine** matrices. For a projection, the caller works with a `Vec4` and
  divides by `w` explicitly: hiding that division would hide where the perspective happens.
- `transposed()`, `determinant()`, `inverse()`: return a value, the matrix is not modified.
- `inverse()` requires an invertible matrix: a zero determinant is caught by `LATTICE_ASSERT`
  in Debug builds, like `normalise()` on a zero vector. When a singular matrix is a legitimate
  case, the caller uses `safeInverse(fallback)`.
- `operator==` is exact; `nearlyEqual(m, epsilon)` compares element by element,
  with the same default epsilon as the vectors.
- No `M + M` or `M * scalar` for now: transforms do not need them.

### 6. Matrix factories

Static member functions, like the constants. All angles in radians (ADR-0007, section 6).

| Function | On | Meaning |
|---|---|---|
| `rotationX(angle)`, `rotationY(angle)`, `rotationZ(angle)` | `Mat3`, `Mat4` | rotation about an axis |
| `rotationAxis(axis, angle)` | `Mat3`, `Mat4` | rotation about a unit axis |
| `scaling(Vec3)` | `Mat3`, `Mat4` | scale along X, Y, Z |
| `translation(Vec3)` | `Mat4` | translation |
| `lookAt(eye, target, up)` | `Mat4` | view matrix: the camera at `eye` looks along `+Z` toward `target` |
| `perspective(fovY, aspect, near, far)` | `Mat4` | the reference projection of ADR-0007, section 5 |
| `orthographic(left, right, bottom, top, near, far)` | `Mat4` | orthographic projection, same clip space (y up, depth `[0, 1]`) |

- Rotations follow ADR-0007, section 7: `rotationY(+π/2) * UNIT_Z ≈ UNIT_X` (up to rounding).
- `rotationAxis` requires a unit axis (asserted in Debug), as for quaternions.
- `lookAt` requires `eye != target` and an `up` not parallel to the view direction (asserted).

### 7. Quaternions

- **Component order: `x, y, z, w`** (vector part, then scalar part), in members and in memory.
  It is the order of glTF, DirectXMath, Unity and of a `float4` on the GPU.
  The constructor `Quat(x, y, z, w)` follows the same order.
  OGRE and GLM put `w` **first** in their constructor: code or formulas copied from them
  must be reordered.
- The default constructor gives the **identity** `(0, 0, 0, 1)`; constant `Quat::IDENTITY`.
- Factories (static member functions):
  - `fromAxisAngle(axis, angle)`: unit axis (asserted), angle in radians, same direction
    of rotation as the matrices.
  - `fromRotationMatrix(const Mat3&)`: the matrix must be a pure rotation.
  - `fromEuler(pitch, yaw, roll)`: rotations about X (pitch), Y (yaw) and Z (roll),
    **applied in the order roll, then pitch, then yaw**, so
    `fromEuler(p, y, r) == fromAxisAngle(Y, y) * fromAxisAngle(X, p) * fromAxisAngle(Z, r)`.
    It is the convention of a Y-up camera: the yaw turns the head, the pitch tilts it.
- Composition: `q1 * q2` is the Hamilton product and composes **like the matrices**:
  `q2` is applied first. The tests check that `(q1 * q2).toRotationMatrix() ==
  q1.toRotationMatrix() * q2.toRotationMatrix()`.
- Rotating a vector: `q * v` with `v` a `Vec3`.
- Conversions: `toRotationMatrix()` returns a `Mat3` (a `Mat4` is obtained through
  `Mat4(Mat3)`); `toAxisAngle(axis&, angle&)`.
- Other members, named as for the vectors: `dotProduct`, `length`, `squaredLength`,
  `normalise` (in place, returns the previous length), `normalisedCopy`, `conjugate`,
  `inverse`, `operator==` (exact), `nearlyEqual`.
- Interpolation: static `slerp(a, b, t)` and `nlerp(a, b, t)`. Both take the **shortest
  path** (when `a.dotProduct(b) < 0`, `-b` is used instead of `b`). `t` is not clamped.
- **Unit length:** every rotation produced by a factory, `*`, `slerp` or `nlerp` has unit
  length. Functions that assume it (`q * v`, `toRotationMatrix`, `toAxisAngle`) check it with
  `LATTICE_ASSERT` in Debug, with a tolerance (squared length within `1e-3` of 1), because
  rounding errors accumulate as rotations are composed.
- **Double cover:** `q` and `-q` represent the same rotation, but `operator==` and
  `nearlyEqual` compare components and see them as different. Comparing two **rotations**
  goes through `sameRotation(q, epsilon)`, true when `|dotProduct| ≈ 1`.

### 8. Angles

- `MathsGeneral.h` gains `toRadians(degrees)` and `toDegrees(radians)`, as promised by
  ADR-0007, section 6. Only the caller converts; no function takes degrees.
- π comes from `std::numbers::pi_v<T>` (`<numbers>`, C++20); no in-house constant.

### 9. Printing

- `operator<<` and `std::formatter`, as for the vectors.
- A matrix is printed **row by row**, as it is written in mathematics, whatever its storage:
  `Mat3((1, 0, 0), (0, 1, 0), (0, 0, 1))`. The format spec applies to each element.
- A quaternion prints as `Quat(x, y, z, w)`.

## Alternatives considered

- **Two separate classes `Mat3` and `Mat4` (OGRE's `Matrix3` / `Matrix4`)** — clearer
  compiler errors, but the product, transpose, comparisons and printing would be written
  twice. A single template follows the choice made for the vectors.
- **A flat array `T m[N * N]`** — easy to send to the GPU, but every access needs an index
  computation, and `m[c]` could not return a `Vec`. An array of `Vec` columns has the same
  memory layout.
- **`m(row, col)` in addition to `m[col][row]`** — familiar to mathematicians, but two opposite
  index orders in the same API invite transposition bugs.
- **Default constructor leaving the matrix uninitialised (OGRE, Eigen)** — faster, but
  reading it is undefined behaviour, and the cost of an identity is negligible.
- **Default constructor giving zero (consistent with `Vec`)** — a forgotten initialisation
  then flattens every object to a point, a symptom far from its cause.
- **A constructor taking N × N scalars** — convenient, but whether it reads row by row (OGRE)
  or column by column (GLM) is invisible at the call site.
- **`Mat4 * Vec3` as an operator** — would have to guess whether the vector is a point or
  a direction (`w = 1` or `w = 0`).
- **Order `w, x, y, z` for quaternions (OGRE, GLM, Eigen's constructor)** — common in the
  literature, but it does not match the memory layout of glTF, of the GPU, nor of `Vec4`.
- **Euler angles as the main representation of rotations** — gimbal lock and ambiguous
  orders; they are only an input format (`fromEuler`).
- **Free functions (`transpose(m)`, `inverse(m)`, `slerp(...)`)** — the GLM style, but the
  vectors chose member functions; `slerp` and `nlerp` are static members for the same reason.

## Consequences

- `lattice::math` reads the same way everywhere: member functions, `static const` constants,
  `normalise` / `normalisedCopy`, `nearlyEqual`, an assert plus a `safe…` variant for
  degenerate inputs.
- `Mat4` can be uploaded to the three backends as is (column-major, 64 bytes).
- **`Mat3` cannot be uploaded as is:** under std140/std430 rules, and in HLSL constant buffers,
  each column of a 3×3 matrix is padded to 16 bytes (48 bytes instead of 36). A `Mat3`
  destined for the GPU (e.g. a normal matrix) is sent as a `Mat4` or repacked explicitly.
- The normal matrix of a non-uniform scale is `world.upperLeft3x3().inverse().transposed()`;
  this formula will be needed by the renderer.
- `inverse()` checks the determinant against exactly zero: a nearly singular matrix passes
  the assert and gives very large values. A tolerance relative to the scale of the matrix may
  be needed later.
- A general `inverse()` of a `Mat4` is relatively expensive; an `affineInverse()` (rotation,
  translation, scale only) may be added when the profiler asks for it.
- Quaternions copied from OGRE, GLM or a paper must be reordered (`w` last).
- Tests must check the conventions, not only the algebra:
  - `IDENTITY * v == v` and `m * IDENTITY == m`;
  - `(A * B) * v == A * (B * v)` (right-to-left composition);
  - `translation(t).transformPoint(p) == p + t` and `translation(t).transformDirection(d) == d`;
  - `rotationY(+π/2) * UNIT_Z ≈ UNIT_X`, and the same for `fromAxisAngle`;
  - `m * m.inverse() ≈ IDENTITY` and `m.transposed().transposed() == m`;
  - `perspective` maps a point at `z = near` to depth 0 and at `z = far` to depth 1,
    and `lookAt` sends `target` onto the `+Z` axis of view space;
  - `q.toRotationMatrix() * v ≈ q * v` for several rotations;
  - `slerp(a, b, 0) ≈ a`, `slerp(a, b, 1) ≈ b`, and `slerp` takes the shortest path;
  - `sameRotation(q, -q)` is true, `q == -q` is false.
