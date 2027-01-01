# Audit of related projects: Pulso360 and CineVerse

**Date:** 2027-01-01  
**Scope:** Read-only review of the public repositories and the current `ipod-os` tree.  
**Purpose:** Identify reusable engineering ideas without assuming code, APIs, or hardware compatibility can be transferred.

## Executive summary

- **Pulso360 is the strongest engineering reference.** Its separation of screen models, logical layouts, draw commands, navigation, playback, library, storage, and platform-specific rendering maps well to the planned iPod OS boundaries.
- **CineVerse is currently a weak technical reference.** The inspected app page is still the default Next.js starter page. Its current code does not provide a mature media UI or reusable player architecture.
- **iPod OS is still a documentation scaffold.** Its module folders contain README placeholders rather than implementation files. The audit therefore compares intended responsibilities, not existing working code.
- **No code should be copied from Pulso360 until its licensing status and third-party dependencies are clarified.** Architectural study and independently written implementations are the safe default.

## What was inspected

### iPod OS
- Root repository listing and README.
- `docs/ARCHITECTURE.md`, `DECISIONS.md`, `HARDWARE.md`, `PROJECT.md`, `ROADMAP.md`, and `TESTING.md`.
- `src/README.md` and the README placeholders under `src/audio`, `core`, `drivers`, `navigation`, `platform`, `storage`, and `ui`.
- `tests/README.md` and `tools/README.md`.

### Pulso360
- Repository README and project structure.
- Design-system notes.
- UI layout implementation and home-screen model.
- Available architecture, renderer, and technical research notes.

### CineVerse
- Repository README and package configuration.
- Current app page and global stylesheet.
- Available source and public directory listings.

This is a targeted repository audit, not a full line-by-line security, license, or build audit.

## Findings from Pulso360

### 1. Portable UI pipeline — high value

Pulso360 documents a pipeline that turns screen models and logical layouts into ordered draw-command frames. The command vocabulary includes panels, focus outlines, text, artwork placeholders, and progress bars. A platform renderer then translates those commands into graphics operations.

**iPod OS application:** adopt the same *separation of concerns*, not the Xbox-specific renderer. The host prototype should produce a platform-neutral screen description; a Linux renderer can display it during development. A future iPod renderer would be a separate implementation and only exist if hardware research proves it feasible.

**Important adaptation:** Pulso360 targets a 16:9 television. Its sidebar, large cards, persistent bottom bar, safe-area fractions, and spatial layout must not be copied literally. The iPod Classic has a much smaller display and a Click Wheel; its interface should be compact, hierarchical, and optimized for rotary navigation.

### 2. Screen models separated from layout — high value

The inspected `home_screen.cpp` builds a screen model from navigation, playback queue, library, and source-folder state. The layout code separately calculates geometry from screen dimensions.

**iPod OS application:** keep content/state separate from visual placement. For example, a menu model should describe its title, items, selected item, and actions; a layout layer should decide how those items fit the iPod display.

### 3. Controller-first navigation — very high value

Pulso360's design notes require every action to be reachable without a mouse and predictable focus order/wrap behavior.

**iPod OS application:** make input device-independent. Define logical events such as wheel movement, select, menu/back, play/pause, previous, next, and hold-state changes. The Linux prototype can generate these events from keyboard controls; a real Click Wheel adapter must be added only after its interface is verified.

### 4. Audio pipeline — high conceptual value, hardware-dependent

Pulso360 separates playback state, queue operations, decoding, buffering, and output. Its project notes describe progressive WAV reading, an MP3 decoder adapter, and a circular audio buffer.

**iPod OS application:** preserve these boundaries in the design. Do not transplant the Xbox audio output or assume its decoder/buffer implementation fits the iPod. Codec availability, memory budget, audio hardware, scheduling, and output APIs remain unverified for the target iPod.

### 5. Music library and metadata — high value

Pulso360's library concepts include tracks, artists, albums, playlists, metadata scanning, search, and persistence.

**iPod OS application:** these are useful domain concepts for the future library model. First define platform-neutral data structures and test them with sample metadata on Linux. Do not assume compatibility with Apple's on-device database or file layout.

### 6. Testing — high value

Pulso360 tests individual components such as decoding, buffers, playback, and filesystem behavior.

**iPod OS application:** add tests early for menu state, input mapping, focus movement, screen transitions, metadata parsing, queue behavior, and error cases. Host tests prove host behavior only; they do not prove device compatibility.

### 7. Visual language — optional inspiration only

Pulso360's design system uses dark surfaces, green focus/active states, artwork-led cards, and a persistent player bar.

**iPod OS application:** this can be considered as a visual direction, but it is not a technical dependency or a fixed design decision. The iPod display size, readability, contrast, and one-handed Click Wheel interaction should determine the final design.

## Findings from CineVerse

The inspected `src/app/page.tsx` is the default Next.js starter screen, and `globals.css` contains basic theme variables and global styling. The current repository does not expose a mature media-library, playback, navigation, or design-system implementation in the inspected files.

**Decision:** do not import CineVerse code or add a dependency on React/Next.js to iPod OS. It may be used later as a lightweight visual experimentation reference if a browser mock-up is useful, but it is not needed for the first native host prototype.

## Capability mapping

| Capability | Current iPod OS status | Reference | Recommendation |
| --- | --- | --- | --- |
| Screen model separate from layout | Architecture intent only | Pulso360 | Specify and implement in host prototype |
| Platform-neutral draw commands | Not documented in detail | Pulso360 | Add as a proposed UI boundary |
| Click Wheel input abstraction | Planned, no code | Pulso360 controller-first principles | Define logical input events and simulator mapping |
| Menu hierarchy and focus | Planned, no code | Pulso360 navigation | First implementation priority |
| Library / artists / albums / playlists | Planned only | Pulso360 | Define domain model after hardware and file-format research |
| Playback queue and state | Planned only | Pulso360 | Define host-testable state model |
| Decoder / audio buffer / output | No implementation | Pulso360 | Keep separate; defer device backend pending research |
| Storage and metadata persistence | Planned only | Pulso360 | Prototype against sample files, read-only to device |
| Linux host simulator | Planned only | Pulso360 separation principles | Build first |
| Hardware drivers | Placeholder only | Neither | Wait for verified model-specific evidence |
| Automated tests | Test plan only | Pulso360 testing approach | Add unit tests with the first navigation code |
| Browser UI framework | Not selected | CineVerse | Not recommended for the core prototype |

## Recommended architecture refinements

1. **Input layer:** translate physical or simulated input into logical events. The navigation system must not depend on keyboard or Click Wheel hardware APIs.
2. **Navigation/state layer:** own menu stack, selected item, focus, back behavior, and action dispatch.
3. **Application/domain layer:** own library models, playlists, playback state, and settings without depending on rendering.
4. **UI presentation layer:** convert application state into screen models and compact layouts.
5. **Rendering interface:** expose a small platform-neutral set of drawing operations. Implement the Linux renderer first.
6. **Platform adapters:** keep host input, host filesystem, host audio, and any future device interfaces separate.
7. **Tests:** validate pure logic on Linux before connecting any physical device.

This is a proposed refinement, not proof that the target iPod can run the same architecture or code.

## Licensing and provenance

- The iPod OS repository's MIT license applies to original iPod OS contributions; it does not automatically license code from other repositories.
- The inspected Pulso360 materials did not establish a clear license grant for reuse. Treat its source as reference-only until the owner adds or confirms an explicit license and audits third-party dependencies.
- CineVerse's license and dependency terms must also be checked before any code reuse.
- Do not copy Apple firmware, proprietary assets, private device dumps, or copyrighted media into this repository.

## Recommended next actions

### Immediate
1. Confirm the exact iPod model number and software version without publishing serial numbers.
2. Record the host development environment and choose a minimal build/toolchain for the Linux prototype.
3. Write a small navigation specification: menu stack, wheel movement, select, back, playback shortcuts, and edge/wrap behavior.
4. Implement a host-only menu simulator and unit tests before adding audio or storage code.

### After navigation works
5. Add screen models and a compact iPod-sized layout.
6. Add a renderer interface and Linux implementation.
7. Prototype library metadata and playback state using sample files on the host.
8. Revisit device feasibility only after Rockbox/RepriseOS research and exact hardware identification.

## Conclusion

Pulso360 contributes valuable architectural patterns, especially the portable UI pipeline, input-independent interaction design, separation of playback/decoding/output, and component-level testing. CineVerse currently contributes little beyond basic web styling scaffolding. The best outcome is to transfer the *ideas* into a small, independently implemented, Click Wheel-first host prototype—not to merge the projects or copy their code.
