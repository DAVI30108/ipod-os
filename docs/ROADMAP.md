# Roadmap

The roadmap is deliberately evidence-driven. Dates are not promised; phases advance when their exit criteria are met. The mandatory workflow, status labels, progress-percentage rules and conversation handoff are defined in [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Phase 0 — Repository and research baseline

- [x] Create project repository and license.
- [x] Add initial project documentation and contribution guidelines.
- [x] Review the owner's Pulso360 and CineVerse repositories and record the findings in [REFERENCE_AUDIT.md](REFERENCE_AUDIT.md).
- [ ] Purchase/obtain the target iPod, then confirm exact model number and revision. (The owner has not purchased the device yet.)
- [x] Gather reliable public hardware references; see [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).
- [x] Review Rockbox and RepriseOS scope, supported hardware, architecture and top-level license.
- [x] Document upstream recovery claims and the fact that no recovery path has been verified on the not-yet-purchased unit.
- [x] Specify the first host prototype in [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md).
- [ ] Purchase/obtain the target iPod, then confirm exact model number, board revision and physical condition.

**Research sub-block:** 4/4 documentation/research deliverables complete. This does not complete hardware identification or the entire Phase 0.

**Exit criteria:** research boundaries and host prototype specification are documented. Exact unit identification and device-specific recovery remain blocked until the iPod is acquired; no physical-device write operations are required.

## Phase 1 — Host-side interface prototype

- [ ] Run a small toolchain spike and choose language and UI/rendering approach.
- [ ] Create a reproducible Linux build and run workflow.
- [ ] Implement the logical input event model defined in [HOST_PROTOTYPE_SPEC.md](HOST_PROTOTYPE_SPEC.md), independent of keyboard or physical Click Wheel APIs.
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

**Do not start firmware replacement or device writes.** The upstream research and host prototype specification are documented. The next block is a toolchain proof-of-concept on Linux Mint, followed by implementation of logical input events and navigation. Device identification remains pending until the iPod is purchased.
