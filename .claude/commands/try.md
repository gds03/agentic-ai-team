---
description: Launch a backlog item's PR branch and give the product owner a click-by-click script to test it by hand
argument-hint: BL-NNNN (or a PR number) [--refresh]
---

Help the product owner test **$ARGUMENTS** by hand. This is a helper, not a pipeline step: do it
yourself in this session, spawn no agent, change no product code, make no commit, merge nothing.
It works at any point once the item has a branch or PR (in review, in QA or done).

1. **Find the item and its branch.** Match `docs/backlog/BL-NNNN-*.md` (for a PR number, use
   `gh pr view <n> --json headRefName,title`). Read its acceptance criteria, its *Log*
   (QA evidence tells you which edge cases were checked and which gaps remain) and the spec
   sections it cites. Find the branch from the item's `pr:` field or `git branch -a`, and an
   existing worktree for it with `git worktree list`. If there is none and the branch is not
   merged, create one outside the repo: `git worktree add ../<repo>-try-bl-NNNN <branch>`
   (fetch first). If the item is already merged, run from the default branch after `git pull`.
   **Reuse a saved script.** If the item file already has a *Manual test script (from /try)*
   section and `$ARGUMENTS` does not contain `--refresh`, do not write a new one: the saved script
   is the script. In that case step 5 means "run the saved seed" (its *Seeded data* list and the
   exact SQL/commands in it, skipping rows that already exist; if a `/deliver` first version says
   "not run yet", run it now and fix a command only if it fails), and steps 6 and 7 mean "show the
   saved script as it is", adding only a short note on any step the running build contradicts.
   **One exception: the *Seeded data* block.** After the seed has run, replace that block (and only
   it) with the real values: logins and passwords, URLs, names, ids, prices, and what was created by
   SQL instead of the UI. A `/deliver` first version is written before anything exists, so it has no
   real logins, and the owner must never be left without one. The *Seeded data model* (step 6) belongs
   to this exception: rebuild it from the live database, and add it if the saved script has none. So does
   the *Worth testing now* verdict (step 6): add it if missing, and update it if the item's state changed
   (a caller item is now done, say). Do not
   rewrite the steps and do not add a *Log* line. Still do steps 2-4 (launch, confirm routes)
   and 8. Regenerate (full steps 5-7, replacing the block) only with `--refresh`, or when the
   item's acceptance criteria or *Design* changed after the script was written (check `git log` on
   the item file); say which reason applied.
2. **Take the commands from `CLAUDE.md`** (*Tech stack*: prerequisites, build, run, local
   services). Never invent a command; if one is `TBD`, say so and stop instead of guessing.
   **Give the item its own compose project**, `<repo>-try-bl-NNNN` (lower case), so its database
   lives in its own Docker volume and keeps its seeded data between `/try` runs: trying the same
   item again goes back to the same data. Start the local services CLAUDE.md names (database, mail
   catcher, ...) with `docker compose -p <repo>-try-bl-NNNN up -d <services>` and run any SQL
   through the same `-p`. Only one item runs at a time (they share host ports), so first **stop,
   never remove,** whatever else holds those ports: `docker compose ls`, then
   `docker compose -p <name> stop` for every other `<repo>-try-*` project and for the shared default
   project if it is running. A new project has an empty database, which step 5 seeds; an existing
   one keeps its rows. With `--refresh`, run `docker compose -p <repo>-try-bl-NNNN down -v` first to
   start from nothing. Never run `down -v` on any other project; QA's projects are not yours.
3. **Free the port the app uses.** Check what listens (`netstat -ano`, then the process command
   line). A leftover process of this repo's app: stop it and say so. Anything else: ask first.
4. **Run the app from the item's worktree**, in the background, without a launch profile that
   opens a browser or picks another port. Wait until it answers, then request the route(s) the
   item adds and confirm they exist (a 404 or a missing page means the wrong branch is running).
5. **Seed the data the script needs.** The product owner must never have to build test data by hand.
   Before writing the script, list what each criterion needs to already exist (a staff member for a
   "signed in as staff" step, a service, a booking, an expired token...), check what the local
   database already holds, and **create the missing rows yourself** so the script can start straight
   at the first check. Prefer the app's own routes (sign-up, invite, forms, API calls) so the data is
   realistic; use SQL against the dev database only for what the UI cannot produce. Seed only the
   local dev database, never touch product code, and reuse rows that already exist instead of
   duplicating them. Record in the script a **Seeded data** list: what you created, with the exact
   logins/passwords, names and ids, so each step can say "as staff `staff@example.test`" rather than
   "create a staff member first". If something cannot be seeded (it needs a real external service),
   say so and name the step it affects. `/deliver` writes its first version without launching the app:
   there, write the seed as exact commands/SQL in the script and say they are not run yet; `/try`
   runs them.
6. **Give the test script.** Write it for a non-developer, from the acceptance criteria and the
   QA evidence, in this shape and nothing longer than it needs to be:
   - **first, a verdict on whether to test it now**: one bold line, `**Worth testing now: yes.**` or
     `**Worth testing now: no, wait for <item or epic>.**`, then a short reason in product words: what
     the owner can really see today, what only automated tests or later items reach (an item with no
     caller yet, whose behaviour is only reachable by faking rows in SQL, usually waits for the item or
     epic that uses it), and whether anything the owner already uses could have broken. When the answer
     is "wait", say what to check before merging instead (CI, a rebase) and which steps still take a
     quick look if they are curious;
   - where to go (app URL, mail catcher URL) and the **Seeded data** list from step 5 (accounts,
     records that already exist); the owner creates nothing before the first step;
   - right after that list, the **Seeded data model** (below);
   - **every value the owner types or pastes is its own inline code span with the real value**
     (email, password, name, URL, slug, price, token, command, SQL), one value per span, so the docs
     viewer (`tools/docs.mjs`) can copy it on click; "enter a 12-character password" without a value to
     copy is not acceptable, and in the *Seeded data* list each login and password is a separate span;
   - numbered steps, each one action and the **expected result**, happy path first, then edge
     cases, each tagged with the criterion it covers (`criterion 3`);
   - states that are hard to reach in the UI (expired, rate limited, failure of an external
     service) with the exact SQL or command to produce them;
   - what cannot be tested by hand yet because a later item builds it, and any known
     deviation the product owner has not accepted yet (name it so they can decide);
   - a closing line asking them to report anything that surprises them.

   **Seeded data model.** The product owner learns the data model as items are delivered, so the script
   shows where the seeded rows live and how the tables connect (in a store without tables, read table
   as collection; a project with no database leaves the model out). Take tables, columns, foreign keys,
   unique indexes and rows from the live database (its schema catalog and plain queries), never from
   memory. It starts with a bold **Seeded data model** line (not a nested
   `<details>`, which the docs viewer cannot render) and holds, in this order:
   - **A diagram** in a text code block, top to bottom, at most 80 columns, with a one-line legend:
     `[n]` rows seeded, `[ ]` empty, `└─` points at its parent, `~` a link with no foreign key. It shows
     the tables the item reads or writes, the seeded tables and their direct neighbours, empty ones
     included, each with a few words on what it holds.
   - **One markdown table per seeded table**: its name, row count and the rule that matters (key,
     "at most one per shop"), then the real rows. Only the columns that help to understand it. Replace
     long internal ids with short labels (`U1`, `S1`) used the same way in every table; keep values the
     owner can recognise elsewhere (emails, provider ids). Never password or token hashes, keys or
     secrets. A very large set shows a few rows and says how many there are.
   - **Mark what the item reads, writes or adds** (new tables and columns too), and say which missing
     row explains an expected result ("no row for this shop, so no button").
   - **A table of the empty neighbours**: what each would hold and how it links.
   - **The rest in brief**: a connected area the item does not touch (another schema, say) is one line
     in the main diagram, plus a compact tree of its table names marked as empty or not. Leave out
     framework and migration history tables, or name them in one line.
7. **Save the script to the item.** Write the same script into the item file as a collapsed
   section, placed after *Design* and before *Open questions* (replace the block if a previous
   `/try` or `/deliver` left one; `/deliver` writes a first version before QA, so refine it against the
   running build). It must start closed, so never add `open`:

   ```
   <details>
   <summary>Manual test script (from /try)</summary>

   (setup, numbered steps with expected results and criterion tags, hard-to-reach states,
   known gaps: exactly what you gave the product owner)

   </details>
   ```

   Append a *Log* line (`date '+%Y-%m-%d %H:%M'`): `orchestrator: /try wrote the manual test
   script`. This edits only the item's markdown file, in the item's own worktree. Leave it
   uncommitted unless the product owner asks you to commit it. On a merged item, edit it on the
   default branch the same way.
8. **Say how to finish:** the app stops when they say so (stop it, then confirm nothing listens
   on the port); the containers stay stopped (`docker compose -p <repo>-try-bl-NNNN stop`), keeping the seed for the
   next `/try` of this item (`down -v` only when they ask); the worktree you created is removed with `git worktree remove` only when they
   ask. Do not merge; merging is the product owner's call.

If the item has no UI or runtime behaviour (docs, ADR, research), say so and give a short
checklist of what to read instead of launching anything.
