---
weight: 50950
title: "Magnitude"
description: "The SSD-streaming trick Slotstream and edge0 run by hand, turned into a cross-platform engine that auto-tunes its kernels to your actual chip and plugs into the agent you already use."
icon: "bolt"
date: "2026-11-30"
lastmod: "2026-11-30"
draft: false
---

[Slotstream](/docs/ai/slotstream/) proved the trick on one Mac, and
[edge0](/docs/ai/edge0/) pushed it to the opposite extreme — phone-class memory.
[Magnitude](https://github.com/magnitudedev/magnitude) is the general-purpose,
production-grade version of the same idea: an open-source inference engine that
spreads a model across GPU, RAM, and SSD so it runs on the machine you already have,
on **Apple Silicon, NVIDIA, AMD, Intel, or a bare CPU** — not just one platform.
Apache-2.0.

## Why this isn't just another runner

Most sparse mixture-of-experts models only activate a small slice of their total
weights per token — a few percent for the biggest ones. Magnitude keeps the shared
layers and the most-used experts in VRAM, the next tier in system RAM, and streams
the rest from NVMe on demand, predicting and prefetching the experts a token is
about to need before the GPU asks for them. That's the same shape of trick as
Slotstream and edge0, generalized: instead of one hand-tuned setup for one chip, it
profiles your actual hardware and configures itself, then writes kernels tuned to
that specific chip rather than shipping one kernel for every GPU the way other local
engines do — the project claims over 2x Ollama's speed from that alone, with
published benchmarks to check it against.

## Install

A downloadable installer for macOS (Apple Silicon or Intel), Windows, and Linux
(.deb/.rpm/.pkg.tar.zst, x64 and ARM64) from
[magnitude.dev/download](https://magnitude.dev/download), or CLI-only for a server:

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex           # Windows PowerShell
```

Docker images are available too. Any GGUF checkpoint from Hugging Face in a
supported family works, including other people's fine-tunes and quants — Magnitude
recommends models for your specific machine before you download anything.

## What it plugs into

One click wires it into **Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My
Pi, and Cline**; anything else talks to it over the OpenAI-compatible API, the same
way [Ollama](/docs/ai/ollama/) exposes a local model to whatever reads that
protocol. It's built for several agents hitting it at once — flexing KV memory and
sharing prefix caches across concurrent sessions rather than treating each one as an
isolated load.

Streaming weights from SSD is read-only, so it costs no flash wear, and KV memory
shrinks automatically when a session goes idle so the machine stays responsive
between requests rather than holding memory hostage to a conversation nobody's
continuing.

Free, private, no API keys or token costs once a model is downloaded, and nothing
leaves the machine.

## Next

A model worth naming specifically, for how far quantization can go without giving
up agentic coding → [Ternary Bonsai 2.5 27B](/docs/ai/ternary-bonsai/)
