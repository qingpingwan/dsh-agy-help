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
- Active conversations (a `presence/<id>.lock` is held) are never deleted.
- The next agy turn then starts a **fresh conversation**, and agy-link's history
  transfer feeds it the post-rewind DSH surface.

### 2. "agy助手" settings page (client)
A settings section lists **every saved agy conversation grouped by workspace
directory**, with:
- per-conversation and bulk (checkbox) deletion,
- an **orphans** bar for stores no longer bound to any DSH session,
- bound / locked badges, a workspace filter, and a manual refresh,
- all the plugin settings below.

### 3. "复制对话历史" context-menu action (client)
Every DSH session header / session row gets a right-click **复制对话历史**
action. It renders the session transcript into a portable prompt and copies it
to the clipboard, ready to paste into any other agent as reference context. The
render:
- prepends a short instruction + a ```` ```conversation-history ```` fence with
  `session:` / `title:` / `workspace:` metadata,
- emits `[user]`, `<thinking>…</thinking>` (optional), `[assistant]`,
  `[tool-call]` (pretty-printed JSON args) and `[tool-result]` records,
- **shadows rewound events** using each rewind marker's `sourceEventSeqs`
  (accepting both the hot flat-number form and the cold range-encoded
  `[start,end]` form), and renders an explicit `[rewind]` divider,
- closes with ```` ```end-of-history ```` and a follow-up instruction,
- clips per-block and to an overall `copyMaxChars` budget.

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
| `copyIncludeThinking` | `true` | Include `<thinking>` blocks in the copied transcript. |
| `copyMaxChars` | `400000` | Overall character budget for the copied transcript (10000–8000000). |
| `agyHomeOverride` | `''` | Force a specific antigravity-cli data root. |
| `agyBinOverride` | `''` | Force a specific `agy` binary path. |

## HTTP API (host)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/dsh-agy-help/v1/state` | Settings + workspace-grouped conversations + orphans. |
| POST | `/api/dsh-agy-help/v1/settings` | Persist coerced settings. |
| POST | `/api/dsh-agy-help/v1/delete` | Delete conversations by `{ids:[…]}` (prunes bindings/forks first). |
| GET | `/api/dsh-agy-help/v1/transcript?sessionId=…` | Rendered transcript prompt (text/plain). |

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
