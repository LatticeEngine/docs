# ADR-0026 — 3D models: converted at build time into motifs, owned by an asset manager

- **Date:** 2026-12-28
- **Status:** Accepted (the manager, section 8, and the name of the files, now `.lmotif`, superseded in part by [ADR-0029](0029-editor.md))

## Context

The `Renderer` lights, shadows and reflects, but only cubes, spheres and planes made by the code. Models made in Blender or
downloaded come as **glTF**, **OBJ** or **FBX** files, and they need more than triangles: several objects placed relative to
each other, a material for each part, and four or five images per material.

[ADR-0020](0020-textures.md) left out the asset system and compressed textures. [ADR-0021](0021-renderer-and-lighting.md) left
out models, and the tangents that come with them. [ADR-0024](0024-virtual-shadow-maps.md) left out holes given by a texture.

| Notion | What it is |
|---|---|
| **Import** | the conversion of a file made by an artist into one made for the engine, once |
| **Prefab** | a tree of objects kept as a model, and copied into the scene as many times as wanted |
| **Tangent** | the direction of the right of the image on the surface, at a vertex: what a normal map leans along |
| **Block compression** (BC) | 4 x 4 pixels in a fixed number of bytes, which the GPU reads without unpacking the image |
| **Masked** | a material with holes given by the alpha of an image: leaves, a fence |

How the reference engines do it:

| Subject | Unreal | Unity |
|---|---|---|
| When | imported in the editor, then cooked; the game only reads the result | same, in the `Library` folder |
| Readers | the FBX SDK of Autodesk, its own for glTF | the FBX SDK of Autodesk; a package for glTF |
| Several objects in a file | static meshes, or a whole scene as actors | a prefab with one GameObject per object |
| Textures | compressed to BC at import | same |
| Lifetime | one copy of each asset, freed by the garbage collector | one copy, freed by `UnloadUnusedAssets` |
| Holes, both sides | Blend Mode `Masked`, `Two Sided` | `Alpha Clipping`, `Render Face` |

What was chosen before this ADR: conversion at build time, ufbx and cgltf as readers, a model kept as a tree like a prefab,
materials and BC textures in this first version, an asset manager, masked and two-sided materials. Animations get their own ADR.

## Decision

### 1. A `Motif`, repeated in the scene

In crystallography, a crystal is a lattice and a **motif** repeated at each of its points. A `Motif` is what Unity calls a
prefab: a tree of nodes with their names, transforms, meshes and materials.

```cpp
asset::MotifRef car = assets().loadMotif("Car.motif");
if (car == nullptr)
    return;     // the reason is in the log

scene::Node& first = car->instantiate(scene());
scene::Node& second = car->instantiate(scene(), parkingLot);
second.findChild("WheelFrontLeft")->transform()->setRotation(turned);
```

- `instantiate` creates one node named after the motif, then the whole tree below it, and returns that first node. The scene owns
  these nodes like any others: they can be moved, renamed or destroyed one by one.
- **An instance is a copy**: changing one changes neither the motif nor the other instances. Meshes, textures and materials are
  shared, so a hundred cars cost a hundred trees and one set of images. A material changed through its handle changes for all.
- A mesh with several materials gives **one `MeshRenderer` per material** on the same node, which the `Renderer` already accepts.
- It is a method of `Motif` and not of `Scene`: the `Scene` module knows nothing of meshes, and stays so.

### 2. Conversion at build time

```cmake
lattice_add_motifs(lattice_app
    FILES Assets/Car.glb Assets/Tree.fbx
)
lattice_add_motifs(lattice_app
    FILES Assets/Statue.obj
    SCALE 0.01          # this file is in centimetres
    FLIP_GREEN          # its normal maps were made for DirectX
)
```

`lattice_asset_tool`, a new program beside `lattice_shader_tool`, turns each file into `assets/<Name>.motif` next to the
executable. The options apply to all the files of the call.

- **One source file gives one `.motif`**, with its images inside: CMake must know the outputs before it reads the model.
- The tool also writes the list of the files it read (`.bin`, `.mtl`, images): changing one of them converts the model again.
- Two files with the same name in one program are an error.
- **What stops the build**: a damaged file, a missing image or `.mtl`, a glTF extension the file declares as required and the tool does
  not know. The message names the file and the object.
- **What gives a warning**: anything ignored (section 9).

### 3. Reading the three formats

| Library | Reads | Version | Licence |
|---|---|---|---|
| [ufbx](https://github.com/ufbx/ufbx) | FBX, OBJ | 0.25.0 | MIT or public domain |
| [cgltf](https://github.com/jkuhlmann/cgltf) | glTF, GLB | 1.15 | MIT |
| [MikkTSpace](https://github.com/mmikk/MikkTSpace) | computes tangents | `3e895b49` | zlib |
| [bc7enc_rdo](https://github.com/richgel999/bc7enc_rdo) | compresses to BC5 and BC7 | `b9438627` | MIT or public domain |

They are copied to `third_party/` as stb_image is. **Only the tool links them**: a game ships none of it. From bc7enc_rdo, only
`bc7enc` and `rgbcx` are taken; the rest of that repository has other licences.

Each reader fills the same structure in memory. Everything after it is written once, whatever the format.

| | glTF | FBX | OBJ |
|---|---|---|---|
| Unit | metre | in the file, converted | unknown: `SCALE`, 1 by default |
| Axes | right-handed, y up | in the file, converted | taken as right-handed, y up |
| Origin of the image | top left | bottom left, turned over | bottom left, turned over |
| Materials | metal and roughness | converted if they are older | converted from the `.mtl` |

The engine is left-handed ([ADR-0007](0007-math-conventions.md)), so everything is **mirrored along x**: positions, normals,
tangents, rotations, and the order of the vertices of each triangle. The sign of the tangent (section 4) changes too.

- The axes of an FBX file are converted in the vertices and in every transform, not by turning its first node: the same model gives
  the same nodes whatever its axes.
- Older materials have a shininess instead of a roughness: `roughness = sqrt(2 / (shininess + 2))`, and no metal. Blender writes both
  in these older values, in a way of its own that ufbx reads back; the newer `Pr` and `Pm` lines of a `.mtl` are used if they are there.
- In an FBX file an image replaces the value of the same name, as Unity does; in a `.mtl` it is multiplied by it.
- Roughness, metal and holes are in separate images there: the tool packs them. An image of holes makes the material masked, and
  two-sided since neither format says it. Without such an image, a transparent material is solid, with a warning.
- Programs write a normal map where a `.mtl` expects heights: an image in greys is heights, ignored with a warning.
- **An image is looked for** where the file says, relative to the model, then beside the model. A path of the artist's computer is
  never followed: the build would work on that computer only.
- Hidden objects of an FBX file, and its levels of detail below the first, are left out with a warning.
- A transform that a position, a rotation and a scale cannot hold (a skew) is applied to the vertices of a copy of the mesh.
- Identical vertices are merged. Triangles without area are removed.

### 4. Tangents in the vertices

`Vertex` gets `math::Vec4 tangent`: the direction of the right of the image, and in `w` the side of the third direction, 1 or -1.
It goes from 32 to **48 bytes**, and the blocks of ADR-0024 keep the same number of vertices: 24 MB instead of 16.

- The tool keeps the tangents of a glTF file, and computes the others with **MikkTSpace**, which Blender, Unreal and Unity use:
  a normal map is only right with the tangents it was made with.
- A mesh without normals gets flat ones, one per triangle. An FBX or OBJ file can say which edges are smooth (the `s` lines of an
  OBJ): their normals are averaged.
- **A null tangent is allowed**: `normalFromMap` then finds the direction from the neighbouring pixels, as today. Meshes made by the
  code keep working, and the shapes of `Shapes.h` get real tangents.

### 5. Compressed textures

| Content | Format | Bytes per pixel | Instead of |
|---|---|---|---|
| Base colour with alpha, emissive colour | `BC7UnormSrgb` | 1 | 4 |
| Occlusion, roughness, metal | `BC7Unorm` | 1 | 4 |
| Normals | `BC5Unorm`: two channels, the third is computed by the shader | 1 | 4 |

- **In the RHI**, these three formats are accepted by `Sampled` textures only. `Format.h` gets `blockSize(format)`, and
  `bytesPerPixel` gives 0 for them. The `rowPitch` of a `TextureLevel` is the size of a **row of blocks**.
- The size of level 0 must be a multiple of 4, which D3D12 asks for. The tool resizes an image that is not, with a warning.
- **The tool computes the mipmaps before compressing**, with `image::generateMips`. Normals are made of length 1 again at each
  level. For a masked material, the alpha of each level is adjusted so that the same part of the image stays visible: without it,
  trees lose their leaves in the distance.
- Occlusion, roughness and metal go into **one image**: red, green and blue. This is the layout of glTF, and what Unreal projects do.
- `loadImage` and `lattice_add_assets` do not change: a PNG can still be loaded without a model.

### 6. The `Standard` surface reads what models have

| Slot | Texture | Default |
|---|---|---|
| `t0` | `baseColorMap`, alpha included | white |
| `t1` | `normalMap` | none: the normal of the mesh |
| `t2` | `ormMap`: occlusion, roughness, metal | white |
| `t3` | `emissiveMap` | white |

- Each is multiplied by the value of the same name, so existing materials look the same.
- `normalFromMap` no longer reads the blue channel: it computes it from the two others. A white pixel still means no normal map.
- Emissive colours are in cd/m2, as in glTF. Many files leave 1 there, which cannot be seen in daylight.

### 7. Masked and two-sided materials

`MaterialDesc` gets two settings, fixed at the creation of the material because they choose its pipelines:

| Setting | Default | Role |
|---|---|---|
| `masked` | false | pixels whose alpha is below `Material::setAlphaCutoff`, 0.5 by default, are not drawn |
| `twoSided` | false | triangles are drawn from both sides; the normal is turned towards the camera |

- `Surface` gets **`alpha`**, 1 by default. Any surface can be masked, not only `Standard`.
- **`lattice_add_surfaces` compiles two more pixel shaders per surface**: `<Name>.surface.mask.ps` for the depth and motion pass,
  `<Name>.surface.shadow.ps` for the shadow maps, which only know `uv`. They call `surface()` and drop the pixel if its alpha is
  too low. The compiler removes the rest.
- What only the alpha of a surface reads exists for its masked materials alone.
- **Depth and motion pass**: masked objects use the first one; the others keep the current one. The colour pass only keeps pixels of
  the same depth, so it has nothing to test.
- **Shadows**: masked objects are drawn after the others, with one indirect call per block **and per masked material**, since a
  call can only have one set of textures. In a shadow map, only `uv` is known: `worldPosition` and `normal` are 0. A mask that
  depends on them would give a wrong shadow. A change of a masked material draws the shadows of its objects again.
- Shadow maps already draw both sides of every triangle.
- **Mirrored objects** (a negative scale) are now drawn right: the `Renderer` swaps the hidden side. Models use it often, for a left
  wheel made from the right one.

### 8. The `Asset` module and its manager

`src/Runtime/Asset`, namespace `lattice::asset`, depends on `Renderer`, `Scene` and `Image`. `Application` owns an `AssetManager`,
given by `assets()`.

| | |
|---|---|
| `MotifRef` | a `std::shared_ptr<const Motif>`: as long as one exists, the motif stays |
| `AssetManager::loadMotif(path)` | the motif, from `assets/` next to the executable; null if it fails, with the reason in the log |
| `Motif` | its nodes, meshes and materials, and `instantiate` |

- **The same path gives the same motif.** The manager keeps a reference too, and destroys the motif when that one is the last.
- **Instances keep it alive**: each node with a mesh gets a small component, `MotifInstance`, that holds a `MotifRef`. When the last
  node and the last `MotifRef` are gone, the meshes, materials and textures are destroyed, at the end of the frame. A motif
  destroyed and loaded again in the same frame is therefore not read twice.
- **The same image in two motifs is one texture**: the tool writes a hash of its contents in the file, and the manager shares on it.
- Loading runs on the calling thread and blocks it, but nothing is decoded: the file is read, then given to the GPU.

A `.motif` is written field by field, little-endian, like a `.shader` file: magic `LTMO`, a version, then the nodes (parents
before children), the meshes, the materials and the textures. Another version is refused, with a message that says to build again.
`Asset` holds `encodeMotifFile` and `decodeMotifFile`: the tool and the engine share them, and they are tested without a GPU.

### 9. Out of scope

Ignored with a warning by the tool:

- **Animations, skeletons and morph targets**: the next ADR on models. The model is shown in its rest pose.
- Transparent materials: drawn as masked, with the default cutoff.
- Lights and cameras of the file; a second set of `uv`; colours in the vertices; moved or scaled textures.
- Compressed geometry (Draco, meshopt): if the file requires it, the build stops.

Not made here:

- Loading on another thread, streaming, reloading a file changed while the game runs.
- Motifs written by hand or from the scene, motifs inside motifs, and instances that follow a change of their motif. They belong
  with an editor and a scene file.
- Coarser versions of distant meshes, one package for all the assets of a game.
- Smaller formats such as BC1 (half the size of BC7), and HDR images (BC6H).

### 10. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0020, sections 2 and 9**: sampled textures accept three compressed formats.
- **ADR-0021, sections 2, 5 and 6**: the vertex holds a tangent, `Surface` has an alpha, materials can be masked and two-sided, and
  `Standard` reads four textures.
- **ADR-0024, sections 2 and 4**: blocks hold 24 MB of vertices, and masked objects have their own indirect calls.

### 11. Order of implementation

Each step can be seen or tested alone, and the first model appears at step 5.

1. **Compressed formats** in the RHI. Tests: a block written by hand gives the right pixels; `rowPitch`; a size that is not a multiple
   of 4 refused; the debug layer has nothing to say.
2. **Tangents**: `Vertex`, the shapes, `normalFromMap`. Tests: a bump leans the right way on each face of a cube, mirrored `uv`, the
   same image as before without a tangent.
3. **The `.motif` file**: `encodeMotifFile`, `decodeMotifFile`. Tests: round trip, a file cut at every byte, a wrong version, a parent
   after its child, an index out of range.
4. **`lattice_asset_tool` with glTF**, geometry and nodes, and `lattice_add_motifs`. Tests: small models written by hand; a triangle
   faces the right way and is not mirrored; the build stops where it must.
5. **`Asset`**: `Motif`, `AssetManager`, `instantiate`. Tests: the same path gives the same motif; destroying the last node frees the
   meshes; a wheel moved to another parent keeps its mesh. **A first model in the sandbox**, all grey.
6. **Materials and images**: BC compression in the tool, `ormMap`, `emissiveMap`. Tests: the error of the compression stays under a
   limit; the same image in two motifs is one texture; average alpha of the mipmaps.
7. **Two-sided materials and mirrored objects**. Tests: a plane seen from below; a mirrored cube shows its outside.
8. **Masked materials**, on screen then in the shadows. Tests: a hole shows what is behind, has no motion, and lets the light through.
9. **OBJ and FBX**. Tests: the same cube in the three formats gives the same `.motif`, whatever its unit and axes.
10. **The sandbox**: one model of each format, one of them masked, and the time to load each of them. Models with a licence that
    allows it, kept beside them.

## Alternatives considered

- **Reading the source files when the game starts.** No tool and no new format, but slow, with every reader shipped in the game, and
  BC7 takes too long to compress there.
- **Assimp.** One library for these formats and dozens of others, but large, slow to build, and it hides what each format means.
- **The FBX SDK of Autodesk.** The reference, but closed, heavy, and its licence does not let us put it in the repository.
- **Our own OBJ reader.** Short and good to film, but ufbx reads OBJ already.
- **Textures in files of their own.** An image shared by two models would be on the disk once, but CMake does not know their names
  before reading the models. The hash avoids the copy in video memory, which matters more.
- **One mesh merged from the whole file.** Fewer draws, but a wheel could not turn.
- **`Prefab` or `Blueprint` as a name.** Known by all, but a blueprint of Unreal also holds code, and the name of the engine gives a
  better one.
- **Our own reference counter** instead of `std::shared_ptr`. It could count without atomic operations, but nothing shows it is needed.
- **`masked` as another surface.** No setting to add, but each surface would have to be written twice.
- **Tangents packed in 4 bytes.** 36 bytes per vertex instead of 48. To look at again when memory runs out: positions and normals
  would be packed with them.

## Consequences

- A model from Blender or from the web is one line of CMake and one line of C++.
- The first build of a large model is slow, because of BC7. The next ones do nothing if its files did not change.
- Images take four times less video memory, and nothing is decoded when the game starts.
- **Every vertex is half as large again**, even without a normal map.
- Every vertex shader that reads a `Vertex`, and every surface, is built again; there are twice as many pixel shaders for surfaces.
- Each masked material adds an indirect call to the shadows: a forest should share a few of them.
- Four libraries more to follow by hand, but none of them in the game.
- `Asset` will hold the next types: sounds, fonts, scenes.
