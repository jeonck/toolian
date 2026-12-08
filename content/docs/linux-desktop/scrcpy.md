---
weight: 120400
title: "scrcpy"
description: "Your Android phone's screen, mirrored and controlled from your desktop with a keyboard and mouse — no root, nothing installed on the phone, under 70ms of latency."
icon: "phonelink"
date: "2026-12-08"
lastmod: "2026-12-08"
draft: false
---

The "also worth a look" mention of **KDE Connect** earlier in this category covers
clipboard, files, and notifications between phone and desktop.
[scrcpy](https://github.com/Genymobile/scrcpy) goes further: it mirrors the whole
screen — video and, on Android 11+, audio — over USB or TCP/IP, and lets you drive
the phone with your actual keyboard and mouse. No root, no app installed on the
device, nothing left behind when you disconnect. Linux, Windows, and macOS.
Apache-2.0, maintained by Genymobile and Romain Vimont since 2018.

## Why it feels instant

30-120fps depending on the device, 1920×1080 or better, 35-70ms of latency, and
about a second from launch to the first frame. The project states its priorities
plainly: lightness (it displays only the device screen, nothing else), performance,
and non-intrusiveness — scrcpy talks to the device over `adb`, the same channel
Android's own developer tools use, rather than requiring an agent app running on
the phone.

## Beyond plain mirroring

- **Camera mirroring and webcam export** (Android 12+): point the phone's camera at
  something and either record it or expose it as a Linux V4L2 device, so any app
  that reads a webcam can use the phone's camera instead.
- **Virtual displays**: `--new-display` spins up a second display on the device
  itself and can launch an app directly into it, separate from the physical screen.
- **OTG mode**: drive the phone with a simulated physical keyboard and mouse with
  no USB debugging enabled at all — useful when a device is in a state where ADB
  isn't an option.
- **Gamepad passthrough**, **screen recording to a file**, and **two-way
  copy-paste** between phone and desktop clipboards.

## Common invocations

```bash
# H.265, capped at 1920px / 60fps, no audio, keyboard simulated as a physical device
scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid

# Control only, no mirroring, no USB debugging required
scrcpy --otg

# Record the rear camera in H.265 at 1920x1080 plus microphone to a file
scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
```

## Prerequisites

Android 5.0 (API 21) or later, with [USB debugging
enabled](https://developer.android.com/studio/debug/dev-options#enable). Some
devices, Xiaomi's in particular, need an additional `USB debugging (Security
Settings)` toggle — a separate setting from plain USB debugging — before keyboard
and mouse input will actually reach the device, and the phone needs a reboot after
turning it on.

> [!WARNING]
> The GitHub repo is the only official source. A release downloaded from a
> third-party site with "scrcpy" in the name is not verified by the project.

## Next

With the desktop sorted, on to writing things down → [Docs & Notes](/docs/writing/)
