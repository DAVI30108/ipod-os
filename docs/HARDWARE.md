# Hardware research

## Initial target

The project owner intends to purchase an Apple iPod Classic with 120 GB capacity, but has not bought it yet. This is a target description, not an identification of a physical unit.

Apple's support documentation identifies the 120 GB iPod classic as model A1238, introduced in September 2008. Community sources often call this 6.5G/Classic 2G, but Apple does not use that generation label in the official model-identification page. The unit must be checked after purchase; do not rely on a seller's title or capacity alone. See [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md).

## Required identification record

Before device-specific development, record:

- Model number printed on the device or shown in its official device information.
- Capacity as reported by the device.
- Firmware/software version, if available.
- Physical condition and any prior modifications.
- Storage type, if verified (do not infer it from capacity alone).
- Display and click-wheel behavior.
- Host OS and connection method used for observations.

Do not publish serial numbers, account details, or other unique identifiers.

## Hardware areas to investigate

| Area | Questions |
| --- | --- |
| CPU / SoC | Architecture, instruction set, clock, documented toolchain |
| RAM | Available memory and known constraints |
| Display | Apple documents 320 × 240 for the intended 120 GB model; confirm panel/revision, color depth, controller/interface and refresh behavior on the actual unit |
| Input | Click wheel, center button, hold switch and event semantics |
| Storage | Disk interface, partition layout, filesystem and safe access method |
| Audio | Codec/DAC, supported formats, output path and control interface |
| Power | Battery reporting, charging and safe shutdown behavior |
| Boot | Boot ROM, bootloader stages, signing/verification and recovery mode |

## Safety requirements

- Do not flash, restore, repartition, or write experimental data to the device during research.
- Use read-only inspection wherever possible.
- Back up user data before any future device-level experiment.
- Keep the original firmware and a known-good recovery method available, where legally and technically possible.
- Never assume that a procedure for one iPod Classic revision applies to another.
- Do not publish proprietary firmware images or private device dumps.

## Evidence log template

For each observation, include:

- Date:
- Device model number:
- Capacity:
- Software version:
- Host OS:
- Tool and version:
- Procedure:
- Expected result:
- Observed result:
- Source or supporting artifact:
- Confidence: verified / observed / hypothesis

## Research references

See [UPSTREAM_RESEARCH.md](UPSTREAM_RESEARCH.md) for the dated review of Apple specifications, Rockbox and RepriseOS, including compatibility boundaries, architecture, licenses and recovery caveats.
