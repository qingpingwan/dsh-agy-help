# dsh-agy-help

[中文文档](README.zh.md)

Keep the **Google Antigravity (agy CLI) side in sync with `dsh-rewind`**, and
give you a place to inspect and clean up agy conversations.

## Install from GitHub (recommended)

Install straight from this repository — no clone, no local path needed.

**Option A — GUI:** open **Settings → Plugins → Add plugin** in the DSH web
UI and enter:

```
github:qingpingwan/dsh-agy-help
```

**Option B — agent / tool:** with the `plugin_manager` tool available, run
`install_bundle` with target `github:qingpingwan/dsh-agy-help`.

**Option C — CLI:**

```
dsh plugin --profile web add github:qingpingwan/dsh-agy-help
```

Pin a specific commit (recommended for reproducibility):

```
github:qingpingwan/dsh-agy-help#<full-commit-sha>
```

Update later: **Plugins → dsh-agy-help → Update** (for a commit-pinned install,
update to the new commit's `github:qingpingwan/dsh-agy-help#<sha>` spec).
Uninstall: **Plugins → dsh-agy-help → Remove**.

Requirements:

- Node ≥ 24 (uses built-in `node:sqlite` and `node:zlib` zstd — zero runtime
  npm dependencies).
- `dsh-rewind-plugin` + `dsh-agy-link` for the rewind-sync path to do anything;
  the settings page and copy-history action work standalone (the page just
  needs the agy CLI on disk to list conversations).
- After installing from a `link:` local copy, remove that copy first — DSH
  refuses to install over an already-installed package.

## The problem

`dsh-rewind` rolls back the DSH session surface, but `dsh-agy-link` keeps a
binding (in `~/.dsh/agy-link/sessions.json`) to an agy CLI conversation. After a
rewind the agy side still remembers the undone turns, so the model can reference
conversation you already took back — and the old agy conversation stores pile up
on disk forever.

## What this plugin does

### 1. Rewind sync (host)
- Watches every session's live event feed for **dsh-rewind markers**
  (`user/message` events whose `data.source.kind === 'dsh-rewind'`, written by
  `dsh-rewind-plugin`).
- On each marker it **drops that session's agy-link bindings AND fork records**,
  then **deletes the underlying agy conversation stores** (main conversation +
  every forked branch), so no orphan `.db` files leak and the agy side never
  replays undone turns.
- Deletion goes through the agy CLI first (`agy conversations clean -y <id…>`),
  which owns agy's own guards (presence locks, parent/child cascades); the
  result is verified by re-listing. Anything still present falls through to a
  direct store scan that matches by filename or `trajectory_meta.cascade_id`,
  removes `-wal`/`-shm` sidecars plus the `brain/<id>/` and
  `annotations/<id>.pbtxt` footprints, and prunes the metadata caches.
- **No more lock-file-based "in use" marking**: agy leaves stale
  `presence/<id>.lock` files behind after crashes and even normal exits, so a
  lock file's existence does not mean a conversation is running. Liveness is
  enforced by the agy CLI's own live guards; on direct deletion a genuinely
  busy file simply fails to delete and lands in the failed list.
- The next agy turn then starts a **fresh conversation**, and agy-link's history
  transfer feeds it the post-rewind DSH surface.

### 2. "agy助手" settings page (client)
The page has **two tabs** at the top:

- **设置 (Settings)** — all plugin settings below, including the copy options.
- **对话历史 (History)** — lists **every saved agy conversation grouped by
  workspace directory**, with:
  - each workspace rendered as an **expandable / collapsible card** (click the
    group header; an "expand all / collapse all" button toggles every group),
    auto-expanded while filtering,
  - a **two-line layout per conversation**: title on line one, then the bound
    badge + size + modified time on line two — nothing crammed into one row,
  - per-conversation, per-group, and bulk (checkbox) deletion,
  - an **orphans** bar for stores no longer bound to any DSH session,
  - a workspace filter and a manual refresh.

All button colors follow the official design tokens, so everything stays
readable in both light and dark mode.

### 3. "复制对话历史" context-menu action (client)
Every DSH session header / session row gets a right-click **复制对话历史**
action. It renders the session transcript into a portable prompt, ready to
paste into any other agent as reference context. Three copy modes
(`copyMode`):

- **text** — copies the full transcript text to the clipboard.
- **file** — saves the transcript to a Markdown file under `copySaveDir`
  (default `~/.dsh/agy-help/transcripts/`) and copies the **file path** to the
  clipboard, so even huge sessions can be handed to another agent as a file
  reference. Where the preamble lives is controlled by `copyFilePreamble`:
  - `file` (default): the preamble is written at the top of the saved file;
    the clipboard carries only the path.
  - `clipboard`: the clipboard carries **preamble + file path**; the file
    itself contains no preamble.
- **auto** — picks file when the rendered transcript exceeds
  `copyAutoThresholdChars` characters, otherwise text.

**Nothing is ever truncated** — in any mode, every block and the whole
transcript are copied in full.

The render:
- prepends a configurable preamble (`copyPreamble`, default: "以下是另一个 AI
  编码代理会话的完整对话历史…") + a ```` ```conversation-history ```` fence with
  `session:` / `title:` / `workspace:` metadata,
- emits `[user]`, `<thinking>…</thinking>` (optional via `copyIncludeThinking`),
  `[assistant]`, `[tool-call]` (pretty-printed JSON args) and `[tool-result]`
  records (optional via `copyIncludeToolCalls`),
- **shadows rewound events** using each rewind marker's `sourceEventSeqs`
  (accepting both the hot flat-number form and the cold range-encoded
  `[start,end]` form), and renders an explicit `[rewind]` divider,
- closes with ```` ```end-of-history ```` and a follow-up instruction.

It reads the live session when present (`session.snapshotEvents()`), otherwise
falls back to a cold read of the on-disk JSONL/zstd session log.

## Settings

Stored at `~/.dsh/agy-help/settings.json`; editable from the settings page.

| Key | Default | Meaning |
| --- | --- | --- |
| `deleteOnRewind` | `true` | Delete agy stores when a rewind marker lands. |
| `orphanCleanupOnStart` | `false` | On startup, delete orphan stores (saved conversations no longer bound to any session). |
| `listTimeoutMs` | `20000` | Timeout for `agy conversations list` (2000–120000). |
| `deleteTimeoutMs` | `30000` | Timeout for `agy conversations clean` (2000–300000). |
| `copyMode` | `'text'` | `text` copies the transcript text; `file` saves it to a file and copies the path; `auto` uses a file above `copyAutoThresholdChars`, else text. |
| `copySaveDir` | `''` | File/auto-mode save directory; empty = `~/.dsh/agy-help/transcripts/`. |
| `copyAutoThresholdChars` | `100000` | Auto-mode threshold (1000–100000000): longer transcripts go to a file. |
| `copyFilePreamble` | `'file'` | File-mode preamble placement: `file` writes it into the saved file (clipboard = path only); `clipboard` copies preamble + path (file has no preamble). |
| `copyIncludeToolCalls` | `true` | Include `[tool-call]` / `[tool-result]` records. |
| `copyIncludeThinking` | `true` | Include `<thinking>` blocks in the copied transcript. |
| `copyPreamble` | default sentence | The sentence prepended to every copied transcript; blank falls back to the default. |
| `agyHomeOverride` | `''` | Force a specific antigravity-cli data root. |
| `agyBinOverride` | `''` | Force a specific `agy` binary path. |

## HTTP API (host)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/dsh-agy-help/v1/state` | Settings + workspace-grouped conversations + orphans + `defaultCopyDir`. |
| POST | `/api/dsh-agy-help/v1/settings` | Persist coerced settings. |
| POST | `/api/dsh-agy-help/v1/delete` | Delete conversations by `{ids:[…]}` (prunes bindings/forks first). |
| POST | `/api/dsh-agy-help/v1/copy` | `{sessionId}` → `{mode:'text',text,chars}` or `{mode:'file',path,chars,preamble}` per `copyMode` (auto switches on `copyAutoThresholdChars`; with `copyFilePreamble:'clipboard'` the `preamble` field is non-empty and the file omits it). |
| GET | `/api/dsh-agy-help/v1/transcript?sessionId=…` | Rendered transcript prompt (text/plain), honors copy settings. |

## Install from a local checkout (development)

```
dsh plugin --profile web add <path-to-this-directory>
```

Requires `dsh-rewind-plugin` and `dsh-agy-link` for the rewind-sync path to do
anything; the settings page and copy-history action work standalone (the page
just needs the agy CLI on disk to list conversations). Zero runtime
dependencies. Node ≥ 24 (uses `node:sqlite` and `node:zlib` zstd).

## Test

```
node --test test/plugin.test.mjs
```
