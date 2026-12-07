---
weight: 161100
title: "Luna Translator"
description: "Self-hosted live captions, translated speech, and session replay for face-to-face conversation or a livestream — the open-source client and backend; the actual translation still comes from a paid API."
icon: "translate"
date: "2026-12-03"
lastmod: "2026-12-03"
draft: false
---

[Sure](/docs/self-hosted/sure/) replaces a subscription outright. [Luna
Translator](https://github.com/VUILabsAI/Luna-Translator) replaces only half of
one: the Web frontend, Go backend, and iOS client are Apache-2.0 and run on your
own box, but the live speech recognition and translation still come from a paid
API — VUI Labs' own Luna service, or Alibaba Model Studio. There's no local model
and no GPU requirement, because none of the heavy work happens on your hardware;
what you're self-hosting is the session management, history, and sharing layer
around someone else's translation model.

## What it's actually for

Real-time captions and translated speech for a conversation, a presentation, or a
livestream, with up to three target languages and a saved, shareable session
afterward. The scenarios it names directly: a solo talk translated live, two people
switching sides in a Chinese–English conversation on one device, an OBS overlay
for streaming, a classroom lecture, and a two-way phone call — each with a
reference architecture, though several (Android, macOS, multiparty meetings) are
still "planned" rather than shipped.

## What's open and what isn't

| | Status |
|---|---|
| Web client, Go backend, Docker Compose deployment | Open source, Apache-2.0 |
| iOS client | Open source, Apache-2.0, solo mode only so far |
| Android, macOS clients | Planned, not yet published |
| Actual speech recognition and translation | Not in this repo — a paid Luna or Model Studio API key |

Without an API key, the whole stack still runs in **simulation mode**: fixed
sample captions and a tone, useful for checking the deployment works before paying
for anything, but it doesn't recognize or translate real speech.

## Install

```sh
git clone https://github.com/VUILabsAI/Luna-Translator.git
cd Luna-Translator
sh ./start.sh          # macOS / Linux
./start.ps1            # Windows PowerShell
```

The script builds the Web and backend images, waits for health checks, and prints
an auto-generated workspace password. Two containers, one data volume, no external
database — open `http://localhost:8088` and sign in.

To turn on real translation, copy `.env.example` to `.env` and set `DEMO_MODE=false`
plus `LUNA_API_KEY` (or the Model Studio variables for source transcription and the
German-input LiveTranslate path). Credentials stay in the backend; the browser only
captures and plays audio.

```dotenv
DEMO_MODE=false
LUNA_API_KEY=your-own-luna-key
```

Sessions persist to a local Docker volume — history, replay, and downloadable
source/translated WAV audio — and a shared snapshot link can be set to expire in
up to 30 days and revoked at any point.

## Next

The thing you actually self-host most often in this category isn't exotic — it's
getting into a machine you aren't sitting in front of →
[RustDesk](/docs/self-hosted/rustdesk/)
