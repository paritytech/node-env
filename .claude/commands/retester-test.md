---
description: Run a retester differential test against a running dev node
allowed-tools: Bash(node-env:*), Bash(curl:*)
argument-hint: <test-path> [--pvm] [--rpc-url <url>] [--profile <profile>]
model: haiku
---

Run a retester differential test. Requires a running dev stack (use `/dev-stack --retester --build` first).

User provided these arguments: `$ARGUMENTS`

Run the following command:

```
node-env retester-test $ARGUMENTS
```

The test path supports shorthand: `complex/foo` and `simple/foo` auto-resolve to `resolc-compiler-tests/fixtures/solidity/{complex,simple}/foo` inside the retester dir.

After the test completes, summarize the pass/fail result.
