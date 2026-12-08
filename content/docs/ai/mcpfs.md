---
weight: 52575
title: "mcpfs"
description: "An MCP server, mounted as a read-only filesystem — tools become executable scripts, resources and skills become ordinary files, so cat, ls, and a shell script can use an MCP server without a client library."
icon: "folder_open"
date: "2026-12-08"
lastmod: "2026-12-08"
draft: false
---

[quickjs-ng](/docs/ai/quickjs-ng/) gives an agent a sandbox to run code in.
[mcpfs](https://github.com/openai/mcpfs) gives it a different kind of substrate
entirely: an MCP server's tools, resources, and skills, mounted as files. A tool
becomes an executable Bash script; a resource becomes a file you `cat`; a skill
becomes a `SKILL.md` you read with anything that reads text. No MCP client library,
no JSON-RPC handling — just the filesystem primitives every shell and every agent
already know how to use. From OpenAI, Apache-2.0, explicitly **a developer demo,
not production ready — only mount servers you trust.**

## What actually shows up under the mount

```text
search
resources/foo/a/b/c
resources/skill/demo/SKILL.md
skills/demo/SKILL.md
skills/demo/references/guide.txt
tools/do_stuff
```

`tools/` holds one executable per MCP tool — open it as text to read its name,
description, and argument schema in comments above the logic, or run it with
`--help`. `resources/` and `skills/` mirror the server's URIs, with skill files
following the [MCP Skills extension](https://skills.extensions.modelcontextprotocol.io/)
(SHA-256 digests verified on open). Mounting several servers at once merges
`tools/`, `resources/`, and `skills/`, disambiguating collisions with a
`server:name` prefix only where two servers actually clash.

## Two very different delivery mechanisms

**FUSE**, for a local Linux mount:

```bash
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs

ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

**vhost-user virtio-fs**, for serving the same mount into a Linux VM guest without
touching the network at all — the host runs `mcpfs-virtiofs` against a socket, the
guest mounts it read-only, and a QEMU `vhost-user-fs-pci` device carries the
traffic. This is the more interesting half for sandboxed-agent setups: a VM-isolated
coding agent gets tool access through a filesystem the hypervisor controls, rather
than a network path the guest could otherwise reach for other things.

## The parts worth reading before you rely on this

- **Caching has real teeth.** Each server keeps up to 256 entries / 16 MiB cached
  for up to 30 seconds (or the resource's own shorter `ttlMs`), and a tool call
  evicts its own server's cache the moment it finishes — so a `cat` right after a
  write-tool call won't hand you stale bytes.
- **Budgets fail the mount, not individual requests.** Discovery reserves room for
  up to 262,144 projected filesystem nodes and a 64 MiB catalog across every server
  in the mount; exceed either and the mount refuses to start at all, not just the
  one oversized server.
- **Timeouts can leave remote state changed.** mcpfs starts cancelling a hung tool
  call or resource read after five seconds without a response — the call may
  already have run on the server's side by then.
- **Bearer tokens want `https://`.** Over plain `http://`, `MCPFS_BEARER_TOKEN` (or
  a named server's `--bearer-token-env`) goes out in the clear.

## Build

```sh
cargo build --workspace --locked --release
```

Produces `mcpfs-fusefs` (local FUSE mounts), `mcpfs-virtiofs` (the VM host backend),
and `mcpfs` (the guest helper binary virtio-fs mounts need installed inside the VM).

## Next

An agent that can act still needs to know things → [Exa](/docs/ai/exa/)
