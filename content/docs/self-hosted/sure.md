---
weight: 161000
title: "Sure"
description: "A full personal finance app — net worth, cashflow, an AI assistant over your own data — that survived its own company's shutdown because it was AGPLv3 the whole time."
icon: "savings"
date: "2026-12-03"
lastmod: "2026-12-03"
draft: false
---

[Resume Matcher](/docs/self-hosted/resume-matcher/) replaces a paid service;
[Sure](https://github.com/we-promise/sure) replaces one that no longer exists to be
paid to. It's a community fork of **Maybe Finance** — a well-funded startup (close
to $1 million spent on development) that built a genuinely complete personal
finance app, including an "Ask an Advisor" feature connecting users to a real
CFP/CFA, open-sourced the codebase when the business didn't work out, briefly tried
a hosted version, and then shut that down too. Because the code was AGPLv3 from the
start, none of that killed the app — it just meant the people still using it had to
start running it themselves. AGPLv3.

## What's actually in it

A Rails app behind Postgres and Redis: net worth and cashflow dashboards, account
and transaction tracking, and an AI assistant that answers questions against your
own financial data rather than a generic chatbot bolted on afterward. Multiple
clients hit the same server and the same data — a browser, a macOS desktop app (a
Tauri shell around the web app), a Flutter mobile app for iOS/Android (currently
focused on login and balances), a documented HTTP API with an OpenAPI spec, and an
MCP endpoint so Claude Desktop or another agent can query it with structured calls
instead of scraping the UI.

## Naming and the trademark line you'll see repeated

"Maybe" is a trademark of Maybe Finance, Inc., so this fork — and anyone who forks
it again — can't use that name or logo. "Sure" is the maintainers' own name and
isn't trademarked. If you fork *this* repo, the README is explicit about what
carrying the AGPLv3 license forward requires: keep the license, state clearly that
your fork is based on Maybe Finance but not affiliated with or endorsed by Maybe
Finance Inc., and don't reuse the Maybe name.

## Install

```bash
mkdir -p ~/docker-apps/sure && cd ~/docker-apps/sure
curl --fail --location --silent --show-error --output compose.yml \
  https://raw.githubusercontent.com/we-promise/sure/main/compose.example.yml
curl --fail --location --silent --show-error --output .env \
  https://raw.githubusercontent.com/we-promise/sure/main/.env.example
```

Generate your own `SECRET_KEY_BASE` (`openssl rand -hex 64`) and put it in `.env`
before the first `docker compose up` — there's no built-in default anymore, and
this key also seeds the encryption keys that protect provider API tokens at rest,
so a shared or guessable value compromises both sessions and encrypted data. If
you're upgrading an existing install rather than starting fresh, keep the
`SECRET_KEY_BASE` it already runs on; generating a new one makes already-encrypted
data unreadable.

```bash
docker compose up -d
```

One-click deploys exist for Render (plain, OpenAI-backed, or external-AI-gateway
variants), PikaPods, and Hostim, for anyone who'd rather not run `docker compose`
themselves.

## Next

Self-hosting the whole app is one route; self-hosting just the shell around a paid
API is another → [Luna Translator](/docs/self-hosted/luna-translator/)
