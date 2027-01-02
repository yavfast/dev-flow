# Phase: Audit — Full `.dev_flow/` + `docs/` Revision & Housekeeping

## Contents

- [Purpose](#purpose) — What the whole-directory sweep reconciles, the opt-in `code` scope, corpus-wide comparison home, phases it composes
- [Command](#command) — `/dev-flow audit [scope] [--dry-run]` syntax, the scope list, the Scope → steps table, invocation examples
- [Role Responsible](#role-responsible) — The Auditor role and the per-lens fan-out of the `code` scope
- [When to Run](#when-to-run) — Sweep triggers: cadence, status-reported drift, hygiene caps, lagging headers/doc statuses; `code` cadence, reduced mode
- [Guiding Principles](#guiding-principles) — Reconcile not fabricate, non-destructive (tool `prev/` copies and test pruning excepted), source-of-truth order, safe under contention (a work list section repaired by Step 2), apply-safe/propose
- [Start Checklist](#start-checklist) — Scope and `--dry-run`, no other live session, the `code` scope's parsed intent and baseline, never commit
- [Procedure](#procedure) — Steps 0–9: live-session check, inventory, reconcile (task headers and work lists), compact & reflect, dashboard, catalog, rules, skills, docs/cache/access (7a–7f), tool verification (7g), tests (7h), report, code
- [End Checklist](#end-checklist) — the `code` scope's source check, walked before the phase ends
- [Report Structure](#report-structure) — Report templates: workspace/docs sweep (applied / work lists / harvested / proposed / flagged / clean) and the `code` scope summary
- [Safety & Contention](#safety--contention) — What audit may rewrite (derived files, closed tasks) vs targeted-only edits on live task files, the work list section among them; re-read before write
- [Dry-Run](#dry-run) — What `--dry-run` covers (Steps 1–7h analysis + Step 8 report, no writes; work list signs reported) and the `code` scope's preview-only equivalent
- [Relation to Other Phases](#relation-to-other-phases) — Table of how audit reuses status, rule, skill, cache, propagate, research, review, onboard, implement/verify

## Purpose

`.dev_flow/` accumulates drift the normal phases never catch: stale dashboard rows, task headers lagging documents and git, verbose closed tasks, duplicate or stale rules/skills. Audit is the periodic **whole-directory sweep** that reconciles every task's recorded state against ground truth, trims the dashboard to what is actually active, compacts and reflects on closed work so its lessons survive while its noise is archived, grooms the `rules/`, `skills/`, and `cache/` catalogues — and reconciles the integrity of the `docs/` set itself (index, statuses, cross-references, orphans, freshness, glossary, duplicated value sets, framework map, reachability, docs↔code drift) through the `docs` scope — and prunes trivial agent-created tests from the project's test tree through the `tests` scope ([Step 7h](#step-7h--prune-trivial-agent-tests-scope-tests--under-all)). It is the write-heavy cousin of [status](status.md): `status` *reports* drift, `audit` *resolves* it.

A separate, opt-in **`code` scope** ([Step 9](#step-9--code-scope-the-whole-codebase-audit)) extends the same "reconcile the project to reality" idea to the *source code itself*: it audits the whole codebase through parallel lenses (architecture / SOLID / DRY / security / …), consolidates the findings, and emits a prioritized **refactoring plan** plus a run report — written under `.dev_flow/audit/` with a timestamped name (not into `docs/`) — plus a `docs/_framework.md` map update. Like every other scope it is **non-committing** — it stops at the Plan→Code gate and hands the plan off to the standard pipeline; it never edits source or commits.

Audit is also the **declared home of a corpus-wide comparison**. A sweep with no per-file signal belongs here or in [propagate](propagate.md), not inside an unrelated task — running the command **in the matching scope** is itself the entry condition (`audit-run`) — a `code`-scope run does not open a `docs` sweep. See [Verification Economy](../references/verification-economy.md).

## Command

```
/dev-flow audit [scope] [--dry-run]
```

- `scope` (optional) — limit the sweep to one area. One of: `context` (dashboard + task reconciliation + compaction), `tasks` (reconcile + compact task files only), `rules`, `skills`, `cache`, `tools` (verify project tools — samples, independent review, bindings), `docs` (documentation integrity — index · statuses · cross-refs · orphans · freshness · glossary · duplicated sets · framework map · reachability · drift), `tests` (delete trivial agent-created tests from the project's test tree), `code` (whole-codebase architecture/SOLID/DRY/security audit → refactoring plan), or `all` (default). `all` runs every workspace + `docs` + `tests` scope below; **`code` is opt-in and excluded from `all`** — it is the heavy, periodic scope and is invoked explicitly.
- The `code` scope takes **free-form intent**, not flags: `/dev-flow audit code <description of intent>`. The `--dry-run` flag below applies to the workspace/`docs` scopes; `code` expresses "report only, no hand-off" in its intent text (e.g. "preview plan") — see [Step 9](#step-9--code-scope-the-whole-codebase-audit).
- `--dry-run` — produce the audit report only; make no changes on disk.

### Scope → steps

Each scope runs a defined subset of the [procedure](#procedure); `all` runs the workspace + `docs` + `tests` steps in order (it does **not** run `code`). Skip steps outside the requested scope; Step 0 runs in every scope.

| Scope | Steps | Reconciles |
|-------|-------|------------|
| `context` | 1–4 | dashboard + task reconciliation + compaction |
| `tasks` | 1–3 | task files only (reconcile + compact) |
| `rules` | 6 | `.dev_flow/rules/` catalogue |
| `skills` | 7 | `.dev_flow/skills/` catalogue |
| `cache` | 7d | `.dev_flow/cache/` index ↔ disk; the inventory of the project's temporary leftovers |
| `tools` | 7g | `.dev_flow/tools/` — verification, independent review and bindings of project tools ([Project Tools](../references/project-tools.md#verification-in-audit)) |
| `docs` | 7a · 7b · 7c · 7e | `docs/` — glossary, open decisions/backlogs/todos/spikes/outcome checks, docs↔code drift, **index · statuses · cross-refs · orphans · freshness · duplicated sets · scaling · framework map · reachability (docs, rules, skills, shipped instruction files)** |
| `tests` | 7h | the project's test tree — trivial agent-created tests deleted ([Test Economy](../references/test-economy.md#pruning)) |
| `all` (default) | 1–8 | everything in the workspace, docs **and** `tests` (**not** `code`) |
| `code` (opt-in, separate) | 9 | the **whole project codebase** — architecture/SOLID/DRY/security/… via lens fan-out → prioritized refactoring plan + run report (timestamped, in `.dev_flow/audit/`) + `docs/_framework.md` update (read-only; hands off to the pipeline, never commits) |

### Examples

```
/dev-flow audit                  # full sweep — workspace + docs + tests (not code)
/dev-flow audit --dry-run        # show what would change, touch nothing
/dev-flow audit context          # only reconcile/trim context, skip rules & skills
/dev-flow audit tasks            # only reconcile + compact the task files
/dev-flow audit rules            # only groom .dev_flow/rules/
/dev-flow audit skills           # only groom .dev_flow/skills/
/dev-flow audit cache            # only groom .dev_flow/cache/
/dev-flow audit tools            # only verify .dev_flow/tools/ (samples, independent review, bindings)
/dev-flow audit tests            # only prune trivial agent-created tests
/dev-flow audit docs             # only check docs/ integrity (index, statuses, refs, orphans, freshness, glossary, duplicated sets, framework map, reachability, drift)
/dev-flow audit code             # whole-codebase audit → refactoring plan (all base lenses)
/dev-flow audit code модуль auth, фокус на architecture та DRY   # scoped + lens-focused (free-form)
/dev-flow audit code focus security                              # security-lens sweep
/dev-flow audit code лише зміни з останнього релізу, прев'ю-план  # incremental + preview-only (no hand-off)
```

## Role Responsible

This phase is handled by **Auditor**: [roles/auditor.ai.md](../roles/auditor.ai.md) — the `code` scope fans out [code-audit-lens.ai.md](../roles/code-audit-lens.ai.md), one per lens.

## When to Run

- Periodically (e.g. end of a milestone, before a release, on a cadence).
- When `/dev-flow status` reports drift, stale tasks, or missing/incorrect indexes.
- When `active_context.md` has grown past its hygiene cap (~80 lines — caps defined in [status phase → Context Hygiene](status.md#context-hygiene)) or carries per-task narratives that belong in the task files.
- Before a new contributor or a fresh session needs a trustworthy picture.
- After a burst of commits, when several tasks closed but their headers were never moved to `done`.
- After a batch of document edits — when a doc's `Status` lags reality (a plan whose phases are all `[DONE]` but still `in-progress`), `docs/_index.md` has drifted from the files, or `Depends on` / `Used by` links broke.
- **(`code` scope)** Periodically on a longer cadence than the workspace sweep — at a milestone, before a release, or after a burst of changes that each passed `review` locally but may have drifted the system (layer erosion, accreting duplication, an abstraction that never got extracted). The codebase must already be `onboard`-ed (documented architecture/rules) for the full conformance lenses; without them the run drops to **reduced mode** (the conformance lenses — `standards`/`architecture`/`specifications` — are dropped; SOLID/DRY/antipatterns/security/correctness/performance/tests still run) and recommends `onboard` first.

## Guiding Principles

1. **Reconcile, don't fabricate.** A task's real state is determined by evidence: the status of its linked concept/spec/plan in `docs/`, and the git history for its traceable ID. Change a recorded state only when evidence supports it. When evidence is missing or contradictory, **flag it in the report and leave the file unchanged** — never invent a status to make the dashboard look tidy.
2. **Non-destructive by default.** History is moved, never deleted; the deletions are Step 7g's `prev/` copy of a tool once the tool is bound and Step 7h test pruning — git restores each deleted test and the commit diff shows it. Overflow logs, completed subtask blocks, and closed task files go to `.dev_flow/session_history/`, not to `/dev/null` — never a task file that still holds an open proportionality row. Indexes are regenerable, so they may be rewritten freely — with one exception: **`cache/_index.yaml` is data, not a derived view** (its `source` metadata exists nowhere else), so it is only ever reconciled entry by entry, never regenerated (see [Resource Cache](../references/cache.md)). Task files and history are not regenerable either — they are only ever appended to or relocated intact. Every other edit, move or deletion of a file needs its [recovery point](../references/recovery-points.md) — Step 7g's `prev/` deletion is in its `dev-flow-state` class; Step 7h's deletions take their point like any other (a committed test has its `vcs` point).
3. **Source-of-truth order.** Task files win over the dashboard and catalog (those are derived). For task *reality*, `docs/` document status and git win over the task header. For rules/skills, the files on disk win over their `_index.yaml`. For the cache, disk decides *existence* (a missing file orphans its entry) but the index owns *metadata* (`source`/`summary` cannot be rebuilt from disk) — flag mismatches, never drop or regenerate entries wholesale (Step 7d).
4. **Safe under contention.** Audit may run while other contributors hold open subtasks, it writes nothing beside another live session ([Step 0](#step-0--live-session-check-every-scope)). It may fully rewrite *derived* indexes and *closed* task files — except `## Proportionality`, whose records it only moves, never rewrites — but it must never rewrite a live contributor's Subtask block or their tagged entries in shared sections — those are reconciled only with targeted edits, and only the header/status fields and, by Step 2's work list signs, the work list section. Re-read immediately before each write.
5. **Apply the safe, propose the judgement.** Derived/reversible changes (index regen, dashboard trim, archival of done work, header reconciliation backed by git) are applied directly and reported. Judgement calls (merging two rules, deleting a skill, removing a cached resource) are **proposed for confirmation**. Step 7h test pruning is the exception: applied directly. Reflection-harvested lessons follow their own gate instead: written **automatically** through the structural [rule](rule.md)/[skill](skill.md) gate (never an auto-`must`; a contradiction routes to independent review), visible in the commit diff — see Step 3.

## Start Checklist

Before the first action: the **Live session** item below, ahead of the phase start's own writes (the phase checklist file, the task file, its dashboard and catalog rows, the primer); then the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Scope and `--dry-run`** — the scope and its steps from the table (`code` only when named); `--dry-run` → no changes on disk ([Scope → steps](#scope--steps))
- [ ] **Live session** — no other agent session live in this project, with what shows it; one live → the pause and the developer's choice ([Step 0](#step-0--live-session-check-every-scope))
- [ ] **`code` scope: intent and baseline** — the parsed `scope`, `lenses`, `depth`, `mode`, `preview_only`, `stage`, each default or assumption stated back, and `REDUCED` when its step 3 marks it; `n/a` for another scope ([Step 9.0](#step-90--parseintent--context-gates))
- [ ] **Never commit** — `no commit`: present the changes and follow the standard approval rule ([Step 8](#step-8--report))

## Procedure

Run the steps in order. Skip steps outside the requested `scope`.

### Step 0 — Live-session check (every scope)

Open tasks never stop an audit; another agent session at work in this project does: its writes and the audit's would meet in the same files.

1. **Determine** whether another agent session is live in this project — before the audit's first write, in every scope, `code` included, and again before the first write of a session that resumes an audit. Your own session, the session that delegated the audit to you, and the delegates of either are not another one; a session at work in another project is not in this one. How to find out is yours to choose, by what your runtime, the machine and the project let you see. No way gives an answer → ask the developer.
2. **None is live**, at once or after a wait → make the phase start's writes not yet made, then go on with the scope's steps.
3. **One is live** → write nothing, the phase start's records included: the start gives its chat line only. Warn the developer — which session, and what shows that it is live — and pause with three offers; going on with writes beside a live session is not one of them:
   - **wait** — repeat this step when the developer says so;
   - **report only** — run the scope as under [`--dry-run`](#dry-run); for the `code` scope the plan and the report are given in the chat, with no file written;
   - **stop**.
4. **Nobody to ask** (`Autonomy: full`, a scheduled run) and a session is live, or no way gave an answer → report only. A delegate returns the warning and the three offers to its initiator and writes nothing until the answer.

Under `--dry-run` a scope of Steps 1–7h writes nothing, so it does not pause; the `code` scope pauses with `--dry-run` or a preview-only intent too, because ProducePlan writes ([Dry-Run](#dry-run)). The report's `Live sessions` line says what was found and what it rests on.

### Step 1 — Inventory & freshness

1. List `.dev_flow/tasks/task_*.md`, read each header (Task ID, Status, Contributors, Last updated, Current Work Item → phase + traceable ID, title).
2. Read `active_context.md` and `tasks/_index.md` if present.
3. Note freshness per the [status read protocol](status.md#read-protocol): tasks older than 7 days are `stale`; a single subtask far behind its siblings is `possibly-stalled` (informational only — no takeover).
4. Build a working table of *recorded* state. The next step establishes *real* state and diffs the two.

### Step 2 — Reconcile task state with reality

For each task, compare its recorded header `Status` against ground truth:

- **Linked documents** — open the concept/spec/plan named in Current Work Item. A plan marked `completed`, or a concept/spec `active` with all plan phases checked, indicates the task's work is done even if the header still says `in-progress`.
- **Git history** — search commits for the traceable ID (`[C_XXX]`, `[PL_XXX]`, …). A commit that lands the task's deliverable is hard evidence the work reached at least `committed`.

Then:

- If reality is clearly ahead of the header (committed / closed but header lags) → update the header `Status` by a targeted edit, refresh `Last updated`, and drop a `[your-id]` Coordination Note recording what evidence drove the change. Do **not** touch contributor Subtask blocks — their work list sections excepted (**Work lists** below).
- If the header says `done` but the task's files are uncommitted and no commit carries its ID → **flag in the report**, change nothing.
- If reality and header disagree in a way evidence cannot settle → **flag in the report**, change nothing.
- If a task references a document or traceable ID that no longer exists → flag as an orphan for the report; consider it for archival in Step 3 only if its work is demonstrably finished.

**Work lists.** Then reconcile each [work list](../references/work-list.md#the-section) section of the task file, of any author, with reality. The repairs run only after [Step 0](#step-0--live-session-check-every-scope) found no other live session; open tasks never block them.

| # | Sign | Repair |
|---|------|--------|
| S1 | a section `open` or `walked` whose phase is not the phase of its block's `**Phase start:**` line and no nested phase explains it | collapse it by what it holds ([Work List → Finish](../references/work-list.md#finish)); its `open` items with no closure into the author's current `open` section, else each a todo |
| S2 | a closure names a file, an ID, a todo or a DEC that does not exist | where the target went is found (a rename, a new ID) → correct the closure; else reopen the item with a note of what is missing |
| S3 | an open `check` whose result is already visible (the file exists, a commit carries the ID) | close it with the fact seen |
| S4 | a section `open`, `walked` or `waiting` in a block with Status `done`, or any section in a task with header Status `done` | collapse it; its `open` items with no closure each a todo |
| S5 | a `carried` section whose author started a later phase whose section does not hold the carried items, and no Coordination Note says another author took them | move them into that section, else each a todo |
| S6 | a `carried` section whose every item is in a later section of the same task | delete the carried section |

- Each repair is a targeted edit of the work list section alone, the task file re-read immediately before the write; the rest of the Subtask block stays untouched ([Safety & Contention](#safety--contention)).
- One Coordination Note per repair: ``<audit id> — work list `<phase>` of <author>: S<n> → <repair> (<evidence>)``.
- A repair that needs a decision `audit` cannot make (whether an open item still matters), an item that does not parse ([Work List → Rules and edge cases](../references/work-list.md#rules-and-edge-cases) V9), and every sign under `--dry-run` → the report, no edit.
- A todo filed here follows the [todo phase](todo.md#step-4-file-the-planning-record)'s record form, the record id and the dashboard trace.
- The report's Work lists part names, per task, the signs found and the repair or the reason it was not made ([Report Structure](#report-structure)).

### Step 3 — Compact & reflect on closed tasks

A task is **closed** when every subtask is `done` and its deliverable is committed or otherwise demonstrably finished (per Step 2). For each closed task:

**Outcome entry** — before Compact, which may archive the Intent: the task's `## Intent` carries an Outcome check line and `outcomes:` of `.dev_flow/evidence/ledger.yaml` has no entry of the task → its closure missed the write: open the entry now and refresh the dashboard's outcome-checks line ([Outcome check](../references/task-intent.md#outcome-check)).

**Compact** — shrink it to durable state, archive the noise:
- Move verbose per-subtask Activity, Coordination Notes overflow, and `done` Subtask blocks into `.dev_flow/session_history/session_YYYY-MM-DD.md` (see the [status archive procedure](status.md#session-history-archive)).
- Order eviction by **effective salience**, not pure age (see [Salience Markers](status.md#salience-markers)): `noise`/`superseded` entries are archived first; a `pin` is retained while its task is still active and goes inert once the task closes — **Reflect** (below) harvests its lesson *before* that demotion, so nothing durable is lost when the pin expires. Flag any task — active or closing — whose `pin` ratio is implausibly high and propose a re-grade (advisory, no hard cap).
- Proportionality: move answered pairs and created records only, never rewrite them; open rows stay in the task file ([Proportionate Caution](../references/proportionate-caution.md#proportionality-block)).
- Leave behind a short outcome summary (1 short paragraph) plus links to the commit(s) and the archived history. The task file should read as "what this was and how it ended", not as a journal.

**Reflect** — harvest lessons before they are buried. This is the task-close **Transition Checkpoint** of [Experience Capture](../references/experience-capture.md) — the same auto-apply reflection, not a parallel path; its *harvest-before-demote* ordering is why it runs before any salience demotion on the closing task:
- Distill what the closed task *taught* that is not already captured. A deterministic check hand-rolled in this and at least one earlier task, or hand-rolled wrong → a tool ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)). A lesson from an incident, or a reusable coding constraint or convention → a `check` tool or a rule by the [checkability rung](../references/experience-capture.md#checkability-rung); a rule is written automatically (apply the [rule](rule.md) phase's category/severity model; default `should`, never auto-`must`). A file or fact found late → a `pointer`; information no channel reached → an `access` proposal, a wide or slow run → a run-map line or an `improvement` ([Run Economy → Process improvement](../references/run-economy.md#process-improvement)), a workaround → its owner's route or an `improvement` for its owner ([Experience Capture → Defects of what the work uses](../references/experience-capture.md#defects-of-what-the-work-uses)) ([owner menu](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)). A gap escalated to a specification → routed by [Sweep gaps](../references/experience-capture.md#sweep-gaps). Project-specific technology knowledge, gotchas, or research results → write/update a skill (apply the [skill](skill.md) phase's non-triviality filter — only what a senior dev arriving fresh would not already know). A would-be `must`, or a rule/skill that contradicts an existing one, routes to an independent clean-context review first. A blocker that recurred → note it so the same class is prevented. A lesson an existing rule, skill, or tool already covers appends a `recurred` or `exercised` observation to that artifact's ledger entry instead of a new write — a hand-rolled check a covering tool covers records a [bypass](../references/project-tools.md#use-accounting) in place of `recurred`, unless one is already recorded for this check (by a failed run or an earlier rung) — never a second ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)). An `owner_kind: rule` entry that received a `recurred` in this task and now has two or more `recurred` dated after its newest `answered` (all of them while it has none) is named in the phase report, once per rule per task (`Remedy not holding`) ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)).
- Feed durable insights **forward** into `rules/`/`skills/`/`tools/` so the knowledge outlives the task; let the rest be archived.
- **Optional `/dream` delegation:** if a reflection/`dream` skill is installed in this environment, delegate the reflection to it for a deeper retrospective; if not, perform the inline distillation above.

**Open rows** — a closed task whose `## Proportionality` section still holds an open row: show those rows in the report, one fragment per task, and offer to answer; apply each answer as at a sign-off ([Proportionate Caution](../references/proportionate-caution.md#proportionality-block)). With `--dry-run`, only show them.

**Retire** — a fully-compacted closed task that is older than the retention window (default ~30 days, per the [tasks index](../templates/tasks_index.md)) is moved in its entirety to `session_history/` and dropped from the catalog. A task file that still holds an open proportionality row is not retired.

### Step 4 — Trim the dashboard

Rebuild `active_context.md` as a thin dashboard (the [status regeneration procedure](status.md#regeneration-procedure)):

- **Active Tasks** table = tasks whose status ∈ {in-progress, blocked, review-pending, paused}, one short row each (link + short title, phase, status, contributors, updated). No per-task narrative.
- **Recently Completed** = the latest 5 `done` tasks, one line each; older ones are already archived by Step 3.
- Any prose, progress checklists, or per-commit logs still living in the dashboard are moved to the owning task file (if active) or to `session_history/` (if historical); `## Notes` is carried over as it is. The dashboard stays under its ~80-line cap.
- The [project primer](status.md#project-primer) — its steps for each part; a write is one line under Applied, a part that is the project's own file and not yet recorded in the dashboard's `## Notes` one line under Flagged.
- The project's instruction file has no `## dev-flow` section that names both `docs/_dev_flow.md` and `.dev_flow/README.md`, and the dashboard's Notes carry no `project pointer: declined` → one line under Proposed in the report ([Project pointer](status.md#project-pointer)); never write the paragraph.

### Step 5 — Rebuild the catalog

Regenerate `tasks/_index.md` from the task headers: Active and Recently Completed lists mirroring the dashboard, plus the standing Conventions section from [templates/tasks_index.md](../templates/tasks_index.md). If the catalog is missing, create it from the template.

### Step 6 — Revise `rules/`

1. **Index ↔ disk (derived layers, applied)** — regenerate the derived layers from the rule headings per [Knowledge Scaling](../references/knowledge-scaling.md): `rules/_index.yaml` category blocks (`rules[]` = the file's units by id plus `moved_to` aliases; stale `file` / `summary` / `severity`; a unit selector wider than its category or a `phases` value outside the closed set → `index-drift`), each category file's `## Contents` digest above `digest_min` units (`digest-drift`; legacy `## Rule:` units get `(legacy)` lines — `heading-legacy`, the heading itself is never rewritten by audit), a missing `{#id}` anchor added from the heading id (`anchor-coverage`), severity words outside `must` / `should` / `prefer` or outside the heading normalized per the [rule phase](rule.md#severity-normalization) with every rename reported (`severity-vocab`), and a category `summary` over `directive_max` or reading as a list of directives replaced by one scope line (`summary-accumulation`), and the principle layers regenerated from the rules' `**Derives from:**` lines and the principle headings of `principles.md` — each principle's `**Precedents:**` line, its digest, the index `principles` block and each rule's `derives_from` (`principle-drift`). Defects reported, never auto-fixed: a duplicate anchor, a `moved_to` whose target is missing, a `derives_from` whose principle is missing. Every line carries its measurement or is `unobserved`.
2. **Semantic duplicates** — scan for rules expressing the same constraint under different names or in different category files. Propose a merge: keep the canonical rule (usually the one with the stable ID and more references), deprecate or redirect the other, and report it. **Do not auto-delete.**
3. **Consistency** — check that each rule has a sane category and severity, that cross-references (rule IDs, file paths, traceable IDs) still resolve, and that `must`-severity rules are genuinely mandatory. Flag stale or dangling references.
4. **Ledger reconcile (every entry except `owner_kind: skill` and `owner_kind: tool`)** — for each intervention entry of `.dev_flow/evidence/ledger.yaml` whose `trigger` is due (the `outcomes:` list belongs to Step 7b), append one verdict (`improved` / `unchanged` / `regressed` / `still-unobserved`) from the window after its last verdict (after its opening while it has none) — the entry's `observations` plus the artifact's evidence records; a `recurred` there gives `regressed` or `unchanged`, never `improved`; an `answered` is read as neither `recurred` nor `exercised`; a `regressed` in history keeps its blocker. `owner_kind: skill` belongs to Step 7.6, `owner_kind: tool` to Step 7g.5. Report artifacts still `present` with no `exercised` ever recorded — evidence record or ledger observation — as **prune candidates** — *proposed*, never auto-deleted (Step 6.2 policy). A rule unit with no ledger entry → open its dormant entry (`lesson` from the rule's Why, `artifact` the rule's anchor, `owner_kind: rule`, `problem_class`, `trigger`: the next change its selector matches) — applied, reported. An `owner_kind: rule` entry with no `answered` whose rule names a `Check:` tool or whose Examples carry its recurrences → append the `answered` that remedy implies ([Evidence Discipline](../references/evidence-discipline.md#consumer-3--the-intervention-ledger)) — applied, reported. An `owner_kind: rule` entry with two or more `recurred` dated after its newest `answered` (all of them while it has none — [Evidence Discipline](../references/evidence-discipline.md#consumer-3--the-intervention-ledger)) → the [checkability rung](../references/experience-capture.md#checkability-rung) over its class: `mechanical` or `mixed` → `tool-candidate` (a `check` tool for the class), `judgement` → `example-candidate` (the recurrences as an example in the rule's body) — both *proposed*, executed by the [tool](tool.md) or [rule](rule.md) phase after confirmation. A remedy of a form the rule already has (a tool, examples, a rule edit) — its `Check:` tool, or one an `answered` note names — is proposed again only with what is new in the recurrences after it; with nothing new, the candidate line names that remedy and proposes none. Absent the file → no-op. See [Evidence Discipline](../references/evidence-discipline.md).
5. **Knowledge scaling — proposed** ([Knowledge Scaling → Audit verdicts](../references/knowledge-scaling.md#audit-verdicts); content changes, executed by the [rule phase](rule.md) only after confirmation; never a rule-id change): `unit-verbosity` — body over `unit_body_max`, `Why` over `rationale_max`, or a directive over `directive_max` → compaction into `<category>.log.md` (a directive is split, never truncated); `split-planned` / `split-required` — file words over `full_read_limit` / `soft_split` → split into a new category file with its own selector, no umbrella; `knowledge-overload` — the probe: for each phase of the closed set, count the rules (aliases excluded) whose `applies_to.phases` is empty or contains it; over `activation_budget` → the remedy menu (narrow selectors · split the category by selector · consolidate the cluster into a skill · merge duplicates · lower to `prefer` — never a `must`); `principle-precedents` — a principle with fewer than two rules deriving from it → dissolution, through an independent clean-context review.
6. **Selector coverage, consolidation and principle signals (advisory; a principle's `tool-candidate` proposed)** — a category without `applies_to` is `always-on`: report `selector-missing` with a selector hint derived from the category name; the hint is never written automatically. Group each category's rules by effective selector; a group strictly above `consolidation_min` not yet listed in full by a skill → `skill-candidate` with the cluster's ids — consolidation is the agent's decision ([skill phase](skill.md)), never executed by audit. Group the whole catalogue's rules also by the reason their `Why` states: two or more rules sharing one reason that no principle names → `principle-candidate` with the ids and the reasons quoted — writing the principle is the agent's decision ([Knowledge Scaling → Principles](../references/knowledge-scaling.md#principles)), never executed by audit; a principle whose precedents carry a mechanical half of its class and that names no `**Check:**` tool → `tool-candidate` for the class, the mechanical half named — *proposed*, executed by the [tool](tool.md) phase after confirmation.

### Step 7 — Revise `skills/`

Curation of **procedural skills** — edit **incrementally, never a bulk rewrite** of the catalogue; see [Procedural Skills → Curation](../references/procedural-skills.md):

1. **Index ↔ disk** — reconcile the root and per-domain `_index.yaml` against the actual skill files (add missing, remove orphaned entries, fix `topics`/`file` fields) using the [skill](skill.md) phase's index format.
2. **Semantic duplicates / overlap** — flag skills covering the same topic or bleeding across domains; propose a merge into the better-placed file.
3. **Staleness** — flag skills whose `updated` date is old, that reference removed code/APIs, or that have decayed into general knowledge no longer worth keeping (re-apply the non-triviality filter). Propose removals; do not auto-delete.
4. **Freshness re-stamp** — where a procedural skill's `written_against` has drifted past the current tool/framework version, mark it `stale` (or re-stamp `current` if re-grounded). This restamp/incremental edit is **applied**; `prune`/`merge` stay **proposed** (destructive → review).
5. **Conflicts** — two skills prescribing different procedures for one surface are **surfaced as an explicit decision**, never silently resolved by picking one. Flag an implausibly high `candidate` ratio for re-grading (advisory).
6. **Evidence & ledger (`owner_kind: skill` entries)** — read `low-hit` from the recorded evidence state rather than estimating it, note skills whose missing `check` keeps them below `exercised` (advisory, never a promotion blocker), and apply the Step 6.4 reconcile to entries with `owner_kind: skill`. See [Evidence Discipline](../references/evidence-discipline.md).
7. **Knowledge scaling — applied** ([Knowledge Scaling](../references/knowledge-scaling.md)): a root `domains[].description` over `directive_max` or carrying inline file lists / history comments → one scope line (`summary-accumulation`); a skill file above `full_read_limit` without `## Contents` → `digest-drift` (the digest is required there; regenerated from its headings), a missing lead summary reported advisory per [Docs Scaling](../references/docs-scaling.md).
8. **Knowledge scaling — proposed** (executed by the [skill phase](skill.md) only after confirmation): `split-planned` / `split-required` for a skill file over `full_read_limit` / `soft_split` (a new file in the same domain, ids unchanged); `knowledge-overload` per domain (entries over `activation_budget`) — advisory for skills.

### Step 7a — Groom `docs/_glossary.md` (if present)

Runs under scope `docs` (and `all`). Keep the project glossary lean and true (see [Glossary](../references/glossary.md)):

1. **Duplicates** — merge terms that denote the same concept under different names; keep the canonical one, fold the rest into its `_Avoid_` list. Do not auto-delete — propose the merge.
2. **Stale ambiguities** — for each entry under *Flagged ambiguities*, check whether the conflict is now settled in the documents; if so, resolve it (canonical term + `_Avoid_`) and drop the flag.
3. **Boundary** — strip any implementation detail, contract, or relationship-as-behavior that crept in (those belong to a concept, not the glossary), and remove general tech terms that are not project domain vocabulary.

### Step 7b — Sweep open decisions, backlogs, todos & spikes (scope `docs` / under `all`)

Open deferrals are sanctioned only while their trigger lives — this step is what keeps them from quietly becoming permanent (see [Interview Mode → open decisions](../references/interview-mode.md)):

1. **Open Design Decisions** — scan `docs/*.concept.md|*.sp.md|*.plan.md` for `DEC_NN` records with `Status: open`. For each, check the **resolution trigger** against evidence (dates passed; the named event visible in git, docs, or task files). Trigger expired → flag it in the report and **propose the closing route**: a [research](research.md) run if the missing information is researchable, otherwise an interview with the developer. Never resolve a decision yourself; an open record with a still-live trigger is healthy — leave it.
2. **Plan backlogs** — flag backlog items that carry no return trigger/owner or whose trigger has expired; propose converting each to an open `DEC_NN` with a trigger, scheduling it into a plan phase, or dropping it explicitly. The plans of `audit code` (every `*.plan.md` under `.dev_flow/audit/`) are swept too: one `in-progress` whose `Updated` is 30 days old or more and that no active task names → every item done: set `completed` and remove its dashboard line; otherwise take it to the developer with its counts of done and open items: run it, defer it with a trigger (written in the plan's header; the sweep passes the plan until the trigger fires), or close it (`deprecated`, with the reason).
3. **Todos register** — in `.dev_flow/todos/_index.md` (deferred work filed by [todo](todo.md)). A `candidate` simply sitting is a **normal** backlog state — do not nag it for age alone. Act on:
   - **triggerless / expired-trigger** entries → propose re-triggering or explicit drop;
   - **orphaned** entries whose relevant docs no longer exist, and `promoted` entries with no matching task → propose reconciling/dropping;
   - **matured candidates** (stable, repeatedly skipped, clearly belongs somewhere durable) → propose **graduating into documentation** — a concept's future-work/scope section or the owning plan's backlog — so it leaves the transient register for its proper home — never a candidate with the trigger `before the first external exposure`;
   - **`improvement` records for an owner outside the project** ([Defects of what the work uses](../references/experience-capture.md#defects-of-what-the-work-uses)) whose artifact is now installed at a newer version or date than the record names → propose re-checking its case; the defect gone → `dropped` with that version;
   - **fell-through queued follow-ups** — a `queued` record triggered `after task_<ID>` whose originating task is `done`/archived **or stale/abandoned** but was never picked up → surface for running or explicit drop (a deferred fix must not vanish when its task closed or stalled);
   - **contested clusters** — several `contested` records ([Review Convergence](../references/review-convergence.md)) pointing at one area is a signal that the area's `Criticality` is absent or declared wrong, not that each record needs a verdict. Propose declaring or correcting the criticality in the owning concept/spec; a `contested` record is never dropped as speculative, and a record missing either position is reported as malformed.
   Same discipline as plan backlogs — "later" is never silent.
4. **Spikes** — flag `docs/*.spike.md` stuck in `in-progress` beyond their time-box; propose concluding them (`concluded` / `inconclusive` / `abandoned`). List each prototype place under `.dev_flow/proto/` whose promotion has not started or whose promoting task is closed, and ask the developer for a verdict ([research](research.md#prototype-in-the-project)); remove none without it.
5. **Outcome checks** — in `outcomes:` of `.dev_flow/evidence/ledger.yaml`: reconcile each `open` entry whose trigger is due; an `open` entry with no trigger, or with an event that can no longer occur, goes to the developer for a new trigger or a drop. Verdicts, `ref`, closing: [Outcome check](../references/task-intent.md#outcome-check). Under `--dry-run` list the due entries, append nothing.

### Step 7c — Docs ↔ code drift detection (scope `docs` / under `all`)

Run the [drift detection algorithm](propagate.md#drift-detection-algorithm) from the propagate phase: collect traceable IDs from code and docs, cross-reference, check freshness by dates. **Obvious mechanical defects are auto-fixed in place** per [propagate → Auto-fix obvious defects](propagate.md#auto-fix-obvious-defects-no-permission-prompt) (broken `Depends on`/`Used by` links, dangling references/anchors, wrong-format IDs) — no permission prompt. A stale `Updated:` date is **not** in that class: it is report-only, per Step 7e.5. Findings that would **change meaning** (rewriting a design document, a substantive status call) are not rewritten — they go into the report and route through [propagate](propagate.md) / [Upstream Escalation](../references/escalation.md); an uncertain case goes to independent review.

### Step 7d — Revise `cache/` (scope `cache` / under `all`)

1. **Index ↔ disk** — reconcile `cache/_index.yaml` against the actual files: flag files with no entry (invisible) and entries pointing to missing files. For a **single-file entry**, the target is its `file`; for a **collection entry**, the targets are every `files[].name` resolved against the entry's `path` — flag a `files[]` sub-entity whose file is missing, and a file under `path` with no matching sub-entity. Unlike other indexes, the cache index carries `source` metadata that exists nowhere else — **reconcile entry by entry (and sub-entity by sub-entity), never regenerate from disk** (see [Resource Cache](../references/cache.md)).
2. **Unreferenced / stale** — flag entries whose `refs` no longer resolve (the doc or task that linked them is gone/closed) and snapshots superseded by newer ones; propose removals. **Do not auto-delete.**
3. **Expired validity** — for entries whose `valid_until` has passed (date) or whose named event has visibly occurred: run a **cheap currency check** where the source supports it (ETag/Last-Modified, Figma version metadata). Confirmed unchanged → extend `valid_until` (evidence-backed — applied directly and reported). Changed or uncheckable → flag for refresh; **audit never re-fetches** — the refresh belongs to the update task that made the resource stale (especially for `reacquire: manual / paid` entries).
4. **Trust & safety** — flag entries missing a `trust` level, and `trust: public` entries missing `checked` (saved without the safety check — see [Resource Cache → Trust & Safety](../references/cache.md)). Audit flags; the check itself runs when the resource is next touched, not from audit.
5. **Hygiene** — flag temporary-workspace material that crept in (logs, build output), missing `summary`/`source` fields, and domains grown disproportionately large; propose pruning oldest unreferenced entries first (cheapest `reacquire` first).
6. **Temporary leftovers** — the inventory of what closed sessions and unclosed tasks left in the temporary places of this project ([Resource Cache → Temporary Workspace](../references/cache.md#temporary-workspace)); a closure only counts them, this step lists them and removes on the developer's word:
   1. **List**, one row a place: every directory the runtime keeps for a session of this project, when they lie beside the auditing session's workspace root and can be read; `<temp>/{project-slug}/` and, under it, every task directory; every other temporary directory tied to the project — a top-level entry of `<temp>` whose name carries `{project-slug}` or that the run map or a project skill records as a program's default place, and each path a closed session's `places` file names that still exists. A row holds `place` · `kind` (`session directory` | `project root` | `task directory` | `other temporary directory`) · `size` · `age` (days since the newest change of a file in it) · `session` (`live` | `closed` | `not determined` | `—`) · `task` (`active` | `completed` | `unknown` | `—`, the task id in the path against the task catalog) · `tie` (an other temporary directory only) · `verdict`.
   2. **Determine** for each session whether it is live — the determination of [Step 0](#step-0--live-session-check-every-scope), by the means the environment gives; the report says what it rests on. Doubt is `not determined`.
   3. **Verdict**, first match: `in use` — the directory of the auditing session, a `live` session, a task directory under a project root whose task is `active`; `not determined` — the session is `not determined`, or an other temporary directory tied by its name alone whose owner session cannot be named; `offer` — a `closed` session, a task directory under a project root whose task is `completed` or `unknown` while no session of the project is live, an other temporary directory tied by a record or by a closed session's row.
   4. **Report** the rows, largest first, with the total of `offer`, and offer the removal of the `offer` rows.
   5. **Remove** only on the developer's word and only the rows the developer named, each through the [removal guard](../references/cache.md#removal-guard); report the size freed. A row whose verdict is `in use` or `not determined` is never removed by audit, whatever the answer. Under `--dry-run`, and in a report-only run of Step 0, items 1–4 run and nothing is offered for removal in the same turn.

### Step 7e — Revise `docs/` integrity (scope `docs` / under `all`)

Grouped with Steps 7a–7c as the **`docs` scope**. `docs/_index.md` is a **derived** view (regenerable per the [status regeneration procedure](status.md#regeneration-procedure)); the documents are the source of truth.

1. **Index ↔ disk** — reconcile `docs/_index.md` against the actual `docs/*.concept.md|*.sp.md|*.plan.md|*.epic.md|*.spike.md` and the `docs/ext_adoption/` pairs (the «Adoption notes» table), and the service files the skill writes (`docs/_dev_flow.md`, the «Service files» table): add missing entries, drop entries for files that no longer exist, fix stale one-line descriptions and a wrong `Status` column. Below the >5-doc threshold where no `_index.md` is required (see [Conventions → File Organization](../references/conventions.md#file-organization)), skip. The index is derived, so regenerate it freely when it has drifted.
2. **Status lifecycle reconciliation** — reconcile documents whose recorded `Status` disagrees with evidence (mirrors Step 2 for tasks, using the [status vocabulary](../references/conventions.md#document-status-vocabulary)). A status that **mechanically contradicts hard evidence** is an obvious defect and is **auto-fixed** (a plan `in-progress` whose phases are all `[DONE]` → `completed`; the index `Status`-column following an evidence-backed reconciliation). A status change that is a genuine **judgement call** (a concept/spec long `draft` with active dependents; a `deprecated` doc still named in an active `Depends on` or referenced by live code IDs → an incomplete migration) is **flagged**, not auto-changed; an uncertain case goes to independent review.
3. **Cross-reference integrity** — check that `Depends on` / `Used by` resolve and are **bidirectional** (if A depends on B, B lists A under `Used by`), that header links (`Specification:`, `Plan:`, `Spike:`) resolve, and that inline `[C_XXX]` / `[SP_XXX]` / `[PL_XXX]` references point at existing documents/sections. An anchor may live in a **child file of a split umbrella set** — resolve against the whole set (corpus search), not only the same-named file, before flagging a reference as dangling (see [Docs Scaling](../references/docs-scaling.md)). Flag dangling or one-directional links; propose the reciprocal fix.
4. **Orphans & completeness** — flag a concept with no spec or plan where one is expected, a spec with no parent concept, a doc file absent from `_index.md`, and an epic referencing a missing concept.
5. **Freshness** — one definition, branched by history medium (see [Docs Scaling](../references/docs-scaling.md)): **vcs branch** — flag a document whose `Updated:` field is older than the file's last change in version control; **in-doc branch** (no vcs in the project) — flag a document whose file-system modification date is newer than its `Updated:` field. Changelog completeness has no mechanical measure where the history policy makes the Changelog optional — assessing it is the agent's judgement during the audit, not a check. Also flag lingering [banned phrases](concept.md#banned-phrases) in an `active` concept/spec. **Report only — never auto-fix the date.** `Updated:` states when the author last edited the document substantively, not when the file was last written. The date is corrected at the document's next substantive edit.
6. **Duplicated value sets** — where the same set of values (an enum, a criteria list, an option set, a gate checklist) is enumerated in more than one document, diff the copies: each must list the same members. Also diff a set restated **within** one document — a contract's pseudocode-enumerated set against its §03 validation rule. Report divergence as drift and propose reconciliation toward the **owning** document (the spec defining the entity, else the concept); a copy is never treated as the authority.
7. **Documentation scaling** — mechanical measurements per [Docs Scaling](../references/docs-scaling.md) (thresholds and service-section list live there; none of these asks anyone to count by hand). The heading measurements skip fenced content — a `## …` line inside a code fence is a sample the document shows, not a section it has:
   - **contents-drift** — the set/titles of substantive h2s disagree with the Contents items, or a plan's Progress links are broken; report, then auto-fixed via [propagate](propagate.md).
   - **anchor-coverage** — a substantive h2/h3 in a concept/spec/plan carries no `{#ID}` anchor (service sections excluded per the closed list; epics excluded entirely — addressed as a whole `E_XXX`), or an anchor has more than one definition site in the corpus. Report only: missing anchors are added at the section's first substantive edit; a duplicate is a defect for manual resolution.
   - **size-trigger** — word count above `soft_split` → verdict `split-planned` (plan the split at the next substantive edit); above `hard_split`, or h3 density above `h3_density` → verdict `split-required` (split before adding new material). Report with the verdict; the split decision stays with the agent/developer, consumed by do/plan.
   - **freshness-branch** — covered by Step 7e.5 above; one definition of freshness, not two.
8. **Framework map** — when `docs/_framework.md` exists: each area a concept describes (its Integration Points, `Depends on`) is in the map or under `Not mapped yet`; each link to a concept, `.dev_flow/rules/` or `.dev_flow/skills/` resolves; an area under `Not mapped yet` that a commit changed after the map's `Updated:` is a docs sync the task missed. The path of a link whose target moved is an obvious defect, auto-fixed via [propagate](propagate.md); every other finding is reported — the next [docs sync](propagate.md#framework-map) in that area or the `audit code` scope maps it. No map while the project has code and `docs/` holds more documents than `docs_index_min` ([Docs Scaling → Thresholds](../references/docs-scaling.md#thresholds)) → report `map absent`; the next docs sync creates it.
9. **Reachability** — every file of a set with an entry point is reached from it through an index entry, a link or a read step: a document of `docs/` from `docs/_index.md`, a rule or a skill from its `_index.yaml`, and — when the project ships instruction files to an agent (a skill, a plugin, a prompt set) — every file of that set from its entry file. The set of shipped instruction files: in each directory that holds a file the entry file leads to, the files of the same type as that file. A file nothing leads to in an indexed set is the finding of that set's own step — Step 6 item 1, Step 7 item 1, Step 7e items 1 and 4 — and is reconciled there; in a run whose scope leaves that step out it is reported and nothing is applied. A shipped instruction file nothing leads to is flagged — the report names it with the two ways out, wiring it or removing it; audit does neither. Run the check by a script, never by reading the files: the [project tool](../references/project-tools.md) that covers it, after its [trust check](../references/project-tools.md#trust-check); with none, a script written for the run in the session workspace — it follows the links from the entry file to the end and prints the files of the set it never reached, with the count it did reach — the report gives the count for every set walked, an empty list included, and offers the script's [Promote](../references/project-tools.md#promote).

**Scope exclusion.** `docs/ext_adoption/` is out of scope for 7e.2–7e.5 and 7e.7: adoption documents are advisory, own no traceable ID, carry no pipeline `Status`, and are listed in the «Adoption notes» table, not in `_index.md`'s document tables — flagging them as orphans or status-drift is a false positive. Check only that each pair's internal links resolve, and report an adoption document whose source repository no longer exists at the recorded path. See [External Repo Adoption](../references/repo-adoption.md).

Apply the derived/index fixes directly; **propose** status changes, reciprocal-link fixes, and removals (per *apply-safe / propose-judgement*). Document *content* fixes route through [propagate](propagate.md) — audit reports the drift, it does not rewrite design documents.

### Step 7f — Revise `access/` (under `all`, when `.dev_flow/access/` exists)

Report-only; never sanction, narrow, suspend, or revoke a channel ([Access Channels](../references/access-channels.md)).

1. **Journal chain** — each line of `journal.log` carries the `sha256` of the previous one; a break is a finding. `journal.log` is git-ignored by effect, in each repository that could track it ([Access Channels](../references/access-channels.md)).
2. **Manifest ↔ sanctions** — walk the git history of `channels.yaml`: every change of permission fields is either a sanction with its quote or a removal of whole operations, targets, or roles; anything else is a finding (an edit with a recomputed hash).
3. **Stored secrets** — no secret in the project tree; a `masked-store` path lies outside it with mode `0700`.
4. **Unused channels** — a `sanctioned` channel with no journal line for the task retention window (~30 days, [tasks index](../templates/tasks_index.md)); propose that the developer narrows or revokes it.

### Step 7g — Verify `tools/` (scope `tools` / under `all`, when `.dev_flow/tools/` exists)

The one place where trust in a project tool is established; `/dev-flow tool verify <names>` runs this same step for named tools. The procedure — the due set, running the samples in a clean environment, the independent review, the binding — lives in [Project Tools → Verification in audit](../references/project-tools.md#verification-in-audit); this step runs it.

1. **Router ↔ disk** — every `_index.yaml` entry has its realization (except a `retired` one) and, for `regime: contract`, its card; every realization, card and samples directory has an entry. A gap is a report row, never a deletion.
2. **Contract tools** — first, once per entry of the skill's shipped index, the seeding rows of [Project Tools → Verification in audit](../references/project-tools.md#verification-in-audit): `not seeded`, `shadowed by a project tool`, a `reseed` of an older seeded version, a `retry` of a failed seed or of a seeded tool whose realization is missing, or an `amend` of a seeded tool failing on a review — none past the tripwire or a failed amend, where the developer decides — a `reseed`, `retry` or `amend` by the Seed delegate ([Seeding from shipped cards](../references/project-tools.md#seeding-from-shipped-cards)), its report's `gaps` filed as one improvement todo, then the full verification. Then, for each `regime: contract` tool not `retired`, compute what is due; verify only that (Verification Economy). Full verification: validate the contract and manifest, run every sample, spawn the independent tool review (clean-context subagent, reviewer role tool-review mode — never in the auditor's own context), then write the card copy, the binding and `state: active`, or `state: failing` with the reason — starting with `tripwire:` when the verdict fires the recurrence limit's tripwire ([Verification in audit](../references/project-tools.md#verification-in-audit)). New environment: run the samples here and append the environment, or report a `port` candidate.
3. **Legacy tools** (`regime: harvested`) — run the self-test on the `good` and `bad` samples as before: a missing sample, a non-clean `good`, a missed `expect` on `bad`, or a project tree changed by the run is a finding; propose a header contract through Adapt.
4. **Runner** (`regime: developer-word`) — not run, not reviewed; reported as skipped.
5. **Use** — reconcile the ledger entries with `owner_kind: tool` whose trigger is due (one verdict each, as in Step 6, with each entry's bypasses read as `recurred` observations — only a `broken` bypass can give `regressed`, any other at most `unchanged` ([Evidence Discipline](../references/evidence-discipline.md#consumer-3--the-intervention-ledger))); from the usage files and the ledger report retire candidates (no `exercised` in the retention window, ~30 days), recent failures per tool, bypass reasons per tool. Proposals only; a retirement goes through Adapt `retire` and its independent review.

6. **Graph sources** — each language `failed` in `.dev_flow/arch_sources.yaml` is tried once per run by [Creating a source](../references/architecture-check.md#creating-a-source) with the reason `retry`; a source it gives is verified in this run by item 2.

In `tools/` audit writes only cards (with their bindings) and the router, and deletes a `prev/` copy once its tool is bound; it never edits, moves or deletes a realization or a sample — a `reseed`, `retry` or `amend` is the Seed delegate's write, a graph source and its register entry the creating delegate's, not audit's. After the per-tool rows, rebuild the router from the cards ([Project Tools → Card, binding, router, usage file](../references/project-tools.md#card-binding-router-usage-file)) — every card write is followed by a rebuild. Under `--dry-run` no tool runs and nothing is written: each due action is listed as `unobserved`.

### Step 7h — Prune trivial agent tests (scope `tests` / under `all`)

Run [Pruning](../references/test-economy.md#pruning) over the project's test tree: filter files by origin, judge each case, delete, run the remaining tests of the changed files and of every test file that uses a changed or deleted file (and the coverage check when a rule or the CI sets a threshold), on failure restore from git the failed test file and every helper file the run changed, report each deleted case. Applied directly — not a proposal. Never change a test or helper file of origin `human` or `unknown`, outside git, or with uncommitted changes; never delete a `keep` test, a test a `Keep-Test` trailer protects, or a test a rule requires. A rule that disables pruning → report it and skip. No test tree → no-op; a project outside git → nothing is deleted. Under `--dry-run` nothing is deleted or run: list the cases that would go.

### Step 8 — Report

Always end with a structured report (and in `--dry-run`, this is the *only* output — nothing is written). Apply the safe/derived changes directly; list the judgement calls as proposals awaiting confirmation. **Never commit** — present the changes and follow the standard approval rule.

A check that could not be run — a *blocked* path, not the no-op of an absent directory — is reported as `unobserved` with the missing observation boundary; no section claims more than its evidence supports. See [Evidence Discipline](../references/evidence-discipline.md).

### Step 9 — `code` scope: the whole-codebase audit

The opt-in `code` scope is its **own multi-stage procedure**, not a subset of Steps 1–8 — it audits *source code*, where the rest of audit reconciles the `.dev_flow/` + `docs/` workspace. It owns the read-only stages — **RunAnalysis → Consolidate → ProducePlan** — preceded by **ParseIntent** (Step 9.0), after [Step 0](#step-0--live-session-check-every-scope), and stops at the Plan→Code gate; execution is the standard pipeline (**HandOff**). The full lens menu, per-lens checklists, the shared bottom-up walk, the SOLID/DRY heuristics, the antipattern catalogue, and the refactoring playbook live in **[references/code-audit.md](../references/code-audit.md)**.

**Scope guiding constraints** (layered on audit's *non-committing* character):

- **Read-only w.r.t. source through the plan.** ParseIntent + the stages touch no source file and never commit. Code change happens only in HandOff, via the standard gated pipeline. (`git status` shows no source change after ProducePlan.)
- **Conclusions, not dumps.** A lens subagent returns Findings — a one-line `conclusion` + `file:line` locations. Raw search hits/traces/logs stay in the workspace, referenced by path, never inlined ([Delegation](../references/delegation.md)).
- **No silent truncation.** If cost/scope narrows the run (sampled, top-N, incremental), the report names what was excluded.
- **Reduced mode is honest.** Without documented architecture/rules, drop the conformance lenses (`standards`/`architecture`/`specifications`) and say so; recommend `onboard`. Never fabricate a conformance baseline.
- **Respect settled decisions & document faults.** A finding contradicting a settled `DEC_NN` cites it, never proposes blind reversal. A finding tracing to a *wrong document* routes to [Upstream Escalation](../references/escalation.md), not into the refactoring plan.
- **Free-form intent, no flags.** Unparsed fields default and the assumption is reported back.

#### Step 9.0 — ParseIntent + context gates

1. Parse the free-form intent text into working parameters — `scope` (path/glob, or `whole`), `lenses` (default: all base lenses), `depth` (`quick`/`standard`/`deep`), `mode` (`full`/`incremental` + `baseline`), `preview_only`, `stage` — read from the project's facts ([Project stage](../references/delivery-focus.md#project-stage)) and stated as an assumption; a security finding's risk reads it. **Never prompt for flags**; an absent/unparseable field takes its default and the assumption is stated back in the result.
2. **`scope` resolving to nothing is an error (NO_SCOPE)** — state what was looked for; do **not** silently fall back to the whole codebase.
3. Run the standard gates (skill / rule / glossary / cache). Load `docs/_framework.md` (if present), the architecture concepts, `.dev_flow/rules/architecture.md`, and the [SOLID reference](../references/solid-architecture.md) as the conformance baseline (project rules override generic guidance). If none of these exist → mark the run **REDUCED**.
4. **Cost gate** (research-style) for a large `scope`/`deep` depth — may narrow to incremental or sampled (the narrowing is logged in the report). Create/Resume **AuditState** in `.dev_flow/audit/` (L2, mirrors onboard's `.dev_flow/onboard/`): `status`, `scope`/`lenses`/`mode`, `units {done,total}`, timestamps. A free-form "audit code continue" resumes from this state instead of re-analyzing settled units.

#### Step 9.1 — RunAnalysis (lens fan-out, parallel, read-only)

First, when the `architecture` lens is selected or the run builds or changes the map's Layers table, run the dependency check by [Architecture Check → Run on the whole code](../references/architecture-check.md#run-on-the-whole-code): its output goes by path to the `architecture` lens, and its `outside` and `empty` lines to Consolidate; the graph it built also gives the walk its dependencies. A check that is off or lacks a source for a language delays nothing: the lens reads those imports itself, and the report says why.

Then fan out **one read-only subagent per lens** (the [code-audit-lens role](../roles/code-audit-lens.ai.md)), in parallel — `standards` / `architecture` / `specifications` / `patterns` / `duplication` / `security` / `correctness` / `performance` / `tests` / … (per the parsed `lenses`). Each applies the **[Shared Bottom-Up Analysis](../references/code-audit.md#shared-bottom-up-analysis)** walk through its one [checklist](../references/code-audit.md#per-lens-checklists) and returns `Finding[]` — **conclusions, not raw output**. No lens sees another's picture; that is what Consolidate is for. If `intent.lenses` parses empty, fall back to the base set — **never run zero lenses** (NO_LENS). The `security` lens audits *statically* (no exploit execution). Persist AuditState (`analyzing → consolidating`) as lenses return.

#### Step 9.2 — Consolidate (barrier — needs all Findings)

One agent (single writer) merges every lens's Findings into ConsolidatedFindings: dedup by normalized location + type; cluster cross-module duplication into a `duplication-cluster` / `abstraction-candidate`; detect docs↔code architecture drift (`docs-code-drift`), the `outside` and `empty` lines of the dependency check and the lens's conclusion on each `unused` permission among its inputs ([Run on the whole code](../references/architecture-check.md#run-on-the-whole-code)); surface **cross-lens conflicts** (e.g. `standards` vs `architecture`) as their own `cross-lens-conflict` kind — **preserved, never averaged away**. For each, compute `blast_radius` via [Impact Walk](../references/impact.md) over the merged `affected` set and `priority = f(max severity, blast_radius, effort)`; return sorted by priority. This is a **barrier** — it needs the whole picture.

#### Step 9.3 — ProducePlan (the scope stops here)

1. Split consolidated findings into **top-N by priority** (plan items) and the **backlog** (each with a return trigger) — **nothing dropped silently**; the report names anything deferred or excluded.
2. Stamp the run once (`ts = YYYYMMDD_HHMMSS`) and emit, **under `.dev_flow/audit/` — not `docs/`**:
   - the plan **`.dev_flow/audit/<scope>_<ts>.plan.md`** (`Status: in-progress`) — each item carries its change-class (`trivial`/`standard`/`architectural`), affected files, rationale, and **links to ≥1 ConsolidatedFinding** (no orphan refactors). See the [refactoring playbook](../references/code-audit.md#refactoring-playbook).
   - the run report **`.dev_flow/audit/code-audit_<ts>.report.md`** — the [Report Structure](#report-structure) block, persisted (conclusions only; links its sibling plan);
   - a line for a plan with at least one item in the dashboard's **Deferred (todos)** section ([template](../templates/active_context.md)), so a plan nobody runs stays in view; whoever changes the plan's status or closes its item updates or removes the line in the same write.
3. Update **`docs/_framework.md`** from the abstraction-candidates — created from [templates/framework.md](../templates/framework.md) when absent; `Coverage: full` and `Not mapped yet` emptied only when the parsed `scope` is `whole`, the parsed `mode` is `full` and the cost gate did not narrow the run (Step 9.0); otherwise the areas the run analyzed leave `Not mapped yet` — a map the run creates lists every other top-level area of the source tree there — and `Coverage` follows the list: empty → `full`, otherwise `partial` — overview + links to the `.dev_flow/rules/`/`.dev_flow/skills/` that hold the detail; **no enforceable detail inlined**. The map stays in `docs/` (loaded as code-touch context). Its Layers table takes the [strict form](../references/architecture-check.md#the-layers-table), and a dependency is not permitted because it exists: a run that builds or changes the table repeats the comparison, and its `undeclared` and `cycle` lines become items or backlog of the plan of item 2 ([Run on the whole code](../references/architecture-check.md#run-on-the-whole-code) step 5).
4. Harvest rules/skills, auto-applied through the structural gate ([Experience Capture](../references/experience-capture.md) — no permission prompt; default `should`, never auto-`must`; would-be `must`/contradictions go to independent review). Route any finding that is really a *wrong document* to [Upstream Escalation](../references/escalation.md), not into the plan.
5. **Fast-track security:** a `security` or `dependencies` finding of risk `real`, or a `secret-exposure` ([Security Scope → Risk](../references/security-scope.md#risk--computed-not-judged)), is surfaced for an immediate [fix](fix.md)/escalation, **not** parked in the backlog; one of risk `deferred` goes to the plan backlog with the trigger "before the first external exposure", its item naming the finding's identity (normalized location + type), severity, risk argument and fix — what [review](review.md) step 1 passes on as carry-over; one of risk `hypothetical` is listed under the run report's security recommendations — no blocker, no fast-track. Persist AuditState (`planning`).
6. **No source change, no commit.** The developer approves the plan at the **Plan→Code gate** — that approval is what authorizes execution.

#### Step 9.4 — HandOff (execution = the standard pipeline)

If `preview_only`: **stop** — report the plan, no hand-off. Otherwise, on developer approval, run each plan item (by priority) through the standard gated phases for its change-class — [implement](implement.md) → [review](review.md) (clean-context) → [verify](verify.md) → commit (with approval). Audit may *orchestrate/offer* the chain but **edits no source and commits nothing itself** — each back-half stage is its own gated phase. Persist AuditState (`handed-off`).

#### Empty / trivial result

If consolidation yields no actionable findings, the plan is empty, HandOff is a no-op, and the run stays a safe read-only pass — report it as clean.

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **`code` scope: no source change** — `git status` shows no source change after ProducePlan → its output, `—` for a run without the `code` scope ([Step 9](#step-9--code-scope-the-whole-codebase-audit))

## Report Structure

Use this template:

```
━━━ /dev-flow audit — <scope> <(dry-run)?> ━━━

👥 Live sessions: none | <session> | not determined — <what it rests on>

✅ Applied (safe / derived)
   • Reconciled <task> status <old> → <new>  (evidence: commit <sha> / plan completed)
   • Compacted <task>: archived N log entries + M done subtasks → session_history/<file>
   • Trimmed active_context.md (<before> → <after> lines)
   • Rebuilt tasks/_index.md
   • rules/_index.yaml: +<a> entries, −<b> orphans, fixed <c> summaries
   • rules: regenerated <d> digests (<l> legacy lines), added <e> anchors, normalized <f> severity words (<old> → <new> each), de-accumulated <g> category summaries, regenerated <h> principle layers (principle-drift)
   • evidence/ledger.yaml: +<v> verdicts appended; <p> prune candidates proposed; +<o> dormant entries opened for rules with none (<RuleName>, …); +<b> answered backfilled (<RuleName>, …)
   • evidence/ledger.yaml: +<n> outcome entries a closure missed (<task>, …)
   • skills indexes: +<a>/−<b>
   • cache: extended valid_until on <n> entries (cheap check confirmed unchanged)
   • docs/_glossary.md: resolved <b> stale ambiguities (flags dropped)
   • docs: auto-fixed <n> mechanical statuses (plan all-[DONE] → completed)
   • Audit plan <file>: every item done → `completed`, its dashboard line removed
   • docs/_index.md: rebuilt (+<a>/−<b> entries, fixed <c> status columns)
   • docs/_framework.md: fixed <n> moved link paths
   • project primer: <path> v<N> written | refreshed v<M> → v<N>
   • tests: deleted <n> trivial agent test cases in <m> files (<file> — <case> — trivial: <sign>)

📋 Work lists (Step 2)
   • <task> · <author> · work list `<phase>`: S<n> → <repair>  (evidence: <fact>)
   • <task> · <author> · work list `<phase>`: S<n> — not repaired: <a decision audit cannot make: <what> | unparsable item | dry-run: would <repair>>

🧹 Temporary leftovers (Step 7d) — <n> places, <size>; offered for removal: <m>, <size> | none | unobserved — <reason>
   • <place> · <kind> · <size> · <age> d · session <live|closed|not determined|—> · task <active|completed|unknown|—>[ · tie: <what>] → <offer | in use | not determined>
   • Removed on your word: <place> (<size>), … — freed <size>

🔁 Reflection harvested (auto-applied; ⚑ = sent to independent review)
   • From <closed-task>: rule <Name> (<category>/<severity>)
   • From <closed-task>: skill <domain/Name>
   • From <closed-task>: tool <name> (check, <mechanical|mixed> class — unverified until Step 7g)
   • From <closed-task>: pointer <file — line> · access proposal <resource — todo> · improvement <change — todo>
   • From <closed-task>: Remedy not holding: <rule> recurred <n>× after <answer> (<date>) | with no answer — /dev-flow audit rules proposes the next one, or names this one when nothing is new

🟡 Proposed (need your confirmation)
   • Open proportionality rows of closed <task>: <fragment> — answer each, or keep it open
   • Merge rule <A> into <B> (same constraint: <reason>)
   • Rule <Name> recurred <n>× (<task refs>) after <answer> (<date>) | with no answer: tool-candidate — a check tool for its <mechanical|mixed> class | example-candidate — the recurrences as an example in its body | <remedy> did not hold, nothing new
   • Compact rule <id> (<n> words > unit_body_max) → <category>.log.md
   • Split <category>.md (<n> words > full_read_limit | soft_split): <id…> → <new-category>.md
   • knowledge-overload: phase <phase> activates <n> rules > activation_budget — remedies: <menu>
   • Dissolve principle <id> (<n> precedents < two) — through independent review
   • Principle <id>: tool-candidate — a check tool for its class (mechanical half: <what>)
   • Merge glossary term <A> into <B> (same concept; fold into _Avoid_)
   • Remove stale skill <domain/Name> (references deleted <X>)
   • Remove cached <domain/file> (unreferenced since <date> / superseded by <newer>)
   • Close <DocID>_DEC_NN — trigger expired (<trigger>); route: research / interview
   • Backlog item "<item>" in <plan> has no return trigger; convert to DEC / schedule / drop
   • Audit plan <file>: <d> of <n> items done, idle since <the plan's Updated> — run / defer with a trigger / close
   • Re-grade <task>: pin ratio implausibly high (<n> pins) — propose demoting the stale ones
   • Reconcile <doc> status <X> → <Y> (judgement: long-draft with active dependents / deprecated still referenced)
   • Fix one-directional ref <A> → <B> (B missing <A> under Used by)
   • Project pointer: the `## dev-flow` paragraph for <CLAUDE.md | AGENTS.md> — append | replace the section

⚠️ Flagged (evidence insufficient — left unchanged)
   • <task> header says <X> but <Y>; cannot resolve from docs/git
   • Orphan task <task> references missing <doc/ID>
   • Drift: orphaned code ref <ID> at <file:line> / stale doc <doc> (code changed after Updated:)
   • Spike <name.spike.md> in-progress beyond its time-box
   • Cache: <a> files without index entry / <b> entries with missing files (cannot invent `source`)
   • Cache: <file> expired (<valid_until>), source changed or uncheckable — refresh belongs to its update task
   • Tests: <files> restored — remaining tests failed after pruning
   • project primer: <path> is the project's own file — the part is not written
   • Tools: <name> <state before> → <state after> — <action: none | full | new-environment | failing | reseed | retry | amend> — <reason>
   • Graph source <language>: retry → source <tool> | failed — <reason>  (.dev_flow/arch_sources.yaml)
   • Tools: <name> without file / file <name> without entry / card without entry (never deleted)
   • Tools (legacy `harvested`): self-test fails (<good not clean | bad missed expect | sample missing>) — propose a contract via Adapt
   • Tools: retire candidates (no `exercised` in the retention window) · recent failures · bypass reasons per tool
   • Docs: orphan <doc> (no spec/plan) / deprecated <doc> still in active Depends on / banned phrase in active <doc>
   • Docs: _framework.md — area <area> outside the map / dangling link <link> / missed sync in <area> (changed after Updated:) / map absent
   • Docs: reachability from <entry file> — reached <n> of <m> by <tool <name> | script <path> — Promote offered>; unreachable: <file>, … — <shipped instruction file: wire or remove, never by audit | file of an indexed set: Step <6 | 7> is outside this run's scope — run `audit <rules | skills>`> | none
   • Rules: duplicate anchor {#<id>} in <file-A>, <file-B> / alias <id> → <moved_to> target missing / category <name> has no applies_to (always-on; hint: <selector>) / skill-candidate: <category> <selector> — <n> rules <id…> (agent's call) / derives_from <id> → principle missing / principle-candidate: <n> rules <id…> — shared reason: "<quoted>" (agent's call)

✔️ Clean — no action: <areas with nothing to do>
```

For the **`code` scope** (Step 9) the output is the refactoring plan itself, summarized:

```
━━━ /dev-flow audit code — <scope> <(preview)?> ━━━

👥 Live sessions: none | <session> | not determined — <what it rests on>

🔍 Run
   • Scope <scope> · lenses {<list>} · depth <d> · mode <full|incremental> · <REDUCED mode? recommend onboard>
   • Assumptions (defaulted, not prompted): <field=value, …>
   • Excluded / sampled (no silent truncation): <what + why>
   • Dependency check: undeclared <n> · cycles <n> · outside <n> · empty <n> · unused <n> | no map — facts only | off — <reason> | not run — <reason>; read by the model: <language — reason>; created in the background: <tool, …>

📋 Refactoring plan → .dev_flow/audit/<scope>_<ts>.plan.md (in-progress)
   • Dashboard: its line added to Deferred (todos)
   • Top-<N> items (priority desc): <id> <one-line> [<change-class>] → <affected> (from <finding-ids>)
   • Backlog: <m> items, each with a return trigger
   • cross-lens-conflict(s): <preserved as explicit decision input>

📝 Run report → .dev_flow/audit/code-audit_<ts>.report.md  (this summary, persisted)

🗺️ Framework map → docs/_framework.md  (stays in docs/ — loaded as code-touch context)
   • <abstractions added / links updated> (overview only — detail stays in rules/skills)

🚨 Fast-tracked (not in backlog)
   • Security <vuln:class> at <file:line> (risk real — <actor> → <entry> → <impact>) → immediate fix/escalation

⏸️ Security deferred (risk deferred — no blocker until the first external exposure)
   • <type> at <file:line> — exposure external, stage <stage> → audit plan backlog, trigger "before the first external exposure"

🔒 Security recommendations (risk hypothetical — no blocker)
   • <type> at <file:line> — lacks <field> | stage prototype — <recommendation, never a restriction of a function>

🔁 Harvested (auto-applied; ⚑ = sent to independent review)
   • rule <Name> (<category>/<severity>) / skill <domain/Name>
   • Upstream escalation: <doc> appears wrong (code diverged because the spec is stale)

⏭️ Next: developer approves the plan at the Plan→Code gate → standard pipeline executes (audit commits nothing).
```

## Safety & Contention

- Audit may run while other contributors' tasks are open; it writes nothing beside another live session ([Step 0](#step-0--live-session-check-every-scope)). It freely rewrites **derived** files (`active_context.md`, `tasks/_index.md`) and **closed** task files — except `## Proportionality`, whose records it only moves, never rewrites — but on **live** task files it makes only targeted header/status edits and appends Coordination Notes — it never rewrites another contributor's Subtask block or tagged entries; the one exception is the work list section, which [Step 2](#step-2--reconcile-task-state-with-reality) repairs by a targeted edit of that section alone, only after [Step 0](#step-0--live-session-check-every-scope) found no other live session.
- Re-read each file immediately before writing it; if a row/block moved, re-locate by Task ID / Author tag and re-apply (see [status targeted-edit safety](status.md#targeted-edit-safety)).
- If you suspect another contributor is mid-write on the same task, prefer flagging over rewriting, and coordinate via a Coordination Note.

## Dry-Run

`--dry-run` performs Steps 1–7h as analysis only and emits the Step 8 report without touching the project's disk — no tool sample runs, no review is spawned and no graph source is tried again in Step 7g; Step 2's work list signs go to the report's Work lists part, each with the repair it would make. The reachability script of Step 7e.9 still runs — it writes only to the session workspace. The report distinguishes what *would* be applied from what would be proposed.

The **`code` scope** is read-only w.r.t. source through the plan regardless of any flag — its `--dry-run` equivalent is **preview-only intent** (e.g. "audit code … preview plan"), which runs ParseIntent + RunAnalysis + Consolidate + ProducePlan and then *stops* without offering the hand-off. (Except in the report-only run of [Step 0](#step-0--live-session-check-every-scope), ProducePlan still writes the plan + report to `.dev_flow/audit/`, adds the plan's dashboard line and updates the framework map; those are derived artifacts, not source.)

## Relation to Other Phases

| Phase | How audit uses it |
|-------|-------------------|
| [status](status.md) | Reuses the read protocol, regeneration procedure, and archive flow. `status` reports drift; `audit` resolves it. |
| [rule](rule.md) | Catalogue edits and reflection-derived rules follow the rule phase's category/severity model and index format. |
| [skill](skill.md) | Skill index reconciliation, dedupe, and reflection-derived skills follow the skill phase's non-triviality filter and index chain. |
| [Project Tools](../references/project-tools.md) | Step 7g (scope `tools`) is where tools are verified and bound; the procedure lives in the reference, the step runs it. |
| [cache](../references/cache.md) | Step 7d reconciles the resource cache index ↔ disk and flags unreferenced/stale entries, and lists the temporary leftovers of closed sessions and unclosed tasks — removed only on the developer's word; the cache index is data (carries `source`), never regenerated. |
| [propagate](propagate.md) | When reconciliation reveals docs and code disagree, route the doc fix through propagate. Step 7c runs its drift detection algorithm as part of the sweep. |
| [research](research.md) | The proposed closing route for expired open-decision triggers whose missing information is researchable, and for stale spikes. The `code` scope borrows its cost gate for large/deep runs and its perspective-panel shape for the parallel lens fan-out + single-writer consolidation. |
| [review](review.md) | The `docs` scope (Step 7e) reconciles in bulk what review enforces per-change — Document Index Maintenance and Deprecation hygiene; review checks them on each change, audit periodically across the whole `docs/` set. The `code` scope (Step 9) reuses review's check catalogue as lenses (the Security check → the `security` lens) and review itself as a back-half execution stage. |
| [onboard](onboard.md) | The `code` scope shares onboard's bottom-up layered module walk — both call the single [Shared Bottom-Up Analysis](../references/code-audit.md#shared-bottom-up-analysis); onboard consumes it to *generate* docs, a lens to *audit* against them. |
| [test](testing.md) | Step 7h deletes what [Test Economy](../references/test-economy.md) does not keep: trivial agent-created tests. |
| [implement](implement.md) / [verify](verify.md) | The back half of the `code` scope: the refactoring plan it produces is *executed* by the standard implement → review → verify → commit pipeline (audit hands off at the Plan→Code gate and changes no code itself). |
