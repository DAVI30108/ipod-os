# Architecture (provisional)

This document describes a possible separation of responsibilities. It is not a commitment to a specific language, operating system, bootloader, or hardware API.

## Layers

```text
+--------------------------------------+
|             User Interface           |
|       screens, widgets, themes       |
+--------------------------------------+
|          Navigation / State          |
|   menus, focus, input interpretation |
+--------------------------------------+
|            Application               |
|   library, playlists, settings       |
+--------------------------------------+
|          Platform Services           |
| display | input | storage | audio    |
+--------------------------------------+
|          Hardware / Runtime          |
|   device-specific interfaces         |
+--------------------------------------+
```

## Proposed modules

- **core/** — application lifecycle, shared types, configuration and error handling.
- **ui/** — screen composition, rendering abstractions, typography and themes.
- **navigation/** — menu hierarchy, focus movement, click-wheel interpretation and button actions.
- **audio/** — playback state and audio abstractions; no device backend until researched.
- **storage/** — library metadata and persistence abstractions.
- **drivers/** — hardware-specific code, isolated behind interfaces and added only when supported by evidence.
- **platform/** — host simulator and, if feasible, device runtime integration.

## Design constraints

- UI code should not directly perform raw storage or hardware operations.
- Navigation should be testable with simulated input events.
- Audio and storage backends should be replaceable.
- The host simulator should not pretend to validate device-specific behavior.
- Hardware-specific code must state the exact model/revision it supports.
- Errors and unsupported features should be visible rather than silently ignored.

## Early implementation direction

Begin with a host-side prototype on Linux Mint. Select the language and rendering approach after comparing project requirements, toolchain availability, memory constraints, and upstream ecosystem support.

## Architecture decision records

Significant choices belong in [DECISIONS.md](DECISIONS.md), including alternatives considered, evidence, trade-offs, and the date of the decision.


## Host prototype boundary

The first executable increment follows [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md). Its layers are:

```text
Keyboard adapter ─┐
                  ├─> Logical input events -> Navigation controller -> Application state
Future device adapter (not implemented) ┘                                  |
                                                                           v
Screen models -> Renderer interface -> Host renderer (window/canvas)
```

- The navigation controller receives semantic events such as `Scroll(delta)`, `SelectPressed`, `BackPressed` and `MenuPressed`; it does not receive raw keyboard keys.
- The host keyboard adapter translates keys into those events. It is not a hardware driver.
- The renderer consumes screen state or draw data and cannot mutate navigation state.
- The initial logical canvas is 320 × 240, based on Apple's specification for the intended 120 GB model. The physical unit and revision remain unverified.
- The host renderer is a development tool. It does not emulate the iPod LCD controller, SoC, memory, audio hardware, storage or boot process.
- The first increment uses demonstration data and no real audio playback.

## Upstream-informed constraints

Rockbox demonstrates target-specific drivers and logical button codes; its Click Wheel driver handles circular position, direction, velocity and acceleration. RepriseOS demonstrates that memory budgets, cache/read-ahead, library import and boot integration are substantial platform concerns. These are architectural lessons, not code dependencies. See [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).

The language, graphics library and future device runtime remain undecided. A small host build spike must establish the first two; device runtime decisions require hardware evidence.
