---
description: Run any node-env subcommand
allowed-tools: Bash(deno run:*), Bash(tmux:*), Bash(cast:*), Bash(curl:*)
argument-hint: <subcommand> [args...]
model: haiku
---

Run a node-env CLI command. Available subcommands:

- `dev-node [build|run]` — Build or run revive-dev-node
- `eth-rpc [build|run]` — Build or run eth-rpc bridge
- `westend [build|run]` — Build or run asset-hub-westend
- `paseo [build|run]` — Build or run paseo
- `eth-anvil [run|proxy]` — Run system anvil
- `anvil [build|run|proxy]` — Build or run anvil-polkadot
- `geth [run|proxy]` — Run geth dev node
- `revive-dev-stack` — dev-node + eth-rpc in tmux
- `westend-dev-stack` — westend + eth-rpc in tmux
- `paseo-dev-stack` — paseo + eth-rpc in tmux
- `anvil-dev-stack` — anvil in tmux
- `geth-dev-stack` — geth in tmux

User requested: `$ARGUMENTS`

```
deno run --allow-all ~/github/node-env/mod.ts $ARGUMENTS
```

If the user wants to interact with a running node after starting it (send transactions, check balances, etc.), use JSON-RPC calls against `http://localhost:8545`.
