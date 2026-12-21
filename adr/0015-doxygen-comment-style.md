# ADR-0015 — Comment the public API in Doxygen style

- **Date:** 2026-12-18
- **Status:** Accepted

## Context

[ADR-0006](0006-generated-documentation.md) set up Doxygen (the `lattice_docs` target, published
on GitHub Pages) and left one point open: *"The code must be commented in Doxygen style for the API
docs to be useful (comment style to be settled in a future ADR)."* This is that ADR.

Today the 38 headers of the engine are commented, but with `//`, which Doxygen ignores: the
generated site lists signatures with no text. The comments themselves are good and already follow
habits worth keeping: one or two sentences above a declaration, a reference to the ADR that
decided it, sections inside a class (`// ---- Hierarchy ----`).

The configuration in `engine/CMakeLists.txt` also predates the modules
([ADR-0014](0014-engine-modules.md)): with no `STRIP_FROM_INC_PATH`, a page would show
`#include "Runtime/Platform/include/Platform/Input.h"` instead of `#include "Platform/Input.h"`;
it documents the sandbox; and `EXTRACT_PRIVATE` shows members the user of a class must not touch.

The engine is about to grow fast (the Win32 window, then the RHI): new files should be written in
the final style from the start.

## Decision

### 1. `///` for what Doxygen reads, `//` for the rest

- **Public headers** (`include/`): every comment that describes the API starts with **`///`**,
  on the lines just above the declaration.
- A field of a struct or an enum value may have its comment **after** it, with **`///<`**.
- **`//` stays** for what is not API: the inside of a function, the `.cpp` files, private
  members, `TODO`s. Doxygen does not show them, and it should not.
- Comments are written in **English**, as the rest of the code.

### 2. The first sentence is the summary

`JAVADOC_AUTOBRIEF` is on: the **first sentence** of a `///` block, up to the first period, is the
brief description shown in the lists; the rest is the detailed description. No `@brief` tag.

### 3. Tags: few, and only when they add something

| Tag | When |
|---|---|
| `@param name` | Only when the name and the type do not say it all (a unit, a range, a special value). |
| `@return` | Only when the summary does not already say it. |
| `@pre` | What a `LATTICE_ASSERT` checks: the caller's side of the contract. |
| `@note`, `@warning` | A trap worth seeing in the documentation (lifetime, threading, cost). |
| `@see` | Another class or function, or an ADR ("ADR-0012, section 7"). |
| `@name` + `@{` / `@}` | The sections of a class: they replace `// ---- Hierarchy ----`. |

Markdown is allowed inside the comments (`` `code` ``, lists, **bold**).

### 4. One file comment per header

Each public header starts, after `#pragma once`, with a short `/// @file` block saying what the
file holds and which ADR decided it. It is the entry of the file in the generated "Files" view,
which follows the modules' folders.

### 5. Example

Before:

```cpp
// A node of the scene graph (ADR-0012): a place in the hierarchy, a name, an active flag and
// its components.
class Node {
public:
	// ---- Hierarchy ----
	// nullptr for the root.
	[[nodiscard]] Node* parent() noexcept;
	// Appended at the end of newParent's children. Moving the root or creating a cycle is an assert.
	void setParent(Node& newParent, bool keepWorldTransform = true);
```

After:

```cpp
/// A node of the scene graph: a place in the hierarchy, a name, an active flag and its
/// components.
/// @see ADR-0012
class Node {
public:
	/// @name Hierarchy
	/// @{

	/// The parent node, or `nullptr` for the root.
	[[nodiscard]] Node* parent() noexcept;

	/// Moves this node under `newParent`, at the end of its children.
	/// @param keepWorldTransform `true`: the node stays where it is in the world and its local
	///        values are recomputed. `false`: its local values are kept and it moves with its
	///        new parent.
	/// @pre This node is not the root, and `newParent` is not one of its descendants.
	void setParent(Node& newParent, bool keepWorldTransform = true);

	/// @}
```

A struct:

```cpp
/// What a window is created with.
struct WindowDesc
{
	std::string title = "Lattice";   ///< UTF-8.
	std::uint32_t width = 1280;      ///< Client area, physical pixels.
	std::uint32_t height = 720;      ///< Client area, physical pixels.
	bool resizable = true;
	bool visible = true;             ///< `false`: hidden (the smoke tests).
};
```

### 6. The configuration

In `engine/CMakeLists.txt`, behind `LATTICE_BUILD_DOCUMENTATION`:

- **`STRIP_FROM_INC_PATH`**: the `include/` folder of every module, so that a page shows the
  include line the code really writes. **`STRIP_FROM_PATH`**: `src/Runtime/`, so that files are
  listed by module.
- **`EXCLUDE`**: `src/Sandbox/` (it is not API).
- **`JAVADOC_AUTOBRIEF = YES`** (section 2).
- **`EXTRACT_PRIVATE = NO`**, now.
- **`EXTRACT_ALL = YES`** while the headers are being converted (otherwise uncommented classes
  disappear from the site); **`NO`** once every header is converted, with
  **`WARN_IF_UNDOCUMENTED = YES`**: Doxygen then lists what is still missing a comment.
  Warnings are read, not fatal: a build must never fail because of a comment.

### 7. Converting the existing headers

- **New files** are written in this style from now on, starting with the Win32 window.
- **The 38 existing headers** are converted module by module (Core, Geometry, Scene, Platform),
  each module in one go, then the site is generated locally (`cmake --build build --target
  lattice_docs`) to check the result. Most of the work is turning `//` into `///`; the rest is
  `@pre` where there is an assert and `@name` for the sections.

## Alternatives considered

- **`/** ... */` blocks (Javadoc style)** — the most widespread style, but heavier for the one-line
  comments that make most of the engine, and the existing `//` comments would need more than one
  added character to convert.
- **`@brief` on every comment** — explicit, but noise on every declaration; the first sentence
  already is the summary.
- **`@param` and `@return` everywhere** — a classic rule, which produces "@param key The key."
  for most functions: comments that repeat the signature, and that nobody reads anymore.
- **One Doxygen group per module (`@defgroup Scene`, `@ingroup Scene` on every class)** — a page
  per module, but one more tag on every class to keep up to date by hand. The folders of the
  modules already give that view in "Files"; groups can come later if the site needs them.
- **Unreal's style** (`/** */` with Unreal-specific tags, documentation generated by their own
  tools) — Unreal's tags only make sense with their tools.
- **Keeping `//`** and documenting in the ADRs only — the ADRs explain why, not how to call a
  function; the API reference would stay empty.

## Consequences

- The site on GitHub Pages becomes a real reference: summaries in the lists, details, contracts
  (`@pre`), links between classes.
- Every new public declaration needs a `///` comment; once `EXTRACT_ALL` is off, Doxygen's
  warnings show what was forgotten.
- Converting the existing headers is one session of mostly mechanical work, module by module.
- [ADR-0006](0006-generated-documentation.md)'s open point on the comment style is settled. The RHI,
  announced as ADR-0014 in [ADR-0013](0013-platform-and-main-loop.md), becomes **ADR-0016**.

## Amendment — 2026-12-18: conversion done, rules learned on the way

The 38 headers are converted. `EXTRACT_ALL` is now `NO` with `WARN_IF_UNDOCUMENTED = YES`, and the
site generates with no warning. The conversion showed a few rules the sections above did not have:

- **A blank line after `/// @{`.** A `///` comment right after `@{` documents the *group*, not the
  declaration under it, which is then reported as undocumented.
- **`/// @overload`** for an overload that says nothing new: the `const` version of an accessor,
  `intersects(B, A)` calling `intersects(A, B)`. Doxygen links it to the documented one.
- **`@name` groups hold members, not classes.** At namespace level, a group of structs shows up
  empty (`Event.h`): there, sections stay plain `// ---- X ----` separators.
- **`@cond` / `@endcond`** around what must not appear: the `using math::Vec3;` that re-export the
  math names in `lattice::geometry` (documented once, in `lattice::math`), and the out-of-class
  definitions of template static members (`Mat<N, T>::IDENTITY`), which Doxygen does not link to
  their declaration.
- **`detail` namespaces are excluded** (`EXCLUDE_SYMBOLS`): they are implementation. Their comments
  stay `//`.
- **`BUILTIN_STL_SUPPORT = YES`**, so that the `std::formatter` specialisations are understood.
- **Enum values that only head a section** (`// Letters` in `Key`) stay `//`: in `///` they would
  document the next value.
- **Doxygen's warnings read `warning :`** (with a space) in the MSBuild log: search for
  `warning`, not `warning:`.
