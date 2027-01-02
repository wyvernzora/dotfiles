# Dotfiles

This repository manages macOS shell and Git defaults plus shared Claude Code and Codex instructions and skills. Linux keeps its existing shell and Git configuration. Author changes on the Mac and use the same reviewed revision on each machine.

## Fresh installation

Use a regular user account on macOS or Linux with an arm64 or x86-64 processor. Install Git, curl, tar, and either `shasum` or `sha256sum`. On macOS, install Homebrew first if you need any of `gh`, `mise`, `starship`, `zoxide`, `direnv` or `fzf`. The bootstrap installs missing commands with Homebrew. Use the default home configuration paths.

For an empty destination, run this once. Keep the checkout at this path because the skill and instruction links depend on it.

```sh
git clone https://github.com/wyvernzora/dotfiles.git "$HOME/Code/dotfiles" && "$HOME/Code/dotfiles/bootstrap"
```

The bootstrap checks for [chezmoi](https://www.chezmoi.io/) 2.75.1 and [Skillshare](https://skillshare.runkids.cc/) 0.38.10. It verifies release checksums before installing missing binaries in `~/.local/bin`. It then applies the profile, syncs skills and instructions, and checks their links. Existing configurations can stop the installation. Follow the migration section below if this machine already has dotfiles.

Add `~/.local/bin` to your PATH if needed. On macOS the first interactive Zsh session downloads Zinit and its plugins. Configure your name, email and SSH signing key in `~/.gitconfig.user.local`. The Mac profile expects 1Password's SSH signer and `~/.ssh/allowed_signers`. GitHub HTTPS authentication uses `gh`.

Install and authenticate the clients separately. See [Ponytail](#ponytail) for plugin setup.

## Test in temporary homes

From the checkout root, run the following with Git, Zsh and network access. Skip the first two commands if the pinned tools are already on PATH.

```sh
./bootstrap --tools-only
export PATH="$HOME/.local/bin:$PATH"
./scripts/verify
```

The check renders the macOS and Linux profiles in temporary homes, downloads the pinned skills, syncs twice, verifies links and Git settings, and checks plugin selection. The Linux profile uses template overrides. Run it on Linux too before deploying. The check skips native plugin installation and interactive shell startup.

## Where to make changes

| Source | Purpose |
| --- | --- |
| `.chezmoiroot` | Limits chezmoi to the `home/` subtree. |
| `home/dot_*` | Shell and Git defaults, global agent instructions, Skillshare settings. |
| `home/dot_agents/AGENTS.md.tmpl` | Global rules, Git conventions, communication and platform guidance for all harnesses. |
| `home/dot_config/skillshare/private_config.yaml.tmpl` | Harness paths, shared sources and the Ponytail revision. |
| `home/.chezmoiexternal.toml` | Upstream skill revisions and SHA-256 checksums. |
| `agents/skills/` | Personal skills and their supporting files. |
| `agents/instructions/` | Shared conduct and domain-specific guidance. |

Keep the checkout at a stable path. Skillshare links files into each harness from this checkout. Editing a linked file edits the source. Use ordinary Git on the Mac to review the whole change. Keep consumer checkouts clean and fast-forward them to a reviewed revision. Keep Skillshare's own Git initialization disabled.

chezmoi renders one handbook at `~/.agents/AGENTS.md`. Both `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` link to it. For a new harness, link its global instruction file to the same handbook. Edit the template in this repository. Writing through either link changes the rendered file for both harnesses.

For private instructions, create `~/.agents/local.md` on each machine with mode `0600`. The shared handbook tells agents to read it before every task if present. Keep it outside the checkout. Neither chezmoi nor Skillshare distributes it.

## Skill sources

chezmoi assembles the Skillshare source in `~/.config/skillshare/skills/`. Skillshare links every skill to both harnesses under its original name.

- `personal/` links to `agents/skills/` in this checkout. Add personal skills there.
- `create-readme/` contains [GitHub’s README skill](https://github.com/github/awesome-copilot/tree/main/skills/create-readme).
- `cc-skills-golang/` contains the [Go skill collection](https://github.com/samber/cc-skills-golang). Start reviews with `golang-how-to`. Use `golang-observability` for structured logging.
- `hallmark/` contains [Hallmark](https://github.com/Nutlope/hallmark) for new page designs. Both clients use the same files.
- `claude/impeccable/` and `codex/impeccable/` contain the matching [Impeccable](https://github.com/pbakaus/impeccable) variants. Target filters give each client one skill named `impeccable`. Skillshare extras sync the five companion agents per client. The Codex extension adjusts the asset producer’s paths for global use.

Use `skillshare sync --global --all` to include companion agents. Manage both skills through the pinned archives. Running their standalone installers again can shadow the links. The profile leaves runtime dependencies and optional hooks alone.

Skillshare 0.38.10 skips transforms during previews, so a dry run can flag all five existing Codex agent files. A normal sync accepts identical files. If an update changes an agent, review the difference, back up the affected file and move it aside before syncing again. Run `./scripts/check-links` to compare the installed files with the expected output.

To update an upstream source, review the new revision and change its URL and checksum together. Run `./scripts/verify`. If the Go collection changes size, review the added or removed skills before updating the expected count. Keep personal files out of `cc-skills-golang/`. chezmoi removes extra files there during apply.

Skillshare requests a 6% skill listing budget for Claude and 10,000 tokens for Codex. Sync can write those settings to the clients’ own configuration files. Claude activates many Go skills when it touches a matching file. The on-demand estimate covers the whole collection, including skills a session might never load.

## Migration checklist

Use a separate checkout for this revision. Keep the original checkout and any uncommitted changes intact until the new setup passes verification. Run the commands from the new checkout root.

1. Run `./bootstrap --tools-only` and put `~/.local/bin` on PATH. Inspect `chezmoi --source "$PWD" status`. Review the diff locally because existing files may contain private information.
2. Make a private, dated backup outside both checkouts. Preserve symlinks and their destinations, local overrides, client settings, plugin records and any Git repository under `~/.agents`. Record the old checkout revision and working tree status.
3. On macOS, move the legacy links for `.zshenv`, `.zprofile`, `.zshrc`, `.gitconfig` and `.gitconfig.macos` into the backup. If a `*.local` override points into the old checkout, copy its contents to a private regular file before detaching the link. Verify that `~/.gitconfig.user.local` resolves independently of the old checkout. Keep it out of Git.
4. Move the old `~/.agents` checkout and conflicting client instruction files into the backup. Preserve unique rules before retiring them. Restore unrelated skills individually. chezmoi removes the legacy `~/.claude/AGENTS.md` only when it matches the original copy exactly.
5. Check `~/.agents/skills`, `~/.claude/skills` and `~/.codex/skills` for existing copies of the managed skills. Move overlaps and retired copies to the backup. For standalone Hallmark and Impeccable installs, include `hallmark/`, `impeccable/` and the matching `~/.claude/agents/impeccable-*.md` and `~/.codex/agents/impeccable_*.toml` files. Keep unrelated skills and native plugin state in place. A local directory can shadow a Skillshare link.
6. Apply the profile using the commands below. Inspect the preview before syncing. Avoid `--force` when a client has local changes.

```sh
chezmoi --source "$PWD" apply --error-on-conflict
skillshare sync --global --all --dry-run
```

```sh
skillshare sync --global --all
chezmoi --source "$PWD" verify
./scripts/check-links
```

7. Open a fresh login shell. Verify aliases, PATH, Git identity, the credential helper and signing. Check a signed commit with `git verify-commit HEAD`. Start both clients and verify their instruction paths, skill discovery and plugin state. Check for remaining links into the old checkout before retiring it.

If a check fails, stop before retiring the old checkout. Move the newly managed files aside and restore the saved links, client settings and agent directory to their original locations. Keep the original link targets available. Reopen a login shell and verify Git and both clients again.

## Ponytail

Skill sync leaves plugins alone. The template skips a client when its native `plugins/cache/ponytail/ponytail` directory exists. This preserves native marketplace IDs, status lines and hook approvals. If that directory is stale, inspect the native installation before removing it and rendering again.

For clients without a native install, install the client CLI and Node.js first. Preview the pinned plugin and review the source, commands and hooks.

```sh
skillshare sync plugins --global --dry-run
```

To install, enter the revision from that preview. Restart the clients and review hook trust in each. Check the Claude status line separately.

```sh
read -r revision
skillshare sync plugins --global --revision "${revision:?Enter the preview revision}"
```

## Updates

Keep consumer checkouts clean. Fetch and review the changes, then fast-forward with `git pull --ff-only`. Preview `chezmoi --source "$PWD" diff` locally. Repeat the apply, sync and verification steps above. Changes to linked files take effect directly from the checkout. Preview plugin changes separately.

Keep credentials, local Git identity, provider sessions, trust records and machine-specific overrides outside Git.
