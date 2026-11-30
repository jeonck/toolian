---
weight: 52450
title: "The Last Page"
description: "A 65-second hand-painted anime short rendered entirely from pure-Python code — no image models, no footage, no assets — as a reference for what code-only video production looks like at the opposite extreme from HyperFrames and Remotion."
icon: "palette"
date: "2026-11-30"
lastmod: "2026-11-30"
draft: false
---

[HyperFrames](/docs/ai/hyperframes/) and [Remotion](/docs/ai/remotion/) both render
video by pointing headless Chrome at a web page. [The Last
Page](https://github.com/ChetasLua/the-last-page) skips rendering entirely and
*paints* — a 65-second, 2048×1152, 24fps short (1,560 frames) where every stroke,
cel, book, cloud, and musical note comes from NumPy, OpenCV, pycairo, and Numba, with
every random seed fixed so the render is fully deterministic. No image models, no
image files, no sampled footage.

**This is an unofficial fan-made concept film.** It is not made or endorsed by
Anthropic, and it announces nothing — the repo states this plainly, and the film's
own prompt (preserved verbatim in [PROMPT.md](https://github.com/ChetasLua/the-last-page/blob/main/PROMPT.md))
is a creative brief asking for "a launch film for Fable 5.5," not a real product
announcement. What's worth cataloguing here isn't the fiction — it's the pipeline:
a genuinely reusable reference for painting anime-quality frames in pure code,
documented in enough depth to study independently of what it was asked to depict.

## No LICENSE file

As of this writing the repository has no `LICENSE` or `LICENSE.txt` at the root, so
none of the usual open-source terms apply — treat the code as the author's, not as
something to redistribute or build on without asking first.

## What's actually in the pipeline

- **`lp/cam.py`** — a metric pinhole camera with plane homographies and near-plane
  clipping, so perspective comes from real 3D geometry rather than hand-guessed
  vanishing points.
- **`lp/ink.py` / `lp/paint.py`** — 2x-supersampled pycairo ink lines with
  pressure variation, and a Numba-rasterised gouache brush engine with masked paint
  edges for the backgrounds.
- **`lp/comp.py`** — compositing: light shafts, disc bokeh, and a 35mm film finish
  (halation, highlight shoulder, grain).
- **`lp/fox*.py`, `lp/greatbird.py`, `lp/clouds.py`, `plants.py`, `books.py`,
  `pages.py`** — the cast and set dressing, each with its own painter.
- **`audio/`** — the score and every sound effect, synthesised rather than
  recorded or sampled.

The accompanying [CONTRACT.md](https://github.com/ChetasLua/the-last-page/blob/main/docs/CONTRACT.md)
is the shot-by-shot working brief the renders were checked against — useful reading
even without running anything, as a worked example of specifying an animated shot
precisely enough for code to hit it.

## Running it

pycairo has no macOS wheel, so the environment comes from conda-forge via
[micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html):

```bash
micromamba create -y -p .mm/env -c conda-forge python=3.12 numpy opencv pycairo scipy pillow numba ffmpeg pysoundfile
./.mm/env/bin/python audio/build.py
./.mm/env/bin/python tools/master.py --jobs 8
```

That writes the full 16:9 master to `dist/`; on an 18-core M5 Pro it's about 7
minutes once the background plates are cached. `tools/still.py` pulls one frame at
a time with 1:1 pixel crops — the same per-frame audit loop the project's own
process describes — for checking brushwork at native resolution without rendering
the whole shot.

## Next

An agent is only as useful as what it can reach → [Composio](/docs/ai/composio/)
