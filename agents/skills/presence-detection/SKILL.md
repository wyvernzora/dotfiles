---
name: presence-detection
description: On macOS only, check screen-lock state when interactive approvals, credential-dependent operations or notifications depend on user presence.
---

# Presence detection: in person vs remote

On other operating systems, skip the probe and treat Mac presence as unknown.

The user operates this Mac both in person and remotely. Treat screen-lock state as the presence signal: locked means remote; unlocked means in person or recently so. Capabilities that require interactive approval on the Mac fail while locked, so adapt immediately instead of retrying or waiting for the user to return unless they asked you to wait.

## Detect presence

Run this at the decision point:

```bash
ioreg -n Root -d1 -a | plutil -extract IOConsoleLocked raw -
```

- `true`: the screen is locked; treat the user as remote.
- `false`: the screen is unlocked; treat the user as in person.
- Probe failure or any other output: presence is unknown; do not claim the user is present.

The state is cheap to read and can change at any time. Re-check after a long operation or whenever a presence-dependent action fails unexpectedly.

## Consume the result

1. Check immediately before the presence-dependent decision.
2. When locked, take the remote-safe path without blocking for local interaction.
3. Tell the user which path was taken and what, if anything, should be redone in person.
4. When unlocked, treat a failure as a real error. Re-check presence once, then report the actual error instead of silently downgrading behavior.

## Known consumer

- Commit signing: use the `commit-signing` skill. The 1Password SSH signer requires local approval, so a locked screen means commit unsigned with an exact range for later re-signing.
