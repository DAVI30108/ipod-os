# iPod OS

An open-source research and development project exploring an alternative software experience for the Apple iPod Classic, with an initial focus on the 120 GB model reported by the project owner.

> **Project status: pre-development / hardware research.** This repository is a planning and experimentation workspace. It does not yet contain a bootable operating system, device firmware, or a tested installer.

## Goals

- Understand the target iPod hardware and its constraints before choosing an implementation strategy.
- Prototype a clear, responsive interface inspired by the iPod's click-wheel interaction model.
- Investigate what can realistically be replaced, extended, or reused in the original software stack.
- Preserve the device's original functionality wherever practical.
- Keep development reproducible, documented, and reversible.

## Non-goals for the first milestone

- Flashing or replacing firmware on a physical iPod.
- Claiming compatibility with every iPod Classic revision.
- Distributing Apple firmware, proprietary assets, or copyrighted media.
- Promising full audio playback, database compatibility, or hardware-driver support before those features are demonstrated.

## Target hardware

The first target is an Apple iPod Classic reported as **120 GB**. Capacity alone is not enough to identify the exact board and revision. The exact model number, hardware revision, storage type, display, click wheel, and boot/recovery behavior must be recorded before device-specific work begins.

See [Hardware notes](docs/HARDWARE.md). The owner has not purchased the device yet; hardware-specific inspection and testing are therefore pending. The current upstream research is documented in [UPSTREAM_RESEARCH.md](docs/UPSTREAM_RESEARCH.md).

## Development approach

1. **Identify the hardware** — collect model and revision information and establish a safe recovery plan.
2. **Study existing work** — review Rockbox, RepriseOS and other relevant open-source projects, their licenses, supported devices, and technical limitations. See [upstream research](docs/UPSTREAM_RESEARCH.md).
3. **Build a host-side prototype** — develop and test navigation and interface behavior on Linux before connecting to the iPod.
4. **Validate feasibility** — investigate boot chain, CPU, memory, display, input, storage, and audio paths using documented evidence.
5. **Integrate incrementally** — only after the target and recovery process are understood.
6. **Test and document** — record exact hardware, steps, results, and known limitations.

## Repository map

| Path | Purpose |
| --- | --- |
| `docs/` | Project plan, hardware research, architecture, decisions, testing, and reference audit |
| `src/` | Future source code, separated by responsibility |
| `assets/` | Original project artwork, icons and themes |
| `tests/` | Automated and manual test plans |
| `tools/` | Safe host-side development utilities (when needed) |

## Project status and continuity

Read [PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before planning or changing the project. It defines the development methodology, status labels, evidence-based progress reporting, validation rules and handoff procedure for future conversations. The first Linux prototype is specified in [HOST_PROTOTYPE_SPEC.md](docs/HOST_PROTOTYPE_SPEC.md).

## Related project research

The findings from reviewing the owner's Pulso360 and CineVerse repositories are recorded in [Reference audit](docs/REFERENCE_AUDIT.md). Pulso360 is an architectural reference only; its code is not being imported. CineVerse is not currently a core technical dependency.

## Current development environment

The planned development environment is **Linux Mint**. Toolchain and language choices are intentionally not fixed yet; they will be selected after the hardware and existing-project research.

## Safety and data protection

Do not use this project to write to, repartition, restore, or flash a physical iPod during the planning stage. Keep a verified backup of any device data before future experiments. Never test an unverified image or boot component on the only working device. All device-level instructions must include the exact supported model and a recovery procedure.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [the roadmap](docs/ROADMAP.md) before opening a change. Early contributions should focus on research, reproducible observations, documentation, and host-side prototypes.

## License

This project is released under the MIT License. See [LICENSE](LICENSE). This license applies to original project contributions; it does not grant rights to Apple's trademarks, firmware, or other third-party material.
