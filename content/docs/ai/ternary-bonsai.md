---
weight: 50975
title: "Ternary Bonsai 2.5 27B"
description: "A 27B agentic coding model at 1.76 bits per weight — 5.93 GB instead of 53.8 GB — that PrismML claims matches FP16 on tool calling and reaches 90% of FP16 on agentic coding, up from 63% in the prior release."
icon: "memory"
date: "2026-12-03"
lastmod: "2026-12-03"
draft: false
---

[Magnitude](/docs/ai/magnitude/) and [Ollama](/docs/ai/ollama/) are the engines;
[Ternary Bonsai 2.5 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)
is a model worth naming specifically, because of how far PrismML pushed
quantization without (by their own benchmarks) giving up the agentic coding it's
built for. Every weight is one of exactly three values — −1, 0, or +1 — with a
shared FP16 scale per group of 128 weights, for **1.76 bits per weight**. The
result is a 27B model (24.35B language + a 0.47B vision tower) at **5.93 GB**,
against 53.8 GB for the FP16 original. Apache-2.0, built on Qwen3.8-27B.

## What ternarization usually costs, and what this release claims back

The predecessor, Bonsai 2, was already this small, but paid for it on agentic
tasks — PrismML's own numbers put it at 63% of FP16 coding performance. Bonsai 2.5
targets exactly that gap, at the **same 5.93 GB**: SWE-bench Verified rises from
60.8 to 75.6, Terminal-Bench 2.1 from 52.8 to 60.1, and DeepSWE from 0 to 27.0 —
about 90% of the FP16 base's 80.6 on SWE-bench Verified. On five tool-calling
benchmarks (τ²-Bench, τ³-Bench, BFCL v3/v4, AppWorld) it averages 77.2 against
77.7 for FP16 — close enough that PrismML calls it indistinguishable from full
precision. General capability across 16 benchmarks sits at 82.1 against 84.3 for
FP16. All of these are PrismML's own reported figures, not independently
reproduced — treat them the way you'd treat any vendor benchmark table.

## Why it runs fast despite the extreme quantization

The weights are stored in a **rotated basis** — each matrix gets an orthogonal
Hadamard rotation before ternary assignment, folded into the stored weights
offline so it costs no extra bits at inference. Three packings ship from the same
ternary model: `PTQ1_0` (smallest, fastest decode on NVIDIA GPUs, needs the
PrismML llama.cpp fork), `PQ2_0` (what they benchmarked on Apple Metal, also the
MLX export source), and `Q2_0` (runs on stock llama.cpp, from release b11556
onward — **older stock builds load it without warning and produce garbage**, so
check `llama-cli --version` first). Multi-token-prediction variants add a draft
head for 1.5–1.8x faster decode on NVIDIA GPUs, reaching roughly 300 tokens/s on
an H200 or B200.

## Running it

```bash
hf download prism-ml/Ternary-Bonsai-2.5-27B-gguf Ternary-Bonsai-2.5-27B-PTQ1_0.gguf --local-dir .

./bin/llama-cli -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
    -ngl 99 -fa on -c 32768 \
    --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
    -p "Explain quantum computing in simple terms." -n 16384
```

`PTQ1_0` and `PQ2_0` need the ternary hybrid-attention kernels from the
[PrismML-Eng/llama.cpp fork](https://github.com/PrismML-Eng/llama.cpp) (CUDA and
Metal); stock llama.cpp rejects them as unknown types and only runs `Q2_0`. For
Apple Silicon there's also an [MLX fork](https://github.com/PrismML-Eng/mlx) and an
[mlx-swift fork](https://github.com/PrismML-Eng/mlx-swift) for iOS/macOS apps. The
[Bonsai-demo repo](https://github.com/PrismML-Eng/Bonsai-demo) is PrismML's stated
source of truth for pinned binaries, serving, and MTP speculative decoding setup
across backends — follow it over this card if the two ever disagree, since it's
the one kept current as the runtimes move. Default reasoning effort is `xhigh`;
`medium` trades accuracy for shorter responses, and `low` isn't actually supported
— selecting it behaves close to `xhigh` anyway.

## Next

A model on a port still needs somewhere to talk to it → [Open WebUI](/docs/ai/open-webui/)
