# ADR-0010 — Geometric primitives

- **Date:** 2026-12-13
- **Status:** Accepted — near plane row of a frustum superseded by [ADR-0019](0019-depth-and-indexed-geometry.md)

## Context

`lattice::math` now has vectors, matrices and quaternions (ADR-0008, ADR-0009). The next systems
on the roadmap need **shapes** on top of them:

- the renderer, for **frustum culling** (is this object visible?);
- the editor and gameplay, for **picking** and **raycasts** (what is under the mouse, what does
  this bullet hit?);
- a future physics and collision layer, for **overlap tests** between bounding volumes and for
  **closest-point** queries;
- spatial structures (BVH, octree), which store and merge **bounding volumes**.

What has to be decided: which shapes exist, how each one is stored, where the queries between
two shapes live, the conventions that are easy to get wrong (plane sign, triangle winding,
"touching" counts or not, an empty box, a ray starting inside a volume), and the order in which
it is built.

ADR-0007 still applies: left-handed, Y up, column vectors, radians, Direct3D clip space.

## Decision

### 1. Module, files, scalar type

- A new module **`lattice::geometry`**, folder `src/Core/include/Geometry/`, tests in
  `tests/Geometry/` (ADR-0005). Geometry is not "math": it is built on it.
- **One header per shape** (`Geometry/Sphere.h`, `Geometry/AABB.h`…) and one header for the
  queries between two shapes, `Geometry/Intersection.h`.
- **`float` only**, no template: `Vec3`, `Mat4`, `Quat`. Culling, picking and collisions all run
  in `float`, and a template would double the work for no current user. If large worlds need
  `double` one day, a new ADR will turn the shapes into templates.
- Header-only, like the math types.

### 2. The shapes

| Type | Storage | Meaning | Default value |
|---|---|---|---|
| `Ray` | `origin`, `direction` (unit) | half-line `origin + t * direction`, `t >= 0` | origin 0, direction `UNIT_Z` |
| `Segment` | `start`, `end` | the points between `start` and `end` | both 0 |
| `Plane` | `normal` (unit), `d` | points `p` with `normal . p + d == 0` | `normal = UNIT_Y`, `d = 0` (the ground) |
| `Triangle` | `a`, `b`, `c` | a triangle, possibly degenerate | all 0 |
| `Quad` | `center`, `halfU`, `halfV` (orthogonal) | a **rectangle** in 3D: `center ± halfU ± halfV` | all 0 |
| `Sphere` | `center`, `radius` (`>= 0`) | a ball; also the **bounding sphere** | center 0, radius 0 |
| `AABB` | `min`, `max` | axis-aligned box | `AABB::EMPTY` (see section 4) |
| `OBB` | `center`, `halfExtents`, `orientation` (`Quat`) | oriented box | center 0, extents 0, `IDENTITY` |
| `Capsule` | `start`, `end`, `radius` (`>= 0`) | a segment swollen by a radius | all 0 |
| `Frustum` | 6 `Plane`, normals pointing **inward** | the visible volume of a camera | built from a matrix only |

- **Public members**, named as in the table, plus `constexpr` constructors. Like `Vec`, the
  types are trivially copyable.
- The **bounding sphere** is a `Sphere` and the **bounding box** is an `AABB` or an `OBB`:
  there are no separate "bounds" types. What makes a shape a bounding volume is how it is used.
- **Invariants** (unit `normal` and `direction`, `radius >= 0`, `min <= max`, orthogonal `halfU`
  and `halfV`) are checked by `LATTICE_ASSERT` in the constructors, with the tolerance of
  quaternions for unit lengths (squared length within `1e-3` of 1).
- **Out of scope for now:** infinite lines (a `Ray` or a `Segment` covers every current need),
  cylinders, cones, discs, convex hulls, meshes, and 2D shapes (`Rect` for the UI will get its
  own ADR).

### 3. Conventions

- **Plane:** `signedDistance(p) = normal . p + d`, positive on the side the normal points to
  (the "front"). The `(normal, d)` layout is the `Vec4 (a, b, c, d)` of the plane equation
  `ax + by + cz + d = 0`, which is what comes out of a matrix when building a frustum.
- **Triangle winding:** `normal() = (b - a) x (c - a)`, normalised. In our left-handed system,
  that normal points **toward a viewer who sees `a, b, c` clockwise**, which is Direct3D's
  default front face. A triangle is front-facing when its vertices appear clockwise.
- **Closed shapes:** touching counts. Two spheres that touch at one point intersect;
  a point on the surface of a box is inside it (`<=`, not `<`).
- **Ray hits** return the **parameter `t`**, which is also the distance since `direction` is
  unit; the hit point is `ray.at(t)`. A ray that **starts inside** a volume (sphere, box,
  capsule) hits it at `t = 0`.
- **Triangles and quads are two-sided** for raycasts: picking must work whichever way they face.
  Back-face culling belongs to the renderer, not to the geometry.
- **Frustum:** its six planes come from a view-projection matrix (Gribb and Hartmann), adapted to
  the Direct3D depth range `[0, 1]` of ADR-0007: the near plane is `row 2`, not `row 3 + row 2`
  as with OpenGL. Normals point **inside** the frustum, so "visible" means "not entirely behind
  one of the planes".

### 4. Members of each shape

Things that concern **one** shape are member functions, as in `lattice::math`:

- `Ray`: `at(t)`.
- `Segment`: `length()`, `squaredLength()`, `direction()` (not normalised), `at(t)` for `t` in `[0, 1]`.
- `Plane`: factories `fromPointNormal(point, normal)` and `fromPoints(a, b, c)` (same winding as
  `Triangle`), `signedDistance(p)`, `project(p)` (closest point on the plane), `flipped()`.
- `Triangle`: `normal()` (asserts a non-degenerate triangle), `unnormalisedNormal()`,
  `area()`, `centroid()`, `plane()`.
- `Quad`: `normal()`, `corners()` (four points, clockwise seen from the front, like `Triangle`),
  `area()`, `plane()`.
- `Sphere`: `contains(point)`, `merged(other)` (the smallest sphere containing both),
  `transformed(const Mat4&)` (the radius is scaled by the largest scale of the matrix, so the
  result still contains the object), static `fromPoints(span)` (Ritter's method: fast, at most
  a few percent larger than the optimal sphere).
- `AABB`:
  - `center()`, `extents()` (`max - min`), `halfExtents()`, `surfaceArea()`, `volume()`;
  - `contains(point)`, `contains(box)`, `isEmpty()`;
  - `merge(point)`, `merge(box)` (in place) and `merged(...)` (copies);
  - `transformed(const Mat4&)`: the AABB of the transformed box (Arvo's method), so it grows
    with rotations;
  - `corners()` (eight points), static `fromPoints(span)`, static `fromCenterHalfExtents(c, h)`.
  - **`AABB::EMPTY` and the default constructor** have `min = +FLT_MAX` and `max = -FLT_MAX`.
    It is the **neutral element of `merge`**, as the identity is for the matrix product:
    `AABB box; for (p : points) box.merge(p);` works with no special case. It is the only
    value allowed to break `min <= max`, and it does not go through the constructor's assert.
    `FLT_MAX` rather than infinity, so that the arithmetic stays finite.
- `OBB`: `axes()` (the three local axes, from the quaternion), `corners()`, `contains(point)`,
  `toAABB()`, static `fromAABB(box, const Mat4&)`.
- `Capsule`: `segment()`, `contains(point)`, `toAABB()`.
- `Frustum`: static `fromMatrix(const Mat4& viewProjection)`, `plane(index)`, and the named
  indices `LEFT, RIGHT, BOTTOM, TOP, NEAR_PLANE, FAR_PLANE` (`NEAR` and `FAR` are Windows macros).

### 5. Queries between two shapes

Queries that involve **two** shapes are **free functions** in `Geometry/Intersection.h`. They have
no natural owner (`a.intersects(b)` or `b.intersects(a)`?), and free functions are **symmetric**:
every `intersects(A, B)` also exists as `intersects(B, A)`.

- **Overlap:** `bool intersects(const A&, const B&)` for:
  `Sphere`–`Sphere`, `AABB`–`AABB`, `Sphere`–`AABB`, `OBB`–`OBB` (separating axis theorem,
  15 axes), `OBB`–`Sphere`, `OBB`–`AABB`, `Capsule`–`Capsule`, `Capsule`–`Sphere`,
  `Triangle`–`AABB` (separating axis theorem, 13 axes; needed to build spatial structures),
  `Triangle`–`Sphere`.
- **Against a plane:** `Side classify(const Plane&, const Shape&)` with
  `enum class Side { Front, Back, Intersecting }` for `Sphere`, `AABB`, `OBB` and `Capsule`.
- **Frustum culling:** `bool intersects(const Frustum&, const Shape&)` for `Sphere`, `AABB` and
  `OBB`. It is **conservative**: it may return `true` for an object just outside a corner of the
  frustum, never `false` for a visible object. Rendering one extra object is harmless,
  losing a visible one is a bug.
- **Raycasts:** `std::optional<float> raycast(const Ray&, const Shape&)` returning `t`, for
  `Plane`, `Triangle` (Möller–Trumbore), `Quad`, `Sphere`, `AABB` (slab method), `OBB` (slabs
  in the box's local space) and `Capsule`. A ray parallel to a plane, or a degenerate triangle,
  gives `std::nullopt`, never a division by zero.
- **Closest points:** `Vec3 closestPoint(const Shape&, const Vec3& point)` for `Segment`,
  `Plane`, `Triangle`, `Sphere`, `AABB`, `OBB` and `Capsule`; `squaredDistance(shape, point)`
  next to it. `closestPoints(const Segment&, const Segment&)` returns both points; it is the
  building block of every capsule test.

Every function is `noexcept`, `[[nodiscard]]`, and `constexpr` when it needs no `std::sqrt`.

### 6. Printing

`operator<<` for every shape, so that GoogleTest prints readable failures:
`Sphere(center: Vec3(1, 2, 3), radius: 4)`. `std::formatter` will be added when the logs need it.

### 7. Order of implementation

As for the matrices: tests first (written by Claude), then the implementation, step by step.

1. `Ray`, `Segment`, `Plane`, `Sphere`, `AABB`: storage, constructors, members.
2. `Triangle`, `Quad`, `OBB`, `Capsule`, `Frustum`: storage, constructors, members.
3. Closest points and distances.
4. Overlap tests, `classify`, frustum culling.
5. Raycasts.

The reference for the algorithms is *Real-Time Collision Detection* (Christer Ericson, 2005).

## Alternatives considered

- **Templates on the scalar type (`Sphere<T>`), like `Vec`, `Mat` and `Quat`** — consistent, but
  no user of geometry needs `double`, and every query would become a template. Can be revisited
  by a new ADR.
- **Everything in `lattice::math`** — the namespace would mix the algebra (vectors, matrices)
  with the shapes built on it; a separate module keeps both readable and gives clang-uml its
  own diagram.
- **Queries as members (`sphere.intersects(box)`)** — consistent with the math types, but
  asymmetric: one of the two types would have to know about the other, and the pair would be
  written twice or only in one direction.
- **A single `Bounds` type (Unity's `Bounds`, Unreal's `FBoxSphereBounds`)** — convenient for
  culling, but it mixes two shapes and their costs. It can be built later from `Sphere` and `AABB`.
- **`AABB` stored as center and half extents** — better for some tests (OBB-AABB), worse for
  merging, which spatial structures do constantly. `center()` and `halfExtents()` are one line each.
- **`OBB` orientation stored as a `Mat3`** — the axes are directly available for the separating
  axis test, but 36 bytes instead of 16, and a matrix can drift away from a rotation. Transforms
  will use quaternions; `axes()` converts when needed.
- **`Quad` as four free points** — can describe any quadrilateral, including non-planar ones,
  for which "the normal" and "the area" have no single meaning. A center and two orthogonal
  half axes can only describe a rectangle, which is what quads are used for (sprites, portals,
  area lights, trigger zones).
- **One-sided triangles in raycasts** — slightly faster, but picking would miss every triangle
  seen from behind. A `cullBackFaces` flag can be added if physics needs it.
- **`AABB::EMPTY` with infinities** — mathematically cleaner, but `center()` of an empty box
  would give `inf - inf = NaN`, and some compiler options assume no infinities.

## Consequences

- Culling, picking and the future physics layer share the same shapes and the same tests.
- `Intersection.h` grows with every pair: the list in section 5 is what is needed now, not a full
  matrix. A missing pair is a compile error, which is better than a silent fallback.
- The number of overloads is large. Each pair is tested in both orders.
- Plane sign, triangle winding and frustum depth range are written down here; tests must check
  them, not only the algebra:
  - `Plane::fromPoints(a, b, c).normal == Triangle(a, b, c).normal()`;
  - a triangle seen clockwise from `-Z` has a normal pointing to `-Z`;
  - `Frustum::fromMatrix(perspective)` keeps a point at `z = near` and rejects one at
    `z = near - epsilon`;
  - two touching spheres intersect;
  - a ray starting inside a sphere hits it at `t = 0`;
  - `AABB box; box.merge(p)` gives a box of size zero at `p`.
- `AABB::transformed` grows with rotations: a spinning object has a box that "breathes". An OBB
  or a bounding sphere avoids that, at a higher cost per test.
- The frustum test is conservative: large objects near the corners of the frustum are rendered
  even when invisible. A more precise test can be added if the profiler shows a cost.
