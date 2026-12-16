# Notebook — data contract (schema v2, app v0.3.7)

Shared contract for any app on the same origin (e.g. `jmarsh85.github.io`) that reads or writes Notebook data — first consumer: the design tool.

## Database
- IndexedDB name: `notebook-db`, version **2**. Notebook owns upgrades.
- Other apps open it **without a version number** (`indexedDB.open('notebook-db')`) and must never create stores or bump the version.
- Every connection must handle `onversionchange` by closing (Notebook does this too) so upgrades aren't blocked.
- localStorage keys starting with `nb-` belong to Notebook. Other apps use their own prefix.

## Stores
| Store | Key | Shape |
|---|---|---|
| `spaces` | `id` | `{id, name, color, order, syncMode: 'local'\|'sync'}` — defaults: `work`, `home`, `projects` |
| `folders` | `id` | `{id, spaceId, parentId\|null, name, created, updated, completed?, archived?}` — nested via `parentId` |
| `notes` | `id` | `{id, spaceId, folderId\|null, title, tags[], pinned, priority: 0-3, due: ms\|null, done, alerted, completed?, archived?, created, updated, blocks[]}` |
| `attachments` | `id` (index `noteId`) | `{id, noteId, blob, mime, name, size, created}` |
| `snippets` | `id` | `{id, trigger: ';xyz', text, spaceId\|null}` |
| `tombstones` | `id` (`kind:ref`) | `{id, kind: 'note'\|'folder'\|'space', ref, at}` — deletion log for future sync |

Timestamps are epoch milliseconds. IDs are any unique string.

`completed` and `archived` (added v0.3.7, ms|null, optional on notes and folders): completed = done, kept for the record (sorted to a Completed section); archived = put away, hidden from lists, Due, search, the Dev log and exports until unarchived. A note inside an archived folder counts as archived. Older versions ignore both and keep them.

## Block types (inside `note.blocks`)
All blocks have `{id, type}` plus:
- `text`, `heading`, `code` → `content`
- `checklist` → `items: [{text, done}]`
- `table` → `rows: string[][]` (row 0 = header)
- `list` → `style, items: [{text, level, collapsed?}]` (added v0.3.3) — flat list; `level` 0 = top, each item at most one level deeper than the one above it. `style` sets the marker per level and repeats past the end: `num` 1. a. i. · `alpha` A. 1. a. i. · `outline` I. A. 1. a. i. · `mixed` 1. • ◦ ▪ · `bullet` • ◦ ▪ · `shape` ◆ ◇ –. `collapsed: true` hides that item's children in the editor only; exports always include every item. Older versions show it read-only and keep it.
- `image` → `attId, caption, notes?` — `caption` is the title shown above the picture; `notes` (added v0.3.2) is free text under/beside it, usually `• ` bullet lines. Older versions ignore `notes` but keep it.
- `file` → `attId, name, size, mime`
- `divider` → (none)
- `changespec` → `project, target, element, before, after, why, status ('proposed'|'sent'|'applied'|'rejected'), source, shotAttId?, pin?, pinId?` — DesignKit writes an `image` block (the marked-up shot) followed by one changespec per pin with `pin` = the number drawn on the picture; exports print them together, numbered, beside that picture (v0.3.7)
- `logitem` → `cat ('bug'|'ui'|'feat'|'idea'|'task'|'refactor'|'note'), summary, area, current, desired, notes, status ('open'|'progress'|'resolved'), priority 0-3, logged: ms, resolved: ms|null` — dev log entry; the folder Log view (`#/log/<spaceId>/<folderId>`) rolls these up across subfolders, along with `changespec` blocks shown as UI items

### Block tags (added v0.3.6)
Any `text`, `heading`, `code`, `checklist`, `list`, `table`, `image` or `file` block may carry an optional
`tag: {cat, status, priority, at, resolved}` — `cat` and `status` use the same values as `logitem`, `priority` 0-3, `at` = when it was tagged (ms), `resolved` = ms|null.
No `tag` (or `tag` removed) means untagged. Tagged blocks appear in the folder Log view, the Brief and every export alongside `logitem` blocks,
summarised from the block's own content. `logitem`, `changespec` and `divider` blocks are never tagged. Older versions ignore `tag` and keep it.

Unknown block types are displayed read-only and preserved, so newer apps can add types without breaking older Notebook versions.

## Design-tool convention
- Change requests go in the `projects` space, folder path `<Project> / Design changes` (create if missing).
- One note per design session or screen; one `changespec` block per change; `source: 'designkit'`.
- Annotated screenshots: save to `attachments` with the note's id, reference via `shotAttId`.
- After writing, set `note.updated = Date.now()`. Notebook picks up changes on next open/route.
- Deep link to a note: `<notebook-url>/#/note/<id>`.

## Dev-log convention
- Quick log appends `logitem` blocks to a note titled `Dev log` (tag `devlog`) in the chosen folder, creating it if missing. An external devkit can write the same way.
