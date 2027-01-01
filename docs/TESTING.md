# Testing strategy

## Testing levels

1. **Unit tests:** menu state, focus movement, input mapping, settings validation.
2. **Component tests:** screen transitions and rendering-independent UI behavior.
3. **Host integration tests:** simulator startup, event loop, asset loading and error handling.
4. **Device tests:** only after hardware identity, support boundaries and recovery procedures are documented.

## Input scenarios for the prototype

- Rotate the click wheel clockwise and counter-clockwise.
- Press and release the center button.
- Use Menu, Play/Pause, Previous and Next events.
- Navigate to the first and last item.
- Handle an empty menu and invalid selection.
- Confirm deterministic behavior for repeated or rapid events.

## Test report template

- Build/commit:
- Host OS:
- Toolchain:
- Test command:
- Device model (if applicable):
- Steps:
- Expected:
- Actual:
- Result: pass / fail / blocked
- Logs or screenshots:
- Known limitations:

## Physical-device safety gate

No write-capable device test should be performed until all of the following are true:

- Exact model and revision are identified.
- The experiment is known to apply to that revision.
- User data is backed up and the backup is verified.
- A realistic recovery path is documented and available.
- The test is reviewed and its possible failure modes are understood.

A successful host simulation is not evidence that device firmware or drivers work.
