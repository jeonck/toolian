---
weight: 70
title: "Network & APIs"
description: "Calling APIs, reading responses quickly, exposing a local server, putting your machines on one private network, and moving files between them."
icon: "api"
date: "2026-08-19"
lastmod: "2026-08-19"
draft: false
---

API work is a loop: construct the request precisely, read the response fast, repeat.
This category starts with `curl`, which exists on every machine you will ever SSH into,
moves to the friendlier HTTPie, covers request collections you can share with a team,
covers opening `localhost` to the internet for webhook testing, and ends with a private
network that lets your machines reach each other wherever they are — the same
NAT-traversal problem a real-time voice/video call has to solve per call, instead of
once — plus the short path for when they're already side by side.
