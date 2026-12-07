> Maintained in [chirag127/greasyfork-plus-userscript](https://github.com/chirag127/greasyfork-plus-userscript). [Install](https://raw.githubusercontent.com/chirag127/greasyfork-plus-userscript/main/greasyfork-plus.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# GreasyFork Plus

A faster, clearer **[GreasyFork](https://greasyfork.org)** — one userscript that replaces the pile of overlapping "GreasyFork enhancer" scripts with a single, small, read-only tool.

Works on **greasyfork.org**, **sleazyfork.org** and **greasyfork.org.cn**.

## Install

First read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** (set up ScriptCat / Tampermonkey once).

Then click:

**[Install greasyfork-plus.user.js](https://raw.githubusercontent.com/chirag127/greasyfork-plus-userscript/main/greasyfork-plus.user.js)**

## What it does

**On a script page** (the toolbar appears only where a `<pre>` code block exists, in practice the `/code` view; locale prefixes must be lowercase, so `/zh-CN/`, `/pt-BR/` pages are skipped)
- **Copy source** — whole script to the clipboard, with a line count
- **Download .user.js** — saves it locally
- **Diff** — compare the current version against another version you paste in
- **Find / go to line** — jump straight to a line
- Tracks which scripts you've opened (only on pages with a code block, in practice the `/code` view)

**On listing & search pages**
- **Instant filter** on the whole row text (name, author, description, stats)
- **Sort** by name, installs or rating
- **"visited"** badge on scripts you've already opened (stored locally)
- Live "n of m" result count

**On author pages**
- script count · total installs · average rating, summarised at the top

## Privacy & safety

- **Read-only.** It never votes, installs, flags or edits anything on GreasyFork.
- **No third-party requests.** It only reads pages GreasyFork itself serves.
- Your "visited" history is stored **locally** in your userscript manager and never uploaded.

## Why one script instead of several

Enhancer scripts commonly overlap (filtering, sorting, install tracking, code tools). Running several means duplicate UI, conflicting listeners and slower pages. This does the common set once, in ~440 lines, with no dependencies.

## Run

There is no build step and no dependency. Install the file in a userscript manager. It runs at `document-idle` on matching pages, top frame only (`@noframes`).

## Test

Syntax check, offline:

```sh
node --check greasyfork-plus.user.js
```

No output and exit code 0 means the syntax is valid. It does not test live-site behavior. For that, open a script page (toolbar and line count), a listing page (filter, sort, visited) and an author page (stats).

## Configuration

There are no settings. Data is kept in userscript-manager storage:

- `gfp_seen`: visit history, keyed by script id, capped at 4000 entries.
- `gfp_last_src`: the source of the last script code page you opened (overwritten on each toolbar load and each diff). Copy source does not write it.

## Known limitations

- A blank diff on the same page compares the source with itself and shows +0 / -0, because the page load already saved the current source as `gfp_last_src`.
- Diffs with more than 4e6 line pairs (`n*m`) are not computed and show +0 / -0 with "(no added lines)", so a large script looks unchanged.
- Listing rows added after the first run (pagination without reload) get no visited badge and are not filtered or sorted.
- The metadata `@description` mentions an inline code viewer, library/stat links and a dark UI; none of these exist (the UI is light).

## Project layout

- `greasyfork-plus.user.js`: the whole product (metadata block and code).
- `AGENTS.md`: contract and change rules for agents.
- `okf/`: knowledge bundle (architecture, commands, decisions).
- `LICENSE`: MIT.

## License

[MIT](LICENSE) © 2026 chirag127
