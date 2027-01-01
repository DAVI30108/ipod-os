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
