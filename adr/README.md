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
| [0005](0005-namespace-and-file-naming.md) | Namespace and file naming convention | Accepted (file locations superseded by 0014) |
| [0006](0006-generated-documentation.md) | Generated documentation with Doxygen and clang-uml | Proposed |
| [0007](0007-math-conventions.md) | Math conventions | Accepted (section 8 superseded by 0009, depth range of section 5 by 0019) |
| [0008](0008-matrix-and-quaternion-types.md) | Matrix and quaternion types | Accepted (projection depths superseded by 0019) |
| [0009](0009-ogre-style-vector-types.md) | OGRE-style vector types | Accepted |
| [0010](0010-geometric-primitives.md) | Geometric primitives | Accepted (frustum near plane superseded by 0019) |
| [0011](0011-dynamic-bvh.md) | Dynamic bounding volume hierarchy | Accepted |
| [0012](0012-scene-graph.md) | Scene graph: a tree of nodes with components | Accepted |
| [0013](0013-platform-and-main-loop.md) | Platform layer, window, input and main loop | Accepted (section 1 superseded by 0014) |
| [0014](0014-engine-modules.md) | Split the engine into modules | Accepted (section 5 partly superseded by 0029) |
| [0015](0015-doxygen-comment-style.md) | Comment the public API in Doxygen style | Accepted |
| [0016](0016-render-hardware-interface.md) | An explicit Render Hardware Interface, D3D12 first | Accepted (section 6 partly superseded by 0027) |
| [0017](0017-shaders.md) | HLSL shaders, compiled with DXC at build time | Accepted (sections 4 to 6 partly superseded by 0018, section 2 by 0027) |
| [0018](0018-resource-binding.md) | Resource binding: fixed slots, linear constant allocator, reflected root signatures | Accepted (sections 3 and 4 partly superseded by 0020, sections 2 and 4 by 0021, section 4 by 0022) |
| [0019](0019-depth-and-indexed-geometry.md) | 3D geometry: index buffers, depth buffer with reversed-Z, back-face culling | Accepted (upload heap of section 1 superseded by 0020) |
| [0020](0020-textures.md) | Textures: copies to video memory, separate samplers, linear colours, images and mipmaps | Accepted (section 5 extended by 0021, sections 2 and 9 by 0026) |
| [0021](0021-renderer-and-lighting.md) | A Renderer module: scene components, surface shaders, physically based lighting | Accepted (sections 6 and 9 partly superseded by 0022, sections 2, 5 and 6 by 0026, section 2 by 0029) |
| [0022](0022-compute.md) | Compute shaders, storage resources, indirect draws, a compute queue and automatic exposure | Accepted (sections 5 and 7 partly superseded by 0027) |
| [0023](0023-temporal-anti-aliasing.md) | Temporal anti-aliasing and upscaling, with a depth and motion pass | Accepted |
| [0024](0024-virtual-shadow-maps.md) | Virtual shadow maps, drawn by the GPU | Accepted (sections 2 and 4 partly superseded by 0026) |
| [0025](0025-sky-and-reflections.md) | A computed sky, reflected by the objects, and screen reflections | Accepted |
| [0026](0026-models-and-motifs.md) | 3D models: converted at build time into motifs, owned by an asset manager | Accepted (sections 2 and 8 partly superseded by 0029) |
| [0027](0027-neutral-rhi-and-vulkan.md) | A neutral RHI, then a Vulkan backend | Accepted |
| [0028](0028-packages-and-releases.md) | Package the sandbox and publish releases from tags | Accepted |
| [0029](0029-editor.md) | An editor: described components, scene files, our own interface, the game in a DLL | Accepted |
