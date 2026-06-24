---
title: START HERE — Overpowered Claude Code
tags: [moc, index, axi, claude-code]
created: 2026-06-24
---

# 🚀 Overpowered Claude Code — Tool Vault

This is an [Obsidian](https://obsidian.md) vault. Open the `AXI-Vault` folder *as a vault* in Obsidian to get wikilinks, graph view, and backlinks. Every `[[link]]` below jumps to a note.

> [!info] What is all this?
> A family of tools by [Kun Chen (@kunchenguid)](https://x.com/kunchenguid) built around one idea: **make CLIs that AI agents love to use**. The umbrella concept is [[AXI - Agent eXperience Interface|AXI]]. The rest are concrete tools that plug into Claude Code to give it parallelism, autonomy, guardrails, and rich human-in-the-loop review.

## The one-paragraph map

You talk to Claude Code. [[firstmate]] turns it into a *fleet commander* that spawns worker agents. Each worker gets an isolated workspace from [[treehouse]]. Workers can run unattended overnight via [[gnhf]]. Before any code reaches a PR it passes through the [[no-mistakes]] quality gate. Day-to-day backlog lives in [[tasks-axi]]. When a worker needs your eyes on something visual, it opens it in [[lavish-axi]]. All of these follow the [[AXI - Agent eXperience Interface|AXI]] design principles so they cost few tokens and rarely confuse the agent.

## 🧭 Concepts
- [[AXI - Agent eXperience Interface]] — the design philosophy behind everything here
- [[TOON Format]] — the token-efficient output format AXI tools emit

## 🧰 Tools (each note = what it is + how to use it with Claude Code)

| Tool | One-liner | Type | Local build |
|------|-----------|------|-------------|
| [[tasks-axi]] | Token-cheap task/backlog manager | npm CLI | ✅ built |
| [[lavish-axi]] | Open agent HTML artifacts for human review | npm CLI | ✅ built |
| [[gnhf]] | Run agents in an autonomous loop overnight | npm CLI | ✅ built |
| [[treehouse]] | Pool of reusable git worktrees for parallel agents | Go CLI | ✅ built |
| [[no-mistakes]] | Validation gate in front of your remote | Go CLI | ✅ built |
| [[firstmate]] | One agent that commands a crew of agents | Clone & run | ✅ verified |
| [[axi (framework)]] | The principles + the AXI skill + benchmarks | Skill/repo | ✅ cloned |

## 📚 Guides
- [[Make Claude Code Overpowered]] — **read this** — how to wire these together for max power
- [[Quick Install Cheatsheet]] — copy-paste install commands
- [[Local Build Status]] — exactly what's already built on this machine and where

## How they fit together
```
                    YOU (the captain)
                          │
                   ┌──────▼───────┐
                   │  firstmate   │  one agent you talk to;
                   │ (commander)  │  dispatches a crew
                   └──────┬───────┘
        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼
   worker agent      worker agent       worker agent
        │                 │                  │
        ▼                 ▼                  ▼
   treehouse worktree (isolated, pre-warmed checkout)
        │
        ├─ runs unattended via ─────────────▶ gnhf (loop)
        ├─ tracks work in ──────────────────▶ tasks-axi (backlog.md)
        ├─ shows you visuals via ───────────▶ lavish-axi (browser review)
        └─ ships only through ──────────────▶ no-mistakes (gate) ─▶ clean PR
```

All built on [[AXI - Agent eXperience Interface|AXI]] principles + [[TOON Format|TOON]] output.

## Source
- Website: https://axi.md
- Author: https://github.com/kunchenguid
