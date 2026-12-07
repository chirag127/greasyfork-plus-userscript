---
type: Architecture
description: Structure and runtime flow of greasyfork-plus.user.js.
tags: [userscript, greasyfork, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `greasyfork-plus.user.js`. No build, no dependencies.

## Scope

- Matches `greasyfork.org`, `sleazyfork.org`, `greasyfork.org.cn`.
- Runs at `document-idle`, top frame only.
- Grants `GM_getValue`, `GM_setValue`, `GM_deleteValue`, `GM_openInTab`. Only the first two are called in code; the other two are granted but unused.

## Flow

- `boot()` calls `addScriptToolbar()`, `addListingTools()`, `addAuthorStats()` inside one `try/catch`.
- A `MutationObserver` on `document.body` re-runs `boot()` debounced by 400 ms.
- Each adder checks the path or selectors and returns early, so re-runs are no-ops. Listing tools check for `#gfp-tools`.

## Features

- Script page (path `/scripts/<id>`, optional locale prefix): copy source (clipboard, falls back to `window.prompt`), download, diff, go to line, line count. Visits are recorded with `markSeen()`.
- Listing pages: filter by text, sort, "visited" badges, result count.
- Author pages (`/users/...`): script count, total installs, average rating.

## Diff

`diffLines()` is an LCS line diff. It returns empty results when `n*m > 4e6`. The diff base is pasted text, or `gfp_last_src` when left blank. The current source is then saved as `gfp_last_src`.

## Storage

`LS.get/set` wrap GM storage in `try/catch`. `gfp_seen` is a JSON map `{id: {n, t}}`. Oldest entries are pruned above 4000.
