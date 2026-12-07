---
type: Reference
description: Design decisions evident in the greasyfork-plus code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- One script replaces several overlapping GreasyFork enhancers, to avoid duplicate UI and conflicting listeners.
- Read-only: never votes, installs, flags or submits.
- No third-party network calls.
- Visit history stays in local userscript storage, capped at 4000 entries.
- Progressive enhancement: missing selectors mean the feature does nothing; entry points run in `try/catch`.
- DOM work is debounced (400 ms) instead of running on every mutation.
- The diff is guarded against quadratic cost (`n*m > 4e6`).
- Install steps live in the shared guide (chirag127/userscript-install-guide), not here.
