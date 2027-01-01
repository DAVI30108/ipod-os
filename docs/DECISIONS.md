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
