---
weight: 53380
title: "Open Code Review"
description: "Alibaba's internal AI code-review assistant, open-sourced: a deterministic file-selection and rule-matching engine wrapped around an agent, benchmarked at higher precision than Claude Code on the same model for ~1/9 the tokens."
icon: "fact_check"
date: "2026-11-30"
lastmod: "2026-11-30"
draft: false
---

[fast-anything](/docs/ai/fast-anything/) proves a performance rewrite didn't change
behavior. [Open Code Review](https://github.com/alibaba/open-code-review) (the `ocr`
CLI) asks the more ordinary question every PR raises: did this change introduce a
real defect? It's Alibaba's own internal review assistant — two years and tens of
thousands of internal developers in, millions of defects caught — open-sourced
rather than kept in-house. Apache-2.0.

## The problem it names in a general-purpose agent

Point Claude Code with a review skill at a large changeset and three things tend to
go wrong: it cuts corners and reviews only some of the files, the line numbers it
reports drift from where the issue actually is, and quality swings with small
prompt changes because nothing enforces the process — it's language-driven all the
way down, with no hard constraint on what gets covered or where a comment lands.

## Deterministic engineering, with an agent only where it has to decide

Open Code Review's split: anything that must not go wrong is plain engineering, not
a model call — which files need review, which get filtered out, which related
files get bundled into one review unit so each runs as an isolated sub-agent (a
`message_en.properties` and its `message_zh.properties` pair, reviewed together),
and separate positioning and reflection passes that check where a comment landed
and whether it holds up. The agent only handles what's genuinely dynamic: reading
around the diff for context, and deciding what the problem actually is once the
engineering layer has already narrowed it down to the right files and the right
rules.

## The benchmark backing the precision claim

AACR-Bench: 200 real pull requests across 50 popular open-source repos and 10
languages, 1,505 ground-truth issues annotated by 80+ senior engineers, [published
on Hugging Face](https://huggingface.co/datasets/Alibaba-Aone/aacr-bench). Against
Claude Code on the same underlying model, Open Code Review scores higher on
precision and F1 at roughly a ninth of the tokens and less wall-clock time — at the
cost of lower recall, a deliberate trade favoring fewer false alarms over catching
every possible issue. That's the opposite tradeoff from
[DeepEval](/docs/ai/deepeval/) or [promptfoo](/docs/ai/promptfoo/), which exist
precisely to catch what a quick pass misses; here the goal is a review a developer
will actually read instead of triage-fatigue noise.

## Two ways to run it

**Native mode** — `ocr` calls its own configured model provider (`ocr config
provider`, `ocr config model`), independent of any coding-agent subscription, and
runs its full pipeline.

**Delegation mode** — no separate API key. `ocr` handles file selection, rule
resolution, and coverage requirements; your existing agent (Claude Code, Codex,
Cursor, Kimi Code) does the actual analysis and reporting on its own subscription,
following OCR's guardrails instead of its own ad hoc judgment.

```bash
npm install -g @alibaba-group/open-code-review

cd your-project
ocr review                                    # all staged/unstaged/untracked changes
ocr review --from main                        # current branch vs. where it diverged
ocr review --from main --to feature-branch     # a specific branch range
ocr scan --path internal/agent                 # full-file audit, no diff needed

ocr delegate preview                           # let your own agent run the review
```

Agent Skills install the same way across supported hosts: `npx skills add
alibaba/open-code-review`. CI integrations cover GitHub Actions, GitLab CI,
GitFlic CI, and Gerrit, and a session viewer replays past reviews in the browser so
you can mark comments fixed or ignored and work through the list.

## Next

A far more extreme answer to the same question — don't review the code, prove it
correct all the way to the executable bytes →
[Rattle](/docs/ai/rattle/)
