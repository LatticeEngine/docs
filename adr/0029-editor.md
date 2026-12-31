# ADR-0029 — An editor: described components, scene files, our own interface, the game in a DLL

- **Date:** 2026-12-29
- **Status:** Accepted

## Context

A scene is written in C++ today: to move a lamp, one changes a number, compiles and starts again. We want an editor, in the style of
Unreal and Unity: see the scene, change it, save it, play it.

What the engine has already: nodes and components (ADR-0012), models that can be instantiated (ADR-0026), a tree of boxes that answers
rays (ADR-0011), text and mouse events (ADR-0013), and a package of the sandbox (ADR-0028).

What it lacks:

- nothing can list the fields of a component, so nothing can show or save them;
- a scene has no file, and refers to its meshes by handles, which mean nothing in the next run;
- pipelines cannot blend: a colour always replaces the one behind it;
- no text, no button, no panel;
- the components of a game are in the program of the game, where an editor cannot reach them;
- the log only goes to the console window, which a player may not have, and which is lost once closed (ADR-0004 left the rest for later).

How others do it:

| | Unreal | Unity | Godot |
|---|---|---|---|
| Interface | its own (Slate), also under the one of games (UMG) | its own | its own, the same as for games |
| Fields of a component | `UPROPERTY`, read by a tool before the compiler | read from the C# code | declared by code in C++, `@export` in scripts |
| Play | a copy of the world, in the editor | the scene itself, restored at the end | another process |
| Code of the game | DLLs, patched by Live Coding | C# assemblies, reloaded with the fields saved and put back | scripts, reloaded |
| Game for players | cooked and packaged by a tool | made by a build window | exported from the editor |

## Decision

### 1. The pieces

| Piece | Where | What it does |
|---|---|---|
| Description of components | `Runtime/Scene` | lists the fields of a component type, and creates one from its name |
| Scene files | `Runtime/Asset` | writes a scene into bytes, and reads it back |
| Logs in a file and in memory | `Runtime/Core` | two more sinks of the `Logger` |
| `UI` | `Runtime/UI`, a new module | draws and runs an interface, for the editor **and for games** |
| The editor | `Editor/`, reserved by ADR-0014 | `lattice_editor.exe`: the panels, the commands, Play, the loading of the game |
| The game | its own folder; the sandbox first | its components, scenes and assets |

`Runtime` never depends on `Editor`: a published game holds nothing of the editor.

### 2. Everything visible is a component

`Transform`, `Camera`, `Light` and `Sky` are components already. **`MeshRenderer` becomes `MeshComponent`**, shown as
"Mesh", with three fields: which mesh, which material, whether it casts shadows.

- **The suffix**: `renderer::Mesh` is already the resource on the GPU.
- **The material is a field, not a component**, as in Unreal and Unity: it does nothing without a mesh.
- **A material is shared**: the field designates one. Changing the wood changes every object made of wood.
- **A mesh without a material is drawn with a checkerboard**, made by the `Renderer`. The same when its material no longer exists. It is
  meant to be noticed. It also replaces the grey material of `AssetManager`.
- **A node can have several**, each with its material: a mesh of a motif that has several materials gives one `MeshComponent` per
  material, on one node, as before.

### 3. A component describes its fields

```cpp
void Light::describe(scene::Fields& fields)
{
	fields.add("intensity", intensity(), [this](float value) { setIntensity(value); }).min(0.0f);
	fields.add("color", color(), [this](const math::Vec3& value) { setColor(value); }).asColor();
}
```

- **A virtual function of `Component`**, empty by default, as `update`: no macro, no tool before the compiler. A game does the same for its
  own components.
- **Each field gives its name, its value now, and how to change it**, through the setter, so that its checks also apply to the editor and to files.
- **The list is asked for again each time, never kept**: it points to its component, which can be destroyed.
- **Types of fields**: `bool`, integers, `float`, vectors, rotation, text, enumerations with the names of their values, a reference to an
  asset, a reference to a node.
- **Hints for the editor**: limits, unit (radians are shown in degrees), colour, a line of help.
- **Registered by name**: `types.add<Light>("Light")`, called by one function per module and one per game. Not by a global object that
  registers itself: the linker drops those of a static library.
- **A described component has a default constructor**, and finds what it needs with `scene().system<T>()`, as the `Renderer` today.
  `Input` becomes such a system, for components like the `Orbit` of the sandbox.

A test checks every registered type: write each field, read it, compare.

### 4. Assets are designated by their path

A handle only lives in one run. In a file, a reference is the path in the assets folder, and a name inside it for the files that hold
several things: `Car.lmotif`, mesh `Wheel`. `AssetManager` gives the handle, and keeps the asset alive as long as a component uses it.

- **A missing asset is not lost**: the component keeps its path, and the log says which file. Without its material, the object shows the
  checkerboard; without its mesh, there is nothing to draw.
- Materials become files too, `.lmaterial`: a surface, its values and its images. An image is a file of the same folder, `Crate.png`, and
  whether it holds colours or numbers. Without one of its images, a material is drawn with the default one, and the log says which is missing.
- A cube, a sphere and a plane need no file: `Shapes:Cube`. An object of a scene can be made of them alone, without a 3D editor.
- Moving a file breaks what refers to it, unless it is done in the editor, which corrects the scenes. Unity avoids this with a second file
  next to each asset; we do not, for now.

### 5. Scene files

A `.lscene` is **binary**, little-endian, like our other files. It holds the nodes, parents before children, and for each component its
type name, then for each field **its name, its type, its size and its value**.

- **It survives changes of the code.** An unknown field is ignored, a missing one keeps its default value.
- **An unknown component is kept as it is**, and written back. Opening a scene without the code of its game does not destroy it.
- **Each node has a 64-bit identifier** that never changes, unlike its handle: references between nodes and undo use it.
- **A file is never trusted.** Every size and count is checked before it is used, with a limit. Tests read truncated and altered files.
- **Saving writes another file, then replaces the first one**: a crash in the middle does not lose the scene.

Git cannot show what changed in a binary file. A small program, `lattice_scene_tool`, prints a scene as text; Git can call it by itself to
show differences (`textconv`). It does not merge: two people should not change the same scene at the same time.

### 6. One mechanism for four needs

Writing the scene into memory and reading it back is used for:

- **Play and Stop.** Play keeps the bytes of the scene, then runs it in the viewport. Stop reads them back: whatever the game did is gone.
- **Undoing a deletion**: the bytes of the nodes that were deleted.
- **Copy, paste, duplicate**: the same with new identifiers.
- **Reloading the code of the game** (section 9).

**While editing, `update` and `fixedUpdate` do not run**, nor does `onStart`: only transforms are updated. `onAttach` and `onEnable` do run,
since they are what makes a mesh visible: a component of a game must not start anything else in them.

### 7. The `UI` module

- **A tree of widgets that stay in memory**, as Slate: `Text`, `Panel`, `Pinned`, `Button`, `TextField`, `Row`, `Column`, `ScrollBar`, `Splitter`, `Tree`,
  `LogView` (section 11). Any of them can draw an image, as the viewport does.
  A widget measures itself, is given a rectangle, draws, and receives events.
- **Layout in two passes**: each widget says the size it wants, from the children up; then each parent gives rectangles, from the top
  down. Sizes are in units that follow the DPI of the screen.
- **Events** go to the widget under the mouse, then to its parents until one takes it. A widget can capture the mouse (a slider being
  dragged) and one has the keyboard: the last one that was clicked, if it wants it. `Escape` gives it back to the game.
- **A shortcut is a letter, not a place**: `Ctrl+A` is the key that prints A, which is not at the same place on QWERTY and on AZERTY. The keys that
  move something stay places (ADR-0013).
- **Drawn in few calls**: rectangles and letters go into one list of triangles per frame, cut only when the image or the clipping
  changes. It is drawn after the scene, without tone mapping.
- **Blending joins `PipelineDesc`** in the RHI, on both backends, with premultiplied alpha.
- **Letters**: `stb_truetype` turns a glyph into an image the first time it is needed, kept in one texture. UTF-8, with accents and kerning.
  The font is Roboto Regular (Apache 2.0), in `fonts/` next to each program.
- `Platform` gains the clipboard and the shapes of the cursor.
- The widgets that the editor needs are in it too, for games to use: `CheckBox`, `NumberField`, `ScrollArea`, `Tree`, `Menu`, `Dialog`.
- `UI` knows nothing of scenes nor of the editor. It is tested without a window: sizes, rectangles, events; then images on both backends.

Not at first: right-to-left scripts, Asian input methods, animations, themes, an editor of interfaces.

### 8. The editor

| Panel | Content |
|---|---|
| Hierarchy | the tree of nodes: create, rename, delete, move under another |
| Viewport | the scene, a camera of the editor, handles to move, turn and scale |
| Inspector | the components of the node, and their fields, made from `describe`: no code per component |
| Files | the assets folder; dragging a model into the viewport adds it, dragging a material onto an object gives it to it |
| Materials | the values and images of a material, with a preview |
| Console | the log: a `LogView` (section 11) |
| Performance | time per frame, objects, draws, shadow pages |

- **The panels have a fixed place and borders that can be dragged.** Console, Files and Performance share one place with tabs, and so do the Inspector
  and the Material. Docking comes later, in the same tree of widgets.
- **The scene is drawn into a texture**, that the viewport shows as an image. `Renderer::render` accepts a given camera, so that the one of the editor
  is not in the scene. In Play, the camera of the scene is used.
- **Outside Play, the scene does not run**: `Application::setSceneRunning(false)`. It is drawn and can be changed, but no component receives `update`.
- **`lattice_editor.exe` is next to the program of the game**, whose shaders and assets it reads. The scenes and the materials are written in the folder of the
  project (section 10), and the next compilation copies them.
- **The scene is only replaced between two frames**, in `Application::onUpdate`: a widget that asks for it would otherwise be destroyed while it handles its event.
- **Every change is a command that can be undone**, from the first field that can be edited. A command holds identifiers and bytes,
  never pointers. Dragging a slider makes one command, not one per frame.
- **A change of a material is written at once**, and is undone with the others. The scene is not modified by it.
- **The preview of a material has its own `Renderer`**, made the first time it is seen, with small shadows: the lights of the scene do not reach it.
- **Clicking an object**: a ray through the tree of boxes, then through the triangles of the ones it meets. For this, the `Renderer` keeps the positions
  on the CPU when asked (`ApplicationDesc::keepsTriangles`), which only the editor does.
- **Play** (F5) keeps the scene in memory, as the bytes of a file, and lets it run, seen by its own camera; the mouse over the viewport and the keys are for the game.
  Stop makes it again from these bytes. What was changed in the meantime is forgotten.

### 9. The game is a DLL in the editor, one program for players

```
in the editor:   lattice_editor.exe ──► Lattice.dll ◄── Game.dll     reloaded when compiled again
for players:     Game.exe, everything inside                          no DLL of ours
```

**The engine must exist once.** If the editor and `Game.dll` each contained the static modules, there would be two `Logger`s. So the editor build
puts all the modules in one `Lattice.dll`, used by both.

- The modules stay static libraries, compiled once; `Lattice.dll` is made from the same object files.
- **First, CMake exports all the functions** (`WINDOWS_EXPORT_ALL_SYMBOLS`), without a change in the code. Tried at step 4: about 16,400
  symbols in Debug, for a limit of 65,535. Variables still need a declaration.
- **In the end, `LATTICE_API` marks what a game may use**, as in Unreal: the DLL then only shows the public API, and not the inside of the
  modules. To do before games are written outside this repository.
- `Singleton::getInstance` is a template in a header: each DLL would have its own instance. It moves into a `.cpp`.

**Reloading**, after a compilation started by the editor or by Visual Studio:

1. stop Play, write the scene into memory, destroy it;
2. remove the types of the game, unload `Game.dll`;
3. load the new one, register its types, read the scene back.

No object of the old code may be left at step 2: its functions no longer exist. The editor loads a **copy** of the DLL, since Windows locks the
file it loads and the compiler could not replace it. If the new DLL does not load, its components are unknown ones (section 5): nothing is
lost.

**Safety.** A DLL can do all that the program can:

- it is loaded by its full path, and Windows only looks for what it needs in its folder and in the system's;
- **the editor asks before loading the code of a project it has never opened.** The answer is kept with the settings of the user, never in
  the project, which could otherwise answer for itself;
- it must come from the same build of the engine, or it is refused with a message. The game is declared with `LATTICE_GAME`, which also gives a number made from the
  compiler, from Debug or Release, and from the size of the classes that both share. Two fields of the same size that change places are not seen;
- a published game loads no DLL of ours.

A game that crashes in Play takes the editor with it. The scene is therefore saved in a recovery file before each Play and each reload, in the folder of the user.
It is removed when all went well; if it is still there at the next start, the editor proposes it.

### 10. Building a game

Play shows the scene to the one who makes it. Players need a program: **the editor has a "Build game" command.**

- **`lattice_add_game(<target> PROJECT … SOURCES … ASSETS … MODELS … SURFACES …)`** in CMake declares both forms at once: `<target>_game.dll` for the editor, and `<target>`
  with its package, `<target>_package`, for players. It generalizes what ADR-0028 does for the sandbox.
- **"Build game" runs CMake and CPack**, in Release, and shows their output in the Console. Everything it does can be done without the editor, so the CI can do it too.
- `Game.exe` opens the first scene, written in the project file `<Name>.lattice`: a text file with the name of the game, its CMake target, the folder of its assets and
  its first scene.
- **The package only holds the assets that its scenes use**: `lattice_scene_tool --assets` finds them from every text of their components. A file that only the
  code of the game names is not found: one of the scenes must name it.
- **The package is started once before it is given**: `Game.exe -check` draws 60 frames, and fails if the log has an error.

It needs Visual Studio and CMake on the machine, as Unreal does for a game in C++. Icon, installer and signature come later.

### 11. Logs: in a file, and on screen

The `Logger` already sends each message to several sinks. Two are added to `ConsoleSink`:

| Sink | For | How |
|---|---|---|
| `FileSink` | understanding what happened, on the machine of a player too | one file per run, without colour codes |
| `HistorySink` | showing the log in the interface | the last 10,000 messages in memory; the oldest go first |

**The file:**

- **Opened by `Application`, first of all**, so that a device that cannot be created is in it. Its name is in `ApplicationDesc`; empty, there is
  no file: this is what the tests use.
- **In a `log` folder next to the program**, easy to find: `log/lattice_editor_2026-12-29_14-43-05.log`. The last 5 are kept, one per run; a file still
  open in another run is left alone.
- **If Windows refuses, in `%LOCALAPPDATA%\<name of the program>\log`**, with the same rule, and the console says where. An installer may write in
  `Program Files`, but the game it installs may not: it runs with the rights of the player.
- **Written to the disk at once from `Warn` up**, like the console from `Error` up: the lines before a crash are the useful ones.
- If neither can be opened, a warning says so and the program goes on without a file.
- It holds paths of the machine, which can contain the name of the user. It is never sent anywhere.

**On screen, `LogView` is a widget of the `UI` module**, not a component of a scene: the log belongs to the program, and must be readable when no
scene is open. It has:

- one line per message, in the colour of its level, with its time and its category;
- filters by level, by category and by text;
- a scroll that follows the last message, until the user goes up;
- a copy of the selected lines, as they are in the file.

A message of several lines takes as many. A line that is too long is cut on the right: the copy has all of it.

It only measures and draws the lines that are seen: 10,000 messages cost no more than 30.

**A sink never calls the interface.** Messages come from any thread, while the interface runs on one. `HistorySink` copies them under a lock of its
own, and `LogView` reads what is new once per frame. Nothing logs while that lock is held.

The Console of the editor is a `LogView`, and a game can open one over its image, with a key.

### 12. Order of implementation

Each step leaves something to see, and the engine working.

| # | Step | What can be seen |
|---|---|---|
| 1 | `FileSink`, `HistorySink` | the log of the last run, in a file |
| 2 | `MeshComponent`, checkerboard | the sandbox unchanged, and a checkered object |
| 3 | `describe`, the registered types | the log lists the components and their fields |
| 4 | `Lattice.dll`, and a `Game.dll` reloaded, as an experiment | the crate turns the other way without closing |
| 5 | Assets by path, `.lscene` and `.lmaterial` files, `lattice_scene_tool` | the sandbox opens its scene from a file |
| 6 | Blending, rectangles | coloured, transparent rectangles over the scene |
| 7 | Letters | the frame rate written in the image |
| 8 | Widgets, layout, events | a button that switches the sun |
| 9 | `LogView` | the log over the sandbox, with a key |
| 10 | `lattice_editor.exe`: panels, viewport and Console | the editor opens a scene |
| 11 | Hierarchy, Inspector, undo | a lamp changed with the mouse, then Ctrl+Z |
| 12 | Save, open, click, handles | a scene made by hand |
| 13 | The game in the editor, reloaded | `Spin` in the Inspector, changed without closing |
| 14 | Play and Stop | the scene comes alive, then comes back |
| 15 | Performance, Files, Materials | the whole editor |
| 16 | Build game | a zip made from the editor |

**The first version of the editor is complete at step 14.** Play comes after the code of the game: without it, nothing would move. Each step has its tests, on both backends when it draws.

### 13. Changes to earlier ADRs

This ADR **supersedes in part**:

- **ADR-0004**: two more sinks, which it announced; `ConsoleSink` is no longer the only one.
- **ADR-0014, section 5**: the modules are also put in one DLL, for the editor.
- **ADR-0020, section 6**: `createTexture`, from an image to a texture, goes from `Engine` to `Asset`, whose materials need it.
- **ADR-0021, section 2**: `MeshRenderer` becomes `MeshComponent`, and draws a checkerboard without a material.
- **ADR-0026, section 8**: `AssetManager` also gives meshes and materials by path; no grey material. `MotifInstance` goes away: each
  `MeshComponent` keeps its motif alive.
- **ADR-0026, sections 2 and 8**: a `.motif` file is now a `.lmotif`, as `.lscene` and `.lmaterial`. What it holds does not change.

## Alternatives considered

- **Dear ImGui.** An editor in a few sessions instead of months. Rejected because the interface is part of what we want to learn, and
  because games need one too. **This is the most expensive choice of this ADR.** Steps 6 to 9 exist only for it.
- **Qt.** Complete, but a very large dependency, and useless in a game.
- **An immediate interface of our own**, as ImGui. Shorter, but layout, focus and animations are harder, and those matter in games.
- **A `MaterialComponent` next to the `MeshComponent`.** This ADR first chose it, to show two blocks in the editor. We began to write it,
  then gave it up: the two must find each other, whichever comes first, and again when one is replaced or removed, for no gain.
- **A `static` function that describes the type, from pointers to its getters and setters.** This ADR first chose it. It needs no component to
  exist, but must forget the type of each one, then find it again, with templates that a component does not need to describe itself.
- **Macros, or a tool that reads the headers, for the fields.** The first are hard to debug, the second is a project of its own.
- **Scenes in JSON.** Git would show and merge them. Binary is smaller, faster to read, and the same as our other files; the tool of section 5
  gives back part of what is lost.
- **The game compiled into the editor.** No DLL, no reloading to write, but the editor is closed at each change of the code.
- **Play in another process**, as Godot. A crash of the game would not close the editor, but nothing could be inspected while it runs.
- **The log always in `%LOCALAPPDATA%`.** Always writable, but hard to find, for the editor and for a zip extracted anywhere.
- **A scripting language**, reloaded without a DLL. Another large subject. `describe` would serve it too.

## Consequences

- A scene can be made without C++, and the same description gives the Inspector, the files, the undo and the reloading.
- Games get an interface: menus, scores.
- **It is long**: the first panel comes at step 10. Steps 1 to 5 are useful to the engine even without an editor.
- Every new component must be described, or it can be neither saved nor edited.
- When something fails for a player, there is a file to ask for.
- The engine is built in two forms, which the CI must both check.
- The rules for the code of a game are stricter: no global state that must survive a reload, no thread left running, nothing done in `onEnable` that
  should wait for Play.
- To watch: the number of exported symbols, the time to reload, and the size of the `UI` module, which tends to grow without end.
