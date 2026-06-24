---
title: AXI — Agent eXperience Interface
tags: [concept, axi, design-principles]
created: 2026-06-24
---

# AXI — Agent eXperience Interface

> "10 design principles for building agent-ergonomic apps." — https://axi.md

AXI is **not a tool** — it's a *design philosophy* (and an installable skill) for building command-line tools that AI agents drive via shell execution. Every other tool in this vault is "an AXI" — it follows these principles.

## The problem it solves
Agents reach external services two ways today, both wasteful:
- **Plain CLIs** — built for humans; agents burn turns running an action, then a separate command to observe the result.
- **MCP (Model Context Protocol)** — structured, but huge schema overhead eats the context window.

AXI claims the structured reliability of MCP at the token cost of a CLI. The benchmarks back it up.

## The 10 principles
1. **Token-efficient output** — emit [[TOON Format|TOON]] (~40% fewer tokens than JSON)
2. **Minimal default schemas** — 3–4 fields per list item, not 10
3. **Content truncation** — truncate big text with a size hint + `--full` escape hatch
4. **Pre-computed aggregates** — include counts/status so the agent doesn't round-trip
5. **Definitive empty states** — say "0 results" explicitly, never ambiguous blank output
6. **Structured errors & exit codes** — idempotent mutations, no interactive prompts
7. **Ambient context** — offer an opt-in `SessionStart` hook, plus an on-demand skill
8. **Content first** — running with **no args** shows live data, not help text
9. **Contextual disclosure** — suggest next-step commands after each output
10. **Consistent help** — concise per-subcommand reference when the agent asks

## Why it matters for Claude Code
Tools built this way are cheaper and more reliable for Claude to use than equivalent MCP servers. Published benchmarks (Claude Sonnet 4.6):

| Domain | AXI tool | vs CLI | vs MCP |
|--------|----------|--------|--------|
| GitHub | `gh-axi` 100% success, $0.050 | `gh` 86%, $0.054 | MCP 87%, $0.148 |
| Browser | `chrome-devtools-axi` 100%, $0.074 | — | MCP 99%, $0.101 |

## How to use it
- **Build your own AXI:** `npx skills add kunchenguid/axi` installs the AXI skill — design guidelines + scaffolding your agent references while building an agent-facing CLI.
- **Use reference AXIs:** `npm i -g gh-axi chrome-devtools-axi`, then in `CLAUDE.md`: *"Use `gh-axi` for GitHub and `chrome-devtools-axi` for browser automation."*

## Related
- [[axi (framework)]] — the actual repo (skill + benchmark harnesses)
- [[TOON Format]] — the output format
- Every tool: [[tasks-axi]], [[lavish-axi]], [[no-mistakes]] are all "AXIs"
