---
weight: 31200
title: "QMD"
description: "Hybrid search for your markdown — BM25 plus vector search plus an LLM reranker, running entirely on-device, with an MCP server that returns exactly the file an agent needs."
icon: "travel_explore"
date: "2026-11-24"
lastmod: "2026-11-24"
draft: false
---

[ripgrep](/docs/files/ripgrep/) finds text you can spell. [PixelRAG
](/docs/files/pixelrag/) retrieves over documents by rendering them to pixels.
[QMD](https://github.com/tobi/qmd) sits between them: point it at a folder of notes,
meeting transcripts, or documentation, and it answers plain-language questions against
all of it — keyword search, semantic search, or both fused and reranked — entirely
on-device, no account, no API key required. MIT licensed.

```sh
npm install -g @tobilu/qmd   # or: bun install -g @tobilu/qmd

qmd collection add ~/notes --name notes
qmd context add qmd://notes "Personal notes and ideas"   # see below — don't skip this
qmd embed

qmd search "project timeline"           # fast keyword search
qmd vsearch "how to deploy"              # semantic search
qmd query "quarterly planning process"   # hybrid + reranking — best quality
```

## The one step the README insists you not skip

`qmd context add` attaches a description to a collection or path, and that description
comes back **with every matching result**. It sounds like a label; it's actually the
thing that lets an agent decide which of ten plausible hits is the right one without
opening any of them first. The README says it plainly: "this is the key feature of QMD
... don't sleep on it."

## What "hybrid + reranking" actually does

`qmd query` doesn't just run two searches and merge them. The pipeline:

1. **Expand** the query — the original (weighted ×2) plus a generated variant, through
   a small fine-tuned model.
2. **Search both ways** — BM25 full-text (SQLite FTS5) and vector/cosine similarity, for
   every expanded query.
3. **Fuse with Reciprocal Rank Fusion**, with a bonus for anything that ranked #1 in any
   single list — so query expansion can't bury an exact match.
4. **Rerank the top 30** with a local LLM (yes/no judgment plus logprob confidence).
5. **Blend by position**: top 1–3 results keep 75% of their retrieval score and only 25%
   reranker — exact matches survive. Rank 11+ flips to 60% reranker, trusting it more
   once retrieval confidence is already low.

That last step exists because naive RRF-then-rerank can let a confident reranker
overturn an exact keyword hit. Worth reading if you're building something similar:
[the architecture section](https://github.com/tobi/qmd#architecture) in the README
diagrams the whole pipeline.

## Built for an agent to call, not just a human to read

```sh
qmd search "authentication" --json -n 10          # structured results
qmd query "error handling" --all --files --min-score 0.4
qmd get "docs/api-reference.md" --full
```

An MCP server ships in the same binary — `qmd mcp`, or `claude plugin install
qmd@qmd` for Claude Code — exposing `query`, `get`, `multi_get`, `status`, and
`metadata` as tools. For a shared server that avoids reloading models per client,
`qmd mcp --http --daemon` runs it as a background daemon with a `/health` endpoint
and both MCP and plain REST (`/query`, `/metadata`) access.

The HTTP server is more careful about its attack surface than most local tools bother
to be: every request is checked against both `Origin` and `Host` headers, rejecting
anything that doesn't name a loopback address — specifically to block a browser tab
from reading your index via DNS rebinding, which loopback binding alone does not stop.
Binding to `0.0.0.0` for a container health check correctly disables the `Host` check
(it can't know what's legitimate) and says so at startup rather than silently
weakening.

## Running fully local, including the models

Three small GGUF models, auto-downloaded on first use and cached in
`~/.cache/qmd/models/` via `node-llama-cpp`: an embedding model (~300MB), a reranker
(~640MB), and a fine-tuned query-expansion model (~1.1GB). Nothing leaves the machine
by default.

Two knobs worth knowing if your corpus isn't English-only:

```sh
# Better multilingual (CJK) coverage than the default embeddinggemma model
export QMD_EMBED_MODEL="hf:Qwen/Qwen3-Embedding-0.6B-GGUF/Qwen3-Embedding-0.6B-Q8_0.gguf"
qmd embed -f   # re-embedding required — vectors aren't portable between models
```

Remote embedding servers are supported too (one OpenAI-compatible endpoint, configured
explicitly) for teams standardizing on a shared embedding model — but it's opt-in, and
switching models always forces a re-embed since the vector spaces aren't compatible.

## A project that's still visibly moving

v2.9.0 shipped a week before this page was written, and the changelog for that single
release reads like a concurrency-hardening pass: atomic config writes, a crash-
recoverable lock shared across the CLI/SDK/embedder so two runs can't corrupt each
other's vectors, and a bounded five-second MCP shutdown that cancels in-flight requests
rather than hanging. That's a healthy sign for a tool you're about to point an agent's
retrieval at — but also a reason to pin a version rather than always pulling `latest`
for anything you depend on.

## Next

With files under control, on to where you write the code →
[Editors & IDEs](/docs/editor/)
