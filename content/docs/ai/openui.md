---
weight: 52050
title: "OpenUI"
description: "Describe a UI component in plain language and watch it render live, then convert the same result to React, Svelte, or Web Components — an open-source v0, bring your own model."
icon: "widgets"
date: "2026-12-07"
lastmod: "2026-12-07"
draft: false
---

[Frontend Design Skills](/docs/ai/frontend-design-skills/) gives a coding agent taste
for the markup it writes by hand. [OpenUI](https://github.com/wandb/openui) skips the
hand-writing step: describe a component, watch it render live as HTML, then ask for
changes or convert it to React, Svelte, or Web Components. It's from Weights &
Biases — built originally as an internal prototyping tool for their own
next-generation tooling — and the README's own framing is blunt: "it's like v0, but
open source and not as polished." Apache-2.0.

## Bring your own model

OpenUI doesn't ship a model of its own — it's a thin, LiteLLM-backed layer over
whichever one you point it at: OpenAI, Anthropic, Groq, Gemini, Cohere, Mistral, any
OpenAI-compatible endpoint (LocalAI and similar), or Ollama for a fully local setup.
Image-capable local models matter here specifically because OpenUI can take a
screenshot or sketch as input, not just a text prompt — [Llava](https://ollama.com/library/llava)
is the Ollama model the project tests against for that.

## Running it

```bash
export ANTHROPIC_API_KEY=xxx
docker run --rm --name openui -p 7878:7878 \
  -e ANTHROPIC_API_KEY \
  -e OLLAMA_HOST=http://host.docker.internal:11434 \
  ghcr.io/wandb/openui
```

Then open `http://localhost:7878`. From source, with [uv](https://github.com/astral-sh/uv):

```bash
git clone https://github.com/wandb/openui
cd openui/backend
uv sync --frozen --extra litellm
source .venv/bin/activate
export OPENAI_API_KEY=xxx
python -m openui
```

A `docker-compose` path bundles an Ollama container too, pulling `llava` on first
run — the README's own disclaimer is honest about it: expect this to be slow without
a GPU passed through to the container.

## Worth knowing before you lean on it

Last meaningful activity on the repo has trended toward dependency and CI upkeep
rather than new features — it still works as described, but don't expect it to track
the newest model APIs the day they ship the way a funded product would. A [hosted
demo](https://openui.fly.dev) exists if you just want to see the live-render loop
before setting up API keys.

## Next

A far more opinionated, single-purpose skill — scroll-driven parallax microsites
built around a model feature that only just shipped →
[nano-banana-parallax](/docs/ai/nano-banana-parallax/)
