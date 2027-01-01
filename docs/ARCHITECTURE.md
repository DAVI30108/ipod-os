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
