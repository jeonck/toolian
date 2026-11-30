---
weight: 53375
title: "fast-anything"
description: "Profile your app, have an agent port only the slow 5% to Rust, and prove the port is correct by replaying real calls before it's ever switched on."
icon: "speed"
date: "2026-11-29"
lastmod: "2026-11-29"
draft: false
---

"Rewrite it in Rust" is usually the wrong advice — most of an app's runtime sits in a
handful of functions, and rewriting the other 95% buys you nothing but risk.
[fast-anything](https://github.com/EL4CTEO/fast-anything) finds the slow 5%, has your
coding agent port *only that*, and proves the port returns the same results on real
recorded calls before it ever gets switched on. Reversible, one function at a time.
MIT licensed.

```bash
npm i -g @el4cteo/fast-anything   # or: cargo install fast-anything
fast-anything doctor               # checks the profiler and your Rust toolchain
fast-anything go --agent claude -- python app.py
```

`--agent` takes `claude`, `codex`, or any command that reads a prompt on stdin. Use
whatever command you'd normally run the app with — `node app.ts`, `go run .`,
`gradle run`, `dotnet run`.

## The actual sequence

`go` chains these; each also runs standalone:

| Command | What it does |
|---|---|
| `scan -- <cmd>` | Profiles the running app, ranks functions by time and portability |
| `port [id]` | Records real calls, generates a one-function Rust crate plus a `TASK.md` for the agent |
| `verify` | Builds the port, replays every recorded call against it |
| `enable` / `disable` | Flips the Rust version on or off |
| `bench` | Times the whole app, original vs. ported, with an A/A noise control |
| `report` | A markdown + SVG card, ready to paste into a PR |
| `status` / `doctor` | Where things stand / what's installed |

`scan --duration 30` for long-running servers and GUIs, `--calibrate` to measure the
profiler's own overhead first, `--explain` to sanity-check setup without running
anything.

## Proof, not vibes

This is the section worth reading before trusting it with anything real, and the name
of the README's own section:

- Every port replays against **up to 500 real recorded calls**, plus edge cases the
  agent didn't choose — NaN, ±infinity, `-0.0`, empty input, non-ASCII, oversized input
  — answered by the *original* function.
- **Every 5th call is held out from the agent during porting**, specifically so the
  port can't special-case exactly what it was shown.
- **Nothing is enabled until every case matches**, and a port that comes out slower
  per call stays disabled regardless.
- `FAST_ANYTHING_DISABLE=1` reverts to the original at any time, no redeploy needed.

The held-out-calls detail is the one worth sitting with: it's the same instinct as a
train/test split, applied to a code port instead of a model, specifically because an
agent generating both the port and its own test cases is exactly the setup where a
plausible-looking but wrong implementation sails through.

## The numbers, and the caveat that matters more than them

| App | Before | After |
|---|---|---|
| Python fuzzy dedupe | 4.91s | **42ms — 116×** |
| PHP fuzzy dedupe | 2.94s | **53ms — 55×** |
| Go fuzzy dedupe | 3.02s | **144ms — 21×** |
| TypeScript fuzzy dedupe | 3.11s | **155ms — 20×** |
| C mandelbrot | 431ms | **127ms — 3.4×** |
| Java fuzzy dedupe | 3.50s | **1.18s — 3×** (11× on the function; the rest is JVM startup) |

From the maintainer's own `examples/`, reproducible, on a 12-thread i5-10500. The
honest caveat sits right in the README: **generated ports are multithreaded**, using
all available cores, so whole-app speedups scale with the machine's thread count —
don't expect the 116× on a 2-core box. It also ports the *outermost* loop it can reach,
so the app crosses the Rust boundary once per run rather than millions of times inside
a hot loop.

## What it can port

Python, JavaScript/TypeScript (native bindings via PyO3/napi-rs), Ruby, Java, Kotlin,
Go, PHP, C/C++, C#, and R — everything except Python and JS/TS calls the Rust port
through one plain C entry point, no headers required. The constraint that actually
matters: **top-level, deterministic functions that take plain data** — numbers,
strings, lists, maps, arrays. `scan` tells you exactly why anything else can't move
yet, rather than silently skipping it.

Android apps are profiled, not ported — `fast-anything scan --android com.example.app`
runs `simpleperf` over adb on a debuggable/profileable build to rank the app's own
methods, since Android runs on ART. It's ranking only; nothing gets rewritten and ART
timings never get compared against host numbers.

## Wired for an agent to drive, not just a human to read

```bash
/plugin marketplace add EL4CTEO/fast-anything   # Claude Code
/plugin install fast-anything@fast-anything

claude mcp add fast-anything -- fast-anything mcp   # MCP server, any client
```

A bundled [skill](https://github.com/EL4CTEO/fast-anything/blob/main/skills/fast-anything/SKILL.md)
teaches any agent the scan → port → verify → enable loop directly, and every command
takes `--json` for scripting. This is the same "agent drives the tool, verification
happens outside the agent's own say-so" shape as
[Flashwright](/docs/ai/flashwright/)'s agent mode and
[Agentic SDLC Kit](/docs/ai/agentic-sdlc-kit/)'s independent acceptance-verification —
a pattern worth noticing by now rather than a coincidence.

## Next

A performance rewrite is one kind of change to check — an ordinary PR is another →
[Open Code Review](/docs/ai/open-code-review/)
