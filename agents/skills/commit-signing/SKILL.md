---
name: commit-signing
description: On macOS with interactive 1Password SSH signing, check user presence before committing or when signing fails. Commit unsigned with notice when the screen is locked.
---

# Commit signing policy

Apply this policy only on macOS with the interactive 1Password signer. On other hosts, follow the host's signing policy. Never disable signing because the macOS presence check is unavailable.

Commit signing on this Mac uses 1Password's SSH agent and requires an interactive approval on the machine. Read and follow the `presence-detection` skill before the first commit in a work stretch, after a long validation or pre-commit hook, and whenever signing fails.

## Rules

1. Check presence immediately before committing.
2. If the screen is locked, commit deliberately with `git commit --no-gpg-sign`. For cherry-pick or rebase continuations, use the equivalent per-command `-c commit.gpgsign=false` when needed. Never change the user's Git configuration.
3. Do not retry a signer against a locked screen. It can hang or fail with errors such as `1Password: failed to fill whole buffer`.
4. Report every unsigned commit in the same response as an exact range such as `abc1234..def5678`, so the user can re-sign it later in person.
5. If the screen is unlocked and signing fails, re-check presence once. If it remains unlocked, report the actual signer error; do not silently downgrade to an unsigned commit without user direction.
6. Do not let signing availability block requested work when the screen is locked. Unsigned-with-notice is the expected remote path.

## Verify signatures

```bash
git log --format="%h %G? %s" -n <count>
```

`G` means a good signature; `N` means unsigned.
