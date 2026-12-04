---
weight: 51650
title: "OpenMausBot"
description: "Several agents in a chat app, each with its own model, cloud computer, and connected apps — the open-source answer to Grok Bot, Meta Muse, OpenAI dots, and Cue by Manus, running on the Claude or Codex CLI you already have."
icon: "forum"
date: "2026-12-04"
lastmod: "2026-12-04"
draft: false
---

[Luvus](/docs/ai/luvus/), [Orca](/docs/ai/orca/), and [herdr](/docs/ai/herdr/) each
answer "several agents at once" with panes, worktrees, or terminals.
[OpenMausBot](https://github.com/milind-soni/OpenMausBot) answers it with a fourth
shape entirely: a Telegram-style chat app where every contact in the sidebar is a
real agent — Claude or Codex running locally, or Grok Build — with its own
personality, model, cloud computer, and connected apps. It's the open-source version
of a shape four closed products shipped within seven weeks of 2026 (Grok Bot, Meta
Muse, OpenAI dots, Cue by Manus), rebuilt local-first on the agent CLIs and
subscriptions you already have. Apache-2.0, except an `enterprise/` folder under its
own source-available license — delete that folder and what's left is the open-source
edition.

## What a "bot" actually is here

Each bot in the sidebar is a full agent session, not a persona layered on one shared
model: its own model (switchable mid-conversation from a provider rail), its own
cloud Linux desktop or isolated local VM (or, on macOS and Ubuntu Xorg after explicit
opt-in, your own computer), and its own set of connected apps through Composio —
Gmail, Slack, GitHub, Notion, and hundreds more, OAuth'd once and usable by every bot.
Shell commands, file edits, and questions surface as inline approval cards (Allow /
Deny / answer in chat) rather than running unattended.

## Local-first, by construction

A small harness server on `127.0.0.1` owns every agent process — transcripts, keys,
and events live in `~/.openmausbot`, not a vendor's cloud. Drivers wrap each
provider's native protocol (Claude and Codex over their local CLIs, Grok Build over
its SDK via ACP) into one canonical event stream; an unknown or misconfigured driver
degrades to "unavailable" rather than taking the rest of the fleet down with it.

```text
App (React, :5199) ──HTTP commands──> Harness server (127.0.0.1:8799)
App <──one SSE stream── Harness server ──drives──> claude / codex / Grok Build CLIs
                         Harness server ──Boat API──> cloud computer
                         Harness server ──Composio Session──> Gmail · Slack · GitHub …
```

## Install a whole team, not one bot at a time

[BotMRR](https://botmrr.io) hosts outcome-driven team packages as a single portable
Markdown file (structured YAML frontmatter the app reads for a one-click install;
ordinary Markdown underneath that a person, or another model, can just read).
Importing one reviews and creates the bots, a Chief of Staff, channels, playbooks,
and a connector checklist before anything runs — connections stay off until
approved, routines arrive paused, and packages never carry credentials or memory.

## Reaching it from outside the app

A stdio MCP server exposes a deliberately bounded control plane — inspect bots and
channels, read transcripts, create and configure bots, send work, wait for
completion, switch models — to Claude Desktop, Cursor, or another MCP client,
without exposing approval grants, deletion, or computer lifecycle. For scripts and
CI, the `openmausbot` CLI drives a running workspace headlessly:

```sh
openmausbot team apply team.yaml
openmausbot run "Room Lead" "Rehearse the launch of https://example.com" --export ./out
```

## Install

```sh
npm install -g openmausbot
openmausbot
```

Or `npx openmausbot` without a global install — first launch walks through choosing
AI access and a model with arrow keys. Packaged desktop builds (signed/notarized
.dmg for Apple silicon and Intel Mac, a Windows installer, a `.deb`/AppImage for
Ubuntu 24.04, an `.rpm` for Fedora) are on the
[releases page](https://github.com/milind-soni/OpenMausBot/releases/latest); from
source it's `pnpm install` plus `pnpm dev:server` and `pnpm dev`, needing Node 24+
and at least one engine — the `claude` or `codex` CLI logged in, or Grok Build,
which ships with the app.

## Next

Whichever agents you run, they work better with a map of the repository →
[Graft](/docs/ai/graft/)
