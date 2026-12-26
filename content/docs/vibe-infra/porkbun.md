---
weight: 140050
title: "Porkbun"
description: "A domain registrar that bundles WHOIS privacy, free SSL, DNS, and email forwarding into every domain's price instead of upselling each one separately."
icon: "language"
date: "2026-12-26"
lastmod: "2026-12-26"
draft: false
---

Every other page in this category assumes you already own a name to point at the thing
you're deploying. [Porkbun](https://porkbun.com/) is where that starts: an ICANN-
accredited registrar (4.5M+ domains, 1M+ customers by its own count) whose whole pitch
is refusing to nickel-and-dime the things other registrars sell back to you one at a
time.

## What comes bundled, free, with every domain

- **WHOIS privacy** — your contact details stay hidden instead of costing extra, which
  is how most registrars still monetize this.
- **SSL certificates** — Let's Encrypt, auto-renewing, at no charge for supported
  domains.
- **DNS management** — free, Cloudflare-powered.
- **Email forwarding** — up to 20 forwards per domain.
- **URL forwarding** — permanent, temporary, and masked redirects.
- **API and MCP access** — a JSON API, a CLI, and an official MCP server
  (`https://mcp.porkbun.com/mcp`) for registering domains and editing DNS straight from
  code or an agent, with spend limits and scoped keys.

Actual domain email hosting (an inbox, not just forwarding) is the one add-on that
costs extra: $3/month per inbox, billed annually.

## What the pricing actually looks like

Porkbun's own framing is "lower prices on registrations and renewals," and many TLDs
do carry a first-year sale price below their regular rate — but **renewal isn't
uniformly pegged to the first-year price**, so the cheap first year on a flashy TLD can
mask a real jump at renewal. `.com` is the exception that's genuinely flat: registration,
renewal, and transfer all land at the same price. Check the renewal column for whatever
TLD you're actually buying, not just the headline registration price, before you
commit a domain name to your brand.

## Why it matters for this stack specifically

A domain with free DNS and a free API means the rest of your stack —
[Vercel](/docs/vibe-infra/vercel/)'s custom domain, [Resend](/docs/vibe-infra/resend/)'s
sending domain verification, [Clerk](/docs/vibe-infra/clerk/)'s auth subdomain — can
all point at records you manage through one API, scriptable in Terraform if you want
DNS as code, without paying a separate fee every time you add a CNAME.

## Next

The name is pointed somewhere. Now put something behind it →
[Railway](/docs/vibe-infra/railway/)
