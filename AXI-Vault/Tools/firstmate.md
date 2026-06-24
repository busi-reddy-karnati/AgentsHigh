---
title: firstmate
tags: [tool, bash, orchestrator, agents, fleet, tmux, worktrees, supervisor]
type: directory-orchestrator
repo: https://github.com/kunchenguid/firstmate
local_build: clone-and-run (AGENTS.md driven; bin/fm-*.sh verified)
created: 2026-06-24
---

# firstmate — "Talk to one agent. Ship with a crew."

> Not a harness, not a skill, not a CLI — a *directory* (an `AGENTS.md` + bash scripts) that turns any one coding agent into a fleet commander. You talk only to the first mate; it spawns, supervises, and reports back finished work.

## What it is
You launch your agent (`claude`) inside the cloned firstmate directory and `AGENTS.md` takes over, making that agent the **first mate**. You (the captain) chat requests and decisions; the first mate dispatches autonomous **crewmates** — one per task — each in its own **tmux window** and its own clean [[treehouse]] worktree. It supervises them to completion and hands you finished PRs, approved local merges, or standalone investigation reports. For bigger fleets, opt into persistent **secondmates** (domain supervisors with their own `FM_HOME`).

## Why it makes Claude Code more powerful
- **One liaison, many workers** — you never babysit individual agent sessions or juggle terminals.
- **Real parallelism** — N crewmates work concurrently, each isolated; an idle crew costs zero tokens (a bash watcher `bin/fm-watch.sh` sleeps on the fleet and only wakes the first mate on a report/stall/merge).
- **A visible crew** — every crewmate is a tmux window you can watch or type into to intervene; the first mate reconciles.
- **Guarded by construction** — read-only over your projects except clean default-branch refreshes, safe local-branch pruning, and *approved* local fast-forward merges; all real work happens in disposable worktrees.
- It's the top of the stack: it orchestrates [[treehouse]] (isolation), ships through [[no-mistakes]] (the gate), tracks work in [[tasks-axi]], and reviews via [[lavish-axi]].

## Install
```sh
# Prereqs: a verified agent harness (claude/codex/opencode/pi), git + GitHub auth, tmux
gh auth login

git clone https://github.com/kunchenguid/firstmate
cd firstmate && claude        # AGENTS.md takes over — that's the whole install
```
On first launch the first mate detects missing/old toolchain (tmux, node, gh, treehouse w/ durable leases, no-mistakes, gh-axi, chrome-devtools-axi, lavish-axi), lists exact install commands, and installs **only after you say go**.
> Local note: cloned at `repos/firstmate`; scripts syntax-verified — see [[Local Build Status]].

## Key usage (you just talk)
```text
> ahoy! look at my github project xyz, fix the flaky login test and add dark mode
  → clones project under projects/, spawns crewmates fm-fix-login-k3 & fm-dark-mode-p7 in tmux
  → minutes later: "PR ready for review, captain: https://github.com/you/xyz/pull/42"
> alright merge it
```

## Task types
- **ship** — follows the project's delivery mode → PR or approved local merge → teardown.
- **scout** — produces a local report at `data/<id>/report.md`, pushes nothing → relays findings → teardown.

## How to use it with Claude Code
1. `git clone` firstmate, `cd` in, launch `claude` (ideally from inside tmux so crewmate windows land in your session).
2. Speak in outcomes: *"investigate X, fix Y, plan Z"* — the first mate decomposes, dispatches a crewmate per task, and supervises.
3. It escalates only real decisions ("approve this merge?", "this finding needs your call") and reports plain outcomes: ready / blocked / needs-you.

## Good to know
- The whole orchestrator is files — `AGENTS.md` + `bin/fm-*.sh`; nothing to install globally.
- Durable wake queue (`state/.wake-queue`) recovers missed crewmate exits; a pull-based guard (`bin/fm-guard.sh`) warns if the watcher stops while tasks are in flight.
- Uses `tasks-axi` for backlog mutations if a compatible version is on PATH; otherwise hand-edits `data/backlog.md`.
- Secondmates route natural-language scopes via `data/secondmates.md`, each with isolated home/state/session-lock.

## Related
- [[treehouse]] — every crewmate's isolated worktree
- [[no-mistakes]] — the gate ship tasks push through
- [[tasks-axi]] — backlog engine · [[lavish-axi]] — rich review surfaces for captain decisions
- [[gnhf]] — the headless loop primitive; firstmate is the higher-level supervisor
