---
title: Quick Install Cheatsheet
tags: [guide, install, cheatsheet, setup]
created: 2026-06-24
---

# Quick Install Cheatsheet

The fastest path to each published tool. Prefer **skills** where offered — the CLI then comes on demand via `npx`, and Claude loads the skill automatically when you ask. See [[Local Build Status]] for running the local builds instead.

## Prerequisites
- **Claude Code** signed in (`claude`), plus `git` + GitHub auth (`gh auth login`).
- **Node** (for npm/npx tools) and **Go** (only if building the Go tools from source).

## Per-tool install

### [[tasks-axi]] — agent backlog
```sh
npx skills add kunchenguid/tasks-axi --skill tasks-axi -g   # recommended (all projects)
# or: npm install -g tasks-axi && tasks-axi setup hooks      # ambient backlog each session
```

### [[lavish-axi]] — HTML review surfaces
```sh
npx skills add kunchenguid/lavish-axi --skill lavish        # recommended
# then in Claude:  /lavish let's discuss our plan here
# or: npm install -g lavish-axi && lavish-axi setup hooks
```

### [[gnhf]] — overnight autonomous loop
```sh
npm install -g gnhf
# usage (inside a clean repo):  gnhf "your objective"
```

### [[treehouse]] — worktree pool
```sh
curl -fsSL https://kunchenguid.github.io/treehouse/install.sh | sh   # macOS/Linux
# or: go install github.com/kunchenguid/treehouse@latest
```

### [[no-mistakes]] — push gate
```sh
curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh | sh
# then per-repo:  no-mistakes init   (also installs the /no-mistakes skill)
```

### [[firstmate]] — fleet commander (no install — it's a directory)
```sh
gh auth login
git clone https://github.com/kunchenguid/firstmate
cd firstmate && claude        # AGENTS.md takes over; it offers to install the rest
```

### [[axi (framework)]] — reference AXIs + build-your-own
```sh
npm install -g gh-axi                # GitHub operations
npm install -g chrome-devtools-axi   # browser automation
npx skills add kunchenguid/axi       # scaffold your own AXI
# Add to CLAUDE.md: "Use gh-axi for GitHub and chrome-devtools-axi for browser automation."
```

## Suggested order for a fresh setup
1. **axi reference AXIs** (`gh-axi`, `chrome-devtools-axi`) + line in `CLAUDE.md`.
2. **tasks-axi** + **lavish-axi** skills (`-g`) — ambient backlog + review surfaces everywhere.
3. **treehouse** + **no-mistakes** — isolation and the ship gate.
4. **gnhf** — for unattended long runs.
5. **firstmate** — when you want to command a whole crew at once (it ties the rest together).

## Related
- [[Make Claude Code Overpowered]] — how to actually *use* them together
- [[Local Build Status]] — running the local builds in `repos/`
- [[00 - START HERE]] — vault index
