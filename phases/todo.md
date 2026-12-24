# Phase: Todo — Capture Future Work for Later

## Contents

- [Purpose](#purpose) — file a planning record for later work; the flavors (deferred, queued, contested); who invokes `todo`
- [Command](#command) — `/dev-flow todo <description>` with deferred and queued examples; contested has no command form
- [Role Responsible](#role-responsible) — handled by TodoPlanner (`roles/todo-planner.ai.md`)
- [Constraints](#constraints) — planning record only, no git, no edits to others' blocks, no triggerless deferral, preliminary analysis
- [Start Checklist](#start-checklist) — planning record only, where the todo runs, the eligibility of an agent-initiated one and its filing without a question
- [Procedure](#procedure) — Steps 0–5: delegation check, context+gates, doc/state search + dedup, flavor/trigger table, filing rules, report
- [Output Style](#output-style) — `chat` register for the answer, `documentation` register for the record

## Purpose

Take a free-form description of work to do **later**, find the documentation it would touch, judge whether it is doable, and **file a planning record** with a return trigger. It does not build anything and does not pass through the pipeline gates.

"Later" comes in flavors — `todo` handles each:

- **Deferred (speculative)** — work the project *might* do; YAGNI-gated; trigger is a future event or date; may end up dropped. A security finding of risk `deferred` — its attack needs an exposure the [project stage](../references/security-scope.md#risk--computed-not-judged) does not have — is also `deferred`, but it is not speculative: always filed, never dropped as speculative. ("колись додамо WebSocket")
- **Queued follow-up (committed)** — a concrete fix/change *noticed while working on the current task* that must wait until that task finishes, because doing it now would interfere (overlapping context corrupts the work in progress). It is **not** speculative and is never YAGNI-dropped; its trigger is the completion of the originating task (`after task_<ID>`). This is the case a parallel [subtask](subtask.md) cannot cover — subtask needs disjoint file scope, but here the contexts overlap, so the work must be *sequenced after*, not parallelized.
- **Contested (unresolved)** — a low-materiality review finding on which the reviewer and the implementing agent did not converge, routed out of the review loop by [Review Convergence](../references/review-convergence.md). Not speculative, so the YAGNI-gate does not drop it. It does **not** surface when the originating task completes. Its trigger is the next deliberate change to the owning file, and it carries **both** readings so the next session does not re-derive the argument. Filed by the review phase, not by a developer request. **A `must` finding and a security finding never take this route** — at any criticality, at any recurrence. A `must` finding blocks without limit; a security finding blocks, waits for its stage, or stays a recommendation by its [risk](../references/security-scope.md#risk--computed-not-judged).

Which flavor applies — and how urgent the work is — is **determined by `todo` from context** (the state of the relevant plans and tasks), **not parsed from the request's wording**: the description may carry no timing or task-binding words at all.

`todo` is invoked **by the developer** (`/dev-flow todo …`), or **by an agent itself** — when, mid-work, it comes on a finding — a defect or a problem, a remark, an idea, a variant of an optimization or of a refactoring — that does *not* belong to its current task and can wait for a later session, it files an agent-initiated `todo` without a question to the developer, rather than derailing into it or losing it ([Step 0](#step-0-delegation-check)). One needing analysis runs in a **cheap subagent** so the discovery is captured without eroding focus; a trivial finding that needs no analysis the agent files inline.

`todo` is the deferred-capture sibling of the routing band: `ask` analyzes and writes nothing; `todo` analyzes and files for later; `do` analyzes and acts now.

## Command

```
/dev-flow todo <description>
```

### Examples

```
# deferred (speculative)
/dev-flow todo колись додати WebSocket до gateway без ламання REST
/dev-flow todo maybe later: rate-limit the export endpoint

# queued follow-up (noticed during the current task, run it after)
/dev-flow todo помітив витік у CacheManager.close() — виправити після поточної задачі
/dev-flow todo after this task: the retry helper double-counts attempts, fix it
```

A **contested** record has no command form — the [review](review.md) phase files it when a finding fails to converge.

## Role Responsible

This command is handled by **TodoPlanner**: [roles/todo-planner.ai.md](../roles/todo-planner.ai.md)

## Constraints

- **Files only a planning record** — a `[backlog]` item in an owning plan, or an entry in `.dev_flow/todos/`. No code, no concept/spec/plan authoring, no pipeline phases.
- **No commits, no git.**
- **No edits to other contributors' subtask blocks** or their tagged entries.
- **No triggerless deferral** — every record names a return trigger (date, event, task completion, or revisit cadence).
- **Capture-time analysis is preliminary** — it decides *where* to store and gives a head-start; the full analysis happens at execution, because context drifts.

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Files only a planning record** — a `[backlog]` item in an owning plan, or an entry in `.dev_flow/todos/`; no code, no commits, no git ([Constraints](#constraints))
- [ ] **Where it runs** — agent-initiated: a cheap subagent, or inline for a trivial finding; developer-invoked: a subagent when this session already owns an in-progress task, otherwise inline ([Step 0](#step-0-delegation-check))
- [ ] **Eligibility (agent-initiated)** — the finding names what to change and where, is not part of the current task and is deferrable to a later session; otherwise fix it now or escalate; one that names no change makes no record ([Step 0](#step-0-delegation-check))
- [ ] **No question (agent-initiated)** — an eligible finding is filed without a question to the developer; the message that ends the turn names each record filed ([Step 0](#step-0-delegation-check), [Step 5](#step-5-report))

## Procedure

### Step 0: Delegation check

Decide where this `todo` runs, by invocation path:

- **Agent-initiated** (an agent came on an out-of-scope, deferrable finding during its own work) — if any analysis is needed, spawn a **cheap subagent** with just the finding's description to execute this phase ([subtask](subtask.md), `todo-planner` role, low-cost model); the agent does not pause its task. Only the conclusion (what was filed and where) returns. A **trivial** finding that needs no analysis (clear placement, no doc search) the agent files inline — a register line — without a subagent.
- **Developer-invoked** — if this session already owns an in-progress task in `.dev_flow/active_context.md`, **delegate to a subagent** for the same focus reason (subtask, or Delegation for Focus when only the verdict is wanted). Otherwise run inline.
- **A delegate that may not write to `.dev_flow/`** (a focus delegate, a reviewer) — it files nothing and starts no subagent for it: it names the finding in the `Spotted:` line of its report, with what to change and where ([Delegation for Focus → How](../references/delegation.md#how)). Its initiator takes each item, in the step that reads the report, as a finding of its own work: the eligibility below decides, and the initiator files the eligible one as an agent-initiated record of its own task. An initiator that may not write there either carries the item up in its own `Spotted:` line.

A **finding** is what an agent notices in the project during its own work: a defect or a problem, a remark, an idea, a variant of an optimization or of a refactoring.

Eligibility for an agent-initiated `todo`: the finding **names what to change and where**, is **not part of the current task**, *and* is **deferrable to a later session**. If it is part of the current task, or urgent, the normal rules apply — fix it now or escalate ([Upstream Escalation](../references/escalation.md)); don't park real in-scope work as a todo. A general impression that names no change makes no record — it stays a line of the turn's report. (A *forecast* about the current change goes to [Consequence-Forecasting](../references/consequence-forecasting.md) `drop+record`; an *observed finding outside the current task* goes here.)

**No question.** An eligible finding is filed without a question to the developer: the record is a planning record only ([Constraints](#constraints)), and the developer reads of it in the message that ends the turn ([Step 5](#step-5-report)).

### Step 1: Load context (read-only) + gates

1. Read `.dev_flow/active_context.md` and any task file whose area matches — read only.
2. **Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml`; load matching skills — the analysis MUST reflect them. See [skill phase](skill.md).
3. **Rule check (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml`; the feasibility assessment MUST honour loaded rules (flag a `must` the idea would violate). See [rule phase](rule.md).

### Step 2: Find relevant documentation & state

Search `docs/` (concepts `*.concept.md`, specs `*.sp.md`, plans `*.plan.md`), `docs/_glossary.md`, and the code for what the idea touches. Reuse the [Impact Walk](../references/impact.md) to bound the radius — do not re-derive it. Also read the **state** of what it touches: is there an **active plan** for the area (and an open phase/backlog that would absorb it)? Is there an **in-progress task** whose files/area **overlap** the idea?

**Dedup.** Check the existing `.dev_flow/todos/` register, plan backlogs, and `.dev_flow/rules/` for a matching item — for a failing or flaky test, the `outside` column of the run map too (`.dev_flow/skills/build/run-map.md`, [Run Economy → Run map](../references/run-economy.md#run-map)): a test it lists is merged into the record its row names. If one exists, update/merge it instead of filing a duplicate; if it is already a known rule, do not file at all.

Output: the linked relevant docs, the owning-plan question, the overlap question, and any existing record to merge into.

### Step 3: Assess for placement, then determine urgency, binding & trigger

A **quick at-capture assessment** — enough to place the record and leave a head-start, **not** the execution analysis (that re-runs at pickup):

- **Feasibility (at capture)** — feasible / with caveats / not feasible, in a line; flag a `must`-rule it would violate.
- **Scope estimate** — likely [Change Class](do.md#change-classes) (Trivial / Standard / Architectural).
- **Suggested phase** — where pickup should route (`fix` / `implement` / `spec` / …).
- **Context snapshot** — one or two lines of why-it-matters + the key files/docs, to speed the re-analysis later.

Then **derive timing and binding from context — never parse them from the request's wording** (the description may carry no timing words at all). Classify from the Step 2 state:

| Context found | Flavor / outcome | Trigger |
|---------------|------------------|---------|
| **Overlaps an in-progress task** — doing it now would corrupt that work | **queued** follow-up; record the originating task and why it must wait | `after task_<ID>` |
| **An active plan owns the area** with an open phase/backlog | bind to that plan (file into its backlog); urgency follows the plan's schedule | the plan event/phase that returns it to scope |
| **Docs/tasks signal it is urgent** — a `must`-rule violation, a blocking defect, a plan phase already waiting on it | do **not** defer — surface a recommendation to run it now (`/dev-flow do …` or `fix`) instead of filing | n/a (act now) |
| **None of the above** — a free-standing concept/idea | a **candidate** deferred to preserve focus on current work | a soft revisit cadence (next planning / when bandwidth frees); sitting in the register is a normal backlog state — audit may graduate a matured candidate into documentation |
| **Filed by the review phase** — a non-`must`, non-security finding that did not converge | **contested**; record both positions and the effective criticality the verdict rested on. Refuse the record for a `must` or security finding, or when either position is empty | the next deliberate change to the owning file — never `after task_<ID>` |
| **Filed by the review phase** — a security finding of risk `deferred` ([override 1](../references/review-convergence.md#finding-materiality--computed-not-judged), [Security Scope](../references/security-scope.md#risk--computed-not-judged)) | **deferred**; record the finding identity, its risk argument and the task's stage; skips the YAGNI-gate | `before the first external exposure` |
| **Filed by the harvest** — an `improvement` for an owner outside the project ([Experience Capture → Defects of what the work uses](../references/experience-capture.md#defects-of-what-the-work-uses)) | **candidate**; an observed defect, not speculation — skips the YAGNI-gate; a record the dedup finds is updated | the trigger that section names |

Trigger discipline: **never a bare "later"**, but the trigger need not be a hard date — a context-derived event, a task completion, or a revisit cadence all qualify. For a *candidate*, run the [Consequence-Forecasting](../references/consequence-forecasting.md) YAGNI-gate (`build now` / `seam+flag` / `drop+record`) to decide the trigger and whether to file at all; an eligible agent-initiated finding is filed whatever the gate answers — the gate chooses its trigger. A *queued* follow-up, a *contested* record, a stage-deferred security finding and an `improvement` for an owner outside the project skip the gate — none is speculation; for a contested record the gate chooses only the trigger.

### Step 4: File the planning record

If Step 3 concluded the work is **urgent (act now)**, do not file a record — report the recommendation to run it now and stop. Otherwise file one record, picking the home by one rule:

| Condition | Where the record goes |
|-----------|-----------------------|
| An **owning plan exists** for the area | Append a `[backlog]` item to that plan's `## Backlog` section (see [plan phase → Backlog](plan.md)), carrying the return trigger. |
| **No owning plan** (concept/spec may or may not exist) | Add an entry to `.dev_flow/todos/_index.md` (create from [templates/todo_index.md](../templates/todo_index.md) on first use), cross-linking any related concept/spec. Spill heavy notes to `<ID>.md`. |

**Record id** — `TD_<YYYYMMDD_HHMMSS>_<slug>` (timestamp + 1–3-word kebab slug), mirroring task naming so concurrent contributors never collide. No sequential numbering.

Every record carries: id, description, relevant-doc links, at-capture feasibility, scope estimate, **suggested phase**, **context snapshot**, return trigger, and a status — `candidate` (deferred; one with the trigger `before the first external exposure` is never dropped as speculative), `queued` (committed follow-up; also records the originating task it waits behind), or `contested` (unresolved review finding) → later `promoted` / `dropped`. An agent-initiated record also names the task it was filed during — ``**From:** `task_<ID>` ``.

A **contested** record additionally carries the reviewer's position, the author's position, the finding identity, and the effective criticality the materiality verdict rested on. Both positions are mandatory: a record with one position is one side's verdict, not a disagreement, and must not be filed. A contested record is likewise refused for a `must`-severity or security finding — those block without limit, wait for the stage as a `deferred` record, or stay a warning with a recommendation when their risk is `hypothetical` ([Review Convergence](../references/review-convergence.md), [Security Scope](../references/security-scope.md#risk--computed-not-judged)).

**Leave a dashboard trace.** Targeted-edit `.dev_flow/active_context.md`'s **Deferred (todos)** section (create the section from the [template](../templates/active_context.md) on first use) so the fact of the addition is visible at the entry point — refresh the `candidate · queued · contested` counts. **Always** add an explicit flag line when the record bound to an already-**closed** plan or task (a backlog item in a `completed` plan, or a change to a `done`/archived task's area): that target is off the active view, so without this line the deferral would be invisible. Per-item detail stays in the register; the dashboard carries only counts + closed-target flags.

### Step 5: Report

State what was filed and where (the plan backlog item, or the `TD_…` register entry), note the dashboard trace, and suggest the command that would execute it later:

> "Filed as `TD_20260623_143000_cache-leak` in `.dev_flow/todos/` and noted on the dashboard. When ready, run `/dev-flow do <description>` to pick it up."

**Agent-initiated.** The agent that filed a record — itself or through a subagent — names it in the message that ends the turn: one line per record with its id, what it is and its return trigger. A turn that filed nothing adds nothing. A subagent lists the records it filed under *Changes* of its report, and its initiator carries the lines up ([subtask → Step 5](subtask.md#step-5-receive-the-full-report-and-integrate)).

Promotion is **out of scope** of `todo` — the later run that picks the record up marks it `promoted` when it opens its task ([When a phase starts on a task](status.md#when-a-phase-starts-on-a-task) step 2). On pickup it **re-runs a full analysis** (the record's at-capture assessment + context snapshot is a head-start, not a trusted final verdict — context may have drifted). A **`queued` follow-up surfaces automatically when its originating task completes**: the task-completion step lists every record triggered `after task_<ID>` and offers to run it next (a suggestion, not an auto-run — the executed fix still goes through its own gates and commit approval). A **`contested` record does not** — it waits for its own file-change trigger. The same report offers, as next work, the open `candidate` and `queued` records relevant to the finished task ([On task completion](status.md#on-task-completion) step 8). See the task-completion surfacing in [do phase → Session wrap-up](do.md#step-7-session-wrap-up) and [status phase](status.md). [Audit](audit.md) grooms the register — see [audit Step 7b](audit.md).

## Output Style

Answer in the `chat` register; the filed record is written in the `documentation` register. See [Output Styles](../references/output-styles.md).
