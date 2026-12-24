---
name: agent-sweep
description: Free RAM and disk taken by coding agents and browser automation on Linux (orphaned headless browsers, idle agent session folders, old files in /tmp). Use when memory or /tmp is filling up, or when asked what is left over.
license: MIT
---

# agent-sweep

`agent-sweep --help` is the reference. Without `--apply`, nothing is stopped or deleted.

| Need | Command |
|---|---|
| What would be freed in RAM | `agent-sweep ram` |
| Which temp files are stale | `agent-sweep tmp [--hours N]` |
| Do it | add `--apply`, after reading the list |
| Check the installation | `agent-sweep doctor --json` |
| Run on a timer | `agent-sweep install --enable` |

Show the dry run and get a go before the first `--apply` of a session. Never pass `--apply` with a shorter `--hours` than asked.
