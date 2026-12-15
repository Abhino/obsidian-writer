# AGENTS.md — obsidian-writer

Two phone-installable PWAs over the same vault, served as plain static
files from GitHub Pages:

- `index.html` + `sw.js` + `manifest.webmanifest` — the **capture app**
  (root, `<pages url>/`): compose targets inbox / today / outside /
  project, a **Today tab** fed by `/today/plan` + `/context` (the day's
  contract: capacity, one lever, floor, inbox strip, quick wins,
  deadlines, moves — NOT the whole plan), pinned lists. Capture stays
  the default tab. The old one-action **Now tab and the trickle queue
  behind it are gone**. The composer destination is deliberately
  EPHEMERAL: it boots at inbox and resets to inbox after every capture
  (persisting it once made plain captures land under a project). The
  kind row (new project / entry / waiting) and tag toggles are removed:
  new projects live in the picker, waiting is an inbox line starting
  `wait:`, urgent is a `!!` prefix or typing `#urgent`.
- `dashboard/` — the **board**, the desktop planning view (sidebar,
  Today, Map, Log, calendar rail, move button). Same origin as the
  capture app, scoped under `/dashboard/` so its service worker never
  evicts the capture shell. The board's Now view is likewise removed;
  Today is the landing view on desktop and phone (the map canvas is
  unreadable on a phone, and the backlog must not be the home screen).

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
- **The plan engine is the only completion path; Today, Day's legacy
  list shape and Map are renderings of it.** Today (board + phone tab,
  from `/today/plan`) is the landing surface: capacity chips, ONE
  lever from `00 This Week.md`, the floor, an inbox strip (pinned via
  `/today/pull`, `#urgent`, or newest — max 3, rolls at midnight),
  quick wins, deadlines, moves with undo. Lever/floor completions post
  `/today/done`; everything else still posts `/map/done` (+ `/check`
  for today's-note lines) and undo is `/map/undo` by done id. The board's Log never offers tick/move on the month
  section. Two checklists were two truths: ticking one left the other
  open. A completion happens once, through `POST /map/done` →
  `plan.complete_node` (steps log today; a recurring instance logs today
  without ever ticking its rule; closing a task ticks/removes its source
  line and logs the task itself only when it has no breakdown — with one,
  the steps are already the record). `POST /map/undo` reverses today's
  records. The Map is a durable plan with no dates: `GET /map` reads Top
  Projects (subtasks + the loose `Tasks:` list), Inbox, and recurring
  rules due today; renders projects → tasks → breakdown steps, marks
  today's logged/retired leaves, and keeps a just-closed task visible as
  a muted `closed_today` ghost (with `close_id`) until midnight so a
  close never reads as a delete. The same payload's `due` list (today's
  month-section lines + due Future Days entries) is Day's top section.
  The nested editor posts `steps` to `/map/breakdown`; the server stores
  both the tree and the flattened leaves, and legacy flat breakdowns
  render as one level. The map is never a second writer and never a
  second id system. There is no queue, no "not now", no wait state and
  no pull: a ⛔ note still renders on the node and is edited in place via
  `/note`. **Day IS completable** on both apps — board Day and the phone
  Day tab both render the `/map` payload (due + today's note first, then
  the branches) and tick through `/map/done` + `/map/undo`; today's-note
  lines tick in place via `/check`. Reads derive from the vault on every
  fetch — there is no stale flag and nothing to rebuild.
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
| `GET /context` | capture Day tab + board rail | live calendar + weather (parallel with /map) |
| `GET /today` | capture composer's today target | today's section (record) as JSON |
| `GET /list`, `POST /list/check` | outside tab + pins | standing lists, cross-file tick |
| `GET /projects` | project picker | `Top Projects:` bullets |
| `GET /map`, `POST /map/done`, `POST /map/undo` | board Map (+ legacy Day list shape) | durable plan (projects → tasks → steps) + `due` + today's done log; complete/undo through the one engine (`plan.complete_node`) |
| `GET /today/plan`, `POST /today/capacity`, `POST /today/done`, `POST /today/pull`, `POST /today/unpin` | board Today + phone today tab | the day's contract: capacity, one lever + floor (from `00 This Week.md`), inbox strip (pinned/urgent/recent), quick wins, deadlines (`00 Deadlines.md`), moves today |
| `POST /map/breakdown`, `POST /map/breakdown/clear` | map editor + breakdown_cli.py | store / remove owner-approved steps (tree + flattened leaves) |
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
