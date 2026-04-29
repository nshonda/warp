# WARP-FORK — nshonda

Personal fork of `warpdotdev/warp` for workflow patches.

- `origin` → `nshonda/warp`
- `upstream` → `warpdotdev/warp` (track `master`)

This file lives on the `nshonda/notes` branch — local `master` stays a pure mirror of `upstream/master` for clean fast-forwards. Update flow:

```
git fetch upstream
git checkout master && git merge --ff-only upstream/master
git checkout nshonda/notes && git rebase master
```

## AGPL boundary

This repo is AGPLv3 (with `warpui_core` / `warpui` crates under MIT). Practical implications:

- **Local patched build for personal desktop use** — no obligations.
- **Sharing a patched binary with anyone** — must offer the modified source to recipients.
- **Running a patched build as a network service that other users interact with** — AGPL §13 applies; source must be available to those users.
- Do not vendor AGPL Warp source into MIT/proprietary projects. Keep patches in this repo.

Pure config/cosmetic changes (themes, keybindings, MCP, Warp Drive workflows) do not require a fork — install the official build and edit settings.

## Patch targets

Frictions surfaced in `workstation-setup` work that were dead-ends without a fork. Re-evaluate before patching.

### 1. Tab title channel that survives Claude Code PTY ownership

**Symptom.** Once Claude Code owns the PTY, subprocesses spawned from PostToolUse / Stop / UserPromptSubmit hooks cannot write to `/dev/tty` (`no such device or address`). OSC `\033]0;TITLE\007` from inside a session is blocked. Tab title is a dead identity channel mid-session. SessionStart hooks reach `/dev/tty` (they fire before Claude takes the PTY) but that only sets the initial label.

**Where to look.** Terminal/PTY layer in `crates/`; tab title rendering in the `warpui` and tab UI crates. Goal: a control channel — local Unix socket or a `warp tab title "..."` CLI — that the Warp process listens on independent of the PTY, so a hook can update the title without OSC.

**Out of scope here.** `claude --name` getting auto-overridden mid-session by Claude's context-derived label is Claude Code's behavior, not Warp's. Not fixable from this repo.

**Reference.** `workstation-setup` memory `claude_code_tab_title_constraints.md`; Nexus #1650.

### 2. WSL config path

**Symptom.** `workstation-setup/scripts/sync-claude.sh` deploys `warp/tab_configs/*.toml` to `~/.warp/tab_configs/` on macOS. WSL Warp reads from Windows-side `%APPDATA%/warp/`, so on Linux the deploy is a no-op. Per-repo tab colors silently broken under WSL — that's the current state on this machine.

**Where to look.** Warp's settings/config loader path resolution. Two clean options:
- Detect WSL and read from Linux `~/.warp/` (or `$XDG_CONFIG_HOME/warp/`).
- Honor a `WARP_CONFIG_DIR` env var as override.

**Workaround without a patch.** Symlink Linux `~/.warp/tab_configs` → `/mnt/c/Users/<u>/AppData/Roaming/warp/tab_configs`. Brittle (depends on Windows username, drive mount); a patch is cleaner.

**Reference.** PR `workstation-setup#335` (`aaf69a9`) explicitly skipped WSL coverage with this rationale.

## Build notes

- `./script/bootstrap` is heavy — full Rust toolchain + platform deps. Defer until you actually want to compile.
- `./script/presubmit` (fmt + clippy + tests) before pushing any patch branch.
- AGPLv3 source must keep its license headers intact in any patches you add.
