# Decision log

This file records decisions that affect the direction of iPod OS. New decisions should include context, alternatives, consequences, and date.

## D-001 — Start with research and a host prototype

- **Status:** Accepted
- **Date:** 2027-01-01
- **Decision:** Begin with hardware identification, upstream-project research, and a host-side UI prototype before attempting device integration.
- **Context:** The exact hardware revision and boot/recovery constraints have not yet been verified.
- **Alternatives considered:** Start by modifying firmware; start with a device-specific driver; build a host prototype first.
- **Reasoning:** A host prototype is reversible, easier to test, and allows interface and navigation work to progress without risking the physical device.
- **Consequences:** Initial code will not run on the iPod. Device-specific implementation is postponed until feasibility is established.

## D-002 — Keep implementation language undecided

- **Status:** Accepted
- **Date:** 2027-01-01
- **Decision:** Do not select a programming language or graphics library yet.
- **Context:** The host prototype and possible target runtime may have different constraints.
- **Reasoning:** Choosing too early could create unnecessary rewrites or imply compatibility that has not been demonstrated.
- **Consequences:** Phase 1 begins with a short toolchain comparison and a documented choice.

## D-003 — Use Pulso360 as an architectural reference, not a code dependency

- **Status:** Accepted
- **Date:** 2027-01-01
- **Decision:** Use the patterns identified in the Pulso360/CineVerse audit to guide an independently implemented host prototype. Do not copy or import code from either repository as part of this decision.
- **Context:** Pulso360 demonstrates useful separation between screen models, layouts, draw commands, navigation, playback, library, and platform output. CineVerse currently contains a basic Next.js starter screen rather than a mature media interface.
- **Reasoning:** The Pulso360 architecture is relevant, but its Xbox-specific layouts and platform output are not directly applicable to the iPod. Its code reuse permissions also need to be clarified before any copying. The iPod's display and Click Wheel require a distinct interaction design.
- **Consequences:** The first prototype will define logical input events, menu/navigation state, screen models, a compact layout, and a host renderer. Device audio/storage/driver work remains deferred until hardware research establishes feasibility.
- **Reference:** [Reference audit](REFERENCE_AUDIT.md).


## D-004 — Adopt an explicit project status and handoff process

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision:** Use [PROJECT_STATUS.md](PROJECT_STATUS.md) as the operational status and continuity document for iPod OS.
- **Context:** The project may span multiple conversations and must distinguish planning, implementation, host validation and eventual device validation. The target iPod has not yet been purchased.
- **Reasoning:** A maintained handoff, explicit status labels, measurable phase progress and mandatory live-repository audits reduce duplicated work and prevent unsupported compatibility claims.
- **Consequences:** Every substantial work block must reconcile the status file with the live repository, update relevant documentation and report only evidence-backed progress. No overall completion percentage will be published; bounded workstream percentages must state their denominator and scope.


## D-005 — Define the first deliverable as a host-side navigation prototype

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision:** The first executable deliverable will be a Linux host application with a 320 × 240 logical canvas, keyboard-to-logical-event adapter, deterministic menu navigation, demo data and automated navigation tests.
- **Context:** The iPod has not been purchased. Apple documents the intended 120 GB model with a 320 × 240 display and Click Wheel, but the physical unit and revision remain unverified.
- **Alternatives considered:** Start device drivers; start a bootloader/firmware experiment; implement the UI directly against keyboard events; create a host prototype with a hardware-independent event model.
- **Reasoning:** A host prototype is reversible and lets the project validate interaction and architecture before hardware access. Logical events keep the navigation core independent from keyboard APIs and any future physical input adapter.
- **Consequences:** The host application is not an OS, firmware, hardware emulator or proof of iPod compatibility. The language and rendering backend remain open pending a small build/toolchain spike.
- **References:** [Upstream research](UPSTREAM_RESEARCH.md), [host prototype specification](HOST_PROTOTYPE_SPEC.md), Apple 120 GB specifications.

## D-006 — Do not choose the eventual device execution path yet

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision:** Do not commit to a RepriseOS extension, Rockbox-based firmware, or fully independent firmware until the exact unit is acquired and the technical constraints are reviewed.
- **Context:** Rockbox and RepriseOS solve different problems. RepriseOS extends Apple's firmware; Rockbox is an alternative firmware with its own target-specific implementation. The target unit is not yet available for inspection.
- **Reasoning:** Each path has different boot, memory, driver, licensing and recovery constraints. A premature choice would create architectural coupling and potentially misleading compatibility claims.
- **Consequences:** Study upstream architecture and licenses, but implement the first host prototype independently. Revisit this decision after exact hardware identification and a documented feasibility proposal.
- **Reference:** [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).
