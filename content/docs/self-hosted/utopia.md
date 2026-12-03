---
weight: 160900
title: "Utopia"
description: "A bitemporal knowledge graph that ingests documents, resolves entities, and flags conflicts instead of overwriting them — one Rust binary and one Postgres, deployable fully offline, with an MCP server for Claude Desktop and Cursor."
icon: "hub"
date: "2026-12-03"
lastmod: "2026-12-03"
draft: false
---

[DeepTutor](/docs/self-hosted/deeptutor/) and [SignuDoc](/docs/self-hosted/signudoc/)
replace a subscription with a box you run yourself.
[Utopia](https://github.com/deeplethe/utopia) replaces something bigger: the
enterprise knowledge-graph-plus-decision-platform category that usually means a
Palantir-sized procurement conversation. The project is explicit that it doesn't
want to be read as "open-source Palantir" — it calls itself **a different route to
enterprise intelligence, built bottom up from knowledge governance to trustworthy
decisions** — but the self-hosting pitch is the same one running through this whole
category: a company can stand up a knowledge foundation, a decision core its agents
can trust, and a compliance audit trail, on hardware it controls. Apache-2.0.

## What makes it different from a knowledge graph or a vector store

Most retrieval systems work hard to get *present* knowledge right and stop there.
Utopia's base layer is **bitemporal**: every fact carries both when it held true in
the world and when the system came to believe it. Correcting a fact closes the old
version and links the new one to it instead of overwriting history, so a question
like "which payment terms applied on 15 March 2024, and who were the parties?"
resolves against the state that was actually true then — not today's amended
version silently read backward. Edges are reified, so a relationship carries
attributes of its own rather than being a bare link.

## Where the agent stops and a person starts

Entity resolution runs in three stages — exact match, embedding similarity, then a
model call on the genuinely doubtful pairs — and every merge can be undone. An
agent adjudicates conflicts on its own using common sense and the source documents,
but low-confidence calls, suspected duplicates, and cardinality conflicts go to a
human review queue, and the decisions made there feed back into tuning the agent.
Reasoning is opt-in: ontology axioms (transitivity, symmetry, inverses) can forward-chain
into derived facts, but derivation is off by default — a wrong axiom derives
wrong facts just as confidently as a right one — and a derived fact always carries
what it was derived from. When a derived fact contradicts an asserted one, the
asserted one wins.

## What goes in and what comes out

Ingest covers PDF, DOCX, PPTX, XLSX, CSV, Markdown, HTML and plain text, with scans
and images read by MinerU or a vision model and recordings transcribed with speaker
labels; web pages, RSS, GitHub, Jira, Notion, WebDAV and S3-compatible buckets sync
on a schedule. Search fuses full-text (Tantivy, embedded in the binary) with vector
search (pgvector) via RRF, and chat answers stream with inline citations. Any
OpenAI-compatible endpoint works — DeepSeek, Qwen, GLM, Ollama, vLLM — so the whole
stack runs air-gapped if that's the requirement. A database can also be mounted
directly (Postgres, MySQL, ClickHouse, or Trino over Iceberg/Delta Lake/Hive,
Databricks, Snowflake) so chat queries structured data through the same ontology,
via the companion [Ontology2SQL](https://github.com/deeplethe/ontology2sql) method.

## Reaching it from an agent

An MCP server ships per knowledge base with fine-grained permissions, so Claude
Desktop, Cursor, or another MCP client can read typed, dated facts — an entity's
state as of a date, the path between two things, what changed in the last week —
rather than untyped passages. Anything the agent wants to *write* back goes to a
person first; reads are the only thing an agent gets without review.

## Install

One Rust binary, one Postgres, nothing else to run:

```bash
git clone https://github.com/deeplethe/utopia.git
cd utopia
docker compose --profile app up -d
```

Open `http://localhost:1516`, register — the first account becomes the
administrator — and configure a chat and an embedding model endpoint under
Administration → Models before extracting real documents.

## Before you expose it

Utopia is still v0.1: the schema evolves between versions, migrations only roll
forward, and there's no rollback. Pin `UTOPIA_IMAGE` to a specific version in
production and back up both the database and the `data` directory before
upgrading. Read [SECURITY.md](https://github.com/deeplethe/utopia/blob/main/SECURITY.md)
before putting it anywhere near the public internet — the same rule as every other
box in this category.

## Next

The subscription this category usually replaces is personal, not enterprise — a
budgeting app whose company already shut down once → [Sure](/docs/self-hosted/sure/)
