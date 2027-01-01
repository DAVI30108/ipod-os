# Project definition

## Summary

iPod OS is an open-source exploration of an alternative software experience for the Apple iPod Classic. The project begins with a reported 120 GB unit and aims to learn what is technically possible before committing to a firmware-replacement strategy.

The name "iPod OS" is a project name, not a claim of affiliation with or endorsement by Apple.

## Product principles

1. **Evidence before assumptions.** Distinguish verified facts, observations, and hypotheses.
2. **Preserve the device.** Prefer reversible experiments and host-side prototypes.
3. **Respect the original controls.** The click wheel and physical buttons should remain central to the interaction design.
4. **Modular architecture.** UI, navigation, media library, audio, storage, and hardware access should be separable.
5. **Open development.** Document decisions, sources, limitations, and test results.
6. **No premature promises.** A working desktop mock-up is not proof that the same code can run on the iPod.

## Intended experience

The long-term concept may include:

- A home screen and nested menus.
- Music library browsing and playback controls.
- Playlists, settings, and device information.
- Themes and accessible visual feedback.
- Reliable behavior with the original display and click wheel.

These are product goals, not implemented features.

## First milestone: research baseline

The first milestone is complete when:

- The exact target model and revision are documented.
- Relevant upstream projects and licenses have been reviewed.
- Hardware capabilities and unknowns are listed with sources.
- A safe backup and recovery strategy is documented.
- A host-side interface prototype can be built and tested without touching the iPod.

## Known unknowns

- Exact model identifier and internal hardware revision.
- Boot chain and what software components can legally and technically be replaced.
- CPU architecture, memory limits, display characteristics, and input interfaces.
- Audio codec/DAC path and available open documentation.
- Storage interface and filesystem/database compatibility.
- Whether an independent bootable system is feasible or whether an extension/alternative firmware approach is more realistic.
