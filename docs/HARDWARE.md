# Hardware research

## Initial target

The project owner reports an Apple iPod Classic with 120 GB capacity. This is a starting description, not a complete hardware identification.

A 120 GB iPod Classic is commonly associated with the 2008 Classic revision often called "6.5th generation" or "Classic 2G" in community discussions. Naming conventions vary, so the project must record the actual model number and corroborating evidence rather than rely on generation labels.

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
| Display | Resolution, color depth, controller/interface, refresh behavior |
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

Start with official Apple support documentation for identifying and handling iPod models, and the documentation and source code of established community projects such as Rockbox. Record exact URLs, access dates, relevant model support, and license terms in the research notes before relying on a claim.
