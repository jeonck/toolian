---
weight: 160800
title: "SignuDoc"
description: "An open-source DocuSign alternative that deploys to your own Vercel, Neon and Resend accounts for $0 a seat — a PAdES-sealed, hash-chained audit trail included, up to roughly 250 documents a month free."
icon: "draw"
date: "2026-11-29"
lastmod: "2026-11-29"
draft: false
---

Every other entry in this category runs on hardware you own. [SignuDoc
](https://github.com/NYLLON-SOFTWARE/SignuDoc) is the cloud-era version of the same
idea: you still deploy it, own the code, and hold the data — just in **your own**
Vercel, Neon and Resend accounts instead of on a box in a closet. MIT licensed, by
Nyllon Software, and explicitly **not affiliated with DocuSign** — the README's own
disclaimer, not a legal nicety added here.

## Why this exists

DocuSign charges per seat: $30–45 a user a month, with an envelope allowance baked in.
A 15-person team on Business Pro pays **$8,100 a year**. SignuDoc has no seats — one
person sending or fifty costs the same — and the free tiers of Vercel, Neon and Resend
together carry roughly **250 documents a month at $0**, whoever sends them.

| Documents/year | SignuDoc | DocuSign Business Pro (30 seats) |
|---|---|---|
| 3,000 | **$0** | $16,200 |
| 5,000 | $240 (Vercel Pro) | $27,000 |
| 7,200+ | $240–480 | Quoted by sales |

## Deploy it

**One click**: the README's "Deploy to Vercel" button clones the repo into your GitHub
account, provisions Resend (email), Neon (Postgres) and a private Vercel Blob store —
all on free plans — and builds the site. No terminal, nothing to type. There's even an
[agent-deployment guide](https://github.com/NYLLON-SOFTWARE/SignuDoc/blob/main/docs/deploy-with-an-agent.md)
written specifically so a browser-using agent can walk the screens for you.

**Local dev** needs just Node 24 and Docker:

```bash
npm install
cp .env.example .env
npm run db:start   # Postgres in Docker, schema applied
npm run dev         # http://localhost:3000
```

Files stay on disk and email writes to `.data/outbox` instead of sending, so local dev
needs no outside accounts at all.

## What actually ships

- **PDF prep** — up to 25 signers, sequential or parallel, nine field types (signature,
  initials, date, name, text, number, checkbox, dropdown, radio), each tied to one
  signer.
- **Signing without an account** — a link by email, typed or drawn signature, on any
  device; optional access codes or an emailed one-time code when who-signed matters.
- **A sealed, checkable result.** The finished PDF and its audit certificate carry a
  **PAdES seal** (self-signed by default, or your own trusted certificate with
  long-term validation). The audit trail is **hash-chained**, so an edited or deleted
  row shows. Anyone can drop a copy on the install's public **Verify page** — the file
  never leaves their device, only its fingerprint does.
- **Your branding, your domain.** Signers see your organization's name, logo, and
  color — on the site, the signing pages, and every email.
- **An API and signed webhooks** in every install, plus embedded signing inside your
  own site for the domains you allow — no separate paid API tier, unlike DocuSign's
  from-$50/month add-on.
- **SSO (OpenID Connect), two-step sign-in, and daily backups** to a second private
  Blob store, all built in rather than gated behind a higher plan.
- **A SOC 2 pack and a Part 11 validation pack** (`docs/soc2/`, `docs/part11/`) —
  starting documents for an audit, not a certification SignuDoc hands you.

## The free tier has a real ceiling, and it's not forgiving in the way you'd expect

**~250 documents a month**, set by whichever of the three free plans runs out first —
usually Vercel Blob's 1 GB storage or Resend's 3,000 emails (five per two-signer
document). None of these plans bills you for going over; they just **stop**: files
stop reading, email stops sending, or the database pauses. Monthly allowances reset;
the two 1 GB storage limits don't, since finished files and rows persist until
deleted. Vercel Pro ($20/month, for the one deploying account regardless of team size)
lifts the storage ceiling; Resend Pro ($20/month) lifts the email one. Move up before
you hit the wall, not after — read [What it costs](https://github.com/NYLLON-SOFTWARE/SignuDoc#what-it-costs)
for the exact math against your own signer count and document length before you
commit a real team to the free plan.

## What it deliberately won't claim to do

The README is unusually direct about this, and it's worth repeating rather than
summarizing away: SignuDoc is **not** built for documents that need an advanced or
qualified electronic signature under eIDAS (unless you connect a separate signing
provider — eID Easy, or a CSC-API trust service), protected health information under
HIPAA, or anything most jurisdictions keep out of e-signature entirely — wills,
family-law matters, court orders, eviction and foreclosure notices, and in most EU
countries real-estate transfers and documents needing a notary. **It is not a law
firm, and nothing here is legal advice** — ask one before you rely on any signature
for a document where it matters.

## Where it loses to DocuSign, honestly

Multiple documents or Word files per envelope, web forms and payments, 1,000+
third-party integrations, signing-page localization past English, and real 24/7
support all stay DocuSign's. If your agreements run through Salesforce, need SMS/ID
checks, or go out by the thousand, that price tag is buying something real. If what
you need is the everyday signing loop — contracts, NDAs, offer letters, purchase
orders — kept as evidence you fully own, this is the swap.

## Next

The subscription-replacing end of this category — a bitemporal knowledge graph
instead of an enterprise decision platform → [Utopia](/docs/self-hosted/utopia/)
