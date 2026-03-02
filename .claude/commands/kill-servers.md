---
description: Kill the running servers tmux window
allowed-tools: Bash(tmux:*)
model: haiku
---

Kill the `servers` tmux window (stops any running dev stack).

```
tmux kill-window -t servers
```
