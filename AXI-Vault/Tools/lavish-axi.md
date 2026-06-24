---
title: lavish-axi (Lavish Editor)
tags: [tool, axi, npm, cli, review, html, human-in-the-loop]
type: npm-cli
repo: https://github.com/kunchenguid/lavish-axi
npm: https://www.npmjs.com/package/lavish-axi
local_build: built (dist/cli.mjs)
created: 2026-06-24
---

# lavish-axi — "For when a rich editor is not rich enough"

> HTML is the new markdown. Lavish opens agent-generated HTML artifacts in a local browser so you can point at things and send feedback back to the agent.

## What it is
A CLI + local HTTP server. The agent writes an `artifact.html`; you run `lavish-axi artifact.html`; it opens in your browser where you can **annotate elements, select text, queue prompts, and chat** — then the agent picks your feedback up via `lavish-axi poll`. Closes the human↔agent loop on anything visual instead of falling back to screenshots and "tell me what to change." It's an [[AXI - Agent eXperience Interface|AXI]].

## Why it makes Claude Code more powerful
- **Turns prose answers into interactive review surfaces** — plans, comparisons, diagrams, tables, code diffs, slides.
- **Precise feedback** — click an element or highlight text; the agent gets the exact target, not a vague description.
- **Layout audit** — the injected SDK detects overflow/clipped/overlapping text in the *real* browser render and tells the agent to fix it *before* bugging you.
- **Local only** — no cloud; state stays under `.lavish-axi/`.

## Install
```sh
# Recommended: install the skill (no npm install needed)
npx skills add kunchenguid/lavish-axi --skill lavish

# Then in Claude Code:
/lavish let's discuss our plan here

# Optional: global CLI + ambient open-sessions in every agent session
npm install -g lavish-axi
lavish-axi setup hooks      # SessionStart hook (Claude Code / Codex / OpenCode)
```
> Local build: `node repos/lavish-axi/dist/cli.mjs` — see [[Local Build Status]].

## Key commands
```sh
lavish-axi                       # show current sessions + usage guidance
lavish-axi <file.html>           # open/resume a review session in the browser
lavish-axi poll <file.html>      # long-poll until you send feedback (leave it running!)
lavish-axi end <file.html>       # end a session
lavish-axi stop                  # shut down the background server
lavish-axi playbook [id]         # focused artifact guidance (diagram/table/plan/code/...)
lavish-axi design                # Tailwind v4 + DaisyUI v5 CDN fallback + Mermaid tooling
```

## How to use it with Claude Code
1. Install the skill.
2. Ask for anything easier to *see*: *"make me a visual plan / comparison / diagram for X."*
3. Claude writes the HTML, runs `lavish-axi <file>` (browser pops open), then `lavish-axi poll` and waits.
4. You annotate / select text / type feedback in the browser → Claude receives it and iterates.

## Good to know
- **File-path identity** — sessions are keyed by the canonical HTML path; no opaque IDs.
- **Live reload** — watches the artifact file; preserves scroll position across reloads.
- **Design priority order** — Lavish injects *no* design system so artifacts stay portable; the agent should match the subject project's design, and only fall back to `lavish-axi design` (DaisyUI `luxury` theme) when nothing else applies.
- **Server self-cleans** — stops after the last session ends or after `LAVISH_AXI_IDLE_TIMEOUT_MS` (default 30 min).
- **Networking** — binds to loopback by default; binding beyond `127.0.0.1` exposes an unauthenticated file server, so only on a trusted network.
- Playbook IDs: `diagram, table, comparison, plan, code, input, slides`.

## Related
- [[firstmate]] uses lavish-axi to give the captain rich review surfaces for complex decisions
- [[AXI - Agent eXperience Interface]], [[TOON Format]]
