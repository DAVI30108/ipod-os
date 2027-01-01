# Source code

No device code is implemented yet.

Planned module boundaries:

- `core/` — lifecycle, shared types and configuration.
- `ui/` — screens and rendering-independent UI components.
- `navigation/` — menu model and input event handling.
- `audio/` — playback abstractions and state.
- `storage/` — library metadata and persistence abstractions.
- `drivers/` — model-specific hardware interfaces, only after feasibility research.
- `platform/` — host simulator and future platform integration.

The first executable milestone should be a host-side menu/navigation prototype.
