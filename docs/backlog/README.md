# Backlog

One markdown file per item: `BL-NNNN-KIND-short-slug.md`, e.g. `BL-0007-ARCH-auth-strategy.md`.
An item split from a parent carries the parent's ID right after its own:
`BL-NNNN-BL-PPPP-KIND-short-slug.md`, e.g. `BL-0018-BL-0017-CODE-services-manage-services.md`
is item 18, a child of `BL-0017`. The parent ID must match the `parent` field. Top-level items
have no parent segment.
One file per item (instead of one big board) means parallel sessions rarely conflict. Copy
[`_template.md`](_template.md) to add one.

## Kind (filename tag)

The `KIND` tag tells you at a glance what kind of work the item is. It is also stored in the
`kind` frontmatter field and must match.

| KIND | Work | Typical owner | Output |
|---|---|---|---|
| `EPIC` | Large outcome, split into child items via `parent` | architect / scrum-master | child items |
| `ARCH` | Architecture: spec, ADR, contract, splitting work | architect | `docs/specs/`, `docs/adr/` |
| `CODE` | Implementing a slice (feature or task) | developer | code + unit tests + PR |
| `RESEARCH` | Spike answering an open question | researcher | note in `docs/research/` |
| `QA` | Integration/e2e tests, regression passes | qa | tests, QA report |
| `BUG` | A defect to fix | developer (found by qa) | fix + regression test |
| `DOCS` | Documentation only | any | docs |

Rules:
- Pick the kind by the item's **main deliverable**, not by the stage it is in. A `CODE`
  item still goes through design, review and QA; it does not turn into `ARCH` or `QA`.
- The `id` never changes. If the kind or parent has to change, rename the file (`git mv`)
  and update `kind`/`parent`; references use `BL-NNNN` so they stay valid.
- Only direct children carry their parent's ID (one level, not the whole ancestry).
- Split items follow the same rule: an `EPIC` is split into `ARCH`, `CODE`, `QA`... children.
- Every `EPIC` has a **How the epic gets delivered** section in its *Design*, written by the
  architect when it splits the epic and checked by the scrum master (see below).

## How the epic gets delivered

The product owner asks "in what order does this epic get built?" for every epic, and the answer is
otherwise scattered over the children's `depends_on`. An epic's *Design* therefore carries a section
named **How the epic gets delivered**, derived from the children's `depends_on`:

- **Stages**: the children grouped in the order they can start, with what each stage delivers in
  one line. Name items outside the epic that gate it (for example kernel or database items) and say
  they are outside.
- **Parallel and sequential**: which children run together and which wait, each with the reason
  (a dependency, or the same files).
- **Diagram**: a small text diagram of `depends_on`.
- **Critical path**: the longest chain, and which stage has slack, so the owner can start gating
  work early.
- **Needs the product owner**: pre-flight confirmations, decisions and merges the stages wait for.

Keep it to children and gating items; do not repeat their criteria. The architect writes it when it
splits the epic. The scrum master checks it matches `depends_on` whenever it adds, splits, reorders
or finishes a child, fixes it or sends it back to the architect if it has drifted, and reports a
mismatch in `/status`.

The board is derived, not maintained: run `/status` to have the scrum master summarise
items by status, what is blocked, and what can start next.

## Worktrees on the board

Agents work in parallel git worktrees, so their item files differ from `main`. `node tools/board.mjs`
reads `git worktree list` (no frontmatter field needed) and loads this folder from every worktree. The
first worktree is the base; for every other worktree the item files its branch changed (committed or
not) override the base copy, and items that exist only there are added. Cards show the branch, an
"uncommitted" marker and a flag when the branch status differs from `main` (for example done on the
branch, designed on main until the PR merges). The "In flight by worktree" panel lists each worktree.
So agents must keep an item's `status` and *Log* current in their own worktree. `--dir` reads one
folder only.

The docs viewer (`node tools/docs.mjs`) does the same for every document it lists, not only items:
the backlog, specs, ADRs, research notes and other `.md` files that a worktree's branch added or
changed replace the base copy (or are added), with the branch badge, the "uncommitted" marker, the
status drift flag and an "also in <branch>" flag when two worktrees change the same file. Its
"Only in other worktrees" toggle shows just that work in flight.

## Frontmatter fields

| Field | Values | Notes |
|---|---|---|
| `id` | `BL-NNNN` | Next free number |
| `title` | text | Short, user-facing |
| `kind` | `EPIC` \| `ARCH` \| `CODE` \| `RESEARCH` \| `QA` \| `BUG` \| `DOCS` | Same as the filename tag, see above |
| `type` | `feature` \| `task` \| `bug` \| `spike` | `spike` = research only, output is a note in `docs/research/` |
| `status` | `idea` \| `designed` \| `ready` \| `in-progress` \| `in-review` \| `in-qa` \| `done` | See the workflow in `CLAUDE.md` |
| `priority` | `P0` \| `P1` \| `P2` \| `P3` | P0 = blocks everything |
| `depends_on` | list of IDs | Must all be `done` before this is `ready` |
| `parent` | ID or empty | For items split from a larger one |
| `owner` | role currently holding it | e.g. `developer` |
| `blocked` | `true` \| `false` | `true` when waiting on the product owner |
| `qa` | `skip` \| `light` \| `full` | QA tier, see below. Missing or unclear means `full` |
| `qa_scope` | `slice` \| `area` \| `full` | Which tests run locally, see *Test scope* below. Missing means `slice` |
| `spec` | path or empty | e.g. `docs/specs/booking.md` |
| `pr` | URL or empty | Set by the developer |

## Epic status

An epic is never delivered itself, so its `status` follows its children (the items whose `parent` is the
epic). Nobody moves an epic by hand outside these rules:

| Children | Epic `status` |
|---|---|
| none has started (all `idea`, `designed` or `ready`) | `idea` or `designed`, as the architect left it |
| at least one is `in-progress`, `in-review`, `in-qa` or `done`, and not all are `done` | `in-progress` |
| every child is `done` | `done` |

- **Who:** the scrum master moves an epic to `in-progress` when its first child starts, and proposes `done`
  when the last child is `done`. Accepting the epic is the product owner's call: `/deliver` and `/status` say
  "BL-NNNN is ready to close" and the epic is set to `done` once the product owner agrees.
- **When:** at the end of every `/deliver` (the item's parent epic is checked) and on every `/status`.
- **Check:** `node tools/board.mjs` lists "Epics out of sync with their children" in its text report and flags
  each epic card ("should be in-progress", "should be done"). A new child added to a `done` epic reopens it.
- Only `kind: EPIC` items follow this rule; an item that merely has children (for example a bug split in two)
  does not.

## QA tier

QA is the most expensive step, so how much of it an item gets is decided per item. The architect
proposes the tier in the `qa` field, the product owner confirms it at `/deliver` pre-flight, and
the reviewer may raise it (never lower it).

| Tier | Use when | What happens in the `in-qa` step |
|---|---|---|
| `skip` | Docs, ADR, backlog or tooling changes; config tweaks; a change with no behaviour change | No QA. Reviewer approval plus green CI closes the item. |
| `light` | Small code change where every acceptance criterion is already covered by a named automated test | The orchestrator maps each criterion to its test and checks that CI is green. No QA subagent. |
| `full` | New endpoint or page, DB schema or migration, auth, public API shape, kit/booking boundary, or any criterion with no automated test | The `qa` agent, as before. |

Rules:
- When in doubt, `full`. A missing `qa` field is `full`.
- `light` must be escalated to `full` if any criterion has no automated test, or a test it relies on
  was changed in the PR without the reviewer noting why.
- `BUG` items found by QA, and items touching auth, tenancy or money, are never below `light`.
- Whoever closes a `skip` or `light` item logs the tier and the evidence per criterion in the *Log*.
- Green CI means a passing run on the PR's latest commit. A push cancels the run in progress, so an earlier or
  cancelled run does not count.
- The reviewer does not routinely build or run tests; only the one test class concerned, to confirm a suspected bug.

## Test scope

The `qa` tier says *how much QA effort* an item gets; `qa_scope` says *which tests run locally* while
doing it. The full suite is slow, and it already runs in CI on every pull request, so agents run only what
the item touched. The architect proposes `qa_scope` from the path table below, the product owner confirms
it at pre-flight, and the reviewer may raise it (never lower it).

| Scope | Developer and QA run locally |
|---|---|
| `slice` (default) | Build, plus the tests of each slice reached, slow tests left out unless a row says they come back |
| `area` | Build, plus the tests of each area reached, same rule for slow tests |
| `full` | Build, plus every test, as CI runs them |

**Slow tests.** A test class that is expensive by design (parallel races, random sequences, whole journeys)
carries the marker `Speed=Slow` (a trait, tag or category, whatever the stack calls it). The architect names
the marker and the tagged list in the spec, and a test pins the list, so a new slow class is a visible line
in a PR and never a silent drop from local runs. Measure before tagging: a test that only looks slow
because it waited for shared start-up (a database container, a build) is not slow.

- Slow tests are **left out of local runs by default** (CI still runs them on every PR).
- They **come back** when the branch changes a file under an area's `_Shared` folder (row 3), or when the
  scope is `full`; then all of them run, not only the area's.
- A test class the branch **adds or edits always runs**, slow or not.

**Host-boot smoke.** The project's quick check that the app starts and every registration resolves (for
example a test that boots the host, plus the tests of each slice's registration). It is added when the
branch adds, edits or removes a slice's or area's registration file and the scope is not `full` (a `full`
run already contains it). Without it, a forgotten registration passes the slice's own tests and fails only
in CI.

### Path table

Each changed file (`git diff --name-only origin/main...HEAD`) gets the first row it matches. **The highest row
reached wins**: the item's scope is the highest scope any file reaches (`slice` < `area` < `full`), and a
`slice` or `area` scope covers every slice or area reached. `<A>` is an area folder, `<U>` a use-case folder
(anything but `_Shared`). The project replaces the folder names to match its layout (`CLAUDE.md`, *Tech
stack*) and records the table in its own README or spec when it differs.

| # | Changed file | Counts as | Scope | Slow tests |
|---|---|---|---|---|
| 1 | `src/**/Features/<A>/<U>/**` and its mirrored tests (the slice's own registration file included) | one slice | `slice` | left out |
| 2 | two or more slices of one area (row 1), or tests directly in an area's folder | one area | `area` | left out |
| 3 | `src/**/Features/<A>/_Shared/**` (the area's own registration file included) | the area's shared code | `area` | **back** |
| 4 | tests of an area's `_Shared` folder | tests of shared code | `area` | left out |
| 5 | any other file under `src/`: kernel (database context and migrations included), host and startup, configuration, static assets, project files, any shared kit or library | kernel, host, shared infrastructure | `full` | all run |
| 6 | shared test helpers (`Support/`), test project files, build and tooling settings (solution, package versions, SDK pin, editorconfig) | shared test helpers or build | `full` | all run |
| 7 | any other file under `tests/` (journeys, host tests, architecture tests, ...) | a test outside the slices | no change | edited tests run |
| 8 | shipped build files (`Dockerfile`, compose files) | build files | no change | also run the architecture tests, if any |
| 9 | anything else (`docs/`, `.claude/`, `tools/`, CI settings, `*.md`) | not run by local tests | no change | none |

### Commands

The commands live in `CLAUDE.md` (*Tech stack*), one line per step, in the stack's own filter syntax. `<ns>`
means the namespace or path of each slice or area reached. Whoever fills in the stack writes all six.

| Step | When | What runs |
|---|---|---|
| 1a scope, slow left out | `slice` or `area`, no `_Shared` file | tests of `<ns>`, excluding the slow marker |
| 1b scope, slow back | a `_Shared` file (row 3) | tests of `<ns>`, slow included |
| 1c full | `full` | every test, as CI (steps 2 to 4 are inside it) |
| 2 the other slow tests | with 1b | slow tests outside `<ns>` |
| 3 host-boot smoke | a registration file changed, not `full` | the smoke tests |
| 4 edited tests | a test class the branch added or edited that steps 1 to 3 did not run | those classes |

Rules:
- Slices never use each other's types, so a change confined to one slice cannot break another; that is why `slice` is safe as the default.
- Filters of different kinds may combine as AND, not OR, in some runners (xUnit's switches do); if so, steps 2 and 3 are separate commands. Check the stack's behaviour once and record it.
- A command that selects **0 tests in total** is a mistake: fix the filter (a runner flag that ignores "no tests in this project" can hide it).
- Whoever runs a command writes it and its test count in the *Log*.
- A scope, slow-test step or smoke below what the diff reaches is a reviewer finding.
- CI runs every test, unfiltered, on every PR; it must be green before the product owner merges. Nobody else repeats it.

Two examples:

- **Marta's item** adds a button to the move-booking page in `Features/Calendar/MoveBooking/` and one line to
  its registration file. Scope `slice`; step 1a (the slice's race tests, tagged slow, are left out, CI runs
  them), then step 3.
- **Joao's item** changes `Features/Calendar/_Shared/ScheduleLockedWrite.cs`. Scope `area`; step 1b (all
  calendar tests, race tests included), then step 2 (the slow journeys of other areas).

## Scannable sections

The product owner reads these items between other things, so the three sections they
read most (*Goal*, *Key decisions*, *Open questions*) are written to be scanned, not read. The facts do
not change; only the layout. Every item follows this, new or touched.

- **Short.** One idea per line, about 15 words at most. Plain words, no class, table or ADR names; spec
  references go last, in brackets, as pointers.
- **The point first.** Start each section with the answer or the ask in bold, then the detail.
- **Chunked.** Bullets, numbered lists and small tables instead of paragraphs; a blank line between
  chunks. No block of more than about 5 lines of running text.
- **Numbers and names, not abstractions.** "40 min, 33 EUR" beats "a longer, dearer booking".
- **One ask per block.** A question block ends with **Your call:** and the choice in one line, the proposed
  answer first.

| Section | Layout |
|---|---|
| **Goal** | `**In one line:**` the goal in one sentence; then at most 3 short bullets for why; then the *Goal diagram*, unchanged. |
| **Key decisions** | A numbered list headed "The N that matter:" (N = the number of decisions). Each item: a bold decision, then at most one short line of why, then `(spec ref)`. The *Key decisions diagram*, if there is one, follows unchanged. |
| **Open questions** | A line first: `**N questions. Blocks the item.**` (or `None.`). Then one block per question: `### Qx. <a question that ends in ?>`, `**You'd notice:**` (one line), a Proposed-versus-Alternative table (or two bullets when a table does not fit), `**Example:**` (short, invented people and numbers), an optional `**One catch:**`, then `**Your call:**`. |

## Screens

The product owner cannot tell from a title whether an item has anything to click. Every item therefore
opens with a **Screens** section, placed right before *Goal*:

- **No screens:** `**Has screens:** no. Backend only (<what it changes instead>).` One line.
- **Screens:** `**Has screens:** yes, N`, where N counts pages or screens the item adds or changes, then a
  table: `Screen` (page name and route), `New or changed`, `For` (what the user does there, in product words).
- Count what the user sees: pages, forms, emails or WhatsApp messages are not screens (name them in the
  *For* column of a screen, or in the Goal). A layout link change counts as a changed screen.
- For an `EPIC`: the sum over its children, with the child IDs in the *For* column.
- The architect sets it when designing and keeps it true if the design adds or drops a page; the scrum master
  writes a first guess when creating the item; the reviewer checks it against the PR's `.razor` files.

## How it works

The product owner sees a feature run before reading criteria. Every item has a `## How it works` section,
placed right after *Goal* and before *Acceptance criteria*:

- **One diagram**, plain text in a code block, top to bottom, no side or upward arrows, about 15 lines of
  80 columns. Product words, no class names.
- **Starts with the trigger** (`EVERY 30 SECONDS`, `CUSTOMER TAPS`, `OWNER SAVES`), then the steps, each with
  the outcomes that matter (sent, skipped and why, refused). Checks that run in order are numbered.
- **Ends with the hand-off**: one line naming what happens next and which item owns it.
- **No flow** (docs, research, pure schema): one line, `No flow: <reason>`.
- Differs from the *Goal diagram*: that one says why (problem, work, result); this one says what happens at
  runtime. For an `EPIC`, show how the children's flows chain.
- The architect writes it and keeps it true; the scrum master may draft it; the reviewer checks it against the
  code. A diagram marked "draft" is rewritten when the item is designed.

Example:

```
 EVERY 30 SECONDS   find reminders due now (all shops, oldest first)
   |
   v
 CHECKS, in order   1 booking still confirmed, same time?  no -> skipped
   |                2 not started yet?                    no -> skipped: missed
   |                3 customer said yes?                  no -> skipped
   |                4 shop WhatsApp connected, no STOP?   no -> skipped
   v
 SEND               WhatsApp text with [Confirm] [Cancel], queued once
   |
   v
 HAND-OFF           customer taps -> handled by the item that owns replies
```

## What changes

The product owner sees what an item reaches outside its own slice. Every item has a `## What changes` section,
placed right after *How it works* and before *Acceptance criteria*:

- **One table**, product words, no class names: *#* (row number), *Where* (another feature, an area's `_Shared`,
  kernel contract, database, specs/docs, screen), *Change* (`add`, `change`, `remove`), *What* (one short line),
  *Why* (the reason this item needs it, in one line), *Needs* (the numbers of the rows it depends on, `—` when
  none). One row per thing, not per file; paths stay in *Design*'s tree.
- **Dependency order, top to bottom**: a row comes after every row it needs, so reading down is the order the
  parts build on each other. Usual order: database, kernel contracts, an area's `_Shared`, the pages and jobs
  that use them, specs and docs, hand-overs to other items.
- **A diagram** when three or more places change: the item on top, then the rows as a chain in the same order,
  without numbers or `needs` (those live in the table only); an arrow joins a row to the next one when the next
  needs it, rows that do not need each other sit on consecutive lines without an arrow between them. One
  direction, no star around the item, about 14 lines of 80 columns.
- **Own slice only**: when nothing outside the slice changes, one line, `Own slice only: <what it adds>`.
- **Keep it true**: the architect writes it when designing; the developer edits it in the same PR when the PR
  touches something not listed; the scrum master may draft it; the reviewer compares it with the PR's diff and
  flags a touched feature or shared part that is missing, has no *Why*, or sits above a row it needs.
- Differs from *How it works* (what happens at runtime) and *Design* (files and classes): this says what else
  moves and why.

Example:

```
 THIS ITEM   customer cancels a booking
   |
   v
 Database         add     one column for that reason
   v
 Booking shared   add     a "cancelled by" reason both slices read
   v
 Reminders        change  cancelled bookings no longer get a reminder
   v
 Specs            change  the booking rules say who may cancel
```

| # | Where | Change | What | Why | Needs |
|---|---|---|---|---|---|
| 1 | Database | add | One column for the reason | It must survive a restart | — |
| 2 | Booking shared | add | A "cancelled by" reason | Both slices need the same meaning | 1 |
| 3 | Reminders | change | Skips a booking that was cancelled | A reminder for a cancelled booking is wrong | 2 |
| 4 | Specs | change | The booking rules say who may cancel | The spec stays the truth | 2, 3 |

## Sections

- **What changes**: the table above. Right after *How it works*.
- **Screens**: see above. Always the first section after the frontmatter.
- **Goal**: why, from the user's point of view, followed by a **goal diagram**: a short text diagram in a
  code block (about 12 lines at most, 80 columns, product words, no class names) in three named steps
  that read top to bottom: `TODAY` (the problem), `THIS ITEM` (the work), `AFTER` (what is true once it
  is done). Arrows only show order; details go inside the steps. It illustrates the Goal text, it does
  not replace it. For an `EPIC`: the problem, the children, the outcome they add up to; for a `BUG`: the
  failing path, then the expected one; for `RESEARCH` / `ARCH`: the question, the decision, what it
  unblocks. Example in `CLAUDE.md` (*Goal diagram*).
- **How it works**: the runtime flow diagram, see above. Right after *Goal*.
- **Acceptance criteria**: numbered, testable. QA verifies each one.
- **Design**: filled by the architect: approach, contracts, files likely touched.
- **Manual test script**: written by `/deliver` after the reviewer approves and before QA (and by `/try`
  on demand), placed after *Design* and before *Open questions*, so the click-by-click steps stay with
  the item and the product owner can try the work themself. It is a collapsed `<details>` block
  (`<summary>Manual test script (from /try)</summary>`, no `open` attribute), so it renders closed on
  GitHub and in `tools/docs.mjs`, where the card shows its heading at the same size as *Log* (h2) with
  the arrow and opens on a click anywhere on it (the styling lives in `tools/docs.mjs`, never in the
  item files, so every item gets it). The item's `## Log` section is rendered the same way by the
  viewer (a closed card, no change to the item file: keep writing it as a plain `## Log` heading). `/try` replaces the block on each run (it is regenerated from the
  criteria and Log, not append-only) and records that in the *Log*.
  **Its first line says whether to test it now**: `**Worth testing now: yes.**` or `**Worth testing now: no, wait
  for <item or epic>.**`, with the reason (what the owner can really see today, what only tests or later items
  reach). Format in `.claude/commands/try.md` step 6.
  **Everything the owner types or pastes is written as its own inline code span**, with the real
  value: an email (`olivia@example.test`), a password, a name, a URL, a slug, a price, a token, a
  command or SQL line. Never "enter a password of 12 characters" without the value to copy, and never
  one code span holding two values. `tools/docs.mjs` makes every code span inside this block
  click-to-copy, so a value that is not in code cannot be copied. Expected results stay prose; put a
  value in code in an *Expected* only when the owner should compare it with something exact.
  After the *Seeded data* list comes the **Seeded data model**: a text diagram of the tables around the
  item (seeded and empty, with how they connect), one table of real rows per seeded table with short
  labels for long ids, what the item reads or writes, and the empty neighbours. It shows no hashes or
  secrets. The full rules are in [`.claude/commands/try.md`](../../.claude/commands/try.md), step 6.
- **Open questions**: for the product owner. Unanswered questions block the item. Every question has
  **examples**, so the owner sees the real problem and decides without reading the spec:
  - One line says what the owner would notice (screen, customer message, money, time), in product words. No
    class, table or ADR names; a spec section is a pointer only (`spec 17`), never the explanation.
  - Then the **proposed answer** and the **alternatives**, each in one line.
  - Then an **Example** with invented, realistic people, times and prices, played through under the proposal
    and under each alternative, so the difference is visible. Use two examples when one cannot show both
    sides (the usual case and the awkward case). Keep it to a few lines; a small table is fine when the
    answers differ by number.
  - An answered question is rewritten as `answered by the product owner YYYY-MM-DD: <answer>`; the example
    may then be dropped.

  Lay each question out as a short block (rules in *Scannable sections* below), not as a paragraph:

  ```
  ### Q1. Block a time that already has a booking?
  **You'd notice:** Marta blocks 13:00-15:00; Joana is booked at 14:00.

  | | Proposed: allow | Alternative: refuse |
  |---|---|---|
  | Marta saves the block | Sees "1 booking affected: Joana, 14:00" | Gets "Move Joana's booking first" |
  | Then | Messages Joana from there | Moves Joana, comes back, blocks again |

  **Example:** at 13:30 Marta must leave now. Proposed: block saved in one step. Alternative: she
  cannot block in a hurry.
  **Your call:** allow (proposed) or refuse?
  ```

  A question with no example is not ready to ask: the architect adds it before setting `blocked: true`.
- **Log**: append-only, one line per hand-off: `YYYY-MM-DD HH:MM role: what happened`.
  Time is 24-hour local time of the machine; read it from the system (`date '+%Y-%m-%d %H:%M'`)
  rather than guessing, and never edit or reorder earlier lines.
