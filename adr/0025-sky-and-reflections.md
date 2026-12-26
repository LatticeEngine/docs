# ADR-0025 — A computed sky, reflected by the objects

- **Date:** 2026-12-25
- **Status:** Accepted

## Context

Behind the objects there is one flat colour, and metals are almost black: a metal only shows what it reflects, and there is
nothing to reflect but the lights ([ADR-0021](0021-renderer-and-lighting.md), section 13). The ambient light is two colours
chosen by hand, which know nothing of the sun.

| Notion | What it is |
|---|---|
| **Atmosphere** | the air, which scatters the light of the sun: blue at noon, orange when the sun is low |
| **Transmittance** | the part of the light that is left after a path through the air |
| **Cube map** | six square images around a point: what is seen from it in every direction |
| **Environment** | the light that comes from everywhere, here from the sky, kept in a cube map |
| **Screen reflections** (SSR) | each pixel follows its reflection through the image, and shows what it meets there |

How the reference engines do it:

| Subject | Unreal 5 | Unity (HDRP) |
|---|---|---|
| Sky | Sky Atmosphere, computed from the air and the sun | Physically Based Sky, the same idea; or a photograph |
| Environment | Sky Light, from the sky or from the scene | the sky, prepared for each roughness |
| Screen reflections | several rays per pixel, smoothed over time; or Lumen | one ray in a smaller and smaller image, or several |
| Settings | actors in the scene | a Volume in the scene |

What was chosen before this ADR: a computed sky, without a photograph; objects reflect the sky **and the screen**; the sky is
a component.

## Decision

### 1. Settings

`Sky` is a component of `Renderer/`, like `Light` and `Camera`. It needs no `Transform`.

| Setting of `Sky` | Default | Role |
|---|---|---|
| `setHaze(float)` | 1 | how much dust is in the air: 0 gives a very clear sky, 5 a white one around the sun |
| `setGroundColor(Vec3)` | 0.3 grey | the colour of the ground of the planet, below the horizon |

| Setting of `ReflectionSettings` | Default | Role |
|---|---|---|
| `screen` | on | the screen reflections |
| `maxRoughness` | 0.5 | above it, a surface only reflects the sky |
| `steps` | 48 | how far a ray can go through the image: the cost of each pixel |

- `Renderer::setReflectionSettings` sets the second table, as `setShadowSettings` does for the shadows.
- **Without a `Sky`, nothing changes**: `clearColor` is the background, and only `AmbientLight` lights the shadows. Screen
  reflections still work: what they do not find is black.
- With one, `clearColor` is not used. `AmbientLight` is added to the light of the sky: it is 0 by default, and still
  useful for a night.
- With several, the first one enabled is used, with a warning logged once.

### 2. The sun

The **strongest directional light is the sun**. Nothing has to be linked by hand: turning it moves the sun in the sky.

- Its intensity becomes the one **above the air**. The `Renderer` multiplies it by the transmittance: a low sun turns orange
  and weak by itself, and gives nothing below the horizon. 120 000 lux above the air give about 100 000 on the ground at noon.
- The other directional lights do not change, and do not light the sky.
- Its disc is drawn with the size of `Light::sourceAngle`, and limited to what a 16-bit float holds.
- Without any directional light, the sky is black.

The CPU computes this transmittance, with the same formula as the shaders. A test compares the two.

### 3. The atmosphere

It is the method of Sébastien Hillaire (2020), also used by Unreal: small images, computed by compute shaders.

| Image | Size | Computed again when |
|---|---|---|
| **transmittance**, by height and angle | 256 x 64 | the haze changes |
| **scattered several times**, by height and angle of the sun | 32 x 32 | the haze or the ground changes |
| **sky view**, in every direction from the camera, finer near the horizon | 192 x 108 | the sun, the height of the camera or one of the above changes |

- The planet is the Earth: 6 360 km, 100 km of air, with ozone. `y = 0` is the ground, one unit is one metre.
- The height of the camera is rounded to a metre: a small move does not compute the sky again.
- They are computed for a sun of **1 lux**, and multiplied by the real one when they are read. The intensity can change
  without computing anything, and the numbers stay small.
- The sky is drawn after the objects, by a triangle over the whole screen, only where the depth is still 0. What is hidden
  costs nothing.
- It writes its motion too: only the rotation of the camera moves it. Without it, the temporal anti-aliasing would blur it
  ([ADR-0023](0023-temporal-anti-aliasing.md), section 3).
- The automatic exposure now counts the sky, but still not a background of one colour. Almost all the pixels of a sky have the
  same brightness: each group of 64 pixels is counted before it is added to the total, or they would wait for each other.

### 4. The light of the sky on the objects

| Data | Content | Used for |
|---|---|---|
| **cube map** | the sky without the disc, 128 x 128 per face, in 6 levels, down to 4 x 4, each one for a larger roughness | reflections |
| **9 colours** (spherical harmonics) | the light received from each side, very smooth | the diffuse part |
| **table** of 64 x 64, computed once | how much a surface reflects, by angle and roughness | both |

- They are computed again only when the sky changes, and are the same for the whole scene. The rough levels are made from
  smaller and smaller copies of the sky, or a sun that moves would cost several milliseconds for each image.
- The disc is left out: the sun is already a light, and would count twice.
- What a rough metal loses between its tiny mirrors is given back. In a sky of one colour, a white metal must then be
  **invisible**, at any roughness: this is the test.
- `Surface::occlusion` applies to both parts.
- The sky goes through walls: a closed room is lit by it. Only screen reflections and `occlusion` hide it.

### 5. Screen reflections

The image being drawn cannot be read. Reflections therefore show **the previous image**, where the motion says the point was.

| Pass | Role |
|---|---|
| **depth pyramid** (new, compute), after the depth and the motion | the depth, then smaller and smaller, keeping the closest one: a ray jumps over empty places |
| colours | the shader of each surface follows its ray, and blends what it finds with the sky |
| **image pyramid** (new, compute), after the temporal pass | the image just made, at half its size, then blurred and smaller: a rough surface reads a smaller one |

- **One ray per pixel**, in the direction of the mirror. The pyramid gives the blur of a rough surface, without grain.
- The ray is followed in the shader of the surface, where the normal, the roughness and the exact reflection are known. No
  other image has to be drawn before.
- A ray finds nothing if it leaves the image, goes behind an object, or comes back towards the camera. The result fades to the
  sky near the edges of the image, and near `maxRoughness`: nothing appears at once.
- The place found is moved by its own motion: an object that moves is reflected where it was, one frame late.
- The colours are multiplied by the ratio of the two exposures, as the history of ADR-0023.
- After `Camera::resetHistory()`, a change of size or a change of camera, one image only reflects the sky.
- With `AntiAliasing::None`, a still scene needs a few images to settle: each one reflects the one before.
- Both pyramids take about 9 MB at 1280 x 720. They do not exist when `screen` is off.

### 6. What the RHI needs

| Addition | D3D12 | Vulkan | OpenGL |
|---|---|---|---|
| `TextureDesc::isCube`: 6 square faces, for `Storage` | array of 6, cube view | `CUBE_COMPATIBLE`, cube view | `GL_TEXTURE_CUBE_MAP` |
| `ShaderBindingKind::TextureCube` | `TextureCube` | same | `samplerCube` |
| `ShaderBindingKind::StorageTextureArray`: a compute shader writes the 6 faces of a level | `RWTexture2DArray` | same | `imageCube` |
| `kMaxTextureSlots`: from 16 to **24** | size of the table | `maxPerStageDescriptorSampledImages` | texture units: 32 on every desktop GPU |

- Faces are in the order +X, -X, +Y, -Y, +Z, -Z, the same in the three APIs. Filtering goes across their edges.
- The `.shader` format goes to version 5.
- Cube maps read from files wait until something needs them.
- The engine keeps `t12` to `t17` and `s4` for the sky, the table, the two pyramids and the motion.

### 7. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0021, section 7**: the ambient light no longer has only two colours, and the intensity of the strongest directional
  light is measured above the air when there is a `Sky`.
- **ADR-0022, section 8**: the automatic exposure counts the sky.
- **ADR-0023, section 3**: the background can have a motion.

### 8. Out of scope

- Clouds, stars and the moon. A photograph of the sky.
- Fog, and the blue of distant objects.
- Reflection probes, and what is outside the image: an object behind the camera is never reflected.
- Several rays for each pixel, and ray tracing.
- Ambient occlusion.

### 9. Order of implementation

1. **Cube maps** in the RHI, and 24 texture slots. Tests: each face written, then read in its direction; filtering across an
   edge.
2. **Atmosphere**: the three images. Tests: the transmittance compared with an exact sum, and with the one of the CPU; a blue
   sky at noon, orange near a low sun.
3. **`Sky`**: the background, the disc, the colour of the sun, the motion, the exposure. Tests: the place and the size of the
   disc; nothing drawn over an object; a sharp sky when the camera turns; the same image as before without a `Sky`.
4. **Light of the sky**: cube map, 9 colours, table. Tests: the white metal that cannot be seen; the 9 colours compared with an
   exact sum; nothing computed when nothing changes.
5. **Pyramids** of the depth and of the previous image. Tests: each level compared with the CPU, with odd sizes; the place of a
   point that moves.
6. **Screen reflections**. Tests: a cube on a mirror, compared with the same cube drawn upside down; nothing from behind an
   object; no edge where they stop.
7. **Sandbox**: a `Sky`, keys to turn the sun and to turn the reflections off, and the time of a frame measured on the
   development machine.

## Alternatives considered

- **A photograph at 360 degrees.** Simpler and very realistic, with clouds, but the hour never changes, and the sun of the scene
  must be lined up by hand. It can be added to `Sky` later.
- **Only the sky in reflections.** Much cheaper, and nothing depends on the previous image, but a crate would not appear in a
  shiny floor. It is what remains with `screen` off.
- **Reflection probes.** Good indoors, but placed by hand, and moving objects are often missing from them.
- **A separate pass for the reflections**, as in Unity and Unreal. It could run at half the size, but needs an image of the
  normals and of the roughness, so every surface would be computed twice. To look at again if step 7 finds them too slow.
- **Several rays per pixel**, chosen at random. Better on rough surfaces, but the grain needs a filter of its own.
- **The sky in one square image** instead of a cube map. Nothing to add to the RHI, but the edges need care at each level, and
  probes would need cube maps anyway.
- **Settings on the `Renderer`** instead of a component. Shorter, but a scene file could not hold its sky.

## Consequences

- Metals look like metals, and the shadows take the colour of the sky, with nothing to set up but a `Sky`.
- The hour of the day is the direction of one light.
- **Scenes that add a `Sky` must use real intensities**: a sun of 12 lux gives a very dark sky.
- Screen reflections cost for each shiny pixel: about 3 ms out of 20 in the sandbox at 1280 x 720, on the development machine
  running on its battery. The number of steps changes almost nothing, since most rays end after a few of them. The sandbox stays
  at 30 images per second with or without them, so it starts with them on.
- What leaves the image leaves the reflections too: they change when the camera turns.
- Rooms are lit by the sky until probes or something better exist.
