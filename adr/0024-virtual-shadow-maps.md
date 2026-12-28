# ADR-0024 — Virtual shadow maps, drawn by the GPU

- **Date:** 2026-12-25
- **Status:** Accepted (size of the blocks, section 2, and indirect draws, section 4, superseded in part by
  [ADR-0026](0026-models-and-motifs.md))

## Context

Lights go through objects: a sphere leaves no shadow on the floor, and seems to float above it. [ADR-0022](0022-compute.md)
brought compute shaders and indirect draws, and [ADR-0023](0023-temporal-anti-aliasing.md) a depth drawn before the colours
and an average over several frames. Both were made for the shadows, among others.

A **shadow map** is the depth of the scene seen from a light. A point is in the shadow if something is closer to the light
than it is. The difficulty is its size: one image for the whole scene is either too coarse close to the camera, or too
large. **Virtual** shadow maps are very large images of which only the pages that the camera needs exist.

| Notion | What it is |
|---|---|
| **Virtual map** | the shadow map of a light, as large as needed, which mostly does not exist in memory |
| **Page** | a square of 128 x 128 texels of a virtual map |
| **Pool** | the video memory the pages share: one large depth image |
| **Page table** | for each virtual page, where it is in the pool, if it is there |
| **Clipmap** | maps of the same size around the camera, each one covering twice the width of the one before |
| **Penumbra** | the soft edge of a shadow, where only a part of the light is hidden |

How the reference engines do it:

| Subject | Unreal 5 | Unity (HDRP) |
|---|---|---|
| Method | virtual shadow maps, pages of 128 x 128 | cascades for the sun, an atlas for the others |
| Objects of a page | chosen by the GPU, drawn by Nanite | chosen by the CPU |
| From one frame to the next | pages are kept where nothing moves | by hand, light by light |
| Soft edges | the size of the light (Source Radius, Source Angle) | the same, with the PCSS filter |

What was chosen before this ADR: virtual maps for the three types of lights; the GPU chooses the objects of each page;
shadows on by default; softer edges with distance; less precision rather than missing shadows when room runs out; one
shared buffer for the geometry; pages kept from one frame to the next, as the last step.

## Decision

### 1. Settings

| Setting | Default | Role |
|---|---|---|
| `Light::setCastsShadows(bool)` | on | the light goes through nothing |
| `Light::setSourceRadius(metres)` | 0.03 | the size of a point light or of a spot: a bulb |
| `Light::setSourceAngle(radians)` | 0.53 degree | the width of a directional light in the sky: the sun |
| `MeshRenderer::setCastsShadows(bool)` | on | off for the glass of a bulb, whose light is inside |
| `Renderer::setShadowSettings(ShadowSettings)` | | the next three |
| `ShadowSettings::poolSize` | 8192 | the side of the pool, in texels: a power of 2, from 1024 |
| `ShadowSettings::distance` | 500 m | from the camera, how far directional lights have shadows |
| `ShadowSettings::samples` | 16 | how many texels a soft edge reads, for each pixel and light |

- A size of 0 gives hard edges.
- 8192 x 8192 texels of 4 bytes are **256 MB**, for 4096 pages. 4096 is 64 MB and 1024 pages. If the pool cannot be created,
  half its side is tried, with a warning, and so on down to 1024.
- Without any light that casts shadows, the pool does not exist.

### 2. One buffer for the geometry

The GPU cannot change the vertex buffer between two draws. All meshes therefore live in the same one:

- `Renderer::createMesh` keeps its contract. It copies the mesh into a **block**: a vertex buffer of 524 288 vertices (16 MB)
  and an index buffer of 2 097 152 indices (8 MB). `Mesh` says where it starts in them.
- When no block has room, another one is created, and a larger mesh gets a block of its own. Nothing is ever moved. The
  shadows take one indirect draw per block: one for most games.
- The place of a destroyed mesh is used again once no frame in flight reads it.
- The camera draws from the same buffers, with `firstIndex` and `baseVertex`. **The CPU still chooses what it sees**, with
  the BVH: the materials and the lights of an object stay chosen as today.

### 3. The virtual maps

| Light | Maps | Size of each one |
|---|---|---|
| Directional | a clipmap of 8 levels or more, up to `distance`; the first one covers 8 m, with texels of 1 mm | 64 x 64 pages, 8192 texels |
| Spot | 1, over its cone | 32 x 32 pages, 4096 texels, and 5 coarser levels |
| Point | 6, the faces of a cube | the same |

- The levels of a clipmap move with the camera **by whole pages**: the edges of shadows do not crawl.
- The depth of a clipmap covers every object of the scene along the light, not only what the camera sees: a tower behind the
  camera casts its shadow in front of it. Depths are reversed, as everywhere ([ADR-0019](0019-depth-and-indexed-geometry.md)).
- Up to 512 maps of points and spots per frame, or about 85 point lights in view. Beyond that, the weakest lights lose their
  shadows, with a warning in the log. It is the only case where a shadow is missing.

### 4. The frame

Between the depth of the scene and its colours:

| | Pass | |
|---|---|---|
| 1 | **ask** | for each pixel, the pages it needs: the level whose texels have its size, for each light that reaches it |
| 2 | **give** | a place in the pool to each page asked for |
| 3 | **choose** | for each object and each map, the pages asked for that its box touches |
| 4 | **draw** | the objects into the pages, with one indirect draw per block. From step 8, only into those that changed (section 7) |
| 5 | colours | every surface reads the page table, then the pool |

- **Ask**: a compute shader works on 8 x 8 pixels at a time, and first keeps the lights that can reach them. The coarsest
  level of each map is always asked for: a page that is missing falls back on it. That of a clipmap has 4096 pages, as many
  as the pool: each pixel only asks for the one it is in.
- **Choose**: for each pair of an object and a map, one draw, with one instance per page that both the box and the sphere
  around the object touch. An instance holds the matrix from the object to the page: the vertex shader has nothing else to
  read. `SV_ClipDistance` cuts what leaves the page.
- **Clear**: only the pages to draw are cleared, by two triangles each. On the development machine, clearing a whole pool of
  8192 took over 2 ms.
- **Draw**: only the depth is written, without a pixel shader, and both sides of the triangles: a floor hides the light from
  below as well.
- The CPU never waits for the GPU, and nothing is one frame late: a page that appears is drawn in the same frame.
- These lists have a fixed size, of 262 144 instances. If a frame needs more, the rest is not drawn, and an error is
  logged a few frames later, once the CPU has read the count.

### 5. When room runs out

The pages asked for are counted, then counted again with every map one level coarser, up to 4 levels. **The first count that
fits is used, in the same frame**, by all the lights. If even the last one does not fit, the pages that are left out read the
coarsest level, which gets its place first. `RenderStats` tells how many pages were used and how much coarser they are, a
few frames later.

- The pixels only ask once: a page covers 2 x 2 pages of the level before, so the pages of each precision are found from
  those of the finest one, in a pass between **keep** and **forget** (section 7).
- The surfaces read the precision of the frame at `t11`, and start from the level it gives.
- If the pool is full of pages in use, those of the coarsest levels take the place of finer ones. A shadow is only missing if
  the coarsest pages alone do not fit: more than 64 of them with a pool of 1024, 4096 with the default one.

### 6. Reading a shadow

1. **Offset**: the point is moved along its normal by about a texel, more at a grazing angle. Without it, a lit surface
   shadows itself in stripes; too much of it would detach shadows from their objects.
2. **Search**: the point and 8 samples around it find the average distance of what hides the light. They cover the
   widest penumbra there can be: for the sun, that of an object 100 metres away; for a lamp, that of an object at a quarter of
   the way from the light.
3. **Width**: the penumbra is the size of the light, times the distance from the hidden point to what hides it, divided by
   the distance from there to the light. A shadow is sharp where an object touches the floor, and soft far from it.
4. **Filter**: `samples` texels over this width, on a disc turned differently for each pixel and each frame.

- The grain that is left disappears in the temporal anti-aliasing. With `AntiAliasing::None`, the disc no longer changes from
  frame to frame: the image is stable, with some grain.
- The samples follow the plane of the surface, and each one finds its own face around a point light: no stripes, and no
  seam between the faces.
- A filter covers 32 texels around the point at most. A wider penumbra reads a coarser level, whose texels are larger, as
  the search does. The **ask** pass takes the pages of both levels, and those a random sample of their discs would touch:
  the neighbours are there.
- The shadow only multiplies the light of its own `Light`. The ambient light has none.
- The shadows of the directional lights fade over the last tenth of `distance`: no line on the ground where they stop.

### 7. Pages kept from one frame to the next

- A page stays as long as nothing changes in it. It is drawn again if an object that moved, appeared or disappeared touches it,
  with its old or its new box.
- A light that moves loses all its pages. A clipmap that follows the camera only draws the pages that come in.
- When the pool is full, the pages unused for the longest time are taken first.
- `ShadowSettings::cache`, on by default, turns it off, to look for an error. The image must be the same with and without; a
  soft edge can only be more precise with it, when it reads a kept page that no pixel asks for.

Between **ask** and **give**, on the GPU:

| Pass | |
|---|---|
| **keep** | each page takes back its place from the page table of the previous frame |
| **coarsen** | the pages needed for each precision are found and counted (section 5) |
| **forget** | the pages that a change touches are marked, to be drawn again |
| **claim** | each page tells its place that it has it; one to draw again, but not asked for, loses it |
| **sort** | the free places, then the oldest ones, by age: 64 ages, counted then put in order |

- There are two page tables, used in turn. The CPU says where each map was in the previous one: a clipmap for the same light
  is the same map moved by whole pages, and a map of a spot or of a point is the same if its matrix is, to the last bit.
  Nothing has to stay at a fixed place in the table when a light comes or goes.
- The CPU compares the matrix and the mesh of each object with those of the previous frame, without any tolerance: an object
  that moves slowly would leave its shadow behind. So an object at rest must give exactly the same matrix in each frame,
  even when it is interpolated.
- The depth of a clipmap covers the whole scene: it is rounded to an eighth of a power of 2, or an object that moves at the
  edge of the scene would lose every page.
- Each table ends with the number of the frame that filled it. If the commands of a frame were never run, nothing is kept.
  Nothing is kept either once the CPU learns that some objects were not drawn (section 4).

### 8. What the RHI needs

| Addition | D3D12 | Vulkan | OpenGL |
|---|---|---|---|
| `Device::writeBuffer(buffer, offset, data, size)`: a part of a vertex or index buffer that no frame reads | copy | `vkCmdCopyBuffer` | `glNamedBufferSubData` |
| `Device::currentFrame()` and `completedFrame()`: when a freed place can be used again | fence | timeline semaphore | `glFenceSync` |
| `DepthCompare::Always`: clears some pages of the pool, by drawing over them (section 7) | `ALWAYS` | `VK_COMPARE_OP_ALWAYS` | `GL_ALWAYS` |

`SV_ClipDistance` needs nothing in D3D12, the `shaderClipDistance` feature in Vulkan, and `glEnable` in OpenGL: every desktop
GPU has it. The engine keeps `t8` to `t11` for the pool, the page table, the maps and the choice of precision
([ADR-0021](0021-renderer-and-lighting.md), section 5).

### 9. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0021**: a mesh no longer has its own vertex and index buffers.
- **ADR-0022, section 10**: the GPU chooses the objects of the shadows, not yet those of the camera.

### 10. Out of scope

- The choice of the objects of the camera by the GPU, and hiding what is behind something else.
- Coarser versions of distant meshes: a dense mesh over many pages is drawn in full for each one.
- Holes given by a texture, such as leaves, and coloured shadows, such as stained glass.
- Reflections of lights with their true size; ambient occlusion.

### 11. Order of implementation

1. **Shared geometry**: blocks, free places, `writeBuffer`. Tests: the same images as before; a destroyed mesh whose place is
   used again; a mesh larger than a block.
2. **Pages**: maps, **ask**, **give**, for the sun. Tests: pages asked for by known pixels, read back; a map that follows the
   camera by whole pages.
3. **Choose and draw**. Tests: the depth of a known object in its page; an object over several pages; an object that casts none.
4. **Shadows of the sun**, with hard edges: the first visible ones. Tests: a cube over a floor, compared with the exact
   shadow; no stripes on lit surfaces, at many angles; no gap at the foot of an object.
5. **Spots and points**. Tests: the same, and no seam between the faces of a cube.
6. **Soft edges**. Tests: the width of a penumbra, compared with the exact one, for several distances.
7. **When room runs out**: coarser pages, settings, `RenderStats`. Tests: a small pool, in which no shadow is missing.
8. **Pages kept**. Tests: the same image with and without; nothing drawn in a still scene; only what is needed when an object
   moves.
9. **Sandbox**: shadows for its three lights, a key to turn them off, and the time of a frame measured on the development
   machine, still and moving, with pools of 4096 and 8192.

Tests use a pool of 1024: the CI draws on the CPU.

## Alternatives considered

- **Cascades and an atlas**, as in Unity. Simpler and lighter for small GPUs, but the size of each map has to be tuned scene by
  scene, and precision jumps between cascades. Not chosen.
- **Pages chosen from the previous frame, read by the CPU.** No indirect draw, but shadows two or three frames late when the
  camera turns. Not chosen.
- **The camera drawn by the GPU as well**, as in Unreal. One path for everything, but the GPU would also have to choose the
  materials and the lights of each object: several steps before the first shadow. Later, with the same tools.
- **One vertex buffer per mesh.** Nothing to change, but one indirect draw per mesh. Not chosen.
- **A pool of 64 MB by default.** Enough for a window of 1920 x 1080 with a few lights, and lighter for the development
  machine. 256 MB keeps shadows sharp with many lights; a game can lower it.
- **A softness from 0 to 1 for each light.** Easier to explain, but unrelated to lux and lumens, and to be tuned by eye.
  Not chosen.

## Consequences

- Objects touch the floor, and lights stop at walls, with nothing to set up.
- Shadows cost the most when much moves, or when the camera moves fast. A still scene costs little, after step 8.
- Measured in the sandbox, on the development machine (Intel Iris Xe), at 1280 x 720, with a sun, a bulb and a torch and soft
  edges. The two lamps always move, and their pages with them. These are times of the GPU, to compare with each other: the
  machine varies by 1 or 2 ms, and is much slower on battery.

  | | Time of a frame |
  |---|---|
  | Without shadows | 4.3 ms |
  | Nothing moves | 14 to 15 ms |
  | The lamps move | 20 ms |
  | The same, with spheres of 1024 triangles instead of 4096 | 16 to 17 ms |

  A pool of 4096 or of 8192 gives the same times. Dense meshes cost the most: they are drawn in full in each page. The
  sandbox now has the lighter spheres.
- 256 MB of video memory by default, taken from the main memory on an integrated GPU.
- Most of the work is done where a debugger does not reach: the tests read the page table and the pool back.
- A bulb with its light inside needs `setCastsShadows(false)` on its glass.
- The same tools will serve the camera, when a scene has thousands of objects.
