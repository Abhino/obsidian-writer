# AGENTS.md — obsidian-writer

Two phone-installable PWAs over the same vault, served as plain static
files from GitHub Pages:

- `index.html` + `sw.js` + `manifest.webmanifest` — the **capture app**
  (root, `<pages url>/`): compose targets inbox / today / outside /
  project, a **Day tab** fed by `/queue/plan` + `/context` (the queue's
  rounds, completable step by step), pinned lists. Capture stays the
  default tab. The old one-action **Now tab is removed** (the backend
  `/now` endpoint stays for the CLI/tests).
- `dashboard/` — the **board**, the desktop planning view (sidebar, Map,
  Day, Log, calendar rail, move button). Same origin as the capture app,
  scoped under `/dashboard/` so its service worker never evicts the
  capture shell. The board's Now view is likewise removed; on a narrow
  screen the board lands on Day, since the map canvas is unreadable.

Both are single-file apps: **all HTML, CSS and JS is inline in each
`index.html`** — vanilla JS, no framework, no build step, no npm, and no
vendored dependencies.

## Hard rules

- **Bump `CACHE` in `sw.js` (and `dashboard/sw.js`) on EVERY change to
  that app's `index.html`.** The shell is served cache-first; a stale
  version string means the phone keeps running the old app no matter
  what was deployed. This bites on every edit — version strings are
  e.g. `inbox-shell-v16`.
- **API responses are never cached.** The service workers only cache
  same-origin GETs (the shell); every call to the backend hits the
  network, and the app's own offline queue handles failures. A cached
  `/today` would show a stale day — the exact problem these apps exist
  to avoid.
- **The offline queue stores the WHOLE destination descriptor**
  (`{id, text, ts, dest, target, project, top}`), not just
  `{id, text, ts}`. It once kept only the short form and an offline
  errand or project capture silently landed in the inbox. Related
  invariant: `postBody()` is the one body builder for both the live
  send and the queue replay, so the two paths can never disagree about
  what a capture meant.
- **`flush()` stops on the first failure and keeps queue order** — a
  tunnel shouldn't reorder a day's thoughts. `force=true` (settings
  save, manual retry) overrides the `navigator.onLine` check only.
- **The queue engine is the only source of truth; Day and Map are two
  renderings of it.** The board's Log never offers tick/move on the month
  section. Two checklists (chunks in Now, parent tasks
  in Today) were two truths: ticking one left the other open. A completion
  happens once, through `/queue/done` or `/map/done` — both call the same
  `complete_chunk` helper in `trickle.py`. The Map is a durable plan with no
  dates: `GET /map` reads Top Projects (subtasks + the loose `Tasks:` list),
  Inbox, and recurring rules due today; renders projects → tasks
  → breakdown steps, and marks today's logged/retired leaves from state.
  Completing a step logs it under today's date but never deletes the plan;
  *Close task* is the explicit finish line and refuses while leaves are open.
  The map's nested editor posts `steps` to `/queue/breakdown`; the server
  still stores the flattened `chunks` the queue consumes, and legacy flat
  breakdowns render as one level. The map is never a second writer and never
  a second id system. "Not now" buries the whole parent round for today
  (counters reset at midnight); "waiting on" writes a `⛔` note to the source
  line until it is resolved.
  In manual-only mode the reservoir of approved breakdowns rotates by
  `last_shown`, so the working set stays fresh. A separate **Day** tab/nav
  shows the same rounds as the old daily view (header, progress, events,
  parent rows that expand to their steps) — a live map of the queue, never a
  `/daily` copy in the month note. Day IS completable: a step's ✓ (and the
  confirm gate) posts `/queue/done` with the step's chunk `id` (rounds carry
  `id` per step plus `closeout_id` for the gate; `/queue/done` and
  `/queue/undo` return fresh `rounds`), and Undo posts `/queue/undo`. The
  plan READ itself stays read-only and must not rotate `last_shown` — but
  ticking a step there is still the one shared engine, not a second
  checklist, because the month note is written only by `complete_chunk`.
  Day also lists `upcoming` future-dated tasks with a **pull** button
  (queue-only `/queue/pull`, no vault write), a `needs_plan` line in
  manual-only mode, and a footer naming the deliberate non-sources. Vault
  edits mark the queue stale; the next Day/board read rebuilds it once.
- **The board never reloads itself.** A move writes to the vault and
  removes the row from its source lane; `↻` / day change / undo are what
  re-fetch, because reloading after every move threw away scroll
  position and open groups.
- There is no destructive delete: removals are moves, and
  destructive-sounding UI actions always have an undo.

## Conventions

- `use strict` IIFE, `const $ = id => document.getElementById(id)`,
  `el(tag, cls)` helper. Keep additions in the same voice.
- CSS custom properties live in `:root` of each `index.html`; both apps
  share the same dark palette and fonts (Hanken Grotesk + JetBrains
  Mono via Google Fonts).
- localStorage keys are namespaced `inbox.*` and **shared between the
  two apps** (same origin): `inbox.cfg` `{url, token, target, outside}`,
  `inbox.composeTarget`, `inbox.project`, `inbox.projTop`,
  `inbox.projects`, `inbox.queue`, `inbox.pins`. Config entered in the
  capture app is already configured in the board — don't add a second
  config store.
- `hidden` is not enough on its own: the browser default only wins
  against rules that don't set `display`, so the stylesheet carries
  `[hidden]{display:none !important}` AND `switchView` sets inline
  `style.display` for the `.today` flex panes. Read the comment at that
  rule before touching view toggling.
- Comments explain why a rule exists and what bug it closes; if you
  change a rule, change its comment in the same edit.
- **A `⛔` note is rendered, never parsed in the client.** The backend
  sends `note` (display) and `raw` (the note-inclusive line); the board
  sends `raw` back on move/note/carry and lets `/note` return the rewritten
  line. `norm()` strips the note only because it mirrors the backend's
  `_norm_task`; don't grow a second grammar here.
- **The ⇢ sheet stays two panes.** Pane 1 is a fixed list (Today /
  Tomorrow / Pick a date / Inbox / `Projects…` + the task's own actions),
  so its height never grows with the vault; the unbounded lists —
  priorities, stalled, review — live behind `Projects…`, which is also the
  only place the filter input appears. Adding a destination to pane 1
  directly, or a second date picker, is how it became an unreadable
  scroll-box the first time. Task actions are 2-up chips; delete stays on
  the row (`×` is visible at every breakpoint, the chips are not).

## Backend contract

The backend URL and token are user config (`inbox.cfg`), not build-time.
Endpoints this app consumes (auth: `Authorization: Bearer <token>`):

| Endpoint | Used by | Purpose |
| --- | --- | --- |
| `GET /health` | capture · Test connection | reachability |
| `POST /capture` | capture composer | `{text, ts, dest, target?/project?, top?}` |
| `GET /now` | CLI/tests only (no UI) | one queued action (+ its `round`), counts, errand plan; kept for `breakdown_cli.py` |
| `GET /queue/plan` | capture Day tab | queue rounds (step `id`s + `closeout_id`) + `upcoming`, `queue_room`, `needs_plan`; read-only read, ticks via `/queue/done` |
| `POST /queue/pull` | capture Day tab | pull a future task into the queue (no vault write) |
| `GET /context` | capture Day tab + board rail | live calendar + weather (parallel with /queue/plan) |
| `GET /today` | capture composer's today target | today's section (record) as JSON |
| `GET /list`, `POST /list/check` | outside tab + pins | standing lists, cross-file tick |
| `GET /projects` | project picker | `Top Projects:` bullets |
| `POST /queue/done`, `/queue/skip`, `/queue/undo` | Day actions (board + phone) | log / bury whole round for today / correct a chunk; replies carry fresh `rounds` |
| `GET /map`, `POST /map/done` | board Map | durable plan (projects → tasks → steps) + complete a step/task through the same engine |
| `POST /queue/wait`, `/queue/unwait` | CLI/backend (no UI since Now's removal) | write a `⛔ waiting on …` note to the source line / undo it |
| `POST /queue/remove`, `/queue/restore` | CLI/backend (no UI since Now's removal) | delete a stale task, undo it |
| `POST /check` | legacy capture day toggle | flip a checkbox in the month section |
| `GET /board`, `POST /move`, `/note`, `/carry`, `/pin/*`, `/projects/add`, `/stalled/projects/add`, `/project/task`, `/project/move`, `/project/from-task` | dashboard + PWA | one-round-trip panes, moves, in-place `⛔` notes, done + carry, pin edits, project creation/moves/promotion |

Behavioral truth for these lives in `../cloudrun_obsidian_writer/` (see
its AGENTS.md). Changing a payload shape is a coordinated edit across
both directories; the backend sends `tags`/`title` alongside `text`
because tags live in the task text and `/check` matches on it.

## Deploy

Any HTTPS static host; the live one is GitHub Pages at
`https://abhino.github.io/obsidian-writer/`, with the board copied as
`dashboard/` beside `index.html`. HTTPS is required for PWA install and
the service worker. After deploying UI changes, remember the CACHE bump
rule above — the deploy isn't done until the version string moved.
