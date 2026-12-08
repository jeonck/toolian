---
weight: 52550
title: "quickjs-ng"
description: "A small, dependency-free JavaScript engine you embed in your own C/C++ app — the community continuation of Fabrice Bellard's QuickJS, useful as a sandbox when an agent needs to run generated code without shelling out to Node."
icon: "javascript"
date: "2026-12-04"
lastmod: "2026-12-04"
draft: false
---

This one isn't AI-specific the way the rest of this category is — it's general
developer infrastructure. It earns a place here because of what it's actually used
for: when an agent (or the app wrapped around one) needs to run a piece of
generated JavaScript without reaching for Node, a browser, or a full container,
you need exactly the thing [quickjs-ng/quickjs](https://github.com/quickjs-ng/quickjs)
is — a small, embeddable interpreter with no runtime dependencies of its own. MIT.

## What it actually is

[QuickJS](https://bellard.org/quickjs) was written by Fabrice Bellard and Charlie
Gordon as a small, embeddable JavaScript engine. When it went dormant, quickjs-ng
forked it to keep development moving: over 40 contributors and 400+ PRs since, a
new release roughly every two months, every PR tested across 50+ OS/build/sanitizer
configurations, and continuous test262 (the official ECMAScript conformance suite)
runs against every change. It aims to be a drop-in replacement for existing QuickJS
users, with minimal API changes, and tracks new ECMAScript features as they land —
Resizable ArrayBuffer, Float16Array, WeakRef, FinalizationRegistry, Iterator
Helpers, Promise.try, Error.isError, and Set operations are all in, along with a
V8-style stack trace API (`Error.captureStackTrace`, `Error.prepareStackTrace`).
Given the project's size constraints, the Intl APIs are unlikely to ever land.

## Where this actually gets used

The project's own list of adopters is instructive for what this engine is *for*:
[txiki.js](https://github.com/saghul/txiki.js) (a tiny JS runtime), radare2 (a
reverse-engineering framework scripting its analysis), llrt (AWS Labs' fast
serverless JS runtime), GodotJS (scripting for the Godot 4.x game engine), a DuckDB
extension that lets SQL queries call out to JS functions, react-native-quickjs (an
alternative JSI runtime to Hermes/JSC), and quickjs-wasi (Vercel Labs' snapshotable
WASI build). The common thread: something else owns the host application, and
QuickJS is the sandboxed scripting layer bolted on, not the main event — the same
shape of problem as an agent that needs to execute a snippet it just generated
without trusting it with the whole machine.

## Build and CLI

```bash
git clone https://github.com/quickjs-ng/quickjs.git
cd quickjs
make        # builds qjs (interpreter + REPL), qjsc (compiler), and test tools
```

CMake is the primary build system now (a Makefile wraps it); Windows needs the
CMake commands run manually rather than `make`. `make debug`, `make test262`, and
`make test262-update` cover the test workflow. For embedding without the full
build, grab `quickjs-amalgam.zip` from Releases and compile the single amalgamated
`quickjs-amalgam.c` — add `-DQJS_BUILD_LIBC` if you want the bundled `std`, `os`,
and `bjson` modules.

`qjs` is the interpreter and REPL (`qjs -e 'EXPR'`, `qjs --memory-limit n`,
`qjs --stack-size n`); it can also bundle a script's bytecode onto a copy of itself
to produce a standalone executable (`qjs -c app.js -o app --exe qjs`), though the
script can't depend on other files at that point — bundle with something like
esbuild first if it does. `qjsc` compiles source to raw bytecode, or generates the
C scaffolding to embed QuickJS and that bytecode directly in your own application.

## Next

A sandbox for running code is one substrate; a filesystem view of an MCP server is
another → [mcpfs](/docs/ai/mcpfs/)
