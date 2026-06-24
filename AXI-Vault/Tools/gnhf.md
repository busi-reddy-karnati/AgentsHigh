---
title: gnhf (good night, have fun)
tags: [tool, npm, cli, autonomous, orchestrator, overnight]
type: npm-cli
repo: https://github.com/kunchenguid/gnhf
npm: https://www.npmjs.com/package/gnhf
local_build: built (dist/cli.mjs, v0.1.42)
created: 2026-06-24
---

# gnhf — "good night, have fun"

> Before I go to bed, I tell my agents: good night, have fun. Wake up to a branch full of clean, committed work.

## What it is
A [ralph](https://ghuntley.com/ralph/)/autoresearch-style **autonomous loop orchestrator**. You give it an objective; it runs your coding agent over and over, each iteration making *one small, committed, documented change* toward the goal. Successful iterations commit; failed ones roll back. You come back to a clean branch and a full log. Agent-agnostic: Claude Code, Codex, Rovo Dev, OpenCode, GitHub Copilot CLI, Pi, or any ACP target.

## Why it makes Claude Code more powerful
- **Unattended long-running work** — refactors, test coverage, "keep improving X" while you sleep.
- **Every iteration is a separate commit** — cherry-pick or revert individual steps.
- **Shared memory across iterations** — agents read/write `notes.md` to carry context forward.
- **Parallel agents** via `--worktree` (pairs naturally with [[treehouse]]'s philosophy).
- **Safety rails** — runtime caps, exponential backoff on retryable errors, abort on 3 consecutive failures or permanent errors (e.g. low credit balance).

## Install
```sh
npm install -g gnhf
# from source: corepack enable && pnpm install && pnpm build && pnpm link --global
```
> Local build: `node repos/gnhf/dist/cli.mjs` (v0.1.42) — see [[Local Build Status]].

## Key usage
```sh
# Start a run (must be inside a clean git repo)
gnhf "reduce complexity of the codebase without changing functionality"

# Bounded run
gnhf "add tests for the api layer" --max-iterations 10 --max-tokens 5000000

# Several agents at once, each in its own worktree
gnhf --worktree "implement feature X" &
gnhf --worktree "add tests for module Y" &

# Commit on current branch and push after each success
gnhf --current-branch --push "keep improving this app"

# Pipe a big spec/PRD
cat prd.md | gnhf
```

## Key flags
| Flag | Meaning |
|------|---------|
| `--agent <claude\|codex\|copilot\|pi\|rovodev\|opencode\|acp:...>` | which agent |
| `--max-iterations <n>` / `--max-tokens <n>` | runtime caps |
| `--stop-when "<condition>"` | end when the agent reports the condition met |
| `--worktree` | isolated git worktree (run many concurrently) |
| `--current-branch` / `--push` | commit on current branch / push each success |

## How to use it with Claude Code
1. `npm i -g gnhf`; make sure the `claude` CLI is installed and signed in.
2. From a clean repo: `gnhf "your objective"` (default agent is `claude`).
3. Walk away. Review the `gnhf/<slug>` branch in the morning; read the exit summary + `.gnhf/runs/<id>/notes.md`.

## Good to know
- Config at `~/.gnhf/config.yml` (agent, arg overrides, commit message preset, sleep prevention).
- Prevents system sleep during runs (`caffeinate`/`systemd-inhibit`/PowerShell).
- Resume by re-running `gnhf` on an existing `gnhf/` branch.
- Opt out of telemetry with `GNHF_TELEMETRY=0`.

## Related
- [[treehouse]] — the worktree pool concept gnhf leans on with `--worktree`
- [[firstmate]] — a higher-level supervisor; gnhf is the headless loop primitive
