---
weight: 51955
title: "Product Engineering"
description: "38 agent skills, from three live products, that take a build from evidence and a proposal through a fresh-reviewer release gate to paying users in production — for PMs and founders who don't read the code line by line."
icon: "rocket_launch"
date: "2026-11-29"
lastmod: "2026-11-29"
draft: false
---

[Agentic SDLC Kit](/docs/ai/agentic-sdlc-kit/) is a process for engineers who read
every requirement ID and every diff. [Product
Engineering](https://github.com/phuryn/product-engineering) is the same shape of
idea — a skill pack that carries a build end to end — aimed one level up, at the
people who decide *what* gets built and *whether it's good enough to charge for*,
not at the code itself. 38 Agent Skills across six packs, MIT, from [The Product
Compass](https://www.productcompass.pm), built from three of the author's own live
products (a Q&A tool, an uptime monitor, and a multi-agent coding relay) rather than
written in the abstract.

## Who it's actually for

Product managers, founders and designers who ship with a coding agent and check the
*product*, not every line the agent writes; engineers who own more than the code —
deciding what to build and running it in production with real users and real
payments; and anyone running more than one agent, where one session coordinates,
another builds, and a third reviews what the second one did. A reviewer session is
meant to start with none of these skills installed — that's the point of it never
having seen the build.

## Evidence in, paying users out

The eight-step arc the skills walk: say what you have → a researched proposal with
sourced screens and open decisions → (complex changes only) a plan with the key
assumptions surfaced → a build where one session never reviews its own work → a
click-through of what shipped → a release review where docs, tests and code get
checked against each other → a release you say go to → production, where
analytics and support notes feed the next round. A change you can verify in a
minute skips straight to build-and-check; only real complexity earns a written
plan.

```text
product        — what to build: propose, competitor-analysis, market-segments,
                  beachhead-segment, value-curve, value-proposition, growth-loops
ai-shipping    — shipping an app you'd sign: code-review, independent-review,
                  intended-vs-implemented, release-gate, test-harness, document-app,
                  derive-tests, static-audit
agent-teams    — delegation: Codex, Claude Code or Grok as peer, builder, or reviewer
agent-harness  — handover, retro, agent-instructions, guardrail-hooks, flight-deck
app-stack      — a SaaS on Next.js/Supabase/Clerk/Netlify: auth, production db,
                  environments, legal pages, transactional email, product analytics,
                  uptime monitoring, an MCP server, embedded agents
work-humanizer — edits AI-sounding prose, or interviews you for a draft
```

`/product:start-here` (Codex: `$product:start-here`) is the one skill you always
invoke yourself — tell it what you have, and it reads the repo and your brief to
say where things stand and what comes next.

## What actually guards the "verified" claim

The same discipline [Agentic SDLC Kit](/docs/ai/agentic-sdlc-kit/)'s
`acceptance-verification` applies, generalized to the whole release: before every
deploying push, and again before a release, a fresh reviewer session that never saw
the build — by default the first installed of Codex, Claude Code or Grok — reads
the change round after round until one pass finds nothing the change introduced
above low severity and nothing high or critical of any age. One proposal artifact
holds the research, screens and open decisions, and the build reads *it*, never a
pile of decision records that go stale. Tests land with the change, each fix paired
with a test that failed before it existed — not written speculatively up front.

## Install

```text
Please install skills from phuryn/product-engineering on GitHub in this project
only. Enable auto updates.
```

Said to an agent in the project folder, that's the whole install in Claude Code or
the Claude desktop app — it turns the six packs on project-scoped
(`.claude/settings.json`) with background updates, then `/product:start-here`
picks up from there. Claude Code and Codex read skills from different locations,
so a coordinating agent and a Codex builder each need their own install; the
builder specifically needs `app-stack` for its screens and MCP server, which its
brief will name. By hand: `claude plugin marketplace add phuryn/product-engineering`
then `claude plugin install <pack>@product-engineering` per pack, or for any other
agent that reads `SKILL.md` folders (Cursor, Gemini CLI, OpenCode, Copilot,
Windsurf), `npx skills add phuryn/product-engineering` (needs Node 22.20+).

## Not a replacement for engineering discipline — a layer above it

The project's own contrast table against "collections written for engineers" is
blunt about the trade: no ticket-by-ticket spec, no line-by-line code review, tests
land with the change rather than first — because the thing being checked is
whether the *product* decision was right and the release is safe to point at paying
users, not whether the diff matches a ticket. It's a companion to the skills, not a
substitute for [Agentic SDLC Kit](/docs/ai/agentic-sdlc-kit/)'s traceability if
that's the risk you're actually managing; the two are aimed at different failure
modes and can run side by side.

## Next

The minimalist opposite — two files instead of thirty-eight skills →
[sdd-app-template](/docs/ai/sdd-app-template/)
