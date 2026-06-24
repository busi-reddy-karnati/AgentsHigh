# AgentsHigh

> A field guide and knowledge base for turning Claude Code into a supervised, parallel, self-checking software team — built on the **AXI** (Agent eXperience Interface) tool ecosystem.

This repo is an [Obsidian](https://obsidian.md) vault (`AXI-Vault/`) documenting seven agent-native tools, how they fit together, and how to drive them from Claude Code. Open the `AXI-Vault/` folder *as a vault* in Obsidian for graph view, backlinks, and clickable `[[wikilinks]]` — or just read the Markdown here on GitHub.

## Why this exists

AI agents talk to the world through CLIs (built for humans) and MCP (heavy protocol overhead). **AXI** is a third paradigm: agent-native CLI tools that treat the token budget as a first-class constraint, emitting terse [TOON](https://toonformat.dev) instead of JSON. Across hundreds of benchmarked runs they beat both raw CLIs and MCP on **cost, speed, and success rate**. This vault collects the tools, the principles behind them, and concrete plays for using them together.

## The stack at a glance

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
   ├─ tracks work in ──► tasks-axi   (cheap backlog mutations, TOON output)
   ├─ shows you visuals ► lavish-axi (HTML review, point-and-comment)
   ├─ runs unattended ──► gnhf        (overnight loop, commit-per-iteration)
   └─ ships through ────► no-mistakes (gate → clean PR, nothing slips to origin)

  everything above is built on ──► AXI principles (token-cheap = reliable)
```

## The tools

| Tool | One-liner | Note |
|------|-----------|------|
| **axi** | The 10 principles + benchmarks behind the whole ecosystem | [Tools/axi (framework).md](AXI-Vault/Tools/axi%20%28framework%29.md) |
| **firstmate** | Talk to one agent, ship with a crew — a directory that turns any agent into a fleet commander | [Tools/firstmate.md](AXI-Vault/Tools/firstmate.md) |
| **treehouse** | A pool of pre-warmed git worktrees so each agent gets instant isolation | [Tools/treehouse.md](AXI-Vault/Tools/treehouse.md) |
| **gnhf** | "good night, have fun" — an overnight autonomous loop; wake to a branch of clean commits | [Tools/gnhf.md](AXI-Vault/Tools/gnhf.md) |
| **tasks-axi** | Task/backlog manager that edits `backlog.md` at near-zero token cost | [Tools/tasks-axi.md](AXI-Vault/Tools/tasks-axi.md) |
| **lavish-axi** | Opens agent-generated HTML so you can point at things and send feedback back | [Tools/lavish-axi.md](AXI-Vault/Tools/lavish-axi.md) |
| **no-mistakes** | `git push no-mistakes` — an AI validation gate that only forwards clean, gated PRs | [Tools/no-mistakes.md](AXI-Vault/Tools/no-mistakes.md) |

## Concepts

- [AXI — Agent eXperience Interface](AXI-Vault/Concepts/AXI%20-%20Agent%20eXperience%20Interface.md) — the 10 design principles and the benchmark results.
- [TOON Format](AXI-Vault/Concepts/TOON%20Format.md) — Token-Optimized Object Notation, ~40% cheaper than JSON.

## Guides

- [**Make Claude Code Overpowered**](AXI-Vault/Guides/Make%20Claude%20Code%20Overpowered.md) — start here; the workflow playbook with copy-paste plays.
- [Quick Install Cheatsheet](AXI-Vault/Guides/Quick%20Install%20Cheatsheet.md) — the fastest path to each published tool.
- [Local Build Status](AXI-Vault/Guides/Local%20Build%20Status.md) — install results and environment gotchas.

## Quick start

```sh
# Reference AXIs you can use today
npm install -g gh-axi chrome-devtools-axi tasks-axi lavish-axi gnhf

# Tell Claude to prefer them (add to ~/.claude/CLAUDE.md or AGENTS.md):
#   Use gh-axi for GitHub and chrome-devtools-axi for browser automation.

# Then try a play:
gnhf "add tests for the api layer" --max-iterations 10   # overnight loop in a clean repo
```

See [Make Claude Code Overpowered](AXI-Vault/Guides/Make%20Claude%20Code%20Overpowered.md) for the full set of plays.

## Credits

All seven tools are by [@kunchenguid](https://github.com/kunchenguid). The AXI standard lives at [axi.md](https://axi.md). This vault is an independent guide for using them with Claude Code.
