---
title: TOON — Token-Optimized Object Notation
tags: [concept, toon, format]
created: 2026-06-24
---

# TOON — Token-Optimized Object Notation

The output format that [[AXI - Agent eXperience Interface|AXI]] tools emit instead of JSON. Website: https://toonformat.dev

## Why
JSON repeats every key on every row and spends tokens on `{`, `}`, `"`, `:`. For an agent reading tool output, that's pure overhead. TOON declares the shape once, then streams compact rows — roughly **40% fewer tokens** than equivalent JSON.

## What it looks like
A list in TOON declares its fields in a header, then one terse row per item:
```
in_flight[1]{id,title,kind,repo}:
  demo-login-k3,fix flaky login test,ship,myapp
summary:
  queued: 1
  ready: 1
```
The `[1]` is the count (principle #4, pre-computed aggregate). `{id,title,kind,repo}` is the minimal schema (principle #2). Compare to the JSON you'd otherwise send the model.

## Where you'll see it
- [[tasks-axi]] dashboard and `list` output
- [[lavish-axi]] `poll` responses and home output
- [[no-mistakes]] `axi` agent interface
- Any tool calling itself "an AXI"

## Takeaway for you
You don't write TOON — the tools emit it. Just know that when a tool's output looks like terse CSV-with-a-header, that's TOON keeping your context window cheap.

## Related
- [[AXI - Agent eXperience Interface]]
