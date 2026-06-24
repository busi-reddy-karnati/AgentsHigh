---
title: Make Claude Code Overpowered
tags: [guide, workflow, overpowered, playbook]
created: 2026-06-24
---

# Make Claude Code Overpowered

The point of this whole vault: these tools aren't a random pile — they **stack** into a single workflow that turns one Claude session into a supervised, parallel, self-checking software team. This guide shows how the pieces fit and gives concrete plays.

## The mental model
```
            you (the captain)
                  │
                  ▼
        ┌───────────────────┐
        │     firstmate     │   ← you talk only to this
        │  (fleet commander)│
        └─────────┬─────────┘
        spawns one crewmate per task
                  │
   ┌──────────────┼──────────────┐
   ▼              ▼              ▼
 crewmate      crewmate       crewmate      ← each an autonomous Claude
   │              │              │
   ▼              ▼              ▼
 treehouse     treehouse      treehouse     ← clean isolated worktree each
   │
   ├─ tracks work in ──► tasks-axi  (cheap backlog mutations, TOON output)
   ├─ shows you visuals ► lavish-axi (HTML review, point-and-comment)
   ├─ runs unattended ──► gnhf       (overnight loop, commit-per-iteration)
   └─ ships through ────► no-mistakes (gate → clean PR, nothing slips to origin)

  everything above is built on ──► AXI principles (token-cheap = reliable)
```

## Why each layer matters
- **[[axi (framework)]] / [[TOON Format]]** — the foundation. Every tool emits terse TOON instead of JSON, so driving them costs ~40% fewer tokens. Cheaper context = more reliable agents (the benchmarks bear this out). This is *why* the stack scales.
- **[[treehouse]]** — isolation. Each agent gets a pre-warmed, conflict-free worktree instantly. No clone, no lost build cache, no stepping on each other.
- **[[tasks-axi]]** — memory of work. A real `backlog.md` Claude reads on session start and mutates one cheap command at a time, with dependency-aware "ready" queues.
- **[[lavish-axi]]** — the human↔agent loop for anything visual. Plans, diffs, comparisons, diagrams become point-and-click review surfaces instead of "tell me what to change."
- **[[gnhf]]** — unattended endurance. "Keep improving X" while you sleep; one committed, documented change per iteration; safe rollback.
- **[[no-mistakes]]** — the quality gate. Review → test → docs → lint → PR → CI, in a disposable worktree; only clean work reaches your real remote.
- **[[firstmate]]** — the conductor. Turns all of the above into a crew you command in plain English, talking to one liaison.

## Plays (copy these)

### Play 1 — Parallel feature work, supervised
```text
cd firstmate && claude
> look at github project xyz; fix the flaky login test, add dark mode, and audit the auth layer
```
firstmate spawns 3 crewmates (2 ship + 1 scout), each in a treehouse worktree, ships the two through no-mistakes, and hands you 2 PRs + 1 report. You only say "merge it."

### Play 2 — Overnight grind on one repo
```text
gnhf "increase test coverage to 80% without changing behavior" --max-iterations 30
```
Wake up to a `gnhf/<slug>` branch full of clean, individually-revertable commits + a notes log.

### Play 3 — Solo session, but gated and visual
```text
/no-mistakes implement the new pricing endpoint
/lavish make me a visual comparison of the three caching strategies
```
Claude does the work behind the no-mistakes gate (clean PR, no slop) and opens an HTML surface you can annotate to steer the decision.

### Play 4 — Lightweight, no firstmate
Install the AXIs (`gh-axi`, `chrome-devtools-axi`, tasks-axi, lavish-axi skills) and add one line to `CLAUDE.md` telling Claude to prefer them. Even without the orchestrator, every Claude task gets cheaper and more reliable.

## Recommended adoption path
1. Start with **Play 4** — install the AXIs, edit `CLAUDE.md`. Immediate win, zero risk.
2. Add **no-mistakes** (`no-mistakes init`) so agent output is gated before it lands.
3. Add **gnhf** for the first overnight run on a low-stakes repo.
4. Graduate to **firstmate** when you want true parallelism and a single point of contact.

## Related
- [[Quick Install Cheatsheet]] — get everything installed
- [[Local Build Status]] — local builds already verified in `repos/`
- [[00 - START HERE]] — vault index · [[AXI - Agent eXperience Interface]] — the foundation
