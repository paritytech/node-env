---
description: Start the Anvil dev stack (anvil-polkadot or system anvil) in tmux
allowed-tools: Bash(node-env:*), Bash(tmux:*)
argument-hint: [--build] [--eth]
model: haiku
---

Start anvil in a tmux window. Use `--eth` for the system anvil (standard Ethereum) or no flag for anvil-polkadot.

User provided these flags: `$ARGUMENTS`

```
node-env anvil-dev-stack $ARGUMENTS
```
