---
title: no-mistakes
tags: [tool, go, cli, git, validation, gate, pr, quality]
type: go-cli
repo: https://github.com/kunchenguid/no-mistakes
local_build: built (./bin/no-mistakes, go1.25.5)
created: 2026-06-24
---

# no-mistakes — "git push no-mistakes: Kill all the slop. Raise clean PR."

> A local git proxy that sits in front of your real remote. Push to `no-mistakes` instead of `origin`; it runs an AI validation pipeline in a disposable worktree and only forwards a clean branch + opens a PR once every check is green.

## What it is
A Go CLI that registers a fake git remote named `no-mistakes`. When you `git push no-mistakes`, it spins up an **isolated disposable worktree** (your working copy is untouched) and runs a pipeline: **review → test → docs → lint → push → PR → CI**. Each step either passes or stops with a **finding**. Safe mechanical fixes are auto-applied; anything touching your intent is escalated to you to **approve / fix / skip**. Nothing reaches your real push target until all green.

## Why it makes Claude Code more powerful
- **A quality gate between agent work and your real remote** — slop never lands on `origin`.
- **Agent-native via `/no-mistakes`** — Claude can do a task *and* gate it headlessly in one shot, applying safe fixes and escalating only real decisions to you.
- **Non-blocking** — the pipeline runs in its own worktree, so you/the agent keep working.
- **Clean PRs by default** — no hand-written PR body, no manual `git push origin`, CI watched and auto-fixed.
- It's the shipping gate [[firstmate]] crewmates push through; agent-agnostic (`claude`, `codex`, `rovodev`, `opencode`, `pi`, `acp:<target>`).

## Install
```sh
curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh | sh
# or build from source:
make build      # → bin/no-mistakes
```
> Local build: `repos/no-mistakes/bin/no-mistakes` (go1.25.5) — see [[Local Build Status]].

## Key commands
```sh
no-mistakes init                 # register the gate remote + install /no-mistakes skill
no-mistakes init --fork-url <u>  # fork workflow: origin stays on parent, push to your fork
git push no-mistakes <branch>    # run a committed branch through the gate
no-mistakes                      # content-first: open the TUI for the active run
no-mistakes -y                   # wizard: branch + commit + push + attach, automatically
no-mistakes axi                  # non-interactive TOON interface (what the skill drives)
no-mistakes doctor               # diagnose setup
no-mistakes runs / status        # list runs / show gate status
no-mistakes daemon / attach      # background pipeline service / attach to a run
```

## Three ways to trigger the gate
1. **`git push no-mistakes`** — explicit Git path; push a committed branch to the gate.
2. **`no-mistakes`** (TUI) — run after changes (no commit needed); wizard branches, commits, pushes, attaches.
3. **`/no-mistakes`** (agent skill) — `/no-mistakes <task>` to do-and-gate, or bare `/no-mistakes` to gate existing committed work.

## How to use it with Claude Code
1. `no-mistakes init` in your repo — this also installs the `/no-mistakes` skill at user level.
2. Tell Claude: *"implement X, then gate it with /no-mistakes"* — Claude does the work, runs the pipeline, applies safe fixes, and stops to ask you about anything that needs a human call.
3. Act on findings (approve / fix / skip). When green, the gate forwards the branch and opens the PR for you.

## Good to know
- Gate repo lives under `~/.no-mistakes/repos/<hash>.git`; your real remote stays the configured push target.
- Under the hood `/no-mistakes` drives `no-mistakes axi`, a TOON interface to the same approval flow ([[TOON Format]]).
- Findings are typed: **auto-fix** (applied for you) vs **ask-user** (judgement call).
- Full docs: https://kunchenguid.github.io/no-mistakes/

## Related
- [[firstmate]] — ship tasks follow each project's delivery mode through this gate
- [[treehouse]] — same disposable-worktree isolation philosophy
- [[AXI - Agent eXperience Interface]] — `no-mistakes axi` is the AXI surface
