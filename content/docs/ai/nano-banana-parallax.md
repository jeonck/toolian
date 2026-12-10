---
weight: 52075
title: "nano-banana-parallax"
description: "An Agent Skill that builds scroll-driven, multi-plane parallax microsites from a brief — generating each depth layer as a transparent 4K PNG with Gemini's Nano Banana 3, then grading the result with automated Playwright contrast QA."
icon: "layers"
date: "2026-12-10"
lastmod: "2026-12-10"
draft: false
---

[OpenUI](/docs/ai/openui/) renders a described component live, in whatever
framework you ask for.
[nano-banana-parallax](https://github.com/google-gemini/demolab/tree/main/skills/nano-banana-parallax)
is narrower and far more opinionated: it's an Agent Skill, from Google's Gemini
team, for exactly one job — a scroll-driven, cinematic 2.5D storytelling
microsite, built around a model capability that didn't exist until recently.
Apache-2.0, part of the [Gemini DemoLab](https://github.com/google-gemini/demolab)
skill collection alongside `deep-research` and `gemini-frontend-design`. The
repo's own disclaimer is worth repeating: despite coming from the google-gemini
org, **this is not an officially supported Google product.**

## What makes this possible now

Gemini Nano Banana 3 (`gemini-nano-banana-3`) is, per the skill's own framing, the
first Nano Banana model with **native image transparency** — it can return a true
4-channel RGBA PNG directly, rather than a flat image you'd have to matte out
yourself. That's the whole trick the skill is built around: generate a background
plate (`z-scene`) opaque, then generate midground and foreground layers
(`z-mid`, `z-near`) with a transparent background and a reference image of the
scene plate, so they composite cleanly without a separate background-removal
step.

## The five-stage workflow

1. **Plan the whole frame first** — 5-6 scenes (a full-bleed cover, 3+ middle
   scenes, a finale), each with three real depth planes, before generating
   anything.
2. **Design a subject-authentic identity** — typography and copy matched to the
   brief rather than reused from a prior build; direct, concrete headlines
   instead of "quiet," "whisper," or other AI-mood-cliché filler the skill
   explicitly tells the agent to avoid.
3. **Generate and check 4K assets layer by layer**, via a bundled Node.js
   pipeline (`layer_pipeline.mjs`): `generate` → `export-base`/`clean-rgba` →
   `inspect-alpha`, inspecting the opaque scene plate for open sightlines
   *before* generating the transparent layers on top of it.
4. **Engineer the stage** — a fixed-position `16:9` layer stack with slight
   overscan, height-aware copy scaling, asymmetric edge-clamping so transparent
   inner edges can travel further than opaque outer ones, and a hard cap of six
   active 4K textures on screen at once.
5. **Verify with automated QA** (`qa_capture.mjs`): Playwright captures desktop,
   short-laptop, and mobile viewports plus reduced-motion and transition-boundary
   frames, then runs `check-contrast` — WCAG 2.1 ratios, worst-15%-of-pixels
   contrast, and background-luminance variance — failing the build on any
   violation rather than relying on a human skimming screenshots.

## Install

```bash
npx skills add google-gemini/demolab --skill nano-banana-parallax
```

Also installable via the Context7 skills CLI, the Antigravity `agy` CLI, a Claude
Code plugin marketplace, Cursor's `/add-plugin`, or OpenAI Codex's plugin
commands — see the [DemoLab README](https://github.com/google-gemini/demolab) for
each exact command.

```bash
cd {skill_dir}/scripts && npm install && npx playwright install chromium
export GEMINI_API_KEY=your-key   # or GOOGLE_API_KEY
```

Image generation calls go out live against your Gemini API key at asset-build
time; the shipped static site itself makes zero runtime API calls and ships with
no keys embedded.

## The failure modes it names explicitly

The skill's own "things to avoid" section is unusually specific, which is worth
reading even if you don't install it: flat single-layer chapters or fake
CSS-gradient-veil parallax standing in for real depth, same-edge "yo-yo" wipe
transitions that look mechanical, UI numbering (`01`, `02`, `Stage 1`) or
eyebrow/kicker lines above headlines, scroll-cue affordances, and em-dashes —
the kind of AI-generated-microsite tells that are easy to miss until someone
points at the list.

## Next

Those are other people's expertise packaged. Now package your own →
[book-to-skill](/docs/ai/book-to-skill/)
