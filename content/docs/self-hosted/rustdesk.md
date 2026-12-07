---
weight: 161200
title: "RustDesk"
description: "A remote-desktop tool you can run end to end on your own servers, including the rendezvous and relay side TeamViewer and AnyDesk never let you touch."
icon: "desktop_windows"
date: "2026-12-07"
lastmod: "2026-12-07"
draft: false
---

[IP KVM](/docs/self-hosted/ip-kvm/) gets you into a machine that's actually broken.
[RustDesk](https://github.com/rustdesk/rustdesk) is for the far more common case —
the machine works fine, you just aren't sitting in front of it. It's a remote-desktop
client and server written in Rust, and the thing that separates it from TeamViewer or
AnyDesk is that the piece those tools never expose — the rendezvous/relay
infrastructure that finds a peer and punches through NAT — is something you can run
yourself instead of trusting to someone else's server. AGPLv3.

## Three ways to run the network side

You can use RustDesk's own public rendezvous/relay servers out of the box (works
immediately, no setup, your traffic's metadata passes through RustDesk's
infrastructure), [stand up your own server](https://rustdesk.com/server) (full
control, still open source), or go further and [write your own rendezvous/relay
server](https://github.com/rustdesk/rustdesk-server-demo) against the published
protocol. A paid "RustDesk Server Pro" exists for teams that want the self-hosted
server with support and extra features, but the self-hosted basics are the same
open-source code regardless.

## What's actually in the repo

- **`libs/scrap`** — screen capture and the video codecs (libvpx, libyuv, opus, aom
  via vcpkg)
- **`libs/enigo`** — platform-specific keyboard/mouse control on the controlled side
- **`libs/clipboard`** — cross-platform clipboard sync for copy/paste between
  machines
- **`src/rendezvous_mediator.rs`** — talks to the rendezvous server, waits for a
  direct (TCP hole-punched) or relayed path to the peer
- **`flutter/`** — the current desktop and mobile UI (the older Sciter UI in
  `src/ui` is deprecated)

File transfer and TCP tunneling ship alongside screen control, not as separate
tools.

## Install

Prebuilt binaries are on the [releases page](https://github.com/rustdesk/rustdesk/releases)
(plus a [nightly build](https://github.com/rustdesk/rustdesk/releases/tag/nightly)),
with F-Droid and Flathub packages for Linux. Building from source needs Rust, a C++
toolchain, and vcpkg for the native codec libraries:

```sh
git clone https://github.com/rustdesk/rustdesk
cd rustdesk
git submodule update --init --recursive
VCPKG_ROOT=$HOME/vcpkg cargo run
```

Or build inside Docker without installing the toolchain locally:

```sh
docker build -t rustdesk-builder .
docker run --rm -it -v $PWD:/home/user/rustdesk \
  -v rustdesk-git-cache:/home/user/.cargo/git \
  -v rustdesk-registry-cache:/home/user/.cargo/registry \
  -e PUID="$(id -u)" -e PGID="$(id -g)" rustdesk-builder
```

## The caveat the project states up front

RustDesk's own README leads with a misuse disclaimer: the same feature set that
makes this useful for legitimate remote support — unattended access, full control,
no configuration required — is exactly what a scam caller wants from a victim. Only
install it on a machine you own or administer, and treat an unsolicited request to
install remote-desktop software, from anyone, as the red flag it almost always is.

## Next

You've been through every category. To start again, pick another from the
[overview](/docs/).
