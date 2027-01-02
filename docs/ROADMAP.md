# Roadmap

The roadmap is deliberately evidence-driven. Dates are not promised; phases advance when their exit criteria are met. The mandatory workflow, status labels, progress-percentage rules and conversation handoff are defined in [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Phase 0 — Repository and research baseline

- [x] Create project repository and license.
- [x] Add initial project documentation and contribution guidelines.
- [x] Review the owner's Pulso360 and CineVerse repositories and record the findings in [REFERENCE_AUDIT.md](REFERENCE_AUDIT.md).
- [ ] Purchase/obtain the target iPod, then confirm exact model number and revision. (The owner has not purchased the device yet.)
- [ ] Gather reliable hardware references.
- [ ] Review Rockbox and RepriseOS scope, supported hardware, architecture and licenses.
- [ ] Document backup and recovery options.

**Exit criteria:** target identity and research boundaries are documented; no physical-device write operations are required.

## Phase 1 — Host-side interface prototype

- [ ] Choose language and UI/rendering approach.
- [ ] Create a Linux build and run workflow.
- [ ] Define logical input events independent of keyboard or physical Click Wheel APIs.
- [ ] Implement a deterministic menu stack, focus/selection behavior, and back/select actions.
- [ ] Build a compact iPod-sized screen model and layout.
- [ ] Add a platform-neutral rendering interface and Linux host renderer.
- [ ] Add automated navigation and state-transition tests.
- [ ] Document what the simulator does not emulate.

**Exit criteria:** a reproducible prototype runs on Linux and its navigation behavior is covered by tests. The prototype must not claim to emulate unverified iPod hardware.

## Phase 2 — Feasibility and platform study

- [ ] Confirm CPU, RAM, display, input, storage and audio characteristics.
- [ ] Study boot and recovery constraints for the exact revision.
- [ ] Determine whether an independent runtime is feasible.
- [ ] Compare extension, alternative firmware and full replacement approaches.
- [ ] Record licensing and distribution implications.

**Exit criteria:** a reviewed technical proposal explains the feasible path and its risks.

## Phase 3 — Platform integration

- [ ] Define a device abstraction layer.
- [ ] Implement only interfaces supported by verified documentation or safe tests.
- [ ] Establish a recovery procedure before any write-capable experiment.
- [ ] Add model-specific compatibility checks.
- [ ] Test incrementally on appropriate hardware.

**Exit criteria:** a minimal, reversible device experiment works on a specifically identified target.

## Phase 4 — Feature development

Potential features, subject to feasibility:

- [ ] Library browsing.
- [ ] Playlist browsing.
- [ ] Playback state and controls.
- [ ] Settings and device information.
- [ ] Themes and accessibility improvements.
- [ ] Robust error handling and power behavior.

## Phase 5 — Alpha and release preparation

- [ ] Publish supported model/revision matrix.
- [ ] Document installation and recovery only after validation.
- [ ] Add reproducible build instructions.
- [ ] Complete regression testing.
- [ ] Publish known limitations and release notes.

## Current priority

**Do not start firmware replacement.** The next practical task is to identify the exact device and build a host-side menu prototype.
