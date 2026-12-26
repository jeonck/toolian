---
weight: 141150
title: "Tally"
description: "A free, unlimited form builder — forms, submissions, payments via Stripe, and conditional logic all included, with the branding and custom domain gated behind Pro."
icon: "dynamic_form"
date: "2026-12-26"
lastmod: "2026-12-26"
draft: false
---

[Clerk](/docs/vibe-infra/clerk/) tells you who's logged in. [Tally](https://tally.so/)
gets data from anyone — a waitlist signup, a bug report, a customer survey, a paid
intake form — logged in or not, without you writing a form component, a validation
layer, or a submissions table. It's built like a doc: type, and insert a block (contact
info, file upload, e-signature, rating, date, ranking) wherever you need one.

## What's actually free, unlimited

Tally's pitch is blunt about this: **unlimited forms and unlimited submissions**, free,
within its fair-use guidelines — no form count or response count caps to budget
around. Also included on the free tier: conditional logic and calculations (show/hide
questions, jump to any page, combine conditions with AND/OR), file uploads (capped at
10MB per file — Pro removes that cap), Stripe-backed payment and signature collection
with no extra fee on top from Tally itself, webhooks, and integrations with Google
Sheets, Notion, Airtable, Zapier, Make, and n8n.

What's gated behind Pro ($24/month): removing Tally's own branding from your forms,
a custom domain for hosting them, custom CSS, partial-submission capture (seeing what
someone started before they abandoned it), and multilingual auto-translation.

## Reaching it from code or an agent

```text
tally.so/r/<form-id>          — the hosted form link
<iframe src="https://tally.so/embed/<form-id>">...</iframe>   — embed on your own page
```

A documented API (`developers.tally.so`) creates forms and syncs submissions
programmatically, and an MCP server lets Claude, Codex, Cursor, or another MCP client
build and analyze forms directly — useful for the same reason as any other MCP
endpoint in this stack: an agent can spin up an intake form without you touching the
dashboard.

## Next

Every app has to send email eventually → [Resend](/docs/vibe-infra/resend/)
