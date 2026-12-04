---
weight: 70550
title: "tgcalls"
description: "Telegram's own VoIP engine — the STUN/TURN/relay dance that gets two peers talking in real time, open-sourced, built on WebRTC, and tested at a scale most teams never get to."
icon: "call"
date: "2026-12-04"
lastmod: "2026-12-04"
draft: false
---

[Tailscale](/docs/network/tailscale/) solves getting two machines to find each other
across NAT once, persistently. [tgcalls](https://github.com/TelegramMessenger/tgcalls)
solves the same NAT-traversal problem for a single real-time call: it's the C++
library behind Telegram's actual voice and video calls, both one-to-one and
group/broadcast, built on top of a WebRTC fork. LGPLv3.

## What it actually is

A VoIP engine, not a chat app — it handles the ICE/STUN/TURN candidate negotiation,
DTLS handshake, and media transport that gets two (or many) endpoints talking once
a call is accepted, falling back to Telegram's own relay servers ("reflectors")
when a direct path isn't available, the same tradeoff Tailscale makes for data
instead of audio and video. The repo structure reflects two call shapes: the
one-to-one path and a `group` engine for broadcast/conference calls, with separate
`v2`, `v2wasm`, and legacy code paths for different platform targets (the `wasm`
build exists specifically for in-browser calling).

## Why this particular checkout is worth knowing about

This isn't just the library — it's Telegram's own testbench for it, with the real
iOS source tree pulled in as a build dependency so the library can be exercised
against the actual app's configuration. The tooling built around it is the
interesting part if you're building real-time communication into anything: a CLI
(`tools/cli`) that runs mass P2P load tests (`run-local-test.sh -n 1000` launches a
thousand parallel calls with configurable packet loss and reports a success rate),
AWS Fargate infrastructure for reflector-relay testing at scale, parity tests that
diff behavior across engine versions, AV1 group-call test coverage, and a Go
reimplementation of the broadcast SFU (`tools/go_sfu`) used to validate the group
protocol independently of the C++ implementation.

## Building it

Bazel, pinned to an exact version checked by SHA256 — never the system Bazel:

```bash
# macOS (from a superproject checkout with the pinned Bazel in build-input/)
./build-input/bazel-9.2.0-darwin-arm64 build //submodules/TgVoipWebrtc/tgcalls/tools/cli:tgcalls_cli
```

```bash
# Linux (Ubuntu 24.04) — WebRTC requires clang + libc++, not libstdc++
apt install gcc g++ clang-18 libc++-18-dev libc++abi-18-dev cmake meson ninja-build nasm
export CC=clang-18 CXX=clang++-18 BAZEL_CXXOPTS=-std=c++17:-stdlib=libc++ BAZEL_LINKLIBS=-lc++:-lc++abi:-lm
./build-input/bazel-9.2.0-linux build //submodules/TgVoipWebrtc/tgcalls/tools/cli:tgcalls_cli
```

A Dockerfile covers a minimal Linux (arm64-only) runtime image in two stages — the
pinned-Bazel build environment, then an Ubuntu base with just `libc++1-18` and
`libc++abi1-18` for actually running the compiled binary.

## Next

The short path for when two machines are already side by side →
[LocalSend](/docs/network/localsend/)
