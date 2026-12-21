# ADR-0011 — Dynamic bounding volume hierarchy

- **Date:** 2026-12-13
- **Status:** Accepted

## Context

ADR-0010 gives the **narrow phase**: exact tests between two shapes (`intersects`, `raycast`,
`classify`). Called on every object of a scene, they cost O(n) per query and O(n²) to find every
overlapping pair:

- frustum culling of 10 000 objects is 10 000 tests per camera per frame, when a few hundred are
  visible;
- a raycast for picking or a bullet tests every object, when it crosses a handful;
- "what is near this point?" (AI, triggers, explosions) has the same problem.

A **broad phase** is needed: a spatial structure that rejects most objects with a few tests, and
calls the narrow phase only on the candidates. A **bounding volume hierarchy** (BVH) does that: a
tree whose nodes are boxes containing their children, so that a whole subtree is skipped as soon
as its box misses the query.

What has to be decided: which kind of BVH, how it handles objects that move every frame, how it is
stored, which queries it offers, and how it is tested.

The objects are **scene objects** (meshes, colliders, lights, triggers): a few to tens of
thousands, of very different sizes, many of them moving. **Triangles inside a mesh** are another
problem (static, millions, built once) and are out of scope here: see Alternatives.

## Decision

### 1. A dynamic AABB tree

- One structure, **`lattice::geometry::DynamicBVH`**, for static and moving objects alike.
- A **binary tree of `AABB`**s. Each **leaf** holds one object; each **internal node** has exactly
  two children and a box that contains both.
- Objects are **inserted, removed and moved one at a time**, at any moment. There is no "build"
  step and no per-frame rebuild.
- This is the design of Box2D's `b2DynamicTree` and Bullet's `btDbvt`, used in production for
  years: incremental, cheap for moving objects, good enough quality for scene queries.

### 2. Files and module

- `src/Core/include/Geometry/DynamicBVH.h` and `src/Core/source/Geometry/DynamicBVH.cpp`: unlike the
  shapes, the tree is **not header-only**. Insertion, removal and balancing are long, non-template
  functions that do not belong in every translation unit.
- The queries take a callback (section 5), so they are **templates in the header**.
- Tests in `tests/Geometry/DynamicBVHTests.cpp`.

### 3. Handles and storage

- Each object is identified by a **`ProxyId`** (`std::int32_t`), returned by `insert` and valid
  until `remove`. `DynamicBVH::NULL_PROXY` is `-1`.
- Each leaf also stores a **`std::uint64_t userData`** chosen by the caller (an entity id, an
  index, a pointer cast to an integer). The tree never interprets it.
- **Nodes live in a `std::vector`**, linked by **indices**, not pointers:
  - a `ProxyId` is simply the index of its leaf, so it stays valid when the vector grows;
  - removed nodes go to a **free list** and are reused, so insert and remove do not allocate once
    the vector is large enough;
  - nodes are contiguous in memory, which is better for the cache than one allocation per node.
- A node holds: its `AABB`, its parent (or the next free node, when free), its two children
  (`NULL_PROXY` for a leaf), its `height` (0 for a leaf, -1 when free) and `userData`.

### 4. Moving objects: fat boxes

- A leaf does not store the object's exact box but a **fat box**: the exact box grown by a
  **margin** (default 0.1, set in the constructor).
- `move(id, newBox)` does nothing while `newBox` stays inside the fat box. Only when it leaves is
  the leaf removed and re-inserted with a new fat box. It returns `true` in that case.
- An object that jitters or moves slowly costs nothing most frames. The price: queries are a
  little conservative, they may return an object whose exact box is up to `margin` away. The
  narrow phase removes these.
- The fat box is what `fatAABB(id)` returns; the tree never knows the exact box.

### 5. Queries

All queries are **depth-first**, without recursion and without allocation: an explicit stack of
64 node indices (the tree is balanced, section 6: 64 levels hold far more than 2³² objects). An
assert guards against overflow.

The caller passes a **callback**, a lambda, called for each leaf whose fat box passes the test:

```cpp
// Overlap: every leaf whose fat box intersects the shape.
// Shape is AABB, Sphere, OBB or Frustum (any shape with intersects(shape, AABB)).
// The callback returns true to continue, false to stop the query.
template<typename Shape, typename F> void query(const Shape& shape, F&& callback) const;

// Raycast: every leaf whose fat box the ray hits with t <= maxT, roughly front to back.
// The callback receives (ProxyId, const Ray&, float maxT), runs the exact test, and returns
// the new maxT:
//   - the hit t, to keep only closer objects (closest hit);
//   - maxT unchanged, to see every object along the ray;
//   - 0, to stop at once (any hit, e.g. line of sight).
template<typename F> void raycast(const Ray& ray, float maxT, F&& callback) const;
```

- Shrinking `maxT` is what makes a closest-hit raycast fast: every subtree farther than the best
  hit so far is skipped.
- `raycast` visits the **nearer child first** (comparing the `t` of the two children's boxes), so
  that `maxT` shrinks early.
- **Frustum culling** marks the planes a node is entirely in front of: its children skip those
  planes. A node entirely inside the frustum reports its whole subtree with no more tests.
- **Pair finding** (all overlapping pairs, for physics) is not part of this ADR. It belongs to the
  physics broad phase, which will use `query` on the leaves that moved.

### 6. Insertion and balance

- **Choosing where to insert** uses the **surface area heuristic** (SAH): the cost of a tree is
  the sum of the surface areas of its internal nodes, since a random query enters a node with a
  probability proportional to its area. The new leaf is paired with the sibling that increases
  this cost the least, found by a branch-and-bound descent (Bittner, Hapala and Havran, 2013),
  the same as Box2D.
- **Balancing** uses **AVL rotations** on the way back up from the inserted leaf: when a node's
  two children differ in height by more than 1, the taller one is rotated up. This keeps the
  height in O(log n) even when objects are inserted in sorted order, which would otherwise build a
  list.
  Because SAH may pair the new leaf with an internal node (even the root), the imbalance can be
  larger than 2: after a rotation, the node moved down is balanced again, recursively.
- Removing a leaf replaces its parent by its sibling, then refits and rebalances the ancestors.
- After every insert, remove or move, the boxes and heights of the ancestors are recomputed
  (**refit**).

### 7. Inspection and validation

- `validate()` checks every structural invariant and returns `false` on the first failure (it does
  not assert, so that tests can report it). Tests call it after every operation:
  - each child's parent is the node it hangs from, and the root has no parent;
  - each internal node has two children, its box contains theirs, and its height is one more than
    the taller one;
  - the free list and the live nodes together account for every node, with no cycle;
  - the number of leaves is `proxyCount()`, the number of live nodes `2 × proxyCount() - 1`.

  Balance is not an invariant checked here: it is a property of step 2, tested by the height bound
  (section 10).
- Accessors:
  - `height()`: 0 for an empty tree and for a single leaf, otherwise the root's height;
  - `proxyCount()`: the number of objects;
  - `nodeCount()`: the number of live nodes, `2 × proxyCount() - 1` (0 when empty);
  - `nodeCapacity()`: the size of the node vector, live and free nodes together;
  - `margin()`, `userData(id)`, `fatAABB(id)`.
- `areaRatio()`: the sum of the internal nodes' areas divided by the root's area. A quality
  measure: it grows when the tree degrades, and tests check it stays bounded.

### 8. Threading

- Not thread-safe. Several `const` queries may run at the same time when nothing modifies the tree;
  any `insert`, `remove` or `move` needs exclusive access. Synchronisation is the caller's job.

### 9. Order of implementation

1. Node storage and free list, `insert` (simple sibling choice, no balance), `remove`, `validate`,
   accessors.
2. The SAH sibling choice and AVL balancing; `move` with fat boxes; `areaRatio`.
3. `query` for `AABB`, `Sphere`, `OBB`.
4. `raycast`, with `maxT` clipping and nearer child first.
5. `query(Frustum)` with the plane mask.

Each step: tests first, then the code, then a Debug and Release run.

### 10. How it is tested

- **Against brute force.** Random scenes of a few hundred boxes, with inserts, removes and moves
  mixed in: every query must return **exactly** the set a linear scan of the fat boxes returns.
  Order is not checked, except where section 5 promises it.
- **Invariants.** `validate()` after every operation.
- **Balance.** Inserting 1 000 boxes **in sorted order** along X gives a height of at most
  `2 × log2(1000) ≈ 20`, not 999.
- **Fat boxes.** A small move does not re-insert (`move` returns `false`, the fat box is
  unchanged); a large one does.
- **Raycast.** The closest hit found with `maxT` clipping equals the closest hit of a linear scan;
  returning 0 from the callback stops after one leaf.
- **Free list.** After removing and re-inserting, ids are reused and the node vector does not grow.

## Alternatives considered

- **A static BVH built top-down with SAH** — better trees, but a full rebuild costs O(n log n)
  every time something moves. Right for **triangles in a mesh**: that will be a separate ADR,
  `MeshBVH`, built once when a mesh is loaded.
- **Refitting a static BVH without rebuilding** — cheap per frame, but the tree degrades as
  objects drift apart, and inserting a new object still needs a rebuild.
- **Uniform grid / spatial hashing** — excellent when all objects have the same size (particles),
  bad with a building and a bullet in the same scene: the cell size suits neither.
- **Octree, loose octree** — needs world bounds fixed in advance, and an object that straddles a
  split either goes up to a large node or is duplicated. A BVH adapts to where objects are.
- **Sweep and prune** — very good for finding pairs when objects move little, but answers no
  raycast or frustum query. It may come back inside the physics broad phase.
- **Nodes as heap objects linked by pointers** — one allocation per node, poor cache use, and
  pointers that are not stable ids.
- **Recursive traversal, or a `std::vector` stack per query** — recursion is slower and can
  overflow; a vector allocates on every query. A fixed stack is enough for a balanced tree.
- **`std::function` callbacks** — type erasure, an indirect call per leaf and possible
  allocations. A template callback is inlined.
- **Storing a template `T` per leaf (`DynamicBVH<T>`)** — would force the whole tree into the
  header. A 64-bit `userData` covers ids and indices.

## Consequences

- Culling, picking, AI queries and the future physics broad phase share one structure.
- The cost of a query becomes roughly O(log n + k), with k the number of objects returned.
- Insert, remove and move cost O(log n). Objects that move a little each frame cost almost nothing
  thanks to the fat boxes; objects that teleport every frame cost a re-insertion each.
- Queries are conservative by `margin`: callbacks must run the exact test (ADR-0010) when that
  matters. The margin is a trade-off to tune with the profiler.
- `ProxyId`s are indices that get **reused**: a caller who keeps an id after `remove` may later
  reach another object. Debug builds assert on access to a free node; nothing more is promised.
- The tree is `float`, like the shapes. Very large worlds will need origin rebasing, as for the
  rest of the engine.
- `MeshBVH` (triangles) and the physics pair finding are left to later ADRs.
- Reference: Box2D `b2_dynamic_tree.cpp` (Erin Catto); Bittner, Hapala, Havran, *Fast insertion-based
  optimization of bounding volume hierarchies*, 2013; Ericson, *Real-Time Collision Detection*,
  chapter 6.
