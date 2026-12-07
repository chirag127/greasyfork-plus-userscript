---
type: Architecture
description: Structure and runtime flow of greasyfork-plus.user.js.
tags: [userscript, greasyfork, architecture]
sources:
  - greasyfork-plus.user.js
  - AGENTS.md
trust: verified-from-code
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `greasyfork-plus.user.js`. No build, no dependencies.

## Scope

- Matches `greasyfork.org`, `sleazyfork.org`, `greasyfork.org.cn`.
- Runs at `document-idle`, top frame only.
- Grants `GM_getValue`, `GM_setValue`, `GM_deleteValue`, `GM_openInTab`. Only the first two are called in code; the other two are granted but unused.

## Flow

- `boot()` calls `addScriptToolbar()`, `addListingTools()`, `addAuthorStats()` inside one `try/catch`. Only `boot()` is wrapped; button and input handlers (copy, download, diff, find, filter/sort) run outside it.
- If `document.body` exists at start, a `MutationObserver` re-runs `boot()` debounced by 400 ms. Otherwise `boot()` runs once on `DOMContentLoaded` and no observer is attached.
- Each adder checks the path or selectors and returns early, so re-runs are no-ops. Listing tools check for `#gfp-tools`, and `rows` is captured once. This contradicts the code comment that re-runs exist for pagination: rows added later get no badges and are not filtered or sorted.

## Features

- Script page (path `/scripts/<id>`, optional lowercase locale prefix `[a-z-]+`, no `i` flag, so `/zh-CN/`, `/pt-BR/`, `/zh-TW/` do not match), only when a `<pre>` exists (selector falls back to any bare `pre`; in practice the `/code` view): copy source (clipboard, falls back to `window.prompt`), download, diff, go to line, line count. Visits are recorded with `markSeen()` only when the toolbar is added.
- Listing pages: filter by substring of the whole row text (name, author, description, stats), sort, "visited" badges, result count.
- Author pages (`/users/...`, same lowercase-locale limitation): script count, total installs, average rating.

## Diff

`diffLines()` is an LCS line diff. It returns empty results when `n*m > 4e6`; `showDiff()` then shows `+0 / -0`, "(no added lines)" and "(no removed lines)", so a large script looks unchanged although nothing was compared.

The diff base is pasted text, or `gfp_last_src` when left blank. `gfp_last_src` is overwritten with the current source when the toolbar is added (page load) and again on every diff. So a blank diff on the same page compares the source with itself and always shows +0 / -0. The prompt says "the last copy you made", but `copySource()` never writes `gfp_last_src`.

## Metadata gap

The `@description` claims an inline code viewer, library/stat links and a compact dark UI. None exist; the UI is light (`#fff`/`#f6f8fa`).

## Storage

`LS.get/set` wrap GM storage in `try/catch`. `gfp_seen` is a JSON map `{id: {n, t}}`. Oldest entries are pruned above 4000.
