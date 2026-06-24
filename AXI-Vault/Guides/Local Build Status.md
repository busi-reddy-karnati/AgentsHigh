---
title: Local Build Status
tags: [guide, build, status, local, environment]
created: 2026-06-24
---

# Local Build Status

All 7 repos were cloned to `repos/` (`git clone --depth 1`) and every buildable tool was built and run-verified on this machine (macOS, Darwin 23.5.0) on 2026-06-24. The published tools were then installed system-wide (see [[#Published installs (system-wide)]] below) and all smoke-tested green.

## Published installs (system-wide)
Done 2026-06-24 — these are the real, updatable installs on `PATH` (prefer these over the `repos/` builds for daily use).

| Tool | How installed | Resolves to | Smoke test |
|------|---------------|-------------|------------|
| [[gnhf]] | `npm i -g gnhf` | `~/.nvm/.../bin/gnhf` | ✅ `--help` |
| `gh-axi` | `npm i -g gh-axi` | `~/.nvm/.../bin/gh-axi` | ✅ on PATH (wraps `gh` — install `gh` to use) |
| `chrome-devtools-axi` | `npm i -g chrome-devtools-axi` | `~/.nvm/.../bin/...` | ✅ on PATH |
| [[lavish-axi]] | `npm i -g lavish-axi` + `lavish` skill | `~/.nvm/.../bin/lavish-axi` | ✅ on PATH |
| [[tasks-axi]] | `npm i -g tasks-axi` + project skill | `~/.nvm/.../bin/tasks-axi` | ✅ no-args dashboard |
| [[treehouse]] | `go install ...@latest` (v1.8.0, go1.25.11) | `~/go/bin/treehouse` | ✅ `--version` |
| [[no-mistakes]] | official `install.sh` (v1.30.1) | `~/.local/bin/no-mistakes` → `~/.no-mistakes/bin/` | ✅ `--version` |
| [[axi (framework)]] | `axi` skill installed | `.agents/skills/` | ✅ skill registered |
| [[firstmate]] | clone-and-run | `repos/firstmate` | ✅ launch with `claude` |

**Skills installed:** `lavish`, `axi`, `no-mistakes` (under `AXI-Vault/.agents/skills/`), `tasks-axi` (under `OverpoweredClaude/.agents/skills/`). All show up in Claude Code's skill list.

**Two install gotchas found:**
- `tasks-axi` skill **cannot be installed with `-g`** ("PromptScript does not support global skill installation") — install it project-local (no `-g`).
- `no-mistakes` **cannot be `go install`-ed** (main package isn't at module root: "no non-test Go files") — use the official `install.sh` curl one-liner instead.

`~/go/bin` and `~/.local/bin` are already on the interactive `PATH` (via `~/.zshrc`), so all tools resolve in a fresh terminal.

## Status table (local source builds in `repos/`)
All 7 repos were also built from source and verified earlier the same day:

| Tool | Type | Build artifact (under `repos/`) | Status |
|------|------|---------------------------------|--------|
| [[tasks-axi]] | npm CLI | `tasks-axi/dist/bin/tasks-axi.js` | ✅ built + functionally verified (wrote byte-exact `backlog.md`) |
| [[lavish-axi]] | npm CLI | `lavish-axi/dist/cli.mjs` | ✅ built, runs (exit 0) |
| [[gnhf]] | npm CLI | `gnhf/dist/cli.mjs` (v0.1.42) | ✅ built, runs (exit 0) |
| [[treehouse]] | Go CLI | `treehouse/treehouse` | ✅ built (go1.25.5), runs (exit 0) |
| [[no-mistakes]] | Go CLI | `no-mistakes/bin/no-mistakes` | ✅ built (go1.25.5), runs (exit 0) |
| [[firstmate]] | directory/bash | `firstmate/` (AGENTS.md + bin/fm-*.sh) | ✅ cloned, scripts syntax-verified (clone-and-run) |
| [[axi (framework)]] | pnpm monorepo | `axi/` (axi-repo-tools) | ✅ cloned; bench/meta repo, no single runtime binary |

## Run commands (local builds)
```sh
node repos/tasks-axi/dist/bin/tasks-axi.js
node repos/lavish-axi/dist/cli.mjs
node repos/gnhf/dist/cli.mjs
repos/treehouse/treehouse status
repos/no-mistakes/bin/no-mistakes doctor
cd repos/firstmate && claude
```
> These run the *local* builds. For day-to-day use, prefer the published installs in [[Quick Install Cheatsheet]] (npm/skills/curl), which keep the tools on `PATH` and updatable.

## Environment notes / gotchas
These bit us during setup — keep them handy if you rebuild.

### Node (nvm) — broken lazy-load in non-interactive shells
The nvm `node`/`npm`/`npx` shell *functions* fail in a non-interactive shell (`_nvm_lazy_load: command not found`, eventually "maximum nested function level reached"). Fix: bypass the functions by putting the real node bin dir first and unsetting the wrappers.
```sh
export PATH="/Users/busireddy.karnati/.nvm/versions/node/v24.12.0/bin:$PATH"
unset -f node npm npx pnpm corepack yarn 2>/dev/null
```
Run this in any shell before npm/pnpm/node commands. (`corepack enable` provides `pnpm` for the axi monorepo.)

### Go — toolchain auto-upgrade
System Go (1.22.10) is too old for go.mod files requiring go1.25.x. Fix:
```sh
export PATH="/usr/local/go/bin:$PATH"
export GOTOOLCHAIN=auto      # auto-downloaded go1.25.5 on demand
```
Both `treehouse` and `no-mistakes` built cleanly with this.

### Working directory
The Bash tool's working directory persists between calls — always use absolute paths (a second `cd repos` fails because you're already inside it).

## Related
- [[Quick Install Cheatsheet]] — the published, PATH-friendly installs
- [[00 - START HERE]] — vault index
