---
weight: 53350
title: "Flashwright"
description: "A drop-in Playwright fork that runs the same tests 2–4× faster — reused browser contexts, event-driven waits instead of polling, and a warm session that reruns one test in 72ms for an agent iterating on a fix."
icon: "bolt"
date: "2026-11-24"
lastmod: "2026-11-24"
draft: false
---

[promptfoo](/docs/ai/promptfoo/), [DeepEval](/docs/ai/deepeval/) and
[Langfuse](/docs/ai/langfuse/) answer "is the model's output any good." If your project
also has end-to-end tests, there's a second bottleneck in that loop: waiting for the
suite to finish. [Flashwright](https://github.com/xcodebeast/flashwright) is a fork of
Playwright 1.64.1 that runs the **same tests, same API, same `npx playwright test`**,
in a quarter to a half the time.

Apache-2.0, independent — not affiliated with Microsoft, and the README says so
explicitly.

## Drop it in

```bash
npm i -D @playwright/test@npm:flashwright-test
npx playwright install chromium
npx playwright test
```

Your imports and commands don't change — Flashwright publishes its packages under
aliases for Playwright's own package names. Using the library without the test runner
is the same swap: `playwright@npm:flashwright`, `playwright-core@npm:flashwright-core`.
Browsers, configs, reporters, the trace viewer, codegen and the VS Code extension all
stay Playwright's. Needs Node 22.18+; it also runs on Bun, where stock Playwright 1.64.1
can't even parse a TypeScript config.

## Where the time actually goes

- **Reused browser context.** Each worker keeps one context and hands each test a new
  tab, resetting storage, permissions and routes between tests — Firefox and WebKit
  reuse the tab too. `isolation: 'strict'` gets you a fresh context per test if you need
  it.
- **Event-driven waits instead of backoff polling.** Actions and assertions react to
  page changes directly rather than waiting through a 20–500ms backoff loop; an
  assertion can fail early once nothing left can change the page before its timeout.
- **No animation-frame wait before a click** — the hit-target check that verifies the
  element actually receives the input still runs; only the wait for it to stop moving is
  gone. `waitForAnimations: true` restores it for an app that ignores input mid-animation.
- **Earlier start, less per-call work.** Workers and browsers start while the CLI is
  still reading the config, longest tests run first across workers, and locator queries
  skip repeated style/accessible-name recomputation.

On the maintainers' own numbers: **1.8–2× faster than Playwright** across a 24-test
TodoMVC suite ported to nine frameworks, and **2.04–4.10× faster** (avg 2.83×) across
Playwright's own 18-scenario benchmark matrix — sign-in flows, an 8,500-element admin
page, failures, screenshots, visual diffs. Compatibility is checked against Playwright's
own test suites on the same machine: `tests/page` passes 2616/2616, `tests/stress`
finishes its 1100 tests in 20s instead of 49s. [Full methodology and reproduction
steps](https://github.com/xcodebeast/flashwright/blob/main/docs/benchmarks.md) are in
the repo if the numbers matter enough to verify yourself.

## The part that matters for an agent re-running tests

A **warm session** keeps a browser alive for up to five minutes after your last local
run, outside CI. A single test rerun drops from 0.6–0.7s to **under 0.1s** — the
difference between an agent waiting out a fresh browser launch after every edit and
not. `FLASHWRIGHT_SESSION=0` turns it off; it's already off by default on Windows, in
CI, and while debugging.

Three more pieces aimed squarely at an agent loop rather than a human watching a
terminal:

- `npx playwright doctor --json` — machine-readable readiness check before a run starts.
- Agent mode writes `test-results/summary.json` and keeps passing-test output out of
  the way, with failed locators suggesting what the page actually has.
- `playwright mcp --adaptive-settle` lets an MCP-driven browser session return as soon
  as the page settles, instead of a fixed 500ms wait on every step.

If you've read the [Agentic SDLC Kit](/docs/ai/agentic-sdlc-kit/) page, this is the
literal mechanism behind "every suite re-run fresh from a cold local stack" costing
less than it sounds like it should.

## What you're actually trading for the speed

The API is compatible, but the defaults change what a test can observe — worth reading
before you point it at a flaky suite and blame the framework:

| Behavior | Default | Restore Playwright's |
|---|---|---|
| Context per test | Reused, reset between tests | `isolation: 'strict'` |
| Pointer actions | No animation-settle wait | `waitForAnimations: true` |
| Assertion timeout | Can fail early on an idle page | `failFastWhenIdle: false` |
| Worker test order | Longest tests first | `testOrder: 'file'` |
| Process lifecycle | Warm session persists locally | `FLASHWRIGHT_SESSION=0` |
| Screenshot PNGs | Same pixels, 1.6–1.9× larger files | — (baselines unaffected) |

Full differences and the migration/codemod path are in
[docs/migration.md](https://github.com/xcodebeast/flashwright/blob/main/docs/migration.md).

## Next

A fifth: proof that an agent's own performance rewrite didn't change what the code does →
[fast-anything](/docs/ai/fast-anything/)
