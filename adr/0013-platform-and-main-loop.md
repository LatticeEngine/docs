# ADR-0013 — Platform layer, window, input and main loop

- **Date:** 2026-12-17
- **Status:** Accepted (section 1 superseded by [ADR-0014](0014-engine-modules.md))

## Context

The engine has math, geometry, a broad phase and a scene graph (ADR-0007 to 0012), all tested, but
nothing runs: `lattice_app` writes a few log lines and exits. Nothing opens a window, nothing reads
the keyboard, and nothing calls `Scene::update` and `Scene::fixedUpdate` frame after frame.
ADR-0012 left three decisions to "the main loop's ADR": the fixed time step accumulator, the limit
on steps per frame (the "spiral of death"), and the interpolation of positions for rendering.

The project is a long-term challenge (365 sessions, filmed) to rebuild an engine in the spirit of
Unreal. Its renderer will go through a **RHI** (Render Hardware Interface, as Unreal's) with three
backends, in this order: **Direct3D**, then **Vulkan**, then **OpenGL**. The RHI gets its own ADR
(0014). This one must not tie the window to any of them:

- Direct3D and Vulkan create their swap chain from the native window (`HWND`), the window itself
  creates nothing graphic;
- OpenGL needs a context made for the window (WGL on Windows), created by the OpenGL backend.

The development machine runs Windows, and Direct3D only exists there. The developer types on an
**AZERTY** keyboard: "the key at the place of W" is Z.

What has to be decided: how the engine talks to the operating system (window, events, input,
time), how a frame is built, and how the code is split so that what can be tested without a
window is.

## Decision

### 1. Module and files

- A new module **`lattice::platform`**: headers in `src/Core/include/Platform/`, portable sources
  in `src/Core/source/Platform/`, Windows sources in `src/Core/source/Platform/Windows/`, tests in
  `tests/Platform/` (ADR-0005).
- The application and its loop live in **`lattice::core`**: `Core/Application.h`, `Core/Time.h`,
  `Core/FixedStepper.h`, tests in `tests/Core/`. `Platform/Clock.h` holds the clock.
- Everything stays in `lattice_core` for now. Splitting the engine into modules (Unreal's `Core`,
  `ApplicationCore`, `Engine`, `RHI`...) will be its own ADR, when there is enough code to split.

### 2. Our own platform layer, Win32 first

- The engine talks to the system through **its own interfaces**, as Unreal does
  (`FGenericWindow`, `FWindowsWindow`): `Window`, `Platform::pumpEvents()`, `Clock`. The rest of
  the engine never includes `<windows.h>`.
- The first and only backend for now is **native Win32**, with no window library. Other platforms
  (Linux for Vulkan) will be other implementations of the same interfaces.
- The process is **per-monitor DPI aware (v2)**. Sizes are in **physical pixels** (what the swap
  chain needs); `window.dpiScale()` gives the ratio for the UI.

### 3. The window

```cpp
struct WindowDesc {
    std::string title = "Lattice";
    std::uint32_t width = 1280, height = 720;   // client area, physical pixels
    bool resizable = true;
};

class Window {
public:
    static std::unique_ptr<Window> create(const WindowDesc& desc);
    virtual ~Window() = default;

    virtual std::uint32_t width() const = 0;    // client area
    virtual std::uint32_t height() const = 0;
    virtual float dpiScale() const = 0;
    virtual bool isMinimized() const = 0;
    virtual bool hasFocus() const = 0;
    virtual void setTitle(std::string_view title) = 0;
    virtual NativeWindowHandle nativeHandle() const = 0;   // { void* hwnd; void* hinstance; } on Windows
};
```

- The window **creates no graphics context and no swap chain**: the RHI backend does, from
  `nativeHandle()`. Closing the window does not destroy it: it sends `WindowClosed`, and the
  application decides.
- One window for now. Several (an editor with docked panels in separate windows) later.

### 4. Events: a queue, read once per frame

- `Platform::pumpEvents()` empties the system message queue (`PeekMessage`) and turns what matters
  into **engine events**, appended to a `std::vector<Event>`:
  - window: `WindowClosed`, `WindowResized{width, height}`, `WindowFocusChanged{focused}`,
    `WindowMinimized`, `WindowRestored`, `DpiChanged{scale}`;
  - keyboard: `KeyPressed{key, repeat}`, `KeyReleased{key}`, `TextInput{codepoint}` (UTF-32);
  - mouse: `MouseMoved{x, y}`, `MouseButtonPressed{button}`, `MouseButtonReleased{button}`,
    `MouseWheel{delta}`.
- `Event` is a **`std::variant`** of these structs: no allocation per event, no inheritance, and
  `std::visit` makes the compiler check that a handler covers every type it claims to.
- The application reads the list after `pumpEvents()`; it is cleared at the next call. **Nothing
  calls engine code from inside the window procedure**: the Win32 callback only fills the list.
- The Win32 **modal loop** (dragging or resizing the window) blocks `pumpEvents()` until the mouse
  is released: the game freezes during the drag. Accepted for now; rendering during a resize will
  come with the RHI if it matters (it needs a timer or a separate thread).

### 5. Input: state built from the events

```cpp
class Input {
public:
    void beginFrame();                 // "this frame" flags cleared, mouse delta reset
    void apply(const Event& event);    // called for each event of the frame

    bool isKeyDown(Key key) const;     // held now
    bool wasKeyPressed(Key key) const; // went down during this frame (repeats excluded)
    bool wasKeyReleased(Key key) const;
    bool isMouseButtonDown(MouseButton button) const; // + wasPressed / wasReleased
    math::Vec2 mousePosition() const;  // client area, pixels, origin at the top left
    math::Vec2 mouseDelta() const;     // since the previous frame
    float wheelDelta() const;          // notches this frame
};
```

- **`Key` names a physical position, not a character** (scan codes, as USB HID): `Key::W` is
  "the key at the place of W on a QWERTY keyboard", which is **Z on AZERTY**. A game written with
  WASD works with ZQSD on a French keyboard, with no setting. To show the name of a key to the
  player ("press Z"), `keyName(Key)` asks the system for the current layout.
- **Text** (a name to type, a chat) does not go through `Key`: it comes from `TextInput`, which
  handles layouts, dead keys (^ then e gives ê) and accents.
- **Losing the focus releases every key and button** (`KeyReleased` sent for each one held):
  otherwise a key held during an Alt+Tab stays down forever.
- `Input` is **pure**: it knows nothing of Win32 and is tested by feeding it events.
- **Within a frame**, the state does not change: every `fixedUpdate` step and the `update` of a
  frame see the same `Input`. `wasKeyPressed` is therefore true during **all** the fixed steps of
  the frame: code that must act once per press does it in `update`, or checks it itself.
- Raw mouse input (`WM_INPUT`, for a first-person camera at high sensitivity) and gamepads come
  later, in the same `Input`.
- Access: `Application::input()`. No global yet; a component reaches it through the application
  when it needs to (to be revisited with the editor and play-in-editor).

### 6. Time

- `Clock` reads `std::chrono::steady_clock` (built on `QueryPerformanceCounter` with MSVC):
  `tick()` returns the seconds since the previous tick (or since the clock was created), as a
  `double`; `elapsed()` the seconds since it was created, without ticking; `reset()` starts both
  again from now.
- **`deltaTime` is clamped** to `maxFrameTime` (0.25 s): after a breakpoint, a drag of the window
  or a slow loading, the game does not jump a whole second ahead.
- `Time`, read-only for the game:

  | Field | Meaning |
  |---|---|
  | `deltaTime` | duration of this frame, clamped, in seconds (`float`) |
  | `fixedDeltaTime` | the fixed step |
  | `elapsed` | time since the start, `double` (a `float` loses the milliseconds after a few hours) |
  | `frameCount` | frames since the start |
  | `fixedAlpha` | position between the last two fixed steps, in [0, 1), for interpolation |

- A time scale (slow motion, pause) comes later; it will multiply `deltaTime` and the accumulator.

### 7. The frame: a fixed step accumulator ("Fix Your Timestep!", Glenn Fiedler)

The arithmetic is a **pure class**, `FixedStepper`, tested without a window:

```cpp
class FixedStepper {
public:
    FixedStepper(double step, int maxStepsPerFrame);   // step > 0, maxStepsPerFrame >= 1
    int advance(double deltaTime);     // adds to the accumulator, returns the steps to run
    double alpha() const;              // accumulator / step, in [0, 1)
    double accumulator() const;        // seconds waiting for the next step
    double droppedTime() const;        // seconds dropped by the last advance (0 if none)
    void reset();                      // empty accumulator (after a loading, a pause)
    double step() const;  int maxStepsPerFrame() const;
};
```

- `advance` adds `deltaTime` to the accumulator and returns how many whole steps fit in it,
  removing them. **At most `maxStepsPerFrame`** (5 by default): if the machine cannot keep up,
  running more steps makes the next frame even slower — the "spiral of death". Beyond the limit,
  the time left is **dropped** (the accumulator keeps less than one step): the game slows down
  instead of freezing. The accumulator keeps the part of the last step that had begun
  (`fmod(accumulator, step)`), so that `alpha()` stays meaningful; the rest is `droppedTime()`.
  A negative `deltaTime` counts as 0. The application logs a warning when time is dropped, once
  per second at most: `FixedStepper` itself does not log.
- `alpha()` is what remains, as a fraction of a step: the renderer will draw objects at
  `previous + alpha * (current - previous)`. This ADR only computes it; keeping previous
  transforms and interpolating belongs to the renderer's ADR.
- Default step: **1/50 s** (Unity's default). A setting of the application.

One frame of `Application::run()`:

1. `Platform::pumpEvents()`; `input.beginFrame()`, then `input.apply(event)` for each event, and
   the application's own reactions (`WindowClosed` → quit, `WindowResized` → later, the swap chain).
2. `deltaTime = min(clock.tick(), maxFrameTime)`; `Time` updated.
3. `n = stepper.advance(deltaTime)`, then `scene.fixedUpdate(fixedDeltaTime)` **n times**.
4. `scene.update(deltaTime)`.
5. `onRender(alpha)`: empty for now; the RHI's ADR fills it (and the swap chain's present, with
   vertical sync, will pace the loop).
6. Until the RHI paces it, an optional **frame limiter** (`targetFrameRate`, 0 = none) sleeps the
   rest of the frame, so that an empty window does not use a whole core.

A **minimized** window keeps updating the game (a network game must not stop) but skips step 5.

### 8. `Application`

```cpp
struct ApplicationDesc {
    WindowDesc window;
    double fixedTimeStep = 1.0 / 50.0;
    int maxFixedStepsPerFrame = 5;
    double maxFrameTime = 0.25;
    int targetFrameRate = 0;
};

class Application {
public:
    explicit Application(const ApplicationDesc& desc);
    virtual ~Application();
    int run();                       // the loop; returns the exit code
    void requestQuit();              // the loop ends after the current frame

    Window& window();  const Input& input() const;  const Time& time() const;
    scene::Scene& scene();

protected:
    virtual void onStartup() {}      // after the window and the scene exist: build the level
    virtual void onShutdown() {}     // before they are destroyed
    virtual void onEvent(const Event&) {}
    virtual void onRender(float alpha) {}
};
```

- The sandbox derives from it: `class SandboxApp : public lattice::core::Application`, and its
  `main` is three lines (create, `run()`, return). **No hidden `main`** behind a macro (as
  `CreateApplication` in some engines): the entry point stays visible and debuggable.
- One scene for now, owned by the application. Loading and switching levels: a later ADR.
- The program keeps the **console subsystem** (`main`, not `WinMain`) during development, for the
  logs. A shipping build can switch later.

### 9. Threading

Everything runs on the **main thread**: Win32 delivers a window's messages to the thread that
created it, and the scene is single-threaded (ADR-0012, section 11). A render thread (Unreal has
one) and a job system will be their own ADRs.

### 10. Order of implementation

1. `Clock`, `Time`, `FixedStepper`: pure, tested.
2. `Event`, `Key`, `MouseButton`, `Input`: pure, tested by feeding events (focus loss, repeats,
   frame flags, mouse delta).
3. The Win32 `Window` and `Platform::pumpEvents()`: scan codes to `Key`, `TextInput` with
   surrogate pairs, DPI, focus, minimize. Tested by a smoke test (create a hidden window, pump,
   destroy) and by hand in the sandbox.
4. `Application::run()` and the sandbox: a window that runs a scene, the title showing the frame
   rate and the fixed steps per frame.

Each step: tests first, then the code, then a Debug and Release run.

## Alternatives considered

- **GLFW** — small and proven, and it works with Direct3D (`GLFW_NO_API`, `glfwGetWin32Window`).
  But it hides the message loop the series wants to show, its key codes are characters of the US
  layout (not positions), its DPI and modal-loop behaviour are not ours to change, and it adds a
  dependency for what a few hundred lines of Win32 do.
- **SDL3** — complete (gamepads, audio, every platform) and a good choice for shipping a game;
  too much hidden for an engine whose platform layer is part of what is being built.
- **Win32 calls scattered in the engine** — fastest to write, but the Vulkan backend on Linux, or
  any second platform, would mean finding them all.
- **Callbacks for events** (the window calls the engine) — the engine would run inside the
  window procedure, in the middle of the system's own call stack, at moments the loop does not
  choose. A queue read once per frame keeps the order of a frame fixed.
- **Virtual-key codes** (`VK_*`) — they follow the layout: WASD would become something else on
  AZERTY, and some keys have no code on some layouts.
- **Variable time step only** — simplest, but physics then depends on the frame rate (tunnelling
  on slow frames, different results on different machines).
- **Fixed step only, lockstep with rendering** — simple and deterministic, but the game slows down
  with the frame rate and cannot use a 144 Hz screen.

## Consequences

- `lattice_app` opens a window and runs a scene: from here on, every system can be seen working,
  and each video can show something on screen.
- The RHI's ADR can start from a window that only offers a handle, a size and resize events, the
  same for its three backends.
- Games written with WASD work on AZERTY keyboards; showing key names needs `keyName()`.
- The loop's arithmetic and the input state are tested without a window; the Win32 part is tested
  by a smoke test and by hand.
- The game freezes while the window is dragged or resized (Win32 modal loop).
- A second platform means a second implementation of `Window`, `pumpEvents` and the scan code
  table.
- To decide later, in other ADRs: the RHI (0014) and the swap chain, interpolation in the renderer,
  raw mouse input and gamepads, a time scale, several windows, the engine's modules, a render
  thread, level loading.

## Amendment — 2026-12-18: details of step 2 (`Event`, `Key`, `MouseButton`, `Input`)

Written with the tests of step 2 (`tests/Platform/EventTests.cpp`, `InputTests.cpp`).

**Files.** Step 2 creates the **Platform** module (ADR-0014): `src/Runtime/Platform/`, namespace
`lattice::platform`, headers `Platform/Key.h`, `Platform/MouseButton.h`, `Platform/Event.h` (which
includes the two others) and `Platform/Input.h`; tests in `tests/Platform/`.

**`Key`** is an `enum class` on `std::uint16_t`. `Key::Unknown` is 0 (a scan code with no
`Key`), `Key::Count` is last (the size of a state array). The values in between are positions,
named after the US QWERTY layout: letters, digits, F1 to F12, arrows, Escape, Enter, Tab,
Backspace, Space, left and right Shift, Control and Alt, and the editing keys. The full list is
the code's; the tests use `A`, `D`, `S`, `W`, `Space`, `Escape` and `LeftShift`.

**`MouseButton`**: `Left`, `Right`, `Middle`, `X1`, `X2`, then `Count`.

**Events**, field types: `WindowResized{std::uint32_t width, height}`,
`WindowFocusChanged{bool focused}`, `DpiChanged{float scale}`, `KeyPressed{Key key; bool repeat =
false}`, `KeyReleased{Key key}`, `TextInput{char32_t codepoint}`, `MouseMoved{float x, y}`,
`MouseButtonPressed{MouseButton button}`, `MouseButtonReleased{MouseButton button}`,
`MouseWheel{float delta}`; `WindowClosed`, `WindowMinimized` and `WindowRestored` are empty.
`Event` is trivially copyable.

**`Input`**, the rules the tests check:

- A press and a release **in the same frame** both count: the key is up, and `wasKeyPressed` and
  `wasKeyReleased` are both true. A quick tap is never lost.
- A **repeat** (`repeat = true`) keeps the key down and is never a press, even for a key that was
  not down (the window got the focus while the key was held).
- A **release of a key that is not down** is ignored: `wasKeyReleased` stays false.
- `Key::Unknown` is ignored: it is never down.
- **Losing the focus** (`WindowFocusChanged{false}`) is handled by `Input` itself: every held key
  and button goes up, with `wasKeyReleased` / `wasMouseButtonReleased` true for this frame. The
  Win32 layer does not need to send the `KeyReleased` events; if it does, they are ignored.
- **The mouse delta** is the sum of the moves of the frame. The **first** `MouseMoved` (after the
  construction, or after a focus loss) only sets the position: the cursor's previous position is
  unknown, and a delta from (0, 0) would jerk the camera.
- `wheelDelta` is the sum of the frame's `MouseWheel` deltas.
- Every other event (window, DPI, `TextInput`) leaves `Input` unchanged: text goes to whoever reads
  the events.
- `beginFrame()` clears the "this frame" flags, the mouse delta and the wheel; held keys, held
  buttons and the mouse position stay.

## Amendment — 2026-12-18: details of step 3 (the Win32 window)

Written with the tests of step 3 (`tests/Platform/Win32InputTests.cpp`, `WindowTests.cpp`).

**Public headers** (module Platform, namespace `lattice::platform`):

- `Platform/Window.h`: `WindowDesc`, `NativeWindowHandle { void* hwnd = nullptr; void* hinstance =
  nullptr; }`, `Window` as in section 3. `WindowDesc` gains **`bool visible = true`**: the smoke
  test creates hidden windows, so that running the tests does not flash windows on screen.
  `title` is UTF-8.
- `Platform/Platform.h`: `const std::vector<Event>& pumpEvents()` (the list stays valid until the
  next call, which clears it) and `std::string keyName(Key)` (UTF-8, the name of the key in the
  current layout; empty for `Key::Unknown`).
- `Platform/Windows/Win32Input.h`, namespace `lattice::platform::win32`: the **pure** part of the
  Win32 layer, without `<windows.h>`, so that it is tested without a window:
  - `Key keyFromScanCode(std::uint16_t scanCode, bool extended) noexcept`: the scan code of
    `WM_KEYDOWN` (bits 16-23 of `lParam`) and its extended flag (bit 24) to a `Key`. Scan codes are
    **set 1** (the PC's): `0x11` is the key at the place of W, `0x48` is numpad 8 and
    `0x48` extended is the up arrow. Every `Key` but `Unknown` has exactly one scan code; anything
    else gives `Key::Unknown`. Windows quirks: `0x45` is Pause and `0x45` extended is NumLock.
  - `Utf16Decoder`, `std::optional<char32_t> feed(char16_t unit) noexcept` and `reset()`:
    `WM_CHAR` gives UTF-16 units, and a character outside the BMP (an emoji) arrives as two
    (a surrogate pair). The decoder keeps a high surrogate and returns the code point with the low
    one. A lone low surrogate is dropped; a high surrogate followed by anything but a low one is
    dropped. **Control characters** (below `0x20`, and `0x7F` to `0x9F`) give nothing: Enter,
    Backspace, Tab and Escape are keys, not text.
  - `float dpiScale(std::uint32_t dpi) noexcept`: `dpi / 96`.
  - `float wheelNotches(int delta) noexcept`: `delta / 120` (`WHEEL_DELTA`).

**Sources**: `src/Runtime/Platform/source/Platform/Windows/` (`Win32Input.cpp`, `Win32Window.cpp`,
`Win32Platform.cpp`), the only files of the engine that include `<windows.h>`.

**Tests**: `Win32InputTests.cpp` tests the pure part. `WindowTests.cpp` is the smoke test: it
creates hidden windows, reads their size and handle, pumps, and destroys them. What needs a user
(typing, focus, resizing, DPI changes) is checked by hand in the sandbox.

## Amendment — 2026-12-18: details of step 4 (`Application` and the sandbox)

Written with the tests of step 4 (`tests/Engine/ApplicationTests.cpp`).

**Module and namespace.** Section 1 put the application in `lattice::core`; ADR-0014 since split
the engine into modules and gave it its own, **Engine** (`Core`, `Scene`, `Platform` as public
dependencies: the header exposes `Window`, `Input`, `Time` and `Scene`). ADR-0005's rule "the path
follows the namespace" makes it **`lattice::engine::Application`**:
`src/Runtime/Engine/Public/include/Engine/Application.h` and
`src/Runtime/Engine/Private/source/Engine/Application.cpp`. The sandbox writes
`class SandboxApp : public lattice::engine::Application`.

**The class** is section 8's, with these precisions:

- `Application` is neither copyable nor movable (it owns the window, and `Win32Window` gave Windows
  its address).
- The constructor creates the window. **If the window cannot be created**, `window()` must not be
  called, and `run()` returns **1** at once, without calling `onStartup()` or `onShutdown()`. An
  error is logged.
- `run()`, in order: `onStartup()`; the frames until a quit is requested; `onShutdown()`; returns
  **0**. `run()` is called once per application.
- **The clock and the stepper start after `onStartup()`** (`reset()`): building the level is not
  counted as the first frame's time.
- **A frame** is section 7's: pump and apply the events (each one also passed to `onEvent`;
  `WindowClosed` calls `requestQuit()`); tick the clock, clamp to `maxFrameTime`; `advance` the
  stepper, `scene.fixedUpdate(fixedTimeStep)` that many times; `scene.update(deltaTime)`; update
  `Time`; `onRender(alpha)` unless the window is minimized; the frame limiter.
- **`requestQuit()`** ends the loop after the current frame. Called from `onStartup()`, no frame
  runs.
- **`Time`** after a frame: `frameCount` is the number of frames run, `deltaTime` that frame's
  clamped duration, `elapsed` the sum of the clamped durations (the game's time, not the wall
  clock's: a breakpoint does not move it more than `maxFrameTime`), `fixedDeltaTime` the step,
  `fixedAlpha` the stepper's `alpha()`. Before the first frame, everything is 0 but
  `fixedDeltaTime`.
- **Dropped time** (`FixedStepper::droppedTime() > 0`) logs a warning, at most once per second
  of `elapsed`.
- **The frame limiter** (`targetFrameRate > 0`) sleeps the rest of `1 / targetFrameRate` with
  `std::this_thread::sleep_for`. Windows' sleep is coarse (about 1 ms, 15 ms on old systems): the
  limiter keeps an empty window from using a whole core, it does not pace frames precisely. The
  swap chain's vertical sync will.

**The sandbox** (`src/Sandbox/`, `lattice_app`) links `Lattice::Engine`. `SandboxApp` builds a few
nodes in `onStartup()`, quits on Escape, and once per second puts in the title the frame rate and
the fixed steps per second, counted by a component of its scene (`fixedUpdate` calls). It is
where what the tests cannot see is checked by hand: typing (text and keys, AZERTY), the mouse,
focus, resizing, minimizing, moving to a screen with another scale.

**Tests.** `ApplicationTests.cpp` drives real applications with a **hidden** window: a test
subclass quits after a given number of frames (from `onRender`) and records the calls. Closing
the window is tested by posting `WM_CLOSE` to `nativeHandle().hwnd` (the test, not the engine,
includes `<windows.h>`).
