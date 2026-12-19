---
weight: 53390
title: "Rattle"
description: "Anthropic's own research-preview language: Rust's syntax, but functions carry requires/ensures contracts checked by a dependent-type proof assistant all the way down to the x86 bytes that actually run — the most extreme answer yet to \"how do you know it's correct.\""
icon: "verified"
date: "2026-12-19"
lastmod: "2026-12-19"
draft: false
---

[Open Code Review](/docs/ai/open-code-review/) catches real defects cheaply by *not*
trying to catch everything. [Rattle](https://github.com/anthropics/rattle) is the
opposite instinct, taken as far as it currently goes: instead of reviewing code
after the fact, make incorrect programs fail to compile in the first place, with
a mathematical proof reaching all the way down to the executable bytes a Linux
process actually runs. From Anthropic, Apache-2.0, published December 17, 2026 as
an explicit **research preview — not maintained, not accepting contributions, not
security audited**, and not for production use.

## Why Anthropic built it

The README states the motivation plainly: formal verification as "a critical
technology for enabling the correct and secure development of software when LLMs
write most code." Rattle's syntax, type system, MIR, and standard library all
follow Rust's on purpose — the bet is that a language developers already mostly
know, with contracts an AI assistant can read and help satisfy, is a more
tractable path to verified software than inventing something unfamiliar from
scratch.

## What a contract actually looks like

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

This `Vec` accessor has no runtime bounds check — every caller has to *prove* the
index is in range before the compiler will accept the call. The `requires` and
`ensures` contracts are written in **AnTT**, a dependent type theory and proof
assistant shipped in the same repo, and get lifted into proof obligations over
the compiler's MIR (its intermediate representation, which has fully defined
formal semantics — the Rattle-source-to-MIR frontend step itself is trusted,
since the surface syntax doesn't have one yet). From there, a verified backend
lowers MIR to an x86 Linux executable, and that backend has to prove it preserved
the original program's semantics on the way down.

## How far "all the way down" actually goes

The repo ships a **formal model of x86 processors and Linux processes**, written
in both Lean and AnTT — complete enough that Linux itself boots on the model
(reset to a shell, on four processors, including booting a second Linux inside a
VM), and full userspace applications run on it: GCC, Python, nginx, Doom, even
Lean running on the model while checking a proof *about* the model, while running
on it. The demos include a verified zlib that decompresses about 1.5x as fast as
libdeflate with three implementations proved against the same 500-line spec
(inline AVX-512 assembly included), and a verified ray tracer proved from the
physics over real numbers down through floating point, SIMD, and threads.

AnTT's own reach goes past systems code entirely: the repo includes nearly all of
Lean's Mathlib translated and checked as an AnTT library — over 230,000 theorems
— plus a translated, checked proof of the Generalized Riemann Hypothesis (based on
Levent Alpöge's proof with Claude, not yet peer-reviewed). Same checker, research
mathematics instead of a `Vec` accessor.

## What the project is explicit it hasn't solved

The honesty here is unusual for a research announcement, and worth reading before
treating any of this as a finished answer:

- **AnTT itself is currently unverified**, and the Rattle toolchain's bootstrap
  depends on it — so "proved by Rattle" doesn't yet mean "proved all the way down
  with no trusted component."
- The x86/Linux model's match with real hardware and kernels **is tested, not
  proved**, and it assumes things nothing checks at runtime (no debugger attached,
  nobody writing to its memory through `/proc`, a bug-free processor and kernel).
- No liveness, timing, or side-channel properties — termination can be proved,
  but not that a program actually makes progress in a useful sense, or that it
  runs in constant time.
- FFI calls to C take their contract as an axiom with no theorem covering the
  resulting binary; x86-64 Linux with no glibc is the only supported target.

## Getting started

```text
rattle/   — the compiler, program logic, standard library, examples
antt/     — the proof assistant contracts and proofs are written in
x86-model/ — the formal x86/Linux model, in Lean and AnTT
skills/   — two Agent Skills, in the standard Agent Skills format, for
            giving an AI model Rattle and AnTT competence directly
```

Building the compiler from source and the language guide are both under
`rattle/README.md`; `antt/docs/primer.md` is the AnTT starting point.

## Next

When one agent becomes a dozen and you need a control plane →
[Paperclip](/docs/ai/paperclip/)
