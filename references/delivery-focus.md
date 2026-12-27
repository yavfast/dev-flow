# Delivery Focus — Priorities by Project Stage and a Watch on Delay

Cross-cutting discipline of every phase that plans or does work — [concept](../phases/concept.md), [specification](../phases/specification.md), [plan](../phases/plan.md), [implement](../phases/implement.md), [fix](../phases/fix.md), [test](../phases/testing.md) — of [review](../phases/review.md) for the first external exposure, and of the [Transition Checkpoint](experience-capture.md). Security work by phase and stage, and a security finding's risk: [Security Scope](security-scope.md). Not a pipeline stage and no command. A project rule in `.dev_flow/rules/` overrides its defaults.

## Contents

- [Why this exists](#why-this-exists) — work not needed now delays the work that is
- [Project stage](#project-stage) — `prototype` / `working` / `production`, inferred from facts, shown at the design sign-off
- [Needed now](#needed-now) — the check before an item enters a plan or the work; what each stage defers; what is never deferred
- [Delay watch](#delay-watch) — signals of delay in the agent's own process (searching, costly calls, missing access, wide and slow runs, workarounds included), the correction, and a delegate's `Friction:` line
- [Boundaries](#boundaries) — what the stage and the watch never change

## Why this exists

Work that is not needed now is not free caution: it delays the work that is. A threat model for a product that does not run yet, a test for a case nobody has met, a third review round over a detail that changes nothing — each spends the developer's time before the product exists. The agent sets the priorities of its own work and checks its own process for delay; it does not wait to be told.

## Project stage

| Stage | True when |
|-------|-----------|
| `prototype` | The main use case does not yet run end to end, and nothing in the `production` row holds |
| `working` | The main use cases run; nobody outside the team uses the product, and it is not deployed where others reach it |
| `production` | The product is deployed where others reach it, people outside the team use it, or the task's goal or diff does either |

Check `production` first: an exposure decides the stage whatever runs. The agent that creates the task file infers the stage from facts — a run of the main use case, a deployment, its users — writes it in the task file's `Stage` row with the fact, and shows it at the design sign-off. A stage the developer states wins. Doubt between two stages → the later one. A diff that deploys the product where others reach it or opens it to people outside the team, or such a fact that arose after the row was written, makes the stage `production`: rewrite the `Stage` row with that fact before the review scopes its round ([review](../phases/review.md) step 0); when the design sign-off has passed, list the records of the first external exposure at the commit sign-off.

**The first external exposure.** While the stage written in the task file is `production`, every open record with the trigger "before the first external exposure" — in `.dev_flow/todos/`, the plan backlogs and the backlogs of the audit plans (every `*.plan.md` under `.dev_flow/audit/`) — has fired. List them at the task's design sign-off, or as a stop of its own when the task holds no design sign-off, before any deploying step. A deferred security finding among them is `blocking` in that task's review, inside or outside its diff ([review](../phases/review.md) step 3). [Review](../phases/review.md) step 3 marks such a record `promoted`.

## Needed now

Before an item enters a concept, a spec, a plan phase or the work itself, ask: does the task's goal need it at the current stage?

- **Yes** → do it, scaled by the [change class](../phases/do.md#change-classes).
- **No** → do not plan it and do not build it. Record it once with a stage trigger — "before the first external exposure", "before the release", "at <N> users" — in the owning plan's backlog or as a [todo](../phases/todo.md) of flavor `deferred`.

Usually not needed yet:

| Stage | Defer |
|-------|-------|
| `prototype` | Any security work beyond the [secure-coding baseline](security-scope.md#secure-coding-baseline) and the handling of a real secret ([Security Scope](security-scope.md#security-work-by-phase-and-stage)); rate limits and abuse handling; scale and performance tuning; migrations and backward compatibility; polish |
| `working` | Hardening against attackers the product cannot meet yet; scale beyond the expected load; polish |
| `production` | What the [YAGNI-gate](consequence-forecasting.md#the-yagni-gate) drops |

Tests are decided by [What gets a test](test-economy.md#what-gets-a-test) at every stage: an exotic case gets no test and no record.

Never deferred, at any stage:

- what the request, the developer, a project rule or a spec contract names;
- error handling that prevents the loss of real data;
- the handling of a real secret the work touches ([Proportionate Caution](proportionate-caution.md#secrets));
- a defect that breaks a main use case;
- the [never-cut set](consequence-forecasting.md#the-yagni-gate), except the controls it lets wait for a later stage.

## Delay watch

The agent watches its own process for what delays the result.

| Signal | True when |
|--------|-----------|
| `review-rounds` | A third round of the same review starts ([A second review in one task](review-convergence.md#incremental-round-scope)) |
| `repeat-check` | A check runs again with no change to its subject |
| `rework` | A phase's output is redone after its gate passed |
| `oversized` | A document, a test or a check costs more than the change it serves |
| `off-goal` | An item serves no part of the task's goal at the current stage |
| `waiting` | The work waits on something the goal does not need |
| `search` | A file or fact the work needs is found only by the third search for it, or not at all |
| `costly-call` | The harness cuts a returned result or saves it aside, or the result is read again to get the rest |
| `fan-out` | The facts of one decision come in more gathering rounds than their dependencies required, or by one call per element where one filtering command answers ([Round-Trip Economy](round-trip-economy.md)) |
| `misread` | A result taken for an answer turns out to be a failure, a cut or partial: a later round shows that a "none" was a failure, an "all" was cut, or a part answered another question ([Round-Trip Economy → Misread](round-trip-economy.md#misread)) |
| `no-access` | Information the work needs sits behind a credential, a privilege or a resource that no channel or tool reaches |
| `brief-gap` | A delegate's run needed a fact its brief did not carry ([A delegate's run](#a-delegates-run)) |
| `wide-run` | A build or a test run is wider than its question: the whole project where a module answers, a release variant where a debug one answers, a `clean`, a cache wipe or a daemon stop when neither stale output was observed nor the build configuration or the toolchain changed ([Run Economy](run-economy.md#build-scope)); or a test or a scenario heavier than its question — its light form answers, or a heavy run started without the developer's go ([Run Economy → Heavy runs](run-economy.md#heavy-runs)) |
| `slow-run` | One build or test command takes 2 minutes or more and runs a third time in the session (its [run record](run-economy.md#run-record): `duration`, `count`) |
| `workaround` | The work goes around a defect of a skill, a plugin, a tool or a script it uses: an instruction that is wrong, contradicts another or misses the case; a run that fails or answers wrong; a capability it lacks, so the work does it by hand; a cut or set-aside result stays `costly-call`, a failure taken for an answer `misread`, information behind access `no-access` |

On a signal:

1. Write one Activity line in the task file: the signal and its cause.
2. Correct now: narrow the scope, defer the item ([Needed now](#needed-now)), drop a repeated check, look for a better means of the kind of action that gave a `costly-call`, `fan-out`, `search`, `slow-run`, `misread` or `workaround` ([Better Alternatives → When to look](better-alternatives.md#when-to-look)), or ask the developer when the correction changes what they approved. A `workaround` is never silent: name it to the developer in your next message — the artifact, its defect, the way around; a way around that drops a gate criterion, a checkpoint or a project rule, or changes what the developer approved, is asked before it is taken — a delegate escalates it to its initiator first ([subtask → Talking to the Initiator](../phases/subtask.md#talking-to-the-initiator)). A delegate names it in its `Friction:` line ([A delegate's run](#a-delegates-run)).
3. At the [Transition Checkpoint](experience-capture.md#transition-checkpoint--the-primary-cadence), the cause becomes a lesson through the [owner menu](experience-capture.md#applying-experience--auto-apply-through-structural-gates) (never an auto-`must`): `search` and `brief-gap` → `pointer`, `no-access` → `access`, `wide-run` and `slow-run` → by [Run Economy → Process improvement](run-economy.md#process-improvement), `workaround` → by the artifact's owner ([Experience Capture → Defects of what the work uses](experience-capture.md#defects-of-what-the-work-uses)), at their first occurrence; any other cause once it is seen in this task and in an earlier one — `costly-call` → `tool`, the rest → `rule` or `tool` by the [checkability rung](experience-capture.md#checkability-rung).

### A delegate's run

A delegate watches its own run for `search`, `costly-call`, `fan-out`, `misread`, `no-access`, `brief-gap` and `workaround` — the cases the brief's friction request names — and ends its report with a `Friction:` line: one item per signal that fired — the signal and its cause; none fired → `Friction: none`. Every brief carries the request in the words of [Delegation for Focus → How](delegation.md#how), so a delegate that never reads this file keeps it. The initiator writes each item as an Activity line of its own task (step 1) and names each `workaround` item to the developer in its next message (step 2) and writes it as a `report` item of its work list ([Work List → Add](work-list.md#add)); a cut an item reports with the size the harness returned is kept as a cut the session has seen ([Round-Trip Economy → Volume](round-trip-economy.md#volume)); the delegate's causes are lessons of that task.

A report with no `Friction:` line, from a run that ended `blocked` or `stopped`, wrapped up, went down a step of the [stall ladder](supervision.md#the-stall-ladder), passed its run bounds, named a fact or an access it lacked, or was the third run of the same kind in the task → the initiator continues that delegate once and asks for the line. A delegate that cannot be continued → its friction is `unobserved` ([Evidence Discipline](evidence-discipline.md)). On the developer's request the initiator does the same for any run. Neither a new subagent nor the initiator reads the delegate's transcript for this.

## Boundaries

- The stage and the watch change the priority of work. They never change a gate criterion, a developer checkpoint, a project rule, or a `must` check of the current stage.
- A deferral is never silent: every deferred item has its record and its trigger.
