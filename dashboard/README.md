# Board

A desktop planning view over the notes you already plan from. Map is the
default view on desktop (Day on a narrow/phone screen, where the canvas is
unreadable): the durable plan. Everything else is a source you move lines
out of. (The Now view is removed entirely — Day is the completable
surface now; Priorities stays hidden with dormant code.)

## Day

`Day` is the completable surface: the whole plan as a list, fed live by
`GET /map` (plus today's note from the day pane). Due items (today's note
lines, due Future Days entries) come first, then Today / Recurring /
Inbox / projects, each task expandable to its steps. Every step and task
completes through `POST /map/done` — the same handlers the map buttons
use — and the reply's fresh map re-renders the list in place, with undo
via `POST /map/undo`. Day is the landing view on a narrow/phone screen,
where the map canvas is too small to read. The old one-action **Now view
and the trickle queue behind it are removed**.

It is a second PWA in this repo, deliberately not a second app: same
origin, same `inbox.cfg` in localStorage, so the backend URL and token you
entered in the capture app are already here. Its service worker scopes to
`/dashboard/`, so the two shells never evict each other.

## Map

`Map` is the durable plan, rendered as an XMind-style canvas: a central
root, the **Inbox** feeder, a **Today** node (the loose `Tasks:` list from
Top Priorities), a **Recurring** node (rules due today), active projects
from `Top Projects:`, their open subtasks, and the approved breakdown
steps as leaves. It has **no dates on the plan** — dates belong to the log
and Day's `due` list. Completing a step
logs it under today's date and marks the leaf *done today*; the step stays on
the map, so tomorrow it is available again. Completing a Today task ticks
its line in Top Priorities. Completing a Recurring instance logs today but
never ticks the rule (a checked rule reads as paused); it stays visible
marked *logged today* and reopens on its next due date.

Task and step nodes carry an inline **✓** button (always visible, not
hover-only) that completes in place; disabled states mirror the inspector
(finished-steps-first, synthetic, retired). The map is a second rendering
of the one plan engine, not a second checklist. **Done** and **Close task**
call `POST /map/done` → `plan.complete_node`: a step logs today; a task
*with* a breakdown closes by ticking/removing its source line only (its
steps are already the record — no extra log line); a task *without* one
logs the task itself, then ticks/removes. A just-closed task stays on the
canvas as a muted *done today* ghost with an undo button, so closing
never reads as deleting. A task with a breakdown is a durable container:
its leaves are the work, and *Close task* appears once every leaf is
logged. Inbox items must be **filed into a project** before they can be
broken down (moving the task changes its `parent_key`).

The editor writes one nested level (task → step → sub-step) to
`POST /map/breakdown` as `steps`; the server still stores the flattened
leaves alongside the tree, and legacy flat breakdowns render as leaves
without migration. The map opens at 100% centered on the root (Home);
Fit shows the whole tree, and double-clicking a node — or Fit branch in
its inspector — zooms to just that branch. An expanded branch shows at
most 3 children plus a "+N more" chip that reveals 3 at a time
(`board.mapWindow`), so the tree never explodes. Pan (drag), zoom
(wheel/buttons), and per-branch collapse are local; the viewport resets
only when the tree itself changes.
`board.mapTheme` (`paper` by default, or `dark`),
`board.mapCollapsed`, and `board.mapWindow` persist.

The map reads `00 Top Priorities.md` (projects + loose `Tasks:`),
`00 Inbox.md`, and `01 Recurring Tasks.md` (due today only). Future Days,
today's month section, Outside, Stalled, Review and habits are deliberately
excluded — the map is not the whole vault. A move or rename changes a task's
`parent_key` and orphans its breakdown (existing behavior); file first, then
break down.

## Install

1. Copy `dashboard/` into the repo that serves the capture PWA, beside
   `index.html`. It is served at `<your pages url>/dashboard/`.
2. Copy `board.py`, `mindmap.py`, and `plan.py` next to `main.py` in the
   Cloud Run service. No new dependency; `COPY . .` already picks them up.
3. Open the board. If the capture app has been used on this browser, there
   is nothing to configure.

`ALLOWED_ORIGIN` needs no change — same origin as before.

## Environment

The board reads three notes the service didn't know about. Defaults match
the vault as it stands; override if you move them.

| Variable | Default |
| --- | --- |
| `APPEND_REVIEW_PATH` | `02 Append and Review Note.md` |
| `STALLED_PATH` | `Stalled, New Project List.md` |
| `AAR_OPEN_CATEGORIES` | `India things to do,Restaurants,To Watch` |

Everything else — the priorities note, the inbox, Future Days, the month
files — comes from the variables already set.

## How the stalled note is read

`Stalled, New Project List.md` is a **mixed scratchpad**, not a project
list. It does NOT need labels. The board scans the whole note and groups by
the nearest heading, so a scratchpad like this works as-is:

```markdown
##### Need to Start Right away
- [[Office Trip Return to USA Oct 2026]]
- [ ] Loft sofa - new project to find a recliner use meta muse
##### Need to Start in future
- [ ] Autonomus Trading Bot
	- [ ] https://github.com/TraderAlice/OpenAlice
- [[AI Testing]]
	- [ ] Use Venice AI and sample prompt ideas?
- Skydiving
```

Only an explicit `- [[wikilink]]` bullet is a **project**. It and its
indented checkboxes are shown in the Projects view, under their source
heading. Everything else is **loose work** shown in the Stalled view:

- `- [ ] text` — a task
- `- text` — a plain task/idea, shown without a checkbox
- indented lines — kept as that item's sub-items; the row says how many,
  and converting the item carries them into the new project

Checked tasks are history and are dropped. The old rule — every top-level
checkbox was a project — is what made the Stalled view look like a project
list. It no longer applies.

## Converting a task to a project

`⇢` on any task opens the move sheet. **Convert to project…** asks for a
project name (prefilled from the task) and:

- in Stalled, rewrites the line in place to `- [[Name]]` — its heading and
  sub-items stay put;
- in Priorities, moves a loose task or a next action to a `Top Projects:`
  bullet;
- from Today / Inbox / Future, first parks the task in Active or Stalled,
  then promotes it there.

If a project with that name already exists, the conversion is refused
rather than merging silently. A next action that has its own sub-items is
also refused, so nothing is orphaned. Every conversion is visible in the
Projects view immediately.

## What a move does

Every move is a real move: the line leaves the source and lands at the
target, so there is still exactly one live copy. The destination is
written first and the source cleared second — a failure in between leaves
a duplicate, which the next load flags, never a lost task.

The `⇢` button on a task row opens the full destination menu: Today,
Tomorrow, any Future Days date, Inbox, Priorities, every active or stalled
project, and Review categories.

| Moved to | What is written |
| --- | --- |
| Today | under `### Today Tasks` (or `### Project Tasks`, nested under that project's bullet, when it came from one) |
| a Future Days date | under that date, nested under its project bullet if it has one |
| a project | a subtask of that project |
| a Review category | a plain bullet at the top of that category — storage, not a task |

Order still matters in one place: a project's first open subtask is its
next action. The move menu does not reorder tasks inside a pane.

## Projects

The Projects view merges the active `Top Projects:` bullets with the
stalled `[[wikilink]]` projects. Each project shows its source
(active/stalled), its open next-action count, the first unchecked subtask,
and how many dated tasks are parked for it in Future Days. The
**All / Active / Stalled** filter remembers its choice in
`board.projFilter`. Two endpoints back the inline add lines:

- `POST /projects/add` `{name}` — append `- [[name]]` to Top Projects.
- `POST /stalled/projects/add` `{name}` — park a project in the stalled note.
- `POST /project/task` `{project, text}` — file a next action at the top
  of that project's subtasks (Top Priorities first, then the stalled
  list).
- `POST /project/move` `{name, from, to}` — move a whole project and its
  next actions between `priorities` and `stalled`.
- `POST /project/from-task` `{text, from, name}` — promote a task or next
  action into a project (see above).

Both creation endpoints are idempotent; rerunning either never duplicates
a line. Each project card has a `→ priorities` / `→ stalled` button that
uses `/project/move`.

## Review is long-term storage

Review categories — restaurants, places to watch, things to do — hold
plain bullets, not tasks. They are destinations for archiving a task or
idea, and the Review view has its own add line so you can store something
directly. `/daily` never reads them, they never appear on Today, and they
have no checkbox or schedule. A stored item can be renamed or removed;
there is deliberately no “move it back to a task” button.

## Removing

There is no destructive delete. `×` on a row or `Backspace` on a focused
row removes the line, and git history keeps it. Every removal has a
five-second undo, so a stray click is never an erasure.

## Reloading is manual

The board never reloads itself. A move writes to the vault and removes the
row from its source lane — it does not re-fetch, because rebuilding the
whole board after every move threw away your scroll position and the
groups you had open.

`↻` reloads. So does changing day, and so does an undo. When something is
unsaved or stale the status line says so (`edited · ↻`, `4m old · ↻`)
rather than acting on it. A failed move reloads on its own, because at
that point the screen and the vault disagree.

## The rest of it

- **Date picker in the header** plans any day. Past days render as the
  record they are.
- **`defer view`** shades every unfinished task with where `/defer` would
  send it tomorrow: `stays`, `→ project`, `→ future`.
- **Type into the day** to add a task straight to it.
- **`✎`** renames in place, **`◷`** schedules for a date, **`⇢`** moves to
  any destination: a date, Inbox, Priorities, a project, or Review.
- **Undo** on every move, for five seconds. It is the same call with the
  ends swapped.
- **Keys**: `←` `→` change day, `r` reloads, `Esc` closes a sheet,
  `Backspace` removes the focused row.
- A warning bar appears when two open tasks normalize to the same text,
  because `/check` cannot tell them apart.

## Endpoints

`GET /board?date=` — every pane in one round trip, all notes read in
parallel plus the calendar.

`POST /move` — `{text, new_text?, from, to, position?}`, where an address
is `{pane, date?, project?, category?, section?, plain?}` and `pane` is one
of `day`, `future`, `inbox`, `priorities`, `stalled`, `aar`. `section` and
`plain` keep a stalled row inside its heading and keep an idea a plain
bullet. A `block` key is still accepted in `to` for compatibility with
older clients but is ignored — the day is one flat list now.

`POST /projects/add` — `{name}`; `POST /project/task` — `{project, text}`;
`POST /project/from-task` — `{text, from, name}`.

## Tests

`test_board.py` (parsers and mutations against the real note samples),
`test_roundtrip.py` (a project task through Future Days and home again),
`test_e2e.py` (real moves in a real browser against `fakevault.py`, which
runs the actual service over an in-memory vault).

```
python3 test_board.py && python3 test_roundtrip.py
python3 fakevault.py &                  # port 8099
(cd dashboard && python3 -m http.server 8098) &
python3 test_e2e.py
```

## Bumping the shell

`sw.js` serves the shell cache-first. Change `index.html` and you must
bump `CACHE` in `sw.js`, or the browser keeps running the old board.
