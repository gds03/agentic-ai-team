---
id: BL-NNNN
title: 
kind: CODE            # EPIC | ARCH | CODE | RESEARCH | QA | BUG | DOCS; must match the filename: BL-NNNN-KIND-short-slug.md
type: feature
status: idea
priority: P2
depends_on: []
parent: 
owner: architect
blocked: false
qa: full              # skip | light | full; set by the architect, confirmed at pre-flight; see docs/backlog/README.md
qa_scope: slice       # slice | area | full; which tests run locally (developer, QA); CI always runs everything; see docs/backlog/README.md
spec: 
pr: 
---

## Screens

<!-- Required, right before Goal (docs/backlog/README.md, "Screens"). One of:
**Has screens:** no. Backend only (<what it changes instead>).

**Has screens:** yes, N (N = pages/screens added or changed)

| Screen | New or changed | For |
|---|---|---|
| <page name, route> | new | <what the user does there> |
-->

**Has screens:** no. Backend only.

## Goal

<!-- Scannable (docs/backlog/README.md): **In one line:** <the goal>, then at most 3 short bullets for why. -->

<!-- Then a goal diagram (code block, <= ~12 lines, top to bottom, see CLAUDE.md "Goal diagram"):

```
 TODAY       <the problem or what is missing>
   |
   v
 THIS ITEM   <the work>
   |
   v
 AFTER       <what is true once it is done>
```
-->

## How it works

<!-- Runtime flow, top to bottom: trigger, steps with outcomes, hand-off. About 15 lines, product words.
     Or one line: "No flow: <reason>". Format in docs/backlog/README.md. -->
```
 <TRIGGER>   <what starts it>
   |
   v
 <STEPS>     <what happens, with the outcomes that matter>
   |
   v
 HAND-OFF    <what happens next, and which item owns it>
```

## What changes

<!-- Required, right after How it works (docs/backlog/README.md, "What changes"): what this item adds, changes or
     removes outside its own slice (other features, an area's _Shared, kernel contracts, database, specs), with why.
     Or one line: "Own slice only: <what it adds>".

| Where | Change | What | Why |
|---|---|---|---|
| <feature, _Shared, kernel, database, specs> | add / change / remove | <one short line> | <why this item needs it> |
-->

Own slice only: 

## Acceptance criteria

1. 

## Design

<!-- Architect: approach, contracts/interfaces, data changes, files likely touched, test strategy. -->

<!-- Manual test script: added by /try, not by hand. Keep it closed:

<details>
<summary>Manual test script (from /try)</summary>

**Worth testing now: yes | no, wait for <item or epic>.** <why, in product words>

...

</details>
-->

## Open questions

<!-- For the product owner. Scannable blocks (docs/backlog/README.md, "Scannable sections"): "**N questions. Blocks the item.**", then per question ### Qx. <question?>, **You'd notice:**, Proposed vs Alternative table, **Example:**, **Your call:**. Every question needs an example ("Open questions"):
     1. **Q1. <what the owner would notice, in product words>.** Proposed: ... Alternative: ...
        *Example.* <invented person, time, price> played through under the proposal and under each alternative.
     Mark answered ones with the answer and date. -->

None.

## Log

- YYYY-MM-DD HH:MM scrum-master: created
