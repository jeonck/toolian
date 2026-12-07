---
weight: 150760
title: "Mimvox"
description: "A desktop app built specifically around cloning your own voice — OmniVoice for zero-shot speech, then RVC training to pull the timbre measurably closer to you, plus audiobooks and video redub. Source-available, non-commercial only."
icon: "graphic_eq"
date: "2026-12-07"
lastmod: "2026-12-07"
draft: false
---

[VoiceStudio](/docs/ai-media/voicestudio/) wraps [OmniVoice](/docs/ai-media/omnivoice/)
and other engines into a general speech workbench.
[Mimvox](https://github.com/tarpetos/mimvox) narrows the same local-first premise to
one specific job — cloning *your* voice as closely as possible — and adds a second
stage most TTS apps skip: it trains an RVC (Retrieval-based Voice Conversion) model on
your own recording and uses it to pull OmniVoice's zero-shot output closer to your
actual timbre.

## License first, because this is the part that differs most from its neighbors

Mimvox is **source-available, not open source** in the usual sense: PolyForm
Noncommercial License 1.0.0. You can use, change, and share the code for personal use,
study, research, hobby projects, and nonprofits/schools — but commercial use needs a
separate license from the author. The OmniVoice weights it speaks with, and the
NLLB-200 translation models used for dubbing, are themselves CC BY-NC 4.0, which is
why the whole project is scoped to non-commercial use regardless.

## The two-stage pipeline, and why it's measurably better than zero-shot alone

```
your recording ─► reference clip (15-30s) ─► OmniVoice (zero-shot, ~60 languages)
                                                       │
                          RVC timbre model, trained on your longer recording (Applio)
                                                       ▼
                                            speech in your voice
```

OmniVoice alone (the *Quick* preset, no training) gets you speaking in about a minute.
Training RVC on top — the *Standard* (6-7 min) or *Pro* (15-20 min) preset — measurably
tightens the match: Mimvox reports a speaker-similarity score (ECAPA) rising from about
0.81 to about 0.94 on an English paragraph, against 0.93 for your own real recordings
compared to each other. That's close enough to real recordings of you that the second
stage isn't cosmetic.

## What's actually useful beyond the core clone

- **Audiobooks**: feed it EPUB, DOCX, ODT, FB2, PDF, TXT, Markdown, HTML, RTF, or
  subtitles; it finds chapters from the book's structure and reads the whole thing in
  your voice, with pause/resume that survives closing the app. An optional local Gemma
  4 12B model can assign the narrator, male, and female lines to different voices.
- **Video redub**: drop a video and it translates and dubs it in your voice (or
  re-speaks, or converts the voice), separating the original music and sound effects
  from the old voice track and keeping them under the new one at the original balance —
  the picture is copied without re-encoding.
- **Native accent conversion**: a voice recorded in one language speaking another
  normally carries your accent; "Native (American)" has a native CMU-ARCTIC speaker say
  the text, then re-times it to your timbre, with no training required.
- **Recording quality checks**: every take gets a plain verdict (duration, peak level,
  clipping, noise floor, SNR) before you waste time training on bad audio.

## Local API and MCP, same premise as VoiceStudio

An OpenAI-compatible speech endpoint (`POST /v1/audio/speech`) plus a full RPC surface
for every engine method, and `mimvox-mcp` for Claude Desktop/Code and other MCP
clients — list voices, speak text, read a document as an audiobook, pause and resume
long jobs. `mimvox-server` runs the whole thing headless. Both are off by default; a
token is required the moment the API is exposed to the local network, never only to
this machine.

```bash
curl http://127.0.0.1:8765/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{"model": "mimvox", "voice": "My voice", "input": "Hello! This is my own voice."}' \
  -o hello.mp3
```

## Hardware reality check

8GB+ VRAM recommended (NVIDIA CUDA on Windows/Linux, AMD ROCm on Linux only and newer,
Apple Silicon via MPS — no Intel Mac support, no ARM Windows/Linux support since
PyTorch doesn't cover those GPUs). CPU-only works but a short sentence takes 1-4
minutes. Budget around 30GB of disk for the runtime and models, downloaded once from
Hugging Face during setup.

## The consent rule, stated as plainly as the project states it

Clone only your own voice, or a voice whose owner has given explicit permission —
never a recording lifted from a call, video, or podcast, and never to impersonate
someone, run a scam, or bypass voice identification. This is the same baseline every
voice-cloning tool in this category needs, and Mimvox's own README leads with it.

## Next

A heavier open-weight model built for scripted, multi-character scenes →
[Fish Audio Drama 3](/docs/ai-media/drama-3/)
