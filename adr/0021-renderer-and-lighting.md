# ADR-0021 — A Renderer module: scene components, surface shaders and physically based lighting

- **Date:** 2026-12-24
- **Status:** Accepted (vertices, surfaces and materials of sections 2, 5 and 6 superseded in part by
  [ADR-0026](0026-models-and-motifs.md); `MeshRenderer`, section 2, by [ADR-0029](0029-editor.md))

## Context

The sandbox draws a textured crate ([ADR-0020](0020-textures.md)), but it does so by hand: it creates
the pipeline and the buffers, computes the matrices and records the draw. The scene has nodes and
transforms ([ADR-0012](0012-scene-graph.md)), and nothing in it can be seen. The crate is also flat: no
light falls on it.

Lighting needs things only a renderer knows: every light, the camera, and which objects are visible.
Writing it in the sandbox would mean writing it again later. This ADR therefore creates the
**Renderer** module planned by [ADR-0014](0014-engine-modules.md), and lights the scene with it.

A few notions this ADR relies on:

| Notion | What it is |
|---|---|
| **Forward rendering** | each object is lit while it is drawn |
| **BRDF** | the function that says how much of the light coming from one direction leaves in another |
| **PBR, metallic/roughness** | a BRDF based on physics, set by a base colour, a metallic value and a roughness |
| **HDR** | colours above 1, the brightest value a screen shows |
| **Tone mapping** | the curve that brings HDR colours back into `[0, 1]` |
| **Exposure, EV100** | how bright the scene appears, as on a camera: about 15 in full sun, 5 to 8 indoors |

How the reference engines do it:

| Subject | Unreal | Unity |
|---|---|---|
| Lighting path | deferred by default, forward as an option | URP: forward, Forward+ or deferred; HDRP: deferred or forward |
| Objects | `UStaticMeshComponent` refers to a `UStaticMesh` and materials, which are shared | `MeshFilter` and `MeshRenderer` refer to a `Mesh` and materials, which are shared |
| Renderer's view of the scene | proxies (`FPrimitiveSceneProxy`), apart from the components | internal, built from the `Renderer` components |
| Custom shading | the material graph gives surface attributes; the engine lights them | Surface Shaders and Lit Shader Graphs work the same way; a full shader can be written too |
| Light units | physical: lux, lumens, candelas | HDRP: physical; URP: none |

## Decision

### 1. The `Renderer` module

`src/Runtime/Renderer`, namespace `lattice::renderer`, depends on Core, Geometry, Scene and RHI. It only
uses the RHI's interface: nothing in it is specific to D3D12. **Engine** depends on it.

| Class | Role |
|---|---|
| `Renderer` | owns the meshes and the materials, keeps the proxies, draws a frame |
| `Mesh`, `Material` | shared resources, designated by `MeshHandle` and `MaterialHandle` |
| `MeshRenderer`, `Camera`, `Light` | the components that make a node visible; each requires a `Transform` |

```cpp
scene::Node& crate = scene().createNode("crate");
crate.addComponent<renderer::MeshRenderer>(_cube, _wood);

scene::Node& sun = scene().createNode("sun");
renderer::Light& light = sun.addComponent<renderer::Light>(renderer::LightType::Directional);
light.setIntensity(100'000.0f);	// lux
```

### 2. Components refer to resources by handle

A `MeshRenderer` holds a `MeshHandle` and a `MaterialHandle`, as in Unreal and Unity where a component
refers to an asset. A hundred crates share one mesh and one material.

- The handles have a slot and a generation, like those of the RHI and `NodeHandle`.
- The `Renderer` creates and destroys the resources. Destruction is explicit, and the GPU objects are
  released through the RHI once no frame uses them.
- An object whose mesh or material no longer exists is not drawn. An error is logged once.

A mesh is made from a `MeshData`: vertices (position, normal, texture coordinate) and 32-bit indices.
Its bounding box is computed at creation. `makeCube`, `makeSphere` and `makePlane` build simple ones.

### 3. Systems registered in the scene

A component must reach the `Renderer`, but Scene does not know that module. The scene gets a list of
**systems**, found by type:

| Method of `Scene` | Role |
|---|---|
| `addSystem(T& system)` | gives the scene access to a system, which it does not own; one per type |
| `system<T>()` | that system, or `nullptr` |

- `Application` adds its `Renderer` before `onStartup`.
- `MeshRenderer`, `Camera` and `Light` register in `onEnable` and unregister in `onDisable`, as planned
  by ADR-0012, section 10. In a scene without a `Renderer`, such as in a test, they do nothing.
- The scene must be destroyed before its systems. `Application` guarantees it.
- Physics and audio will use the same mechanism.

### 4. What is drawn: proxies and culling

- Each registered `MeshRenderer` has a **proxy** in the `Renderer`, with its world box in a `DynamicBVH`
  ([ADR-0011](0011-dynamic-bvh.md)). Boxes follow `Scene::changedTransforms()`.
- `changedTransforms()` only holds the last update, while a frame can run several fixed steps: the
  `Renderer` reads it after each of them and after `update`.
- A frame queries the tree with the camera's frustum, and only draws what it returns.
- Draws are sorted by pipeline, then by material, then from near to far.

### 5. Surface shaders

A game describes a **surface**, not its lighting. It writes one function in `<Name>.surface.hlsl`:

```hlsl
// Crate.surface.hlsl
cbuffer Material : register(b3)
{
    float4 baseColor;
    float metallic;
    float roughness;
};
Texture2D baseColorMap : register(t0);
SamplerState surfaceSampler : register(s0);

Surface surface(SurfaceInput input)
{
    Surface result = defaultSurface(input);
    result.baseColor = baseColorMap.Sample(surfaceSampler, input.uv).rgb * baseColor.rgb;
    result.metallic = metallic;
    result.roughness = roughness;
    return result;
}
```

- `Surface` holds the base colour, metallic, roughness, normal, emissive light and ambient occlusion.
- A new CMake function, `lattice_add_surfaces`, wraps this file between two files of the engine: the
  declarations before it, the lighting and `main` after it. The result goes through DXC and
  `lattice_shader_tool` like any other shader. A compilation error names the user's file and line.
- The vertex shader is the engine's. Moving to deferred rendering would change the wrapper, not the
  surfaces.
- The engine provides a **`Standard`** surface: base colour, metallic, roughness, normal map, emissive.

The slots are shared as follows:

| Slots | Used by | Contents |
|---|---|---|
| `b0` | engine | the frame: camera, exposure, ambient light, directional lights |
| `b1` | engine | the object: world matrix, normal matrix |
| `b2` | engine | the point and spot lights chosen for the object |
| `b3` | surface | the material's values |
| `b4` to `b7` | engine | reserved |
| `t0` to `t7`, `s0` to `s3` | surface | the material's textures and samplers |
| `t8` to `t15`, `s4` to `s7` | engine | reserved: shadows, environment |

A surface that uses a slot of the engine fails the build.

### 6. Materials: values set by name

```cpp
renderer::MaterialHandle wood = renderer().createMaterial({ .surface = "Crate", .name = "Wood" });
renderer::Material& material = *renderer().material(wood);
material.set("baseColor", math::Vec4(1.0f, 1.0f, 1.0f, 1.0f));
material.set("roughness", 0.8f);
material.setTexture("baseColorMap", _crateTexture);
```

- `lattice_shader_tool` also writes the **name** of each resource, and the name, type and offset of each
  member of its constant buffers. The `.shader` format goes to **version 3**.
- An unknown name, or a value of the wrong type, logs an error with the names that exist, and changes
  nothing. A `Material` buffer accepts `float`, `float2`, `float3` and `float4`; another type fails the
  build.
- Not set, a value is 0, a texture is a white pixel, and a sampler is linear, repeated, with an
  anisotropy of 8. `createStandardMaterial` gives usable values to the `Standard` surface.
- Materials with the same surface share one pipeline.
- The values stay in CPU memory and are sent with `setConstants`, once per material and per frame. The
  persistent constant buffers that ADR-0018, section 2 left to this ADR are **not added**: a material is
  a few dozen bytes.

### 7. Lights

| Type | Intensity | Settings |
|---|---|---|
| `Directional` | lux, on a surface facing it | direction |
| `Point` | lumens | range |
| `Spot` | lumens | range, inner and outer angles |

- One unit of the world is one metre. A light shines along the `+Z` axis of its node, the forward axis
  of [ADR-0007](0007-math-conventions.md).
- Lumens become candelas by dividing by 4π for a point light and by π for a spot, so that changing the
  angle of a spot does not change its brightness at the centre.
- Light decreases with the square of the distance, and is brought smoothly to 0 at its **range**, so
  that a light only concerns the objects near it.
- **Up to 4 directional lights** apply to the whole scene. Beyond that, the weakest are ignored, with a
  warning logged once.
- **Up to 8 point and spot lights per object.** Each light in view queries the `DynamicBVH` with the
  sphere of its range. Each object found keeps the 8 that give it the most light, estimated at the
  closest point of its box.
- **Ambient light** has two colours in lux, one for surfaces facing the sky and one for those facing the
  ground, blended by the direction of the normal. It belongs to the `Renderer`'s settings.

### 8. The shading model

The model is the usual one for metallic/roughness, also used by the glTF format:

- Lambert for the diffuse part;
- for the reflection, Cook-Torrance: GGX distribution, Smith visibility and Schlick's Fresnel;
- a reflectance of 4 % for non-metals; for metals, the base colour, and no diffuse part;
- the roughness is squared before use, so that it feels regular to set, and has a minimum that keeps
  reflections from becoming infinitely small.

One difference with the sample code of glTF: the diffuse part is multiplied by `1 - F` twice, once for
the light that enters the surface and once for the light that leaves it. With the glTF formula, a
non-metal seen at a grazing angle gives back up to 1.3 times the light it receives.

**Normal maps** need no tangent in the vertices: the pixel shader finds the direction of the texture on
the surface from the derivatives of the position and of the coordinates. The function is given to
surfaces as `normalFromMap`. The green of a normal map goes up, as in glTF, Blender and Unity; the green
of a map made for Unreal or DirectX must be inverted.

### 9. HDR, exposure and tone mapping

1. The scene is drawn into an **`RGBA16Float`** texture the size of the window.
2. A full-screen triangle applies the tone mapping, and writes to the back buffer.

- The **exposure** is a setting of the `Camera`, in EV100, chosen by hand; 15 by default. Colours are
  multiplied by it **before** they are written: the sun would otherwise exceed the largest value of a
  16-bit float.
- The curve is an approximation of **ACES**, the look of Unreal, also offered by Unity.
- `ApplicationDesc::clearColor` is not multiplied by the exposure, but goes through the curve.

The RHI needs, on every backend:

| Addition | D3D12 | Vulkan | OpenGL |
|---|---|---|---|
| `TextureUsage::RenderTarget`: drawn into, then read by shaders | `ALLOW_RENDER_TARGET` | colour attachment, sampled | framebuffer object |
| `ResourceState::ShaderRead` | `PIXEL_SHADER_RESOURCE` | `SHADER_READ_ONLY_OPTIMAL` | nothing to do |
| `Format::RGBA16Float`, for `RenderTarget` and `readTexture` | `R16G16B16A16_FLOAT` | `R16G16B16A16_SFLOAT` | `GL_RGBA16F` |
| `draw` without a vertex buffer, for a pipeline without attributes | `SV_VertexID` | same | empty vertex array |

### 10. In `Application`

- `Application` owns the `Renderer`, given by `renderer()`, and calls it at every frame. A game that adds
  a camera and objects writes no drawing code.
- `onRender` keeps its contract, and now runs **after** the scene and its tone mapping: it draws on top,
  in the back buffer, with the depth of the scene.
- Without an active `Camera`, the `Renderer` draws nothing, and the frame is the one of today. With
  several, the one with the highest priority is used.

### 11. Interpolation, object by object

An object moved in `fixedUpdate` only moves 50 times per second. `Transform` gets a setting to draw it
between its last two fixed steps:

| Method of `Transform` | Role |
|---|---|
| `setInterpolated(bool)` | off by default; on, the values of the previous step are kept |
| `resetInterpolation()` | after a teleport: the object does not slide to its new place |
| `renderMatrix(alpha)` | the world matrix to draw with; `worldMatrix()` when nothing in the chain is interpolated |

- `Scene::fixedUpdate` saves the previous values before each step, only for the transforms that ask for it.
- Children follow their interpolated parent. Cameras and lights use `renderMatrix` too.
- The box in the tree covers both steps, so that culling stays right.
- It adds up to one fixed step of delay. An object moved in `update` must not use it.

### 12. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0018, sections 2 and 4**: no persistent constant buffers; the `.shader` format goes to version 3.
- **ADR-0020, section 5**: `readTexture` also accepts `RGBA16Float`.

It **adds** to ADR-0012 the systems of a scene and the interpolation of transforms, and to ADR-0017 the
files named `<Name>.surface.hlsl`.

### 13. Out of scope

- **Shadows**: the next lighting ADR.
- **Environment reflections** (image-based lighting). Until then metals look dark, since they only
  reflect the lights.
- Automatic exposure and bloom.
- Transparency, antialiasing (MSAA, TAA), instancing.
- Forward+ and deferred rendering.
- Loading 3D models, and tangents stored in vertices, which will come with them.
- Custom vertex shaders, and an editor for materials.
- Several cameras in one frame.

### 14. Order of implementation

1. **RHI**: `RenderTarget` textures, `RGBA16Float`, `ShaderRead`, `draw` without a vertex buffer. Tests: a
   texture is drawn, then read by a second draw; no message from the debug layer.
2. **`.shader` version 3**: names and members. Tests: round trip, version 2 refused, a wrong type in
   `Material` fails the build.
3. **Systems in `Scene`**. Tests: found by type, absent, two of the same type refused.
4. **The `Renderer` module and its meshes**: `MeshData`, handles, simple shapes. Tests: normals point
   outwards, winding, boxes, stale handles.
5. **Surfaces and materials**: `lattice_add_surfaces`, `Material`, the `Standard` surface. Tests: each
   type of value, unknown names, an engine slot refused at build time.
6. **`Camera`, `MeshRenderer`, culling, `Application`**. Surfaces show their base colour. Tests: the right
   pixels, an object out of view is not drawn, moved, disabled and destroyed objects.
7. **HDR, exposure, tone mapping**. Tests: values above 1 are kept, the effect of one EV, a resize.
8. **Directional and ambient lights, the shading model**. Tests: computed values against pixels read back,
   metal and non-metal, no energy created.
9. **Point and spot lights**, 8 per object. Tests: decrease with distance, range, cone, the choice of
   the 8 strongest.
10. **Normal maps**. Tests: a flat map changes nothing, a tilted one turns the light the right way.
11. **Interpolation**. Tests: halfway between two steps, a parent and its child, a teleport.
12. **The sandbox**: a floor, the crate, and spheres from matte to polished, lit by a sun, a bulb and a
    torch. Done when the scene has no drawing code, and the lighting looks right from every side.

## Alternatives considered

- **Lighting in the sandbox first.** Faster to see, but thrown away when the renderer comes. Not chosen.
- **A renderer without lights, then lights in another ADR.** Smaller decisions, but the frame's constants
  and the surface shaders depend on the lighting. Not chosen.
- **Deferred rendering.** Hundreds of lights at a low cost, but several render targets, more memory and
  a second path for transparency. Not chosen; surface shaders keep it possible.
- **Forward+.** Forward with a list of lights per screen tile. The natural next step, but it needs compute
  shaders and buffers readable by shaders, which the RHI does not have. Postponed.
- **Blinn-Phong or Lambert alone.** A few lines, but materials would have to be set again when moving to
  PBR. Not chosen.
- **Meshes and materials held by `shared_ptr`.** Nothing to destroy by hand, but the moment of the
  destruction is hard to see, and the rest of the engine uses handles. Not chosen.
- **A global `Renderer`.** Short to write, but only one could exist, and tests would share it. Not chosen.
- **A `Renderer` that walks the scene at every frame.** No registration, but slow with many nodes, and
  against ADR-0012, section 10. Not chosen.
- **Full pixel shaders that include the engine's lighting.** Total control, but each one depends on the
  inside of the renderer. Not chosen.
- **A C++ struct per material.** Fast, but it must match the HLSL by hand, and an editor could not list
  its values. Not chosen.
- **Lights without units**, as in Unity's URP. Easy to set by eye, but values taken from real lamps mean
  nothing. Not chosen.
- **Interpolating every object.** No setting to know, but a delay on everything, camera included. Not
  chosen.

## Consequences

- A game describes its scene, and the engine draws it. The sandbox loses most of its code.
- Real values can be used for lights. In return, the exposure must suit the scene: a bulb of 800 lumens
  is invisible at the exposure of full sun, and that is correct. Automatic exposure will help.
- A very large object, such as a floor, only receives 8 point and spot lights. It must be cut into
  pieces to receive more.
- Each material costs one copy of its values per frame, and each object one draw. Instancing will be
  needed for thousands of identical objects.
- Normal maps are slightly less precise on curved surfaces than with stored tangents.
- Colours on screen are no longer exactly those of the images, since the tone mapping changes them.
- All shaders are rebuilt: `.shader` files of version 2 are refused.
- This is a long ADR. Each step leaves an engine that compiles and passes its tests, so the work can
  stop between two of them.
