---
type: Reference
description: Local commands for greasyfork-plus and their healthy output.
tags: [userscript, commands, test]
sources:
  - greasyfork-plus.user.js
  - AGENTS.md
trust: verified-from-code
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json and no test suite.

## Syntax check

```sh
node --check greasyfork-plus.user.js
```

Healthy output: nothing printed, exit code 0. Verified on 2026-12-07.

This checks syntax only. Live behavior needs a manual run on GreasyFork pages (script, listing, author).
