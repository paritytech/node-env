---
description: Start the Geth dev stack in tmux
allowed-tools: Bash(node-env:*), Bash(tmux:*)
argument-hint: [--retester] [--proxy]
model: haiku
---

Start geth in a tmux window, wait for RPC, and fund the default dev address.

User provided these flags: `$ARGUMENTS`

```
node-env geth-dev-stack $ARGUMENTS
```
