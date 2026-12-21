# ADR-0012 — Scene graph: a tree of nodes with components

- **Date:** 2026-12-13
- **Status:** Accepted

## Context

The engine has math (ADR-0007 to 0009), shapes (ADR-0010) and a broad phase (ADR-0011), but
nothing that holds a **scene**: the objects of a level, how they are arranged, and where they
are. The next systems all need one:

- the renderer, to know what to draw and where, and to fill the `DynamicBVH` with world boxes;
- gameplay code, to attach behaviour to objects;
- a future editor, to show and edit a hierarchy;
- the UI, whose elements also form a tree.

What has to be decided: how objects are made (inheritance or composition), how they form a tree,
how they refer to each other safely, how and when world transforms are computed, what happens
when an object is destroyed while the scene is being updated, and how this connects to the
systems that need speed (rendering, collisions).

Two models were discussed:

- **Unity**: every `GameObject` is a node in a tree and gets its behaviour from **components**
  (composition). Every node has a `Transform`; UI nodes have a `RectTransform`.
- **Godot**: the hierarchy belongs to every node, but the **position depends on the kind of
  node**: `Node` has none, `Node3D` has a 3D transform, `Control` (UI) has a rectangle.

Not every node has a 3D position: UI elements are laid out in screen space with anchors and
sizes; a game manager, a music player or a folder used to organise the scene have no position
at all.

## Decision

### 1. Module and files

- A new module **`lattice::scene`**, headers in `src/Core/include/Scene/`, sources in
  `src/Core/source/Scene/`, tests in `tests/Scene/` (ADR-0005).
- `Scene.h`, `Node.h`, `NodeHandle.h`, `Component.h`, `Transform.h`.

### 2. The model

- A **`Scene`** owns a **tree of `Node`s**. Each node owns **components**.
- The **node** holds what every object has: its place in the hierarchy, a name, an active flag
  and its list of components. Nothing else.
- **Behaviour and data come from components** (composition, as in Unity): a node is not a
  "mesh" or a "light", it has a `MeshRenderer` or a `Light` component.
- **The position is a component too: `Transform`**, optional, as in Godot. A node without a
  `Transform` has no position. UI layout will be another component, in its own ADR.

### 3. Nodes, handles and lifetime

- The scene stores its nodes in a vector of **slots**; each slot owns its node through a
  `std::unique_ptr`. A `Node&` or `Node*` therefore **stays valid** while the vector grows, until
  the node is destroyed. Code that keeps a reference **across frames** keeps a handle instead.
- **`NodeHandle`**: `{ std::uint32_t index; std::uint32_t generation; }`.
  - Each slot has a generation, incremented when its node is destroyed. A handle whose generation
    does not match is **invalid**: an old handle never reaches the new node of a reused slot.
  - `scene.isValid(handle)`, `scene.get(handle)` (returns `Node*`, `nullptr` when invalid),
    `node.handle()`.
  - `NodeHandle{}` is the null handle, never valid.
- **The scene has an implicit root**, `scene.root()`: a node without parent, transform or
  component, which cannot be destroyed. Every other node has a parent; top-level nodes are
  children of the root.
- `scene.createNode(name)` creates a child of the root, `scene.createNode(name, parent)` a child
  of `parent`; both return a `Node&`. `scene.nodeCount()` counts the nodes that exist, root and
  nodes pending destroy included.
- Nodes are owned by the scene only. Nobody `delete`s a node; nobody copies one.

### 4. Hierarchy

- Each node has one parent and an **ordered** list of children (order matters for the editor and
  the UI). Children are stored as handles.
- `node.setParent(newParent, keepWorldTransform = true)`, as Unity's `SetParent`: by default the
  node stays where it is in the world, so its local transform is recomputed. With `false`, its
  local transform is kept and it moves with its new parent.
- Making a node a child of itself or of one of its descendants would create a cycle: it is an
  assert.
- Children are kept in creation order; `setParent` appends the node at the end of its new parent's
  children, and does nothing when the parent does not change.
- `node.parent()` (`nullptr` for the root), `node.childCount()`, `node.child(i)`,
  `node.children()` (the handles), `node.findChild(name)` (first direct child with that name, or
  `nullptr`), `node.isDescendantOf(other)`, `node.isRoot()`, `node.name()`, `node.setName()`,
  `node.scene()`. The root is named `"Root"`.
- `scene.validate()` checks the structure (parent and child links agree, no cycle, handles valid,
  one root) and returns `false` on failure, as `DynamicBVH::validate()`. Tests call it after every
  operation.

### 5. Destruction is deferred

- `scene.destroy(node)` **marks** the node and its whole subtree. They are removed at the next
  **`scene.flushDestroyed()`**, which `Scene::update` calls at the end of the frame.
- Until then the nodes still exist, so a loop running over them is not broken.
  `node.isPendingDestroy()` tells them apart; `createNode` refuses a parent pending destroy.
- At the flush, for each destroyed node, **children before parents**: its components receive
  `onDestroy()` (in reverse order of attachment), the node is removed from its parent's children,
  its slot is freed and its generation incremented. From then on, every handle to it is invalid.
- Destroying the root is an assert. Destroying a node twice before the flush does nothing more.

### 6. Components

- Base class **`Component`**, with a virtual destructor and virtual hooks, all empty by default:
  - `onAttach()`: just added to a node, active or not; the first moment `node()` is valid (it is
    not in the constructor). The role of Unity's `Awake`. Only the components added before this
    one are certain to be on the node;
  - `onEnable()` / `onDisable()`: the node becomes active or inactive in the hierarchy (section 8);
  - `onStart()`: once, just before the component's first `update` or `fixedUpdate`, when every
    component created before that frame is in place: the place to look up other components or
    nodes. Only when the node is active in the hierarchy: a component that is never active never
    starts (section 9);
  - `update(float deltaTime)`: once per frame, with a variable time step (section 9);
  - `fixedUpdate(float fixedDeltaTime)`: at a constant time step, for physics and anything that
    must be deterministic; zero, one or several times per frame (section 9);
  - `onDestroy()`: about to be removed, alone or with its node.
- `component.node()` returns the owning `Node&`. Components are not copyable.
  `component.isPendingDestroy()` is true once it is removed, alone or with its node, until the
  flush.
- `node.addComponent<T>(args...)` constructs a `T` (which must derive from `Component`), owned by
  the node through a `std::unique_ptr`, calls `onAttach()`, and returns `T&`.
- `node.getComponent<T>()` returns the **first** component that **is a `T`**, including classes
  derived from `T`, or `nullptr`. `node.getComponents<T>()` returns all of them, as a
  `std::vector<T*>` in the order they were added. `node.componentCount()` counts them all.
  - A node has few components (rarely more than ten): a linear scan with `dynamic_cast` is simple
    and supports inheritance. To revisit if the profiler says so.
- **Several components of the same type are allowed** (two `AudioSource`s), except where a type
  says otherwise: `Transform` is **unique** per node, a second one is an assert.
- `node.removeComponent(component)` is **deferred** like destruction, for the same reason. Until
  the flush, the component is still on the node and still found by `getComponent`; removing it
  twice does nothing more.
- **At the flush**, each component that goes away (removed, or on a destroyed node) receives
  `onDisable()` if its node is active in the hierarchy, then `onDestroy()`, then is deleted. On a
  destroyed node, components go in reverse order of attachment; nodes go children first.
- **Destroying the scene** does the same for every node still there: no component is deleted
  without its `onDestroy()`.
- **Required components**, as Unity's `RequireComponent`: a component class may declare
  `using Requires = std::tuple<Transform>;`. `addComponent` first adds every required type the
  node does not have yet, in the order of the tuple (recursively: a required type may require
  others), default-constructed. A `MeshRenderer` therefore always has a `Transform`. Removing a
  component that another one requires is an assert.

### 7. Transform

- **`Transform`** is a component with a special status: at most one per node, and the node keeps a
  direct pointer to it (`node.transform()`, `nullptr` when there is none), so that hierarchy code
  never searches the component list.
- **Local** transform, relative to the parent: `position` (`Vec3`), `rotation` (`Quat`, unit),
  `scale` (`Vec3`, non-uniform allowed). Setters and getters for each, and a constructor
  `Transform(position, rotation = IDENTITY, scale = UNIT_SCALE)` besides the default one.
  `localMatrix()` returns the local matrix.
- **World** transform: `worldMatrix()` (`Mat4`), `worldPosition()`, `worldRotation()`.
  `local = translation * rotation * scale` (ADR-0007: column vectors), and
  `world = parentWorld * local`.
- **Where the chain stops.** The parent transform is the `Transform` of the **direct parent**.
  If the direct parent has none (the root, a folder, a manager), the node's world transform is
  its local transform: the chain stops at the first ancestor without a `Transform`.
- **Lazy, with a dirty flag.**
  - Changing a local value marks the transform **dirty**, and every transform below it in the
    chain. Marking stops at a transform that is already dirty: everything below it is too.
  - `worldMatrix()` recomputes only when dirty: the parent's world matrix (recursively), then the
    product.
  - `isDirty()` tells whether the world matrix must be recomputed (for tests, and for
    `updateTransforms`). A new `Transform` is dirty.
  - Adding or removing a `Transform`, or changing a parent, marks the affected subtree dirty.
- `setWorldPosition()` and `setWorldRotation()` convert to local values through the parent's
  world transform.
- **Non-uniform scale under a rotation** makes the world matrix sheared: it is still exact, but it
  can no longer be split into position, rotation and scale. `worldRotation()` and
  `setParent(..., keepWorldTransform = true)` are then approximations, as Unity's `lossyScale`.
  Documented, not fixed.

### 8. Active state

- `node.setActive(bool)` sets the node's own flag (`activeSelf()`). The node is **active in the
  hierarchy** (`isActiveInHierarchy()`) when its own flag and all its ancestors' are set.
- When `isActiveInHierarchy()` changes, for the node and the subtree it affects, every component
  receives `onEnable()` or `onDisable()`: parents before children, components in the order they
  were added. Nodes whose state does not change (a child inactive by itself) receive nothing.
  This also happens when `setParent` moves a node under a parent with another state.
- A component added to an active node receives `onEnable()` right after `onAttach()`; added to
  an inactive one, it receives `onEnable()` when the node becomes active.
- Inactive nodes do not receive `update()` nor `fixedUpdate()`. Their transforms keep working.

### 9. The frame: `Scene::update(deltaTime)`

1. **Components**: `update(deltaTime)` on every component of every node active in the hierarchy,
   **depth first, parent before children, components in the order they were added**. Components
   added during this pass are not updated before the next frame. Nodes created during it neither.
   The state is checked when each component's turn comes: a component removed (or whose node is
   destroyed or deactivated) by one updated before it is not updated. The root's components are
   updated too.
2. **Transforms**: `scene.updateTransforms()` recomputes every dirty world matrix, top down, and
   records the transforms whose world matrix changed since the previous `updateTransforms()` in
   `scene.changedTransforms()` (a `std::vector<Transform*>`, parents before children). A transform
   changed then already read during the frame (`worldMatrix()` cleaned it) is still recorded. A
   transform pending destroy is not: the flush would delete it while the list still points to it.
   The list is valid until the next `updateTransforms()`; it is empty when nothing moved.
3. **Destruction**: `flushDestroyed()`.

`worldMatrix()` also works in the middle of a frame (it is lazy); step 2 gives the systems one
fixed point to read what moved.

**Start.** Each pass (`update` or `fixedUpdate`) begins with a start pass: `onStart()` on every
component of an active node that has not started yet, in the same order. All the `onStart()` of
a frame therefore run before its first `update` or `fixedUpdate`. A component added or activated
during a pass starts at the beginning of the next pass. The lifetime of a component reads:
`onAttach` → `onEnable` → `onStart` → `fixedUpdate` / `update`… → `onDisable` → `onDestroy`.

**`Scene::fixedUpdate(fixedDeltaTime)`** calls `fixedUpdate(fixedDeltaTime)` on the same
components, in the same order and with the same rules for components and nodes created during
the pass, then runs steps 2 and 3, so that what physics moved and destroyed is settled before the
next step.

How many times `fixedUpdate` runs per frame is **not** the scene's decision: the main loop keeps
an accumulator ("Fix Your Timestep!", Glenn Fiedler) and calls `scene.fixedUpdate(step)` while
the accumulated time exceeds the step, then `scene.update(deltaTime)` once. The value of the step,
the limit on steps per frame (to avoid the "spiral of death" on a slow frame) and the
interpolation of positions for rendering belong to the main loop's ADR.

### 10. Fast systems register, they do not use `update()`

A virtual `update()` per component is fine for gameplay, not for 10 000 objects. Components that
matter for speed **register with a system** in `onEnable()` and unregister in `onDisable()`:
a `MeshRenderer` will create a proxy in the renderer's `DynamicBVH`, then the renderer reads
`changedTransforms()` to call `move()`, and culls with the BVH, never walking the tree. This ADR
only provides the hooks; the renderer's ADR will use them.

### 11. Threading

Not thread-safe. The scene is created, updated and modified on one thread.

### 12. Order of implementation

1. `Scene`, `Node`, `NodeHandle`, root, `createNode`, hierarchy (`setParent` without transforms,
   cycle check, child order, `findChild`), deferred `destroy` and `flushDestroyed`, generations,
   active state without callbacks, `validate`.
2. `Component`: `addComponent`, `getComponent(s)` with inheritance, deferred `removeComponent`,
   `onAttach` / `onDestroy` / `onEnable` / `onDisable`, `Requires`.
3. `Transform`: local values, lazy world matrix with dirty flags, the chain rule, world setters,
   `setParent` with `keepWorldTransform`.
4. `Scene::update` and `Scene::fixedUpdate`: `onStart`, component update order, `updateTransforms` and
   `changedTransforms`, creation
   and destruction during an update.

Each step: tests first, then the code, then a Debug and Release run.

### 13. How it is tested

- **Structure**: `validate()` after every operation; random sequences of creations, reparenting
  and destructions checked against a simple reference model of parents and children.
- **Handles**: a handle is invalid after its node is flushed, even when the slot is reused, and
  valid until then.
- **Callbacks**: a test component records every call in a shared log; tests compare the log with
  the expected sequence (order of `onAttach`, `onEnable`, `update`, `onDisable`, `onDestroy`).
- **Transforms**: world matrices compared with the explicit product of local matrices along the
  chain, on random hierarchies, after random changes; the chain stops at a node without
  `Transform`; `keepWorldTransform` keeps the world position.
- **Dirty flags**: after a change, only the affected transforms appear in `changedTransforms()`.

## Alternatives considered

- **A full ECS** (entities as ids, components in arrays, systems) — the best for the cache, but a
  large design before anything appears on screen, and hierarchies are awkward in it. The hybrid of
  section 10 keeps the door open: fast systems already work on their own data.
- **A mandatory `Transform` on every node (Unity)** — wrong for UI and for nodes without position;
  UI would need a `RectTransform` deriving from a 3D transform it does not use.
- **Node types by inheritance (Godot's `Node3D`, `Control`)** — one kind of position per class,
  but behaviour by inheritance again: a node cannot be both a light and a sound source.
- **OGRE's `SceneNode` with attached `MovableObject`s** — a transform tree only, with no place for
  gameplay behaviour.
- **Raw pointers between nodes** — fast, but nothing detects a pointer to a destroyed node.
  Handles with generations do, for 8 bytes.
- **`std::shared_ptr` / `std::weak_ptr`** — detects destruction too, but every access locks a
  reference count, and ownership becomes shared, which a scene does not want.
- **Nodes stored by value in a contiguous vector** — better for the cache, but every `Node&`
  would be invalidated by the next `createNode`.
- **Immediate destruction** — breaks any loop over the scene that destroys something, which is
  exactly what gameplay code does.
- **Eager world transforms** (recomputed on every change) — moving a parent then its child would
  recompute the subtree twice; lazy dirty flags do it once, when needed.
- **A type id per component class instead of `dynamic_cast`** — faster, but loses "get a
  `Collider` and find a `SphereCollider`". Can be added later behind the same API.

## Consequences

- Gameplay code reads like Unity's: `node.addComponent<Health>()`,
  `node.getComponent<Transform>()->setPosition(...)`.
- Nodes without position (managers, folders, UI) cost no transform.
- A handle kept across frames is checked before use; a `Node&` is only valid until the node is
  flushed. Mixing the two up is the main source of bugs to expect.
- Destroyed nodes and removed components live until the end of the frame: code must check
  `isPendingDestroy()` when that matters.
- Components are individual heap allocations, reached through virtual calls: fine for hundreds of
  gameplay objects, not for the hot paths, which go through systems (section 10).
- Sheared world transforms (non-uniform scale under rotation) cannot be decomposed exactly.
- To decide later, in other ADRs: the main loop (fixed time step accumulator), `lateUpdate` if
  cameras need it, UI layout, the renderer's components, serialisation of a scene,
  prefabs, and whether update order needs priorities.
