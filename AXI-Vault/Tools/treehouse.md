---
title: treehouse
tags: [tool, go, cli, worktrees, parallel, isolation]
type: go-cli
repo: https://github.com/kunchenguid/treehouse
local_build: built (./treehouse binary, go1.25.5)
created: 2026-06-24
---

# treehouse — "Manage worktrees without managing worktrees"

> A pool of reusable, pre-warmed git worktrees so each agent gets its own isolated environment instantly — no cloning, no conflicts.

## What it is
A Go CLI that maintains a **pool of git worktrees per repo**. Instead of cloning the repo (slow, loses build cache) or branching in your one checkout (conflicts), you grab a clean worktree from the pool, work in it, then return it. Dependencies and build cache stay warm for the next agent.

## Why it makes Claude Code more powerful
- **Instant parallelism** — run N Claude agents on the same repo, each fully isolated.
- **No lost build cache** — returned worktrees keep `node_modules`, compiled artifacts, etc.
- **Conflict-free** — auto-detects in-use worktrees; agents never step on each other.
- It's the isolation layer [[firstmate]] gives every crewmate, and complements [[gnhf]] `--worktree`.

## Install
```sh
# macOS / Linux
curl -fsSL https://kunchenguid.github.io/treehouse/install.sh | sh
# Go
go install github.com/kunchenguid/treehouse@latest
# Nix
nix run github:kunchenguid/treehouse
```
> Local build: `repos/treehouse/treehouse` — see [[Local Build Status]].

## Key commands
```sh
cd myproject
treehouse                       # get a worktree + drop into a subshell (exit to return)
treehouse get --lease           # durably lease a worktree, print its path, no subshell
treehouse status                # pool status (shows leased + current)
treehouse return [path]         # release lease, kill lingering procs, return to pool
treehouse prune                 # dry-run remove stale idle worktrees (--yes to delete)
treehouse prune --all           # sweep every managed pool
treehouse destroy [path]        # remove a worktree
treehouse init                  # create treehouse.toml
```

## How to use it with Claude Code
- **Manual parallelism:** open a terminal, `cd repo`, `treehouse` → you're in a clean worktree → launch `claude` there. Repeat in another terminal for a second agent. Each is isolated.
- **Programmatic:** `path=$(treehouse get --lease)` gives a long-lived isolated home for an agent (this is exactly how [[firstmate]] seeds crewmates and secondmates).

## Key concepts
- **Detached HEAD** worktrees reset to whichever of local/origin default branch is further ahead — no branch-name conflicts.
- **No daemon** — all operations are inline CLI; no background state to corrupt.
- **Durable leases** (`get --lease`) survive with zero processes inside and aren't recycled by `get`/`prune` until you `return` them.
- **Safe pruning** — only removes idle worktrees that are clean *and* merged into the default branch; dry-run by default.
- **Lifecycle hooks** — `post_create` / `pre_destroy` in user-level config (`~/.config/treehouse/config.toml`).

## Config (`treehouse.toml` or `~/.config/treehouse/config.toml`)
```toml
max_trees = 16
# root = "$HOME/worktrees"
[hooks]                          # user-level only, for safety
post_create = ["./scripts/setup-venv.sh"]
```

## Related
- [[firstmate]] — gives each crewmate a treehouse worktree
- [[gnhf]] — `--worktree` mode is the same idea, built in
