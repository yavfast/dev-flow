# Decision Levels — Who Owns a Fork

Bound to eight moments: a task's start writes the initiator's zone; each later phase start catches it up; a decision of the developer outside the zone extends it when it is made; a fork that passes the [decision-point test](interview-mode.md#when-to-trigger) gets its owner here; a brief carries the zone down a delegation link; the start of a phase that writes a design document again checks it for foreign edits; the design sign-off shows the zone and the executor's decisions and revisions; a revision or a known flaw changes a recorded decision. [Interview Mode](interview-mode.md) asks the developer's forks; this file decides whose fork it is.

The rule: the initiator decides at the levels at which it set the task; the executor decides at every other level at which it plans or implements, without asking, and records each fork with its decision, its owner and its reason. An initiator that decides at a level outside its zone — by editing a document, in a message, by an objection — takes that level into its zone until the task ends.

## Contents

- [Levels](#levels) — four keys from `concept` to `code`; a fork's level is the highest level it changes
- [The zone](#the-zone) — the initiator's levels: the task file's `Decision zone:` line, how a task's start reads it, a task without it
- [Owner test](#owner-test) — ask, carry or decide: the hard floor, the zone, the executor; decisions the developer delegated
- [Delegation links](#delegation-links) — the brief's `Decision zone:` line; a carried fork and the agent-initiator's answer
- [Extending the zone](#extending-the-zone) — the four events, what is no extension, an objection, foreign edits of a design document
- [The record](#the-record) — the `Decision owner` and `Level` lines, status and owner, where the record goes, the design sign-off lines
- [Revising a decision](#revising-a-decision) — two grounds, the owner revises, the `Replaced` and `Replaces` lines
- [Flaws and re-confirmation](#flaws-and-re-confirmation) — a known flaw is removed by a revision or re-confirmed by the initiator; the `Flaw` line, status `proposed` until the answer

## Levels

| Key | Order | Document | A fork of this level changes |
|-----|-------|----------|------------------------------|
| `concept` | 1 (highest) | concept (`*.concept.md`) | what the product does and why; behaviour the developer or the product's users see; what they decide; what they pay for (a paid service, a licence, a vendor contract, an account); what they answer for (a business rule, the scope boundary) |
| `specification` | 2 | specification (`*.sp.md`) | a data structure, a field, a contract, a validation rule, a state transition, an error model; the technical form of an element the concept already defines |
| `plan` | 3 | plan (`*.plan.md`) | the phases and their order, a technology, a library, storage, the concurrency model, the test strategy |
| `code` | 4 (lowest) | code, shipped files, tests | implementation within the plan: a helper's boundary, a name, a local algorithm |

- The keys are written in English, lower case, in a document of any language — like the record statuses.
- **A fork's level** — the highest level any of its options changes, by the markers above. Unsure between two levels → the higher. The cost of undoing a fork does not raise its level: a field that is hard to migrate is still `specification`.
- **"See" at `concept`** — behaviour visible to the developer or the users; the technical form of an element the concept already defines is `specification`.

## The zone

The initiator's zone — the levels at which the executor does not decide a fork but brings it to the initiator. The main agent's initiator is the developer; a delegate's initiator is the agent that briefed it ([Delegation links](#delegation-links)). The zone is a set of levels, not a range: a request that decides a technology puts `plan` into the zone without `specification`. Only the events of [Extending the zone](#extending-the-zone) change it; the agent never widens or narrows it on its own.

### The zone line

One header line of the task file, right after `> **Autonomy:**` ([task template](../templates/task_context.md)):

```
> **Decision zone:** `concept` — always the developer's[ · `<level>` — <ground>]…
```

- **Entry** — a level key in backticks, ` — `, its ground; entries in level order, separated by ` · `; one entry per level, so at most four.
- **Grounds** — `always the developer's` (only `concept`, always the first entry); `request: «<the request's words>»` — the request itself decides at that level; `profile: «<preference>»` — a standing preference of `.dev_flow/profile/user.md` that asks the developer to decide at that level; `extended <YYYY-MM-DD HH:MM>: <cause>` — an [extension](#extending-the-zone), `<cause>` one of `edit of <document> <sections>`, `decision in a message: «<words>»`, `objection at the design sign-off: <document code> DEC_NN`, `unattributed change of <document>`.
- **Only added** — until the task ends no entry is removed or narrowed. Only the main agent writes the line; a line a delegate wrote or an agent narrowed is invalid and is restored from the task file's Activity and the version history.
- **Place** — the task file's header only; a delegate's zone lives in its brief.

When the task ends, its zone ends: the line stays as history, every decision keeps its owner, and the next task reads its own request.

### Reading the zone

At a task's start the main agent writes the line with the other fields of a new task ([Phase start](phase-start.md#the-checklist) item 1, [do Step 6](../phases/do.md#step-6-update-context)):

1. `concept` — always the developer's.
2. For each statement of the request that decides something: the level whose markers it decides, when not yet in the zone — `request: «<statement>»`. A statement that only names a phase command (`spec`, `plan`, `implement`) adds no level — it names a phase, not a decision; a detail named as an example ("for example, as in X") adds none; doubt whether a statement decides → it decides.
3. Each profile preference that asks the developer to decide at a level — `profile: «<preference>»`.

No request text (a task opened from a `todo`, or from a checkpoint older than this rule) → the words of the task file's `## Intent`; without them the zone is `concept` and the profile's levels.

- **A task without the line** (started before this rule) — its zone is `concept` plus the levels the `## Intent` words decide; the next phase start writes the line.
- **An entry with an unknown key or a broken form** — its level counts as in the zone (doubt → higher); the next write of the line repairs it.

## Owner test

Applied to each fork that passes the [decision-point test](interview-mode.md#when-to-trigger), when it is found, by the agent that found it — the executor of its link — against the zone of that link (the task's zone line for the main agent, the brief's line for a delegate):

1. **Hard floor.** A hard-floor question, an [access channel](access-channels.md#sanction) card, a `named-hard-floor` operation → the developer's: the main agent asks; a delegate carries it up.
2. **Zone.** The fork's [level](#levels) is in the initiator's zone → the initiator's: the developer is asked through [Interview Mode](interview-mode.md#the-procedure); an agent-initiator receives it carried.
3. **Otherwise** → the executor's: it takes the recommended option and records it `resolved (agent)` ([The record](#the-record)), without asking.

- **Ask** — Interview Mode as it stands; with no live channel the record is `proposed` and is asked at the design sign-off.
- **A Trivial change** holds no design sign-off ([do → Change Classes](../phases/do.md#change-classes)). Before its first edit of code or shipped files the executor applies the owner test to each fork the request leaves open: a fork of the zone is asked in the options dialog then by the main agent ([Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask)) and carried by a delegate, its record in the task file ([The record](#the-record)); no edit rests on a `proposed` record; a fork found later is asked when it is found. No stop is added.
- **A change above Trivial that writes no design document** holds the design sign-off all the same, before its first edit of code or shipped files ([Developer Checkpoints → The stops](developer-checkpoints.md#the-stops)); its decision records are in the task file.
- **Carry** — the fork goes into the *Open items* of the delegate's report: options with markers, a recommended answer and the fork's level ([Delegation for Focus](delegation.md#running-a-delegate)). A delegate never asks the developer.
- **Delegated by the developer** — under `Autonomy: full` an *ask* closes as `resolved (delegated)`, except an access channel card and a `named-hard-floor` operation, which wait for the developer. An answer "decide it yourself" to one question hands that fork to the executor: `resolved (delegated)` with the answer's words. Neither changes the zone.
- **Profile** — a preference can add a level to the zone ([Reading the zone](#reading-the-zone)), never take one away ([Adaptation Profile](adaptation-profile.md)).

## Delegation links

The same rule holds at every link: the agent that briefs a delegate is its initiator, and the brief gives the delegate its initiator's zone. Depth does not change the rule; a delegate asks no developer and holds no checkpoint. When a delegate's work ends, the zone of its brief ends; the forks it carried wait in its report's *Open items*.

### The brief's zone line

```
Decision zone: <level>[, <level>]… — <level>: <ground>[; <level>: <ground>]…
```

- **Levels** — the briefing agent's own initiator zone (the task's zone line for the main agent; its own brief's line for a delegate), plus the levels the brief itself decides, read as in [Reading the zone](#reading-the-zone); in level order, `concept` always among them.
- **Grounds** — `the developer's zone` (a level of the task's zone line, in a brief the main agent writes), `the initiator's zone` (a level of the briefing delegate's own line), `the brief decides: «<the brief's words>»`.
- **Which briefs** — the brief of a delegate that authors a design document, edits code or shipped files, or runs a phase or a subtask. A reviewer, a tester and a search delegate bring findings, not decisions; their briefs carry no zone line of their own — a pre-commit reviewer's brief quotes the task's line as a fact to check ([review](../phases/review.md#pre-commit-review-procedure) step 1) ([Delegation for Focus → How](delegation.md#how)).
- **A brief without the line** — the delegate reads its zone as `concept` plus the levels the brief decides, and its initiator holds the delegate's decisions against its own zone ([A carried fork](#a-carried-fork)).

### A carried fork

On a fork a delegate carried up, the agent-initiator, before it continues the delegate:

1. Checks the named level by [Levels](#levels): its own reading wins; unsure between the two → the higher.
2. A hard-floor fork → carries it up.
3. The level is not in its own initiator zone → decides it: records it `resolved (agent)` with its own role as the owner, and answers the delegate by continuing it.
4. Otherwise → carries it up: the main agent asks the developer through Interview Mode; a delegate puts it into its own report's *Open items*.

The agent-initiator holds each `resolved (agent)` decision of a delegate's report against its own initiator zone the same way: a decision at a level of that zone is treated as a carried fork.

## Extending the zone

The initiator's own decision at a level outside its zone adds that level to the zone until the task ends. Four events:

| Event | What | Level |
|-------|------|-------|
| `edit` | the [foreign edit check](#foreign-edits) found the initiator's edit of a design document of the task | the document's |
| `message` | the initiator's decision in a later message or in an answer | the fork's |
| `objection` | the initiator's objection at the design sign-off against an executor's decision | the record's |
| `unattributed` | a change of a task document that no agent of the task recorded — counted as the initiator's | the document's |

**No extension:** an answer "decide it yourself"; an `Autonomy: full` instruction; "confirm" on a [re-confirmation](#flaws-and-re-confirmation); a detail named as an example; the answer to a question asked in the zone. A level already in the zone → the decision applies and the line stays as it is.

**Writing it.** The main agent appends `` `<level>` — extended <YYYY-MM-DD HH:MM>: <cause> `` to the zone line when the event happens; a `message` that was missed is caught up at the next phase start ([Phase start](phase-start.md#the-checklist) item 1). Each extension is a `report` item of the phase's work list — `zone extended: <level> — <cause>` — named in the phase report and in the commit message ([Work List → Items and closures](work-list.md#items-and-closures)). A delegate that meets such an event reports it to its initiator, which extends the zone it gives in the brief when it continues the delegate.

**The decision itself.** A fork the decision settles is recorded `resolved`, owner `developer`. An objection, or an edit that changes an executor's record, rewrites that record under its own number: the initiator's decision, status `resolved`, owner `developer`, the initiator's words as the rationale, and the executor's former choice added to `Rejected because` with "replaced by the developer's objection <YYYY-MM-DD>" — an objection is a decision at a fork, not a [revision](#revising-a-decision). Every lower-level document of the task that rests on the record is updated in the same change.

### Foreign edits

At the start of a phase that writes again a design document of the task (concept, specification, plan) which the agent already wrote in it — before the first write:

- **In the session** — compare the document with the agent's own last written state of it.
- **After a session boundary or a compression of the context** — compare the document with its last commit, in the repository that owns the document (`docs/` can be a repository of its own), minus the writes to it that the task file's Progress and Activity record.

A change found → each change is read as the initiator's decision at the document's level: an `edit` extension, and the change is kept. The document was deleted outside the task → stop and name it to the developer: a deleted design document is no edit to interpret. Neither the agent's last state nor a version history → the check is `unobserved` with the absent fact ([Evidence Discipline](evidence-discipline.md)) and a `report` item. A delegate that writes a design document runs the same check against its own last state, reports a change to its initiator and extends nothing.

## The record

Two header lines of each Design Decisions record, right after `> **Date:**` ([Interview Mode → Recording](interview-mode.md#recording--the-design-decisions-section)):

```
> **Decision owner:** developer | agent (<role>)[ — delegated by the developer: «<words>»]
> **Level:** concept | specification | plan | code
```

- `<role>` — the name of the role file in which the agent decided, without `.ai.md`: `concept-author`, `spec-author`, `plan-author`, `implementer`, `subtask-executor`, `dev-flow-orchestrator`, and so on. The delegation suffix only with `resolved (delegated)`: the answer "decide it yourself", or the quoted `Autonomy: full` instruction.
- `Level` — the fork's level by [Levels](#levels).
- The author of the record writes both lines; they stand only in a decision record.
- A record that allows a new dependency between layers, moves an area to another layer or accepts a ring of areas adds its `Permission`, `Relayered` or `Cycle` lines after `Level` ([Architecture Check → The record of a permission](architecture-check.md#the-record-of-a-permission)).

| Status | Decision owner |
|--------|----------------|
| `resolved` | `developer` |
| `resolved (agent)` | `agent (<role>)` — the executor that decided outside the initiator's zone, or the agent-initiator that answered a carried fork |
| `resolved (delegated)` | `agent (<role>) — delegated by the developer: «…»` |
| `proposed`, `open` | the owner the owner test gave — the one who will answer |

A pair outside this table is a review finding. A `Decision owner` text that is neither `developer` nor an `agent (<role>)` form is read as `developer`. A record written before this rule has neither line and is read as: owner `agent` for `resolved (agent)`, else `developer`; level — the level of the document that holds it. Such records are not migrated.

**Where it goes.** Into the Design Decisions section of the document of the fork's level — the highest document it changes. A code-only fix → the fix report and the task file ([Interview Mode in Fix](../phases/fix.md#interview-mode-in-fix)). The task has no document of that level → the highest document of the task, else the task file; `Level` still names the fork's level. An executor's decision is also a `report` item of the phase's work list: `` `report` — agent decision <document code> DEC_NN — <decision> ``.

### The design sign-off lines

The [design sign-off](developer-checkpoints.md#the-stops) adds, in the chat register:

```
Decision zone: <the zone's level keys, comma-separated>
<document code> DEC_NN — <decision> — <owner> · <level> — <reason>
<document code> DEC_MM replaces DEC_NN — <ground> — <new decision> — <owner> · <level>
```

- **Executor decisions** — one line per `resolved (agent)` or `resolved (delegated)` decision since the last stop: those of the current phase from the `report` items of its walked work list, those of earlier phases from their records.
- **Revisions** — one line per [revision](#revising-a-decision) an agent owner made.
- The developer's decisions, `proposed` records and records with a `Flaw` line awaiting re-confirmation are asked in the options dialog ([Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask)), not by these lines.
- An objection to an executor's line → an `objection` [extension](#extending-the-zone).

## Revising a decision

A recorded decision changes only on one of two grounds, by its owner:

- `new circumstances` — a fact that did not exist, or was not known, when it was decided;
- `unexpected result` — what was observed differs from what the decision was to achieve by its Rationale.

Weighing the same facts again is no ground — the decision stays. A `proposed` or `open` record is answered, not revised. An actor that is not the owner, without the owner's consent, does not revise: it raises the ground to the owner as a [flaw](#flaws-and-re-confirmation), with its evidence and a recommendation.

A revision writes a new record under the next free number of the same Design Decisions section — the old record's status, owner and level, and after its `Level` line:

```
> **Replaces:** [DEC_NN](#<anchor>) — <ground>: <the evidence in one sentence, with its source>
```

and adds to the old record, which keeps its whole text and status, after its `Level` line:

```
> **Replaced:** <YYYY-MM-DD> by [DEC_MM](#<anchor>) — <ground>
```

A record carries at most one `Replaced` line; a new record revised again makes a chain, read from the oldest. Every lower-level document of the task that rests on the old record is updated in the same change. An agent owner names its revision at the next stop by the revision line of [The design sign-off lines](#the-design-sign-off-lines).

## Flaws and re-confirmation

A known flaw or contradiction of a decision does not stay in use silently. A flaw — a consequence not weighed when it was decided; a contradiction — a conflict with another decision, a higher-level document, a project rule or the facts. A trade-off weighed and recorded in the record's options or `Rejected because` is no flaw.

Whoever finds it — the executor, a reviewer, a delegate:

1. A delegate reports it to its initiator, which handles it on its own link.
2. The executor owns the decision and removes the flaw → a [revision](#revising-a-decision) on the ground `new circumstances`: the flaw found is the new circumstance.
3. Otherwise — the executor keeps its decision despite the flaw, or the decision is the initiator's — the record gets, after its owner, level and revision lines, one line per flaw:

   ```
   > **Flaw:** <YYYY-MM-DD> — <the flaw or contradiction in one sentence> — awaiting re-confirmation (was: <status>)
   ```

   and status `proposed`; the work that rests on the record waits, the rest goes on. The initiator is asked with the flaw, its evidence, what it means at the initiator's level and a recommendation — `A` keep the decision, `B` the recommended revision: the developer in the options dialog, with no live channel at the next stop; an agent-initiator as a [carried fork](#a-carried-fork).

The answer:

- **Confirm** → the status returns to the one in brackets; the line's state becomes `confirmed <YYYY-MM-DD>: «<words>» (<who>)`; the owner and the zone are unchanged.
- **Revise** → a revision on `new circumstances`; the old record's status returns; the state becomes `revised <YYYY-MM-DD>: [DEC_MM](#<anchor>)`. An option the initiator composed itself makes the initiator the new record's owner and is a `message` extension.

The `Flaw` line stays in the record after the answer. The finder writes the `awaiting` state on its link; the agent that received the answer writes `confirmed` or `revised`. A task that ends with a record awaiting re-confirmation leaves it `proposed` and names it in its completion report; a later task meets it as `proposed`.
