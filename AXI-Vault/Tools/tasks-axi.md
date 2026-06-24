---
title: tasks-axi
tags: [tool, axi, npm, cli, tasks, backlog]
type: npm-cli
repo: https://github.com/kunchenguid/tasks-axi
npm: https://www.npmjs.com/package/tasks-axi
local_build: built (dist/bin/tasks-axi.js)
created: 2026-06-24
---

# tasks-axi

> Task and backlog manager for agents. Edits a human-readable `backlog.md` in place at near-zero output-token cost.

## What it is
A CLI that makes one tiny structured change to a `backlog.md` per command, instead of having the model regenerate the whole markdown file (expensive, error-prone). The markdown stays the source of truth — hand-editable, byte-exact round-trip — while [[TOON Format|TOON]] output keeps reads cheap. Borrows the dependency-graph + "ready queue" model from [beads](https://github.com/gastownhall/beads). It's an [[AXI - Agent eXperience Interface|AXI]].

## Why it makes Claude Code more powerful
- **Persistent memory of work across sessions** — a real backlog Claude reads on session start.
- **Cheap mutations** — `tasks-axi done x --pr <url>` costs one command, not a markdown rewrite.
- **Dependency awareness** — `ready` shows only unblocked work, so Claude always picks valid next steps.
- It's the backlog engine [[firstmate]] uses under the hood.

## Install
```sh
# Recommended: install the skill, CLI comes on demand via npx
npx skills add kunchenguid/tasks-axi --skill tasks-axi -g

# Or global CLI + ambient backlog in every session
npm install -g tasks-axi
tasks-axi setup hooks      # SessionStart hook for Claude Code / Codex / OpenCode

# Or zero-install
npx -y tasks-axi
```
> Local build on this machine: `node repos/tasks-axi/dist/bin/tasks-axi.js` — see [[Local Build Status]].

## Key commands
```sh
tasks-axi                                   # content-first dashboard (no args)
tasks-axi add login-k3 "fix flaky login" --kind ship --repo myapp --priority 2 --start
tasks-axi start <id>                        # queued -> in flight
tasks-axi done <id> --pr <url>              # close with a PR link (auto-prunes + archives)
tasks-axi block <id> --by <other>           # add a dependency edge
tasks-axi ready                             # only unblocked queued work
tasks-axi update <id> --append "note"       # add to the task body
tasks-axi show <id> --full                  # full notes (truncated by default)
tasks-axi prune --keep 10                   # archive surplus Done (never deletes)
tasks-axi render                            # normalize backlog.md in place
```

## How to use it with Claude Code
1. Install the skill (`-g` for all projects).
2. Just ask: *"file a task to fix the login bug"* or *"what's ready to work on?"* — Claude loads the skill and runs the verb.
3. Optionally run `tasks-axi setup hooks` so every session starts with the live backlog as ambient context.

## Good to know
- Backend/path resolves via `--file` flag → `TASKS_AXI_FILE` env → `.tasks.toml` → `~/.tasks-axi/config.toml` → defaults (`backlog.md`, then `data/backlog.md`).
- Mutations are **idempotent** (`already: true` on a no-op) — safe to re-run.
- Concurrency-safe: advisory lockfile + atomic write; refuses if a hand-edit lands mid-operation.
- P1 ships the **markdown** backend only; sqlite + github/jira/linear are planned behind a `Store` seam.

## Verified locally
Created two tasks and confirmed the byte-exact `backlog.md`:
```
## In flight
- [ ] demo-login-k3 - fix flaky login test (repo: myapp) (kind: ship) (priority: 2) (since 2026-06-24)
## Queued
- [ ] demo-dark-p7 - add dark mode (repo: myapp) (kind: ship) (since 2026-06-24)
```

## Related
- [[firstmate]] uses this as its backlog engine
- [[AXI - Agent eXperience Interface]], [[TOON Format]]
