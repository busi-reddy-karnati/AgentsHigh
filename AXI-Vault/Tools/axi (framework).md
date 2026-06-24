---
title: axi (framework)
tags: [framework, axi, principles, benchmark, monorepo, meta]
type: framework-monorepo
repo: https://github.com/kunchenguid/axi
website: https://axi.md
local_build: monorepo (axi-repo-tools, pnpm workspace — bench harnesses)
created: 2026-06-24
---

# axi — "10 design principles for building agent-ergonomic apps"

> The meta-project behind the whole ecosystem. AXI defines a new paradigm: agent-native CLI tools that treat token budget as a first-class constraint — beating both human CLIs and MCP on cost, speed, and success. See the concept note [[AXI - Agent eXperience Interface]] for the principles in depth; this note covers the *repo*.

## What it is
The `axi` repo (`axi-repo-tools`, a pnpm-workspace monorepo) is the home of the AXI standard: the 10 principles, the benchmark harnesses that prove them, the AXI Catalog (official + community AXIs), and the **AXI skill** for building your own compliant tool. Website: https://axi.md

## The 10 Principles (quick reference)
| # | Principle | Summary |
|---|-----------|---------|
| 1 | Token-efficient output | Use [[TOON Format\|TOON]] (~40% fewer tokens than JSON) |
| 2 | Minimal default schemas | 3–4 fields per list item, not 10 |
| 3 | Content truncation | Truncate large text with size hints + `--full` escape hatch |
| 4 | Pre-computed aggregates | Counts/statuses inline to kill round trips |
| 5 | Definitive empty states | Explicit "0 results", never ambiguous blank output |
| 6 | Structured errors & exit codes | Idempotent mutations, structured errors, no interactive prompts |
| 7 | Ambient context | Opt-in SessionStart integration first, then on-demand skill |
| 8 | Content first | No-args run shows live data, not help text |
| 9 | Contextual disclosure | Suggest next steps after each output |
| 10 | Consistent help | Concise per-subcommand reference on demand |

## Why it matters for Claude Code (the benchmarks)
Across hundreds of runs with Claude Sonnet 4.6, AXI tools beat raw CLI and MCP:
- **GitHub:** `gh-axi` 100% success, $0.050/task, 3 turns — vs `gh` CLI 86%/$0.054 and GitHub MCP 87%/$0.148/6 turns.
- **Browser:** `chrome-devtools-axi` 100% success, $0.074, 4.5 turns — cheapest and fastest of 7 conditions.
- Takeaway: **less token overhead → more reliable, cheaper, faster agents.**

## Install / use
```sh
# Reference AXIs you can use today:
npm install -g gh-axi
npm install -g chrome-devtools-axi
# Then add to CLAUDE.md / AGENTS.md:
#   Use `gh-axi` for GitHub and `chrome-devtools-axi` for browser automation.

# Build your own AXI (gets design guidelines + scaffolding):
npx skills add kunchenguid/axi
```

## How to use it with Claude Code
- **As a consumer:** install `gh-axi` / `chrome-devtools-axi` (and the other AXIs in this vault) and tell Claude to prefer them — every one of these tools is an AXI, which is *why* they're cheap to drive.
- **As a builder:** `npx skills add kunchenguid/axi`, then ask Claude to scaffold a new AXI for some service; the skill enforces the 10 principles.

## Catalog (where the ecosystem lives)
- **Official:** `gh-axi` (GitHub), `chrome-devtools-axi` (browser), [[lavish-axi]] (human review).
- **In this vault:** [[tasks-axi]], [[lavish-axi]], [[no-mistakes]] (`no-mistakes axi`) are all AXIs.
- **Community:** npm-axi, sqlite-axi, slack-axi, gws-axi, harvest-axi, metabase-axi, otter-axi, and more.

## Related
- [[AXI - Agent eXperience Interface]] — the principles, in depth
- [[TOON Format]] — the output format the principles mandate
- Every tool in [[00 - START HERE]] is an AXI or built on AXI ideas
