# Contributing

Thanks for helping with iPod OS. At this stage, careful research and reproducible documentation are more valuable than unverified device modifications.

## Before contributing

- Read the [README](README.md), [roadmap](docs/ROADMAP.md), and [hardware notes](docs/HARDWARE.md).
- Search existing issues and discussions to avoid duplicate work.
- Keep claims tied to a source, a test, or a clearly labeled hypothesis.
- Do not upload copyrighted firmware, proprietary Apple resources, private data, or device dumps.

## Preferred early contributions

- Verified hardware identification and board/revision notes.
- Links to upstream documentation and source repositories, with license notes.
- Host-side interface prototypes and automated tests.
- Documentation improvements and reproducible test reports.

## Changes

- Keep each change focused and explain why it is needed.
- Do not silently change the supported hardware target.
- Avoid adding a dependency until its purpose, license, and maintenance status are understood.
- Do not include real-device write, restore, or flash operations without an explicit, reviewed safety plan.

## Reporting observations

Include the device model number, reported capacity, firmware/software version if known, host operating system, exact steps, expected result, actual result, and relevant logs. Remove serial numbers and other personal identifiers from reports.

## Commit messages

Use concise messages such as:

- `docs: record verified hardware revision`
- `feat(ui): add menu navigation prototype`
- `test: cover click-wheel navigation states`
- `fix: handle empty library state`

## License

By contributing, you agree that your original contribution is offered under the repository's MIT License, unless a different arrangement is stated before the contribution is submitted.
