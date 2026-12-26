---
weight: 141550
title: "Umami"
description: "Cookieless, open-source web analytics — MIT licensed, self-hostable for free, or a cloud Hobby tier with 100K events/month and no consent banner required."
icon: "bar_chart"
date: "2026-12-26"
lastmod: "2026-12-26"
draft: false
---

[PostHog](/docs/vibe-infra/posthog/) bundles product analytics, replay, flags, and
experiments into one platform built to answer "why." [Umami](https://umami.is/) answers
a narrower question — who's visiting, from where, doing what — without bundling
anything else, and without the cookie-consent machinery that answer usually drags in.
It's MIT-licensed (confirmed directly in the repo's `LICENSE` file), open source, and
genuinely free to self-host, not just free-tier-limited.

## No cookies means no banner

Umami's own framing: it tracks "traffic, campaigns, custom events, funnels, journeys,
retention, revenue, performance, error tracking" without cookies, cross-site tracking,
or automatic collection of personal data, and it's GDPR and CCPA compliant as shipped.
That claim is doing real work — it means you can skip the consent-banner UX entirely for
analytics specifically, something [PostHog's own page](/docs/vibe-infra/posthog/)
notes you still need to think about if you're tracking more than that.

## Self-hosting it

Next.js plus Prisma, backed by Postgres (v12.14+), on Node 20.19+:

```bash
git clone https://github.com/umami-software/umami.git
cd umami
pnpm install
# .env: DATABASE_URL=..., APP_SECRET=$(openssl rand -hex 32)
pnpm run build   # creates tables and a default login
pnpm run start   # serves on :3000
```

Default login is `admin` / `umami`, with a forced password change on first sign-in. A
Docker image (`docker.umami.is/umami-software/umami`) and a `docker-compose.yml` that
wires up Postgres alongside it are both in the repo, plus deploy configs for Vercel,
Netlify, and Podman if you'd rather not run `docker compose` yourself.

## Umami Cloud, if you'd rather not host it

The Hobby plan is $0/month: **1 website, 100K events/month, 6-month data retention**.
Every pageview, every custom event, and every event or session property you store
counts against that 100K — worth knowing before you instrument aggressively and burn
through it faster than raw pageviews would suggest. Hobby pauses collection (not your
dashboard access) once you hit the cap, resuming next month or on upgrade. API access
and the MCP server are Pro-and-up ($20/month: 1M events, 20 websites, 10 team members,
2-year retention); session replay and heatmaps don't show up until Business
($200/month).

## Next

To know which link brought them in the first place → [Dub](/docs/vibe-infra/dub/)
