# Phase 3: Implementation Plan Authoring

## Purpose

Break the specification into actionable phases with concrete technology choices, file paths, and task tracking. This is where language, framework, and library decisions are made.

## Role Responsible

This phase is handled by **PlanAuthor**: [roles/plan-author.ai.md](../roles/plan-author.ai.md).

## Key Rules

- **Goal restates the intent:** The plan's Goal section restates the task's recorded intent (goal / target state / expected result — see [Task Intent](../references/task-intent.md)) for this plan's scope, so phases are checked against *why* the work exists, not only against the spec.
- **Concrete technology choices:** This is the only document where you specify languages, frameworks, libraries, file paths, and module names.
- **Always track progress:** Every phase must have a status: `[DONE]`, `[IN PROGRESS]`, `[TODO]`, or `[BACKLOG]`.
- **Top-level progress summary:** The plan must have a checkbox summary showing overall progress at a glance; each item links to its phase anchor (`#PL_XXX_PN`) — the linked Progress serves as the plan's Contents (a plan has no separate Contents section; see [Docs Scaling](../references/docs-scaling.md)) and is updated in the same edit that adds/renames/removes a phase.
- **Backlog section:** Out-of-scope items go to the backlog at the bottom. Each item names the **trigger** that returns it to scope (event or date) or an owner who decides — an untriggered backlog item is a hidden "later" ([audit](audit.md) flags them).
- **Declare Required Knowledge:** list the rules/skills/tools this plan's work must apply, plus any skill *use / create / update* as tracked work items. This is the source of truth for the per-burst [Knowledge Activation](../references/application-enforcement.md) — re-surfaced beside each implementation burst, not just loaded once.
- **No orphaned phases:** Every phase must reference which spec sections it implements.
- **Per-phase verification checklist:** Every phase carries a `Verify:` field beside `Implements:` — the spec Verification Criteria (`SP_XXX_05_*`) covering the contracts it implements, plus any phase-local acceptance check the spec does not carry. It is the phase's definition-of-done and the ready, reusable checklist that [Test](testing.md) and [Verify](verify.md) consume.
- **Promoted prototype:** a plan that promotes a prototype marks each prototype file — [research → Prototype in the Project](research.md#prototype-in-the-project).
- **Security as architecture only:** a plan phase builds the security controls the spec's architecture decided; the [secure-coding baseline](../references/security-scope.md#secure-coding-baseline) needs no phase of its own. Hardening the spec does not call for goes through [Needed now](../references/delivery-focus.md#needed-now): not needed at the stage → recorded with its stage trigger ([Security Scope](../references/security-scope.md#security-work-by-phase-and-stage)).
- **Pseudocode, not production code:** Include short sketches to clarify intent, but do not write full implementation.
- **Formatting:** Follow [Documentation Formatting](../references/formatting.md) — no hard line wraps inside sentences or paragraphs; one paragraph = one logical line.

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Specification** — the specification and the spec sections each phase will implement ([No orphaned phases](#key-rules))
- [ ] **Intent** — the task's recorded intent (goal / target state / expected result) the Goal restates ([Goal restates the intent](#key-rules))
- [ ] **Refactor or full plan** — `refactor` ([Refactoring Protocol](#refactoring-protocol)) when the change restructures modules, files, or internal organization without changing the specification contracts ([When This Applies](#when-this-applies)); otherwise the full plan
- [ ] **Foreign edits** — a design document of the task this phase writes again, which the agent already wrote in the task: the changes the agent did not make, each the initiator's decision and a zone extension, or `—` ([Decision Levels → Foreign edits](../references/decision-levels.md#foreign-edits))
- [ ] **Recovery points** — before the first operation on each existing file the change touches: its recovery point, or the route that gives one ([Recovery Points](../references/recovery-points.md#routes))

## Context Loading

Loading project knowledge is a **gate** (see [Project Knowledge Is Binding](../SKILL.md#project-knowledge-is-binding)):

**Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml` and load skills matching the plan's scope — they inform technology decisions and record known pitfalls. See [skill phase](skill.md).

**Rule check (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml` and load rules for the planned area; the plan MUST NOT propose anything violating a `must` rule. Reference applicable rules in the Technology Decisions table. See [rule phase](rule.md).

## Interview Mode for Technology Decisions

Technology forks — language, framework, library, persistence, concurrency model — are hard to reverse. The Technology Decisions table records *what* was chosen; when a choice is genuinely contested (e.g. two libraries that both fit, a build-vs-buy call, a sync strategy), do not pick silently. The [owner test](../references/decision-levels.md#owner-test) picks who answers by the fork's level against the initiator's zone: a fork of the zone goes through an interview with 2–4 options and your **recommended answer**, or is carried up by a delegate; any other fork is the executor's, recorded `resolved (agent)` with its owner and level, without asking. Capture the *why* in **Design Decisions** either way.

A rule, an existing concept, or a documented convention that already settles a choice is **not** a decision point — follow it and cite it. Interview only the genuinely open technology forks. See **[Interview Mode](../references/interview-mode.md)**.

**Forecast check (advisory).** Before fixing phase order or a structural choice, forecast at *plan altitude* — which phase unblocks which, and the cost a later structural change would force — and route each anticipation through the YAGNI-gate (`build now` / `seam+flag` / `drop+record`); a deferred phase goes to the backlog with a return trigger, never dropped silently. Before the forecast, the [Needed now](../references/delivery-focus.md#needed-now) check: an item the task's goal does not need at the project stage is not planned — it is recorded once with a stage trigger. See [Consequence Forecasting](../references/consequence-forecasting.md).

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Index row** — the plan's row in `docs/_index.md` → the row ([Structure](#structure) → Index)

## Design Sign-off

When the plan passes [its gate](implement.md#gate-check-plan---code), stop before implementation: present what the design sign-off presents ([Developer Checkpoints → The stops](../references/developer-checkpoints.md#the-stops)) — the decision zone and the executor's decisions and revisions, one line each with owner and level ([Decision Levels → The design sign-off lines](../references/decision-levels.md#the-design-sign-off-lines)), the developer's Design Decisions (one not yet answered, and a record whose `Flaw` line awaits re-confirmation, is asked in the dialog of [Interview Mode → Ask](../references/interview-mode.md#4-ask--and-how-to-ask)), the documents created or changed, the files implementation will touch (with no repository: the [repository recommendation](../references/recovery-points.md#repository-recommendation), or its recorded answer when it was made before), the project stage, the [proportionality block](../references/proportionate-caution.md#proportionality-block); wait. On the go, write the design sign-off line ([implement → Gate Check](implement.md#gate-check-plan---code)). Skipped only under `Autonomy: full`. See [SKILL.md → Developer Checkpoints](../SKILL.md#developer-checkpoints).

## Structure

**Index.** The step that creates the file adds its row to `docs/_index.md`, without asking the developer; no index yet and `docs/` crossed the threshold → create the index from the files on disk ([Docs Scaling → Index router](../references/docs-scaling.md#index-router)).

```markdown
# Implementation Plan: Feature Name  {#PL_XXX}

> **Code:** PL_XXX
> **Status:** draft | in-progress | completed | deprecated
> **Created:** YYYY-MM-DD
> **Updated:** YYYY-MM-DD
>
> **Concept:** [C_XXX](./concept_file.md)
> **Specification:** [SP_XXX](./spec_file.sp.md)
> **Depends on:** [PL_YYY](./other.plan.md)
> **Used by:** [PL_ZZZ](./another.plan.md)
>
> Brief description of the implementation goal.

## Goal

Brief statement of what will be achieved when this plan is complete.

## Technology Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Python 3.12 | Project standard |
| Serialization | dataclass + JSON | Lightweight, native |

## Required Knowledge

Rules/skills this plan's work must apply — the source of truth for the per-burst [Knowledge Activation](../references/application-enforcement.md). Skill *use / create / update* are tracked items, not left implicit. Omit if nothing applies.

| Kind | Ref | Applies to | Note |
|------|-----|-----------|------|
| rule | NamingConvention | Phase 2 | parser identifiers |
| skill (apply) | RateLimitingPatterns | Phase 3 | current — outranks the prior |
| skill (create) | — | Phase 3 | capture the retry-backoff procedure if it passes the non-triviality filter |

## Progress

- [x] [Phase 1 — Data models](#PL_XXX_P1)
- [ ] [Phase 2 — Parser (current)](#PL_XXX_P2)
- [ ] [Phase 3 — Integration](#PL_XXX_P3)
- [backlog] Phase 4 — Admin UI

## Phases

### Phase 1 — Data Models (`engine/model.py`) [DONE]  {#PL_XXX_P1}

**Depends on:** none
**Implements:** [SP_XXX_01](./spec.sp.md#SP_XXX_01)
**Verify:** [SP_XXX_05_02](./spec.sp.md#SP_XXX_05_02) invariants (`id` immutable) — all SP_XXX_01_01 fields present

What to create:
| Entity | Module | Purpose |
|--------|--------|---------|
| Model | engine/model.py | Core data model |

Notes:
- All fields from SP_XXX_01_01 table must be represented

### Phase 2 — Parser (`engine/parser.py`) [IN PROGRESS]  {#PL_XXX_P2}

**Depends on:** Phase 1
**Implements:** [SP_XXX_02](./spec.sp.md#SP_XXX_02)
**Verify:** [SP_XXX_05_01](./spec.sp.md#SP_XXX_05_01) (happy path + malformed input) + [SP_XXX_05_04](./spec.sp.md#SP_XXX_05_04) edge cases — plus: rejects malformed input with line number

What to implement:
- Parse input format
- Validate against spec constraints

Pseudocode sketch:
    ON parse(input):
        validate(input)
        model = build_model(input)
        RETURN model

### Phase 3 — Integration [TODO]  {#PL_XXX_P3}

**Depends on:** Phases 1, 2
**Implements:** [SP_XXX_03](./spec.sp.md#SP_XXX_03)
**Verify:** [SP_XXX_05_03](./spec.sp.md#SP_XXX_05_03) integration scenario (end-to-end)

...

## Backlog

Items deferred from the current implementation cycle (each with a return trigger):
- Admin UI for management — return when: first admin-facing feature is scheduled
- Dynamic configuration — return when: second consumer of the config appears

## Design Decisions  {#PL_XXX_DEC}

ADR-style record of every contested technology fork surfaced via Interview Mode.
Omit if no technology choice was contested. One record per decision:

### DEC_01 — {short question}  {#PL_XXX_DEC_01}

> **Status:** proposed | resolved | resolved (delegated) | resolved (agent) | open
> **Date:** YYYY-MM-DD
> **Decision owner:** developer | agent (<role>)[ — delegated by the developer: «<words>»]
> **Level:** concept | specification | plan | code

**Question:** {the fork, in one sentence}

**Options considered:**
| Option | Consequence |
|--------|-------------|
| A — {choice} | {what it commits us to} |
| B — {choice} | {what it commits us to} |

**Decision:** {chosen option, or "OPEN — see resolution trigger"}
**Rationale:** {why this option / what trade-off it optimises for}
**Rejected because:** {one line per rejected option}
**Resolution trigger:** {open decisions only: the event/date by which this must close}
```

## Changelog Requirement

A plan's Changelog follows the history policy of [Docs Scaling](../references/docs-scaling.md): entries pass the content filter (incidents, ambiguous decisions, structural events — e.g. a reversed technology decision, an added/removed phase, a scope change), and the table is optional when vcs is the primary history medium. Status updates (TODO → DONE) never produce an entry — progress lives in the Progress checklist.

## Refactoring Protocol

When a code change restructures modules, files, or internal organization **without changing the specification contracts**, use a lightweight plan-only workflow:

### When This Applies

- Renaming or moving modules/files
- Extracting helper functions or classes (no new public API)
- Splitting a large module into smaller ones (same contracts)
- Merging closely related modules
- Internal dependency reorganization

### Refactoring Workflow

```
1. Verify: spec contracts remain unchanged (inputs, outputs, errors — all identical)
2. Update the plan:
   - Add a Refactor phase with [TODO] status
   - List file moves, renames, and structural changes
   - Reference which existing plan phases are affected
   - Name each output of the refactored code that no covering test asserts; each gets a golden (references/test-economy.md → Golden capture)
   - Design sign-off: present the Refactor phase, the project stage and the proportionality block, and wait for the developer's go (SKILL.md → Developer Checkpoints); on the go, write the design sign-off line (phases/implement.md → Gate Check (Plan -> Code))
3. Capture the goldens from the old code before the first edit; implement the refactoring; update file paths in other phases of the plan
4. Run the task's tests that cover the refactored code (references/test-economy.md → When to run; gates around the run: phases/testing.md → Gate Check (Code -> Test), Gate Check (Test -> Review)) — all must pass without modification — and the goldens, each matching under its comparison policy; wider breadth belongs to Verify; after the last code edit, run once the checks the fast variant turned off (lint, static analysis) on the touched modules (references/run-economy.md → Fast variant); then the dependency check, each of its lines taken to its exit (references/architecture-check.md → Run on a change); then the docs sync (phases/propagate.md → Docs sync at task end) — concept and spec skipped (step 7), the plan and the service files follow the change (a moved module may change the layers of docs/_framework.md), without asking
5. Review (clean-context, phases/review.md) → Verify when its Activation Condition holds (phases/verify.md → Activation Condition); otherwise record the skip as `unobserved` with its reason
6. Update the plan: mark Refactor phase [DONE]
7. Skip Concept and Specification updates — contracts did not change
8. When no Transition Checkpoint ran over the task's last segment, run it before the sign-off of the task's last commit is asked (phases/status.md → On task completion). Commit sign-off — changed files by repository of the task, the `Docs sync:` line when the project repository ignores `docs/`, the `Map:` lines of a change that altered the map's layers or accepted a ring, review verdict with open advisories, intent verdict (+ pending outcome check), the proportionality block, the `access` needs and `improvement` proposals the harvest made, the open records the first external exposure lists when the `Stage` row became `production` after the design sign-off, unpushed commits by repository; "Ready to commit?"; at the commit that completes the work, offer the push as its own question (`references/git-workflow.md` rule 6); wait; on the yes at the task's last commit, close the task before `git commit` (phases/status.md → On task completion)
```

### Refactor Phase Format in Plan

```markdown
### Phase N — Refactor: {description} [TODO]  {#PL_XXX_PN}

**Type:** refactor (no spec changes)
**Depends on:** {phases whose file paths will change}
**Affects phases:** {list of phases that reference moved/renamed files}
**Goldens:** {each output no covering test asserts → its comparison policy (exact, or the normalized fields with their reasons); or "none — {covering tests} assert every output"}
**Verify:** the task's tests covering the refactored code pass unchanged and every golden matches under its comparison policy (contracts unchanged); regression breadth in Verify when it activates

Changes:
| From | To | Reason |
|------|----|--------|
| engine/utils.py | engine/utils/strings.py | SRP — separate string helpers |
| engine/utils.py | engine/utils/paths.py | SRP — separate path helpers |

Post-refactor updates:
- Update Phase 1 file path: engine/utils.py → engine/utils/strings.py
- Update Phase 3 imports
```

### When NOT to Use Refactor Protocol

- If you add a new public function or endpoint → this is a spec change, use full pipeline.
- If error handling changes → spec contract change, update spec first.
- If you rename a public API → breaking change, requires spec versioning.

## Staleness Detection

- If the `Updated` date is older than `stale_after` ([Docs Scaling](../references/docs-scaling.md)) and related code changed — the plan is stale.
- If a phase has held `[IN PROGRESS]` longer than `phase_stalled_after` (same source) — reassess whether it is abandoned.
