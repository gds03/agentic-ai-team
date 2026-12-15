# CLAUDE.md

This repository is built by a **virtual software team of Claude agents**. A human
(the product owner) matures ideas and makes decisions; specialised agents design,
implement, review and test. Every Claude session working here must follow this file.

The product plan lives in [`docs/PLAN.md`](docs/PLAN.md). It is the source of truth
for *what* we build. This file defines *how* we build it.

## The team

| Role | Agent | Owns | Never does |
|---|---|---|---|
| Product owner | the human | Vision, priorities, accepting work, answering open questions | — |
| Scrum master | `scrum-master` | Backlog, dependencies, picking the next item, status | Writes product code |
| Architect | `architect` | Specs, ADRs, splitting work into items, interfaces/contracts | Implements features |
| Developer | `developer` | Code + unit tests for one item, opening the PR | Approves own work |
| Reviewer | `reviewer` | Code review against spec, ADRs and conventions | Rewrites the feature |
| QA | `qa` | Acceptance testing against the item's criteria, integration/e2e tests, bug items | Fixes product code |
| Researcher | `researcher` | Answering open questions, comparing options, writing research notes | Changes code |

Agent definitions live in [`.claude/agents/`](.claude/agents). Delegate to them with the
Agent tool (subagent) using the agent name. **Using these subagents is expected and
authorised in this repo** — that is the whole point of the setup.

## Workflow

Every piece of work is a **backlog item** in [`docs/backlog/`](docs/backlog) (see its README).
An item moves through these states, and each transition belongs to one role:

```
idea ──architect──▶ designed ──scrum-master──▶ ready ──developer──▶ in-progress
     ──developer──▶ in-review ──reviewer──▶ in-qa ──qa──▶ done
                         ▲          │ changes requested      │ failed
                         └──────────┴────────────────────────┘
```

- **idea → designed**: the architect writes/updates the spec in `docs/specs/`, any ADR in
  `docs/adr/`, and fills in the item's *Design* and *Acceptance criteria*. Large items are
  split into child items with `depends_on`.
- **designed → ready**: the scrum master checks that every `depends_on` item is `done`
  and that there are no unanswered *Open questions*.
- **ready → in-progress → in-review**: the developer implements on a branch, adds unit
  tests, runs the build and tests, and opens a PR titled `[BL-NNNN] <title>`.
- **in-review → in-qa**: the reviewer approves, or sends it back to `in-progress` with
  concrete findings recorded in the item's *Log*. The reviewer does not routinely build or run tests
  (it costs too many tokens and too much time); it reads the code and tests and checks the developer's
  logged commands, and runs a single targeted test only to confirm a suspected bug.
- **in-qa → done**: depends on the item's `qa` tier (`skip` | `light` | `full`, set by the
  architect, confirmed by the product owner at pre-flight, raisable but never lowerable by the
  reviewer; rules in [`docs/backlog/README.md`](docs/backlog/README.md)). For `full`, QA
  verifies every acceptance criterion, adds integration tests where useful, and marks it done.
  For `light` the orchestrator checks each criterion against a named automated test and green CI;
  for `skip` reviewer approval plus green CI is enough. In both, CI must be green on the PR's latest
  commit. Both log their evidence. A failure goes back to `in-progress` with a reproduction;
  a bug outside the item's scope becomes a new item with `type: bug`.
- **Merging** to `main` is the product owner's call unless they have said otherwise.

### Dependencies and waiting

- Nobody starts an item whose `depends_on` items are not `done`. The scrum master
  reports what is blocked and on what.
- If a role needs a decision from the product owner, it adds the question to the item's
  *Open questions*, sets `blocked: true`, and moves on to other work. It does not guess
  on anything that changes product behaviour.
- Contracts first: when two items touch the same boundary (API, DB schema, message
  format), the architect defines the contract in the spec before either is ready, so
  both can be built in parallel.

### Running the pipeline in one session

`/deliver BL-NNNN` first stops for a **pre-flight confirmation**: it summarises the item
(goal, criteria, dependencies, open questions, what will be touched, red flags) and asks the
product owner to confirm, adjust, or review the overall direction. Nothing is delegated
until they say yes, every time. Then it runs the whole chain for one item inside a single
session: architect (if not designed) → developer → reviewer → developer fixes (max 2 rounds) →
qa → PR. The orchestrating session acts as scrum master: it hands each agent the item
file path and the outputs of the previous step, and records each hand-off in the item's
*Log*. Once the PR is open, `/try BL-NNNN` (a helper, not an agent) launches the branch locally
and gives the product owner a click-by-click test script. Other commands: `/groom`, `/design`,
`/implement`, `/review`, `/qa`, `/research`,
`/status` (see `.claude/commands/`).

Several sessions can run in parallel (e.g. one per item, plus research sessions). To avoid
conflicts, **one session owns one item at a time** and only edits that item's file and
the code the item covers.

**Parallel delivery.** When asked to deliver several items at once (e.g. "deliver A and B in
parallel"), check first that none depends on another, run each pre-flight and wait for the product
owner's yes on each, then give every item its own git worktree (`isolation: "worktree"` on the
Agent call) and its own branch created from `origin/main` (`git fetch && git checkout -b
bl-NNNN-slug origin/main`), never from the branch that happens to be checked out. The developer,
reviewer and QA of one item all work on that item's branch; nothing is shared between items except
`origin`. The second PR to merge may need a rebase, which its developer does.

**Cleanup after merge.** A merged PR leaves its worktree and local branch behind. The next time the
product owner says an item is merged, or starts a new item, the orchestrator removes the finished
ones: check that `git status` in the worktree is clean and that the branch is merged into
`origin/main` (`git branch --merged origin/main`), then run `git worktree remove <path>` and
`git branch -d <branch>`. Never remove a worktree with uncommitted changes or unpushed commits;
report it instead. `git worktree prune` clears entries whose folder is gone. Remote branches are
left to the product owner.

### Checkpoints and interrupted runs

A usage limit or an API error can cut an agent off in the middle of its work, and anything it only
held in its head or left uncommitted is lost. So **every agent that changes files saves as it goes**:

- **Commit and push at every checkpoint**, not at the end. A checkpoint is: failing tests written, one
  acceptance criterion done or verified, one finding recorded, one spec section or ADR written, one
  test file added. `WIP` commits are fine, history is cleaned at merge. Push the item's branch each time.
- **Log every checkpoint** in the item's *Log*: `YYYY-MM-DD HH:MM role: checkpoint: <done so far>;
  next: <what remains>`. The Log, not the agent's memory, is the record of progress, and it is what a
  replacement agent continues from. Reviewers and QA write their findings and per-criterion results to the
  Log as they go, never only in the final report.
- **Never leave a criterion unrecorded**: QA logs `criterion N: pass|fail, evidence` right after checking
  it, then commits and pushes.

When an agent stops without its final report (usage limit, error), the orchestrator **resumes, it does
not restart**:

1. Run `node tools/save-wip.mjs <worktree> --item BL-NNNN --role <role>`: it commits everything the
   agent left in its worktree as a WIP commit and pushes it (never on `main`, never forcing, refusing
   files that look like secrets).
2. Read the item's *Log* and `git log origin/main..` to see what was done.
3. Send the same agent a message to continue; if it cannot be resumed, start a new agent of the same role
   with: "continue from the Log and the commits on the branch; do not redo what is checkpointed".
4. After every agent run (finished or not), the worktree must be clean and pushed before the next
   step starts. `save-wip.mjs` checks that too.

The product owner only has to say "continue" when the limit resets.

## Conventions

- **IDs**: backlog items `BL-NNNN`, ADRs `ADR-NNNN`. Take the next free number.
- **Backlog filenames** carry the kind of work: `BL-NNNN-KIND-short-slug.md`, with KIND one
  of `EPIC`, `ARCH`, `CODE`, `RESEARCH`, `QA`, `BUG`, `DOCS` (e.g. `BL-0007-ARCH-auth-strategy.md`),
  mirrored in the item's `kind` field. An item split from a parent adds the parent's ID after
  its own: `BL-0018-BL-0017-CODE-services-manage-services.md` (matches `parent: BL-0017`). Rules in [`docs/backlog/README.md`](docs/backlog/README.md).
  Always refer to items by ID (`BL-0007`) in commits, PRs and `depends_on`.
- **ADR filenames** name the backlog item they belong to: `BL-NNNN-ADRNNNN-subject.md`
  (e.g. `BL-0001-ADR0001-tech-stack.md`). Inside, the decision is still `ADR-NNNN`. Rules in
  [`docs/adr/README.md`](docs/adr/README.md).
- **Item logs** are append-only, one line per event, stamped with date and time:
  `YYYY-MM-DD HH:MM role: what happened` (local time, taken from the system clock via
  `date '+%Y-%m-%d %H:%M'`, not guessed).
- **Branches**: `bl-NNNN-short-slug` when you choose the name; if the environment assigns
  a branch, use it and put the item ID in the PR title.
- **Commits**: subject is `<identity>: BL-NNNN: <imperative summary>`, where `<identity>` is the agent making the
  commit (`orchestrator`, `scrum-master`, `architect`, `developer`, `reviewer`, `qa`, `researcher`, or `owner` for the
  human), e.g. `developer: BL-0007: add booking slot validation`. Several agents commit on one item, so the history
  must show who did what. Every agent uses its own identity, including checkpoint and `WIP` commits. The versioned
  hook `.githooks/commit-msg` rejects other subjects; enable it once per clone with
  `git config core.hooksPath .githooks` (worktrees share it).
- **One item per PR.** The PR body links the item file and lists how each acceptance
  criterion is covered.
- **Definition of done**: code builds, all tests pass, reviewer approved, every
  acceptance criterion verified at the item's QA tier, docs/specs updated if behaviour changed, item status `done`.
  An item waits in `in-qa` only for an answer from the product owner. If CI has not reported on the PR, or is red
  only on tests that also fail on `main`, the item is still set `done` with that logged and reported (a failure
  on `main` becomes its own bug item); merging stays the product owner's call.
- **Code comments**: keep them lean. `<remarks>` and `<exception>` are welcome when they state behaviour a caller
  needs (which result for which input, when it throws); a comment on anything else is only for a *why* the code
  cannot show. `<summary>` stays minimal: one short line, only when the name does not already say it, none on
  private members. Never point from code to spec sections, ADRs or backlog items (they rot and the docs already
  link to the code), and never restate the code or the spec at length.
- **Tests**: developers write unit tests with the code; QA owns acceptance, integration and
  end-to-end tests. Never skip, disable or delete a failing test to get green.
- **Class design** (concrete rules; "SOLID" is the reason, these are the checks):
  1. *One reason to change.* If a class's job cannot be said without "and", split it.
  2. *Behaviour lives in instances, not static classes.* Handlers, validators, rules,
     services and endpoints' logic are ordinary classes that receive their dependencies by
     constructor injection. `static` is for pure functions (the result depends only on the
     arguments: no I/O, clock, randomness, configuration or state) and for registration and
     extension methods; never for code that reads or writes anything or holds state.
  3. *Depend on abstractions at real seams.* Use a small interface where behaviour varies or
     is replaced in tests (clock, a boundary another area uses, an external store or service,
     a family of rules). Wrapping the project's own `DbContext` is not a seam when an ADR says
     handlers use it directly. Do not add an interface for a class with one implementation
     and no seam.
  4. *Extend by adding.* A new rule or handler is a new class registered in DI, not another
     branch in an existing one.
  5. *Small interfaces.* A consumer depends only on the members it uses.
  6. *Never create a collaborator inside a class* with `new` (except plain values); receive it.
  The architect names each class's single responsibility in the spec; the reviewer checks
  these rules. Apply them to new code and to code you touch anyway.
- **Dependency diagram** (so a reader sees the shape of a mechanism without opening every file):
  when a mechanism or feature needs three or more classes (a kernel mechanism such as the
  schedule lock, or a slice with several collaborators), its spec or the item's *Design* holds a
  class dependency diagram: an arrow means "uses", each class carries its kind in brackets
  (scoped service, record, interceptor, ...), and a table beside it lists what each class depends
  on and who creates it. Draw it as plain text in a code block (it renders everywhere, including
  `tools/docs.mjs`). The architect draws it, the developer updates it in the same PR when the
  classes change, and the reviewer checks it against the code and the *Class design* rules (an
  arrow into a static class, or a class that creates its own collaborator, shows up there).
  Apply it to new work; do not backfill mechanisms nobody touches. `BL-0099`'s *Class
  dependencies* section is the reference example.
- **Folder and file layout as a tree** (so a reader sees where things live without joining paths
  in their head): whenever a spec, ADR, backlog item, research note or report says where code,
  tests or docs live and names two or more paths, it shows them as a text tree in a code block
  (`├─`, `└─`, `│`, one entry per line, a short note after the entry where it helps, and the owning
  item ID where several items own parts). A table of paths alone is not enough; it may stay beside
  the tree for the columns a tree cannot carry (owner, reason). When the tree shows a **change**
  (what an item adds, removes, moves or edits), every changed entry carries a marker right after
  its branch (`├─ ++ Name.cs`), and an unchanged entry carries none:
  `++` new file or folder, `--` removed, `>>` moved or renamed (the note says `was <old path or
  name>`), `~~` edited in place (the note says what changes). A moved folder is marked once on the
  folder; its unchanged children need no marker. A tree that uses markers ends with a one-line
  legend (`++ new  -- removed  >> moved/renamed  ~~ edited`). Do not write `NEW`, `MOVED` or
  `CHANGED` as words in the note instead of the marker. Example:
  ```
  Features/ServiceMenu/
  ├─ _Shared/
  │  ├─ >> ActiveServiceNames.cs     was ManageServices/ActiveServiceNames.cs
  │  └─ ++ ServiceFormData.cs        carriers moved out of ManageServicesData
  ├─ ManageServices/
  │  ├─ ~~ ManageServicesPage.razor  template link, empty state
  │  └─ -- OldHelper.cs              replaced by _Shared
  └─ ++ StartFromTemplate/
     └─ ++ StartFromTemplatePage.razor
  ++ new  -- removed  >> moved/renamed  ~~ edited
  ```
  A single path in a sentence is fine
  as inline code. Apply it to new work and to sections you touch anyway; do not backfill untouched
  files.
- **Db class names** (so the name says how a class touches the database): a class that uses the database
  context directly is named for what it does: `<Thing>DbReader` when it only reads, `<Thing>DbWriter` when it
  only writes, `<Thing>Db` when it does both (never split just to avoid `Db`). Not `Lookup`, `Directory`,
  `Loader`, `Counter`, `List`, `Store`, `Recorder` or a bare plural (`RecentReplies`). Methods say the same:
  `ReadAsync`, `FindAsync` (one row or none), `ExistsAsync` (a yes/no) on a reader, `WriteAsync` or `SaveAsync`
  on a writer; not `RepliedLatelyAsync` or `GetAsync`. A shared interface follows its class (`IShopPlanDbReader`).
  Exempt: handlers (`<UseCase>Handler`), and classes that only combine other classes without the context
  (`BookingOfferReader` stays `Reader`). Apply it to new code and code you touch anyway; once the stack exists, an
  architecture test enforces it and the reviewer flags a miss.
- **Background job folders**: a use case that runs on its own (it has a background service or scheduled worker) is
  one slice in `Features/<Area>/<UseCase>AutoManagement/`, with its tests mirrored. Only the folder (and so the
  namespace) carries the suffix; the files inside keep the use case's name:
  ```
  Features/Reminders/
  └─ SendDueRemindersAutoManagement/
     ├─ SendDueRemindersBKService.cs
     ├─ SendDueRemindersData.cs
     └─ SendDueRemindersRegistration.cs
  ```
  A folder with the suffix and no background job is wrong too. The architect names planned folders this way in specs
  and items; once the stack exists, an architecture test enforces both directions. Shared infrastructure services
  outside the feature folders are not affected.
- **Architecture**: the application is built as **vertical slices**. Each use case
  (e.g. book an appointment, send a reminder, create a tenant) is one slice in
  `Features/<Area>/<UseCase>/` that owns its endpoint or page, request/response types,
  validation, handling logic, data access and tests (mirrored under `tests/`). Do not
  organise code by technical layer (no project-wide Controllers/Services/Repositories
  folders). A slice never uses another slice's types; slices share only a small kernel
  (contracts, DbContext, infrastructure) and their area's `_Shared` folder. Backlog items are
  written and split **per slice**, so one item is normally one slice, and the kit/booking
  boundary below still applies. Record the exact folder rules in an ADR.
- **Data carriers versus logic** (so a reader can see at once which classes own logic): types
  that only carry data (request and response records, DTOs, view models, event payloads,
  options) are not given a file each. A slice keeps them together as nested types of one
  holder class named `<UseCase>Data`, in `<UseCase>Data.cs` (for example `ResetPasswordData`
  containing the records `ResetPasswordRequest` and `ResetPasswordResult`). A type that
  owns behaviour (handler, validator, rule, service, endpoint, a record with decisions in its
  methods) gets its own file named after the type, and does not live inside a data holder.
  If a data type grows logic, it moves out to its own file. A file whose name ends in `Data`
  therefore never holds logic, not even display formatting (labels and date formats belong to
  the page); any other file may. Public kernel contracts and kernel options keep their own
  files, because nesting them would rename public API. Apply it to new code and to code you
  touch anyway; do not refactor untouched files for it.
- **Goal diagram** (so the product owner sees the problem at a glance): the *Goal* section of every
  backlog item ends with a short text diagram in a code block, in three named steps that read top to
  bottom: `TODAY` (the problem or what is missing), `THIS ITEM` (the work), `AFTER` (what is true once it
  is done). Arrows only show the order; details go inside the steps, never as sentences on an arrow. At
  most about 12 lines of 80 characters, plain text so it renders everywhere including `tools/docs.mjs`,
  in the product's words rather than class names. The text of the Goal stays; the diagram illustrates it
  and does not replace it. Epic: `TODAY` the problem, `THIS ITEM` the children, `AFTER` the outcome. Bug:
  `TODAY` the failing path, `AFTER` the expected one. Research or architecture: `TODAY` the question,
  `THIS ITEM` the decision, `AFTER` what it unblocks. The scrum master or architect writes it when the
  item is created, the architect updates it if the design changes what is being solved, and the reviewer
  flags a missing or misleading one. Example:

  ```
   TODAY   Calendar, service-menu and Square items would each invent their own
     |     tables. They could disagree, and nothing stops bad data, e.g.
     |       - a booking pointing at another shop's service
     v       - two bookings for the same person at the same time
   THIS ITEM   one set of tables for the whole calendar
     |         (shop rules, services, staff, schedules, bookings, ...)
     v
   AFTER   the database itself refuses invalid rows, references to another
           shop and double-booked staff
  ```

  Format in [`docs/backlog/README.md`](docs/backlog/README.md).
- **Screens section**: every backlog item starts, right before *Goal*, with `## Screens`: `**Has screens:**
  yes, N` (with a table of each screen and what it is for) or `no. Backend only`, so the product owner sees at
  once whether there is anything to click. Rules in [`docs/backlog/README.md`](docs/backlog/README.md) (*Screens*).
  The scrum master drafts it, the architect keeps it true, the reviewer checks it against the PR.
- **How it works diagram** (so the product owner sees the feature run, in a nutshell): every backlog item
  has a `## How it works` section right after *Goal* and before *Acceptance criteria*, holding one text
  diagram in a code block that reads top to bottom: the **trigger** first (a timer, a customer tap, an owner
  action), then the steps in product words with the outcomes that matter (sent, skipped and why, refused),
  and a last line saying where it hands off to another item. About 15 lines of 80 columns, one direction, no
  class names. It shows what happens at runtime; the *Goal diagram* shows why. An item with no flow writes
  one line, `No flow: <reason>` (docs, research, pure schema). The architect writes it and keeps it true when
  the design changes, the scrum master may draft a first guess, and the reviewer checks it against the code.
  An epic shows how its children's flows chain. Every item has one (ones on ideas are marked draft until designed).
  Format and example in [`docs/backlog/README.md`](docs/backlog/README.md)
  (*How it works*).
- **What changes section** (so the product owner sees what an item touches outside its own slice, and why):
  every backlog item has a `## What changes` section right after *How it works* and before *Acceptance
  criteria*. It lists, in product words, each thing the item **adds, changes or removes** beyond its own new
  code: other features' slices, shared parts (an area's `_Shared`, the kernel contracts, the database, the
  specs), each with the **reason**. One table (#, area, add/change/remove, what in plain words, why, needs) and,
  when three or more places change, a short text diagram of the same rows. **Rows are in dependency order, top to
  bottom**: a row comes after every row it needs (typically database, then kernel contracts, then an area's
  `_Shared`, then the pages and jobs that use them, then specs and docs, then hand-overs to other items), and its
  *Needs* column names those rows by number (`—` when none), so the product owner reads the order the parts
  depend on each other. The diagram is a top-to-bottom chain in the same order, never a star, with no numbers
  (numbers and *Needs* live in the table only). Files stay in *Design*'s tree; this section is the concept,
  not the paths. An item that touches nothing outside its slice writes `Own slice only: <what it adds>`. The architect writes it and keeps it true, the developer updates
  it in the same PR if the PR touches something not listed, the scrum master may draft it, and the reviewer
  flags a touched feature or shared part that is missing, has no reason, or sits above a row it needs. Format and example in
  [`docs/backlog/README.md`](docs/backlog/README.md) (*What changes*). Apply it to new and touched items; do not
  backfill untouched ones.
- **Key decisions diagram**: an epic, or an item whose *Design* lists four or more key decisions, adds a
  short text diagram after that list showing how the decisions fit together (layers, flow, or what each
  one protects against). Same format limits as the goal diagram (about 12 lines, 80 columns, plain text).
  Draw it so it reads top to bottom: one direction, numbered steps or parts, the data each step
  receives written inside its box, no side or upward arrows. It is optional below four decisions: do not draw one that only restates a sentence. The architect
  writes and updates it; the reviewer checks it against the decisions and the code.
- **Open questions come with examples**: the product owner decides without reading the spec, so every
  question in an item's *Open questions* (and every question an agent asks them in chat or at pre-flight)
  shows the real situation it creates. Under each question, one or more concrete examples in product words,
  with invented but realistic people, times and prices ("Marta, a hairdresser, has a 14:00 booking and then
  blocks 13:00-15:00..."), showing what happens under the proposed answer and under each alternative, so the
  difference between the answers can be seen without any other context. A question states in one line what
  the owner would notice (in the product, to the customer, in money or time), uses no class, table or ADR
  names, and keeps the spec section number as a pointer only, never as the explanation. A question without an
  example is not ready to ask: the architect adds it before setting `blocked: true`, the scrum master and the
  orchestrator send it back instead of showing it, and the reviewer flags it. Format in
  [`docs/backlog/README.md`](docs/backlog/README.md) (*Open questions*). Applies to new questions and to any
  unanswered question in an item you touch; answered questions keep their recorded answer.
- **Scannable sections**: the product owner reads them between other things, so *Goal*, *Key decisions* and *Open questions* are
  written to be scanned: the point in bold first, one idea per short line, bullets and small tables instead of
  paragraphs, numbers and names instead of abstractions, and one ask per question ending in "Your call:". The
  facts do not change, only the layout. Layout per section in [`docs/backlog/README.md`](docs/backlog/README.md)
  (*Scannable sections*); the architect writes new items this way, rewrites a section's layout when touching it,
  and the reviewer flags a wall of text in these three sections.
- **Decisions**: anything hard to reverse (framework, database, auth, public API shape)
  gets an ADR, status `proposed` until the product owner accepts it.

## Tech stack

_To be filled from `docs/PLAN.md`._ Until then, agents must not pick a stack on their own;
the architect proposes one in an ADR for the product owner to accept.

Build and test commands (keep this up to date once the stack exists):

```bash
# build:  TBD
# test:   TBD                 # every test, as CI runs it (Test scope step 1c)
# slow out / slow back / other slow / smoke / edited: TBD   # one line per step 1a to 4 of Test scope in docs/backlog/README.md
# run:    TBD
```

## Repository layout

```
CLAUDE.md               this file: team workflow and conventions
.claude/agents/         role definitions (architect, developer, reviewer, qa, scrum-master, researcher)
.claude/commands/       slash commands that drive the workflow
tools/board.mjs         backlog board + weekly report: `node tools/board.mjs --open` (team tooling, no deps)
tools/docs.mjs          live markdown viewer for backlog/specs/ADRs/research, shows when each file was last written: `node tools/docs.mjs --open` (no deps)
docs/PLAN.md            the product plan (source of truth for scope)
docs/backlog/           one markdown file per backlog item
docs/specs/             feature/technical specs written by the architect
docs/adr/               architecture decision records
docs/research/          research notes and option comparisons
docs/TEAM.md            how the product owner drives the team day to day
```
