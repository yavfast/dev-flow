# Work List

Bound to three moments of a phase: its start opens the list, a step adds what arose, its end walks it. The read steps that send here: [`SKILL.md` → Phase end walk](../SKILL.md#phase-end-walk), [Phase Start](phase-start.md#the-checklist) item 8 and [After completing a step](../phases/status.md#after-completing-a-step) ([Round-Trip Economy → Standing text](round-trip-economy.md#standing-text)).

## Contents

- [Purpose](#purpose) — what the list is for, who reads it
- [The section](#the-section) — its header, states and place in the Subtask block
- [Items and closures](#items-and-closures) — the three kinds, when each is written, what closes it
- [Open](#open) — at the phase start, with the start record
- [Add](#add) — in the step where something arose or an `open` item got its answer; a delegate's report
- [Walk](#walk) — before the phase ends: the end items, the list among them, up to the stop
- [Finish](#finish) — after the stop's yes: the collapse line and the carried items
- [Reopen, keys and a nested phase](#reopen-keys-and-a-nested-phase) — a change request at the stop, the keys of `fix`, a phase inside another
- [Report](#report) — the report block; a stop built from the walked list
- [Panel](#panel) — the session plan panel as a view of the list
- [Common end items](#common-end-items) — E2, E3 and E5–E7 for the End items section of the phase checklist file
- [Rules and edge cases](#rules-and-edge-cases) — V1–V9 with the parse rule; the edge cases

## Purpose

The work list holds what arose in a phase that the phase still owes or must name: a check deferred, an event the report must name, a question still open. The start opens it, each step adds to it, and before the phase ends the agent walks the End items of the phase checklist file, the list among them: a self-check, the source of the phase report and of the stop that follows, and the handoff to the next phase. `checkpoint` and `resume` read it ([Readiness set](../phases/status.md#readiness-set) R8, [The resume brief](../phases/status.md#the-resume-brief)); `audit` repairs it ([Step 2](../phases/audit.md#step-2--reconcile-task-state-with-reality)). It is written in the write of the step it belongs to and adds no write round ([Round-Trip Economy](round-trip-economy.md)).

Who keeps a list: V1 in [Rules and edge cases](#rules-and-edge-cases).

## The section

The list lives in the author's Subtask block of the task file, after `**Progress:**` and before `**Activity:**`:

```
**Work list:** `<phase>` · <state> · end items: `.dev_flow/checklists/<phase>.md` § End items[ · key `<key>`]
- [ ] `<kind>` — <what> — <source>
- [x] `<kind>` — <what> — <source> → <closure>
```

- `<phase>` — the command name of [`SKILL.md` § Pipeline Phases](../SKILL.md#pipeline-phases); an alias takes its command (`spike` → `research`). The path is the phase's checklist file ([Phase Start → The phase checklist file](phase-start.md#the-phase-checklist-file)).
- `<key>` — `fix` only: the key in progress, rewritten at a key change.
- The items stand in the order they were written, carried items first.

| State | Meaning | Leaves by |
|-------|---------|-----------|
| `open` | the phase runs | the walk: `walked` when a stop follows, else [Finish](#finish) |
| `walked` | the walk is done; the stop waits | the yes → [Finish](#finish); a change request → `open` ([Reopen](#reopen-keys-and-a-nested-phase)) |
| `waiting` | a nested phase of the same author runs | that phase's Finish → `open` |
| `carried` | header `**Work list:** carried from `<phase>``; only `open` items routed `carry` | the author's next [Open](#open), or `audit` |

Counts (V7): an author holds at most one `open` or `walked` section per task, and its phase is the phase of the block's `**Phase start:**` line; a `waiting` section only while a nested phase of that author is `open` or `walked`; at most one `carried` section. A section holds no end item: the end items stay in the checklist file.

## Items and closures

An item is one line of at most two sentences: no output, log, diff or excerpt, no path under the temporary workspace, no profile value, no secret ([Context Hygiene](../phases/status.md#context-hygiene)).

| Kind | Written when | Closed by |
|------|--------------|-----------|
| `check` | the agent defers a check it owes in this phase and does not close it in the same step: a re-read after an edit, a tool run after a change, a delegate's claim checked against its owner | the result seen — what was run or read and what it showed (`owner-copies: 0 lines`); `—: <reason>` when the phase removed the check's object. An open `check` holds the phase at the walk |
| `report` | an event the phase report or a stop must name: an agent decision (`resolved (agent)`, `resolved (delegated)`), a revision of the agent's own decision, a zone extension ([Decision Levels](decision-levels.md#extending-the-zone)), an auto-write into `.dev_flow/`, a skipped step with its reason, an `unobserved` record ([Evidence state](evidence-discipline.md#evidence-state)), a `workaround` ([Delay watch](delivery-focus.md#delay-watch)) — always written, closed or not | the place it was named: `named: <place>[ + <place>]`, a place one of `phase report` · `message <HH:MM>` · `design sign-off` · `commit sign-off` · `commit message` |
| `open` | a question or a deferral that does not close in the step where it arose, a delegate's Open item not answered in the step that read the report, and a record awaiting re-confirmation ([Decision Levels → Flaws and re-confirmation](decision-levels.md#flaws-and-re-confirmation)) | its answer, when it comes in this phase: `answered: <the answer> (<who>)`; else a route: `todo <TD id>` · `DEC <document> <DEC id>` · `Blocking Issue` · `carry` |

- `<source>` — `<phase file> § <section>` of the step where it arose · `delegate <role> report` · `carried from <phase>`.
- An `open` item a `check` turned into carries ` · was check: <reason>` after its source.
- `answered` closes an `open` item whose question got its answer in this phase — the developer's reply, a fact found, a delegate's answer read; an answer that settles a design fork is a DEC and closes by the route `DEC`. `<who>` — `the developer`, `delegate <role>`, or the source the fact was read in. Example: `answered: the commits stay (the developer)`.
- A route names a record that exists when the closure is written — the todo filed, the DEC recorded, the Blocking Issue written — in the same write round as the closure.
- `carry` is no route on the task's last phase: the phase whose walk is followed by the task's last commit, or the end of the work on a route with no commit (V6).

## Open

At the phase start, in the same write as the start record ([Phase Start](phase-start.md#the-checklist) item 8):

1. A command that keeps no list (V1) → `NO_LIST`: nothing is written; the start goes on as before.
2. The author's sections decide what comes next:
   - the phase starts inside another phase of the same author → that phase's section becomes `waiting` ([Nested phase](#reopen-keys-and-a-nested-phase));
   - an `open` or `walked` section of this phase — a start after `resume` — is a continuation: keep it; Open ends here;
   - an `open` or `walked` section of another phase → `LIVE_SECTION`: that phase ended without a walk — [walk](#walk) it first, as an ending phase with no stop, then open.
3. Write the header: the phase, `open`, the checklist path, the key for `fix`.
4. Carried items. The author's own `carried` section → its items move into the new section, unless a Coordination Note says another author took them, and the carried section is deleted. Another author's `carried` section → its items are copied, source `carried from <phase>`, with the Coordination Note `<id> — took the carried items of <author>'s <phase> work list` ([Collaboration Model](../phases/status.md#collaboration-model-read-first)).
5. Each auto-write of the start — the phase checklist file written or regenerated, the project primer refreshed — is a `report` item.
6. Show the section on the session plan panel ([Panel](#panel)).

## Add

In the step where something arose, in the same write as the step's other records ([After completing a step](../phases/status.md#after-completing-a-step)) — never a write round of its own:

1. Take the kind by the table of [Items and closures](#items-and-closures). A `check` or an `open` that closes in this step → nothing is written.
2. An `open` item of the author's `open` or `waiting` section whose answer comes in this step → closed in the same write, `→ answered: <the answer> (<who>)`.
3. No `open` section — the phase started before the list shipped → [Open](#open) first.
4. Append `- [ ] `<kind>` — <what> — <source>`; a `report` the step already named is written closed, `→ named: <place>`.
5. Show the item on the session plan panel.

**A delegate's report**, when the initiator reads it: each Open item not answered in that step → an `open` item, source `delegate <role> report`; each claim the initiator must check against its owner → a `check`; each `Spotted:` item not filed or answered in that step → an `open` item; each `Friction:` item stays an Activity line ([A delegate's run](delivery-focus.md#a-delegates-run)), and a `workaround` item is also a `report` item. The initiator never writes the delegate's list, nor the delegate the initiator's (V2).

## Walk

Before the phase ends — before its report, before the stop that follows it, before the writes of [After completing a phase](../phases/status.md#after-completing-a-phase) — walk the End items section of the phase checklist file in order, each end item answered with a fact, `—` with its reason for one that does not apply ([Phase Start → The checklist](phase-start.md#the-checklist)). The stop that follows is the design sign-off, the commit sign-off, or none — none also under `Autonomy: full` ([Developer Checkpoints](developer-checkpoints.md#the-stops)).

1. **Freshness.** The round that reads the checklist file lists its sources; stale ([The phase checklist file](phase-start.md#the-phase-checklist-file) → Fresh or stale) → regenerate it; the write is a `report` item.
2. **E1 — own exit checks**, the phase file's End Checklist; for `fix`, the subsection of the current key.
3. **E2 — the list's items**, in order:
   - `check` → closed by the result seen. One that stays open is `CHECK_OPEN`: run it now; if it cannot run in this phase, turn it into `open` with ` · was check: <reason>` and a route — the report names it.
   - `open` → closed by its answer, or by its route with the route's record written in this round. One with neither an answer nor a route is `ROUTE_MISSING`: give it one, `carry` only when the phase is not the task's last.
   - `report` → closed at step 6.
4. **E3 — Transition Checkpoint** over the closing segment ([Experience Capture](experience-capture.md#transition-checkpoint--the-primary-cadence)); its step 1 reads the walked list as the segment's index; each auto-write it makes is a `report` item.
5. **E4 — outgoing gate**: each criterion of the gate that leaves the phase, as a self-check. A criterion the stop that follows meets → `—: the stop that follows`; a conditional gate whose next phase the route skips → `—: <the phase skipped, with its reason>`. The formal check stays at the next phase's start ([Phase Start](phase-start.md#the-checklist) item 3).
6. **E5 — report**: the phase report with the report block ([Report](#report)); each `report` item closed by the place it is named.

Then: no stop → [Finish](#finish) at once. A stop → the section becomes `walked`, the stop is presented from the walked list, and the agent waits.

A phase that ends early — a route change, the developer stops it; a [pause](../phases/pause.md) ends no phase — walks with what it has: each `open` item with no answer gets a route, each open `check` is `CHECK_OPEN`. No section at the phase end → the end items alone, and the report block says `work list: absent`.

## Finish

After the stop's yes, or right after the walk when no stop follows — in one write round with the other writes of the phase end:

1. **E6** — the writes of [After completing a phase](../phases/status.md#after-completing-a-phase).
2. **E7** — the collapse line in place of the section: one checked line of Progress, after the last checked item and before the `**Next:**` item.

   ```
   - [x] Work list `<phase>` walked — end items <n> (— <m>) · check <c> · report <r> · open <o>[: <what> → <closure>; …]
   ```

   `<n>` — the end items walked (E1–E7 that applied; for `fix`, with the key subsections walked in the phase); `<m>` — of them answered `—`; `<c>`, `<r>`, `<o>` — the section's `check`, `report` and `open` items; `<what> → <closure>` — each `open` item, its `what` cut to 60 characters, with its answer or its route. The line names no closure fact of a `check` or a `report`: those are in the phase report and, at a commit, in its message.
3. The `open` items routed `carry` → `**Work list:** carried from `<phase>`` with those items, in the same block.
4. Close the phase's stage on the session plan panel.

On the task's last phase Finish runs after the yes to the task's last commit and before `git commit`, so the collapse line is in that commit, in the repository that tracks the task file ([On task completion](../phases/status.md#on-task-completion)).

## Reopen, keys and a nested phase

**Reopen** — the stop is answered with a change request instead of a yes: the section becomes `open`; the answers of the end items are void, and the next walk answers them again; each closed item whose closure names an object the change touches is reopened, its closure removed; the other closed items keep theirs.

**Keys** (`fix`) — at the end of a key's steps: walk the E1 items of that key's subsection, each answered with a fact; rewrite the section's key to the next key; E2–E7 wait for the end of the phase. The phase start of the next key follows in the same round.

**Nested phase** — a phase that runs inside another (`research` in the middle of `concept`): its start opens its own section, and the outer one becomes `waiting`; its end walks and finishes its section with `carry` read as "into the waiting section" — its carried items are appended there, source `carried from <nested phase>`; the waiting section becomes `open`, and the outer phase's start record is written again ([Phase Start](phase-start.md#the-checklist) item 8), so the block's `**Phase start:**` line names it.

## Report

The walk adds a block to the phase report, in the chat register:

```
Work list `<phase>`: end items <n> — `—` <m>: <title> (<reason>); … · check <c> · report <r> · open <o>
Open: <what> → <closure>; …
```

- Each `report` item is named in the phase report — in its own place (an agent decision among the decisions, an auto-write among the writes) or in the block's line `Named: <what>; …`.
- A stop that follows builds what [Developer Checkpoints → The stops](developer-checkpoints.md#the-stops) has it present from the walked list: its agent decisions and auto-writes of this phase are the list's `report` items; those of earlier phases come from their records — DEC records, the task file.

## Panel

When the environment offers a session plan panel, show the work list on it, in the same step as the list write that changed it:

| Work list | Panel |
|-----------|-------|
| the phases of the task's route | stages; the running phase is the running stage |
| an open `check` or `open` item of the running phase | an item of the running stage |
| a `report` item | a note |
| an item closed | the panel item closed |

The list is the source: nothing is read back from the panel, a panel entry with no item in the list is no item, and the list never waits for the panel (V8). No panel → nothing is done.

## Common end items

The End items section of a phase checklist file takes these items word for word, in the order E1–E7 with E1 and E4 from their sources ([The phase checklist file](phase-start.md#the-phase-checklist-file)):

- [ ] **E2 · Work list items** — walk the work list section's items in order: a `check` closed by the result seen, else `CHECK_OPEN`; an `open` closed by its answer, or by its route with the route's record, else `ROUTE_MISSING`; a `report` left to E5 → `check <c> · report <r> · open <o>`, or `work list: absent` — `references/work-list.md` § Walk, step 3
- [ ] **E3 · Transition Checkpoint** — run it over the closing segment, its step 1 reading the walked list; each auto-write it makes is a `report` item → the lessons and writes it made, `—` when none — `references/experience-capture.md` § Transition Checkpoint
- [ ] **E5 · Report** — the phase report with the report block; each `report` item closed by the place it is named → the report given, every `report` item `named:` — `references/work-list.md` § Report
- [ ] **E6 · After completing a phase** — the writes of that section, in Finish's write round → each write named, `—` with its reason for one that does not apply — `phases/status.md` § After completing a phase
- [ ] **E7 · Collapse and carry** — the collapse line in place of the section, the `carried` section when an item is routed `carry`; on the task's last phase after the yes to the last commit, before `git commit` → the collapse line written — `references/work-list.md` § Finish

## Rules and edge cases

- **V1 — Who keeps a list.** A command that writes a task file and runs as a phase of its own: `onboard`, `research`, `concept`, `spec`, `plan`, `implement`, `test`, `review`, `verify`, `propagate`, `fix`, `rule`, `skill`, `tool`, `audit`, `adopt`; a `subtask` participant running one of them keeps its list in its own block. No list: `ask` and `status` (with `checkpoint` and `resume`: they read and repair the current list, and give the start record's chat line only, so the `**Phase start:**` line keeps naming the list's phase), `pause` (the list of the phase it interrupts keeps its state — [Pause](../phases/pause.md)), a request of `rule`, `skill` or `tool` that writes nothing (list, show, find), an `audit` that is report only or under `--dry-run` outside the `code` scope, `todo` (a planning record only), `do` (a router: each phase it runs keeps its own, the trivial route included), a command running inside another phase (an inline `todo`, a `subtask` initiator), a delegate briefed for one step.
- **V2 — Single writer.** Only the block's author writes its sections; the exception is `audit` [Step 2](../phases/audit.md#step-2--reconcile-task-state-with-reality). An initiator never writes a delegate's list, nor a delegate the initiator's.
- **V3 — Item form.** One line, the kind in backticks, `what` and `source` separated by ` — `, an optional ` · was check: <reason>` after the source, a closure after ` → `.
- **V4 — When written.** `check` and `open` only when not closed in the step where they arose; `report` always.
- **V5 — Closure.** By the kind ([Items and closures](#items-and-closures)); a bare "done", "ok" or "checked" is no closure.
- **V6 — Last phase.** No `carry` on the task's last phase; its `open` items with no answer go to a todo, a DEC or a Blocking Issue.
- **V7 — Counts.** As [The section](#the-section) states them.
- **V8 — Panel is a view.** Nothing is read back from the panel; the list never waits for it.
- **V9 — Parse rule**, one for every reader — the author, `checkpoint`, `resume`, `audit`. A section starts at a line that starts with `**Work list:**` and runs to the next line that starts with `**` or to the end of the block. An item line matches `- [ ] ` or `- [x] `, then a kind in backticks, then ` — <what> — <source>`, then optionally ` · was check: <reason>`, then optionally ` → <closure>`. A line inside the section that does not match is unparsable: its author rewrites it at the next write; `audit` reports it and changes nothing.

| Case | What happens |
|------|--------------|
| Nothing arose in the phase | the walk answers the end items alone; the collapse line says `check 0 · report 0 · open 0` |
| The checklist file has no End items section (written before it existed) | this file is absent from its marker line → stale by presence → regenerated at the walk's step 1 |
| A project-owned checklist file (no marker line) | the end items are taken from their sources by hand, as the start items are |
| Another contributor writes in my section | not allowed (V2); [targeted-edit safety](../phases/status.md#targeted-edit-safety) applies; only `audit` repairs |
| Items in Progress, the dashboard or the catalog | not allowed: Progress holds steps with one `Next` and the collapse line; the dashboard and the catalog hold rows |
| The session ends mid-phase | the section stays in the task file; `checkpoint` and `resume` read it |
| The task closes with a live section | Finish on the last phase leaves none; found later → `audit` Step 2 |
| `Autonomy: full` | no stop: the walk and the report are the same; Finish runs at once |
| Another author continues the task | the items are copied into the new author's list with a Coordination Note; the old carried section is deleted at its author's next Open, or by `audit` |
| A conditional gate the route skips | `implement` with no test suite: the Code → Test items answered `—: test skipped (<reason>)` |
| What the walk leaves as it was | every source of an end item, every gate criterion, every stop's required element; Progress keeps its one `Next`; the formal gate check stays at the next start |
