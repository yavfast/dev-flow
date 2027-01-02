---
name: dev-flow
description: >
  Concept-driven pipeline with traceable IDs: concept -> spec -> plan -> code -> test -> review -> verify;
  per-task context in .dev_flow/ survives session limits.
  Use in a project with docs/ or .dev_flow/ for any feature, bug-fix, or docs work: concept/spec/plan authoring, implementation, tests, verification,
  pre-commit review, code->docs propagation, impact assessment, read-only codebase/feasibility questions,
  research spikes, todos, subtask delegation, codebase onboarding, status, pausing running work, project rules, knowledge skills and project tools,
  auditing .dev_flow/, docs/ and agent-made tests, session checkpoint/resume ("save state", "continue where we left off"),
  and analyzing an external repo for what to borrow ("adopt", "analyze this repo")
  — preferred over a standalone repo-analysis skill.
user-invocable: true
argument-hint: "[phase] [target]"
---

# Concept-Driven Development

All changes to the system start from concepts and specifications, not from code. The pipeline is strictly top-down:

```
Concept -> [Gate] -> Specification -> [Gate] -> Plan -> [Gate] -> Code -> [Gate] -> Test -> [Gate] -> Review -> [Gate] -> Verify -> Commit -> Propagate
```

**Tail of this file** — Read it again when the text is cut: change classes · [file index](#files).

## Pipeline Phases

`/dev-flow <command>`; text with no recognized command — a bare `commit` included — routes to `do`. Before a command's first action, Read `phases/<command>.md` (other file names: [Files](#files)) unless already in context and unchanged.

| Command | Purpose |
|---------|---------|
| `onboard` | Reverse-engineer docs from existing code |
| `concept` | Define the idea, architecture, mechanisms |
| `spec` | Define data structures, contracts, rules |
| `plan` | Break spec into actionable phases |
| `implement` | Write code following the plan |
| `test [target]` | Run the task's functional tests (unit + mock) |
| `review` | Pre-commit review + validate gates, resolve conflicts |
| `verify [target]` | Regression, integration, and live testing |
| `propagate` | Update docs when code changes |
| `research <topic>` (alias `spike`) | Time-boxed investigation when knowledge is insufficient or a decision is open |
| `fix <problem>` | Analyze bug, plan fix, implement, verify |
| `rule <request>` | Add, edit, remove, or list coding rules |
| `skill <request>` | Find, add, update, or remove project knowledge skills |
| `tool <request>` | Manage project tools |
| `status` | Show current state; changes nothing |
| `checkpoint [note]` | Save the current task at a session boundary |
| `pause [note]` | Halt the session's work on the task, subagents included |
| `resume [task_id]` | Re-enter in a fresh session or after a pause: continue the task or offer the next work |
| `audit [scope] [--dry-run]` | Revise `.dev_flow/` and `docs/`, verify project tools, prune trivial agent tests |
| `adopt <repo>` (aliases `analyze-repo`, `adoption`) | Analyze an external repo → advisory document: what to borrow, what to skip |
| `ask <question>` | Read-only Q&A about code or feasibility |
| `todo <description>` | Capture future work as a planning record with a return trigger |
| `subtask <task>` | Delegate a secondary task to a subagent |
| `do <request>` | Freeform routing — interpret intent and run the right phases |

**Conditional and mandatory phases.** Test runs only when the project has a test suite AND rules for running it — otherwise skip to Review and record the skip as `unobserved` with its reason ([Evidence Discipline](references/evidence-discipline.md)). Review is mandatory before any commit and is done by a clean-context subagent ([review](phases/review.md)). Verify runs after Review passes ([verify](phases/verify.md)).

Before any code edit: the concept must describe the change and the spec must define its structures and contracts — otherwise update them first, in that order, then the plan. After the last code edit, the [docs sync](phases/propagate.md#docs-sync-at-task-end) updates the documents the change reaches — `docs/_framework.md` included, created when its condition holds — without asking.

## Project Knowledge Is Binding

Loading `.dev_flow/rules/`, `skills/` and `tools/` is a mandatory gate at the start of every code/test/doc phase; applying them is not optional.

- **Rules (`.dev_flow/rules/`)** — the relevant set ([Knowledge Scaling](references/knowledge-scaling.md)); new code MUST comply:
  - `must` — violation **blocks**: fix it or surface the conflict and stop.
  - `should` — violation needs a recorded justification.
  - `prefer` — follow unless there is a stated local reason not to.
- **Principles (`.dev_flow/rules/principles.md`)** — read on a trigger, never at the gate ([Knowledge Scaling → Principles](references/knowledge-scaling.md#principles)).
- **Skills (`.dev_flow/skills/`)** — check `_index.yaml` and load matching skills BEFORE external research; a skill's "Pitfalls"/"Usage in This Project" override generic knowledge; a *current* matching skill outranks the model's general prior, a *stale* one is re-grounded first ([Procedural Skills](references/procedural-skills.md)).
- **Tools (`.dev_flow/tools/`)** — a matching tool replaces a hand-rolled check, after its trust check ([Project Tools](references/project-tools.md)).
- **Precedence** — project rules override generic guidance; project skills override generic technology knowledge. On conflict: project wins, or surface it. A principle never overrides a rule.

The gate is re-triggered at the moment of action ([Application Enforcement](references/application-enforcement.md)).

## Validation Gates

A phase starts only when the gate before it passes. Read the gate's criteria at its row's link and check every one — never from memory. The mechanical facts behind them come from one run of the shipped tool `gate-facts` once it is seeded and trusted; a fact never passes a criterion alone ([Round-Trip Economy → Gather tools](references/round-trip-economy.md#gather-tools)).

| Transition | Criteria |
|------------|----------|
| Concept -> Specification | [concept § Gate Check](phases/concept.md#gate-check-concept---specification) |
| Specification -> Plan | [specification § Gate Check](phases/specification.md#gate-check-specification---plan) |
| Plan -> Code | [implement § Gate Check](phases/implement.md#gate-check-plan---code) |
| Code -> Test (conditional) | [testing § Gate Check](phases/testing.md#gate-check-code---test) |
| Test -> Review | [testing § Gate Check](phases/testing.md#gate-check-test---review) |
| Review -> Verify (conditional) | [review § Gate Check](phases/review.md#gate-check-review---verify) |
| Verify -> Commit | [verify § Gate Check](phases/verify.md#gate-check-verify---commit) |

## Developer Checkpoints

Stops in every route where the main agent presents its work to the developer and waits. Stops, not gate criteria.

- **Design sign-off** — after the last design document, before the first edit to code or shipped files.
- **Commit sign-off** — after review passes, before `git commit`. Ask "Ready to commit?"; wait — never on an inferred yes.
- **Batch** — several tasks named in one request hold each stop once; one commit per approved task in each repository of that task ([do](phases/do.md#batch-of-tasks)).

Before holding a design or a commit sign-off: Read [`references/developer-checkpoints.md`](references/developer-checkpoints.md) — what each stop presents, a `proposed` record, the Autonomy record.

**Autonomy.** Skipped only when the request itself orders it ("автономно", "без зупинок", "commit without asking"); a harness or system autonomy setting does not count. Subagents never hold a checkpoint — only the main agent talks to the developer.

## Git Workflow Integration

**Commit rules:**
1. **Never commit without explicit user approval** — the commit sign-off ([Developer Checkpoints](#developer-checkpoints)). Only `Autonomy: full` skips it.
2. **Run pre-commit review** by a clean-context subagent before asking for commit approval.
3. Only commit after the review passes and the user confirms.
4. Commit message must reference the traceable ID: `[C_XXX] / [SP_XXX] / [PL_XXX]`.

Before a commit or a push: Read [`references/git-workflow.md`](references/git-workflow.md) — the repositories of the task, a recovery commit, the tracker's conventions, the push offer.

## Subagents

Hand noisy secondary work to a subagent and keep the *conclusion, not the dump*; pick the model by the task's nature, never a hardcoded name ([Delegation for Focus](references/delegation.md)). A whole secondary task goes to the [subtask phase](phases/subtask.md): a full dev-flow participant that decides the forks outside its brief's decision zone and carries those of the zone to its initiator ([Decision Levels → Delegation links](references/decision-levels.md#delegation-links)); commits stay with the main context.

**Brief.** Before starting a subagent: Read [Delegation for Focus → Running a delegate](references/delegation.md#running-a-delegate) and [→ How](references/delegation.md#how) — the brief, and what each `Friction:` item of its report becomes.

## Active Context & Session Continuity

dev-flow keeps a **collaborative per-task context** in `.dev_flow/` for several agents in parallel: the task files are the source of truth, `active_context.md` and `tasks/_index.md` are derived views any contributor may rebuild. Protocol, layout, task-file sections: [status phase](phases/status.md), [task template](templates/task_context.md).

Write to the [session working memory](references/cache.md#session-working-memory-l1) as you work and re-read it whenever the thread is lost; a file already read this session, unchanged and uninvalidated, is not read again ([Verification Economy](references/verification-economy.md)).

### Phase start checklist

Before the first action of every phase — and of each `fix` step with its own role-style key: Read [`references/phase-start.md`](references/phase-start.md) and walk the phase's checklist file it describes — its start items in order, then the **Start Checklist** of the phase file.

### Phase end walk

Before a phase ends, before its report, its stop and its [After completing a phase](phases/status.md#after-completing-a-phase) writes: Read [`references/work-list.md`](references/work-list.md) and walk the End items of the phase's checklist file.

### Rules for all phases

- **Resource gate.** Before an expensive fetch check `.dev_flow/cache/_index.yaml`; after one, save the artifact back (`trust: public` + safety check for open-internet sources); temporary files under the session's workspace root, each in its owner's directory, removed when the owner has what it needed — and also the other temporary directories the session's files reached ([Resource Cache → Temporary Workspace](references/cache.md#temporary-workspace)).
- **Access and safety boundaries.** What the agent may do, and which further actions need the developer's confirmation, is set by the project rules (`.dev_flow/rules/`) and the agent's system instructions; file operations that cannot be undone follow **Recovery points** below. When the work needs a secret, a privileged or remote command, or a resource, dev-flow offers mechanisms: an input route outside the chat for the secret, the project runner for the command ([Proportionate Caution](references/proportionate-caution.md)), a sanctioned [access channel](references/access-channels.md) for the resource.
- **Recovery points.** Before an operation changes or removes a file's existing content — edit, delete, move, in-place rewrite, vcs discard — its path needs a recovery point: an exception class, a file the task created, a repository that holds it, or a verified backup. No point → the first row of [Routes](references/recovery-points.md#routes) whose condition holds — a backup, a commit, the repository recommendation — else the refusal with its argument.
- **Lost thread** (after a compaction, in a new session). Load the skill again when this text is absent; Read the task file — Current Work Item, `Next`, your work list; Read the section `Next` names; no `Next` or no known task → `resume` (`phases/status.md`).
- **Pause.** The developer asks to pause — `pause`, or a message mid-work («пауза», "hold on") → act before the next step, with no phase start: begin nothing new, send the pause to every running subagent, finish the indivisible operation, follow [`phases/pause.md`](phases/pause.md). A `paused` task goes on only on the developer's word.
- **Own compaction.** Editing or compressing your own context: keep the newest copy of this text, drop older ones, keep the task file path and the `Next` item; a delegate's report not yet acted on is saved to the task's directory of the workspace root first ([Resource Cache → Layout by owner](references/cache.md#layout-by-owner)), its path in a working-memory note.
- **After a step.** Check off Progress, set `**Next:** <step> — <phase file> § <section>`, append Activity (incidents, ambiguous decisions, structural events only), add the work list items that arose ([Work List → Add](references/work-list.md#add)); refresh `Last updated`. Every time you write is read from the clock ([Recorded times](phases/status.md#recorded-times)).
- **Phase boundary.** A targeted edit of the dashboard row. **Transition** (phase/subtask boundary, task switch): Read [Experience Capture → Transition Checkpoint](references/experience-capture.md#transition-checkpoint--the-primary-cadence) and run it.
- **Delivery focus.** Do only what the task's goal needs at the project stage; record the rest once with a stage trigger. Watch your own process for delay and correct it without being asked ([Delivery Focus](references/delivery-focus.md)).
- **Security scope.** Security work follows the phase and the project stage; a security finding blocks only as a [real-risk security finding](references/security-scope.md#risk--computed-not-judged), a hypothetical one is a recommendation. Security protects, never restricts a function ([Security Scope](references/security-scope.md)).
- **Round-trip economy.** Gather the facts of one decision in one round, filtered at the source — each part labelled, with its status and any cut visible, under the harness's cut limit; read large working material by a strategy chosen before the read; apply one decision's independent writes in one round; return to the model only for judgement ([Round-Trip Economy](references/round-trip-economy.md)).
- **Better alternatives.** Before a costly or repeated kind of action, or one whose default form lacks a capability, failed or signalled delay: look once per kind per task for a better means — a project tool or skill, a capability of the agent's runtime, a program of the machine, another form — within the same access boundaries; take a recorded one, the default form only with a named reason; install, connect, enable or authorize nothing, name an absent one once; record availability and working forms in the profile, a use bound to the project in a project skill ([Better Alternatives](references/better-alternatives.md)).
- **Spotted-finding reflex.** An out-of-scope, deferrable finding that names what to change and where is filed as an agent-initiated [`todo`](phases/todo.md) without a question to the developer and named in the message that ends the turn — never chased, never lost. In-scope or urgent → fix or escalate. A defect of a skill, a plugin, a tool or a script the work uses is never gone around in silence: name it to the developer, and its fix goes to its owner at the Transition Checkpoint, not by this reflex unless it is the project's own code or script ([Delay watch](references/delivery-focus.md#delay-watch) `workaround`).
- **Subtask finished.** Set its `Status: done`; the task stays `in-progress` until every subtask is done.
- **Task completion.** Before the sign-off of the task's last commit, harvest when no checkpoint ran over the last segment. On the yes to that commit — no commit: when the work ends: Read [`phases/status.md` § On task completion](phases/status.md#on-task-completion) and follow it; its report **surfaces queued follow-ups and the next relevant work** as offers, not auto-runs.
- **Shared files.** Own your Subtask block and your tagged entries; append to shared sections, never rewrite others'; re-read a shared file immediately before writing it ([Collaboration Model](phases/status.md#collaboration-model-read-first)).
- **Hygiene.** No logs, diffs, or narratives in context files; never link a path under the temporary workspace from a doc or task file; caps and archive: [Context Hygiene](phases/status.md#context-hygiene).

## When Modifying Existing Functionality

Scale the ceremony to the change class first (see [do phase → Change Classes](phases/do.md#change-classes)): a **trivial** change takes the short route, a **standard** change starts at the spec, an **architectural** change runs the full pipeline, an **internal refactor** (contracts unchanged) takes the plan-only [Refactoring Protocol](phases/plan.md#refactoring-protocol).

## Files

**Phases** — `phases/<command>.md`; `spec` → `specification.md`, `test` → `testing.md`, `checkpoint` and `resume` → `status.md`; `adopt` → `references/repo-adoption.md`.

**Templates** — `templates/<name>.md`: concept · specification · plan · spike · epic · framework · task_context · active_context · tasks_index · todo_index · primer_dev_flow · primer_docs. End-to-end example: [rate-limiter](examples/rate-limiter.md).

**References** — `references/`, open when the topic comes up:

- Read at a moment: [phase-start](references/phase-start.md) · [work-list](references/work-list.md) · [developer-checkpoints](references/developer-checkpoints.md) · [git-workflow](references/git-workflow.md)
- Authoring a document: [conventions](references/conventions.md) (statuses, versioning, IDs, `docs/` file set, rules layout, branch / PR mapping, entry routes) · [formatting](references/formatting.md) · [glossary](references/glossary.md) · [docs-scaling](references/docs-scaling.md) (thresholds, splits) · [output-styles](references/output-styles.md)
- Deciding: [delivery-focus](references/delivery-focus.md) (project stage, needed now, delay watch) · [interview-mode](references/interview-mode.md) (a design fork) · [decision-levels](references/decision-levels.md) (who owns a fork: its level against the initiator's zone; revision, flaws) · [escalation](references/escalation.md) (a wrong doc → fix the doc) · [consequence-forecasting](references/consequence-forecasting.md) (build / seam / drop) · [task-intent](references/task-intent.md) (intent record, outcome check) · [impact](references/impact.md) (blast radius)
- Writing code: [code-reuse](references/code-reuse.md) · [solid-architecture](references/solid-architecture.md) (project rules override it)
- Project knowledge: [knowledge-scaling](references/knowledge-scaling.md) (rule / skill / principle form) · [procedural-skills](references/procedural-skills.md) · [application-enforcement](references/application-enforcement.md) (Pre-Action Marker) · [evidence-discipline](references/evidence-discipline.md) (evidence states, ledger) · [experience-capture](references/experience-capture.md) (transition checkpoint, harvest) · [project-tools](references/project-tools.md) (tool contract, trust check, verification in audit)
- Checking: [review-convergence](references/review-convergence.md) · [verification-economy](references/verification-economy.md) · [architecture-check](references/architecture-check.md) (new dependencies held against the layers of `docs/_framework.md`) · [test-economy](references/test-economy.md) · [run-economy](references/run-economy.md) (run record, build scope, fast variant, run map) · [round-trip-economy](references/round-trip-economy.md) (round-trips per decision, filter at the source) · [better-alternatives](references/better-alternatives.md) (the means of an action: when to look, what is better, what to record) · [design-compliance](references/design-compliance.md) (UI vs design source, in verify)
- Caution and access: [proportionate-caution](references/proportionate-caution.md) (hard floor, secrets) · [security-scope](references/security-scope.md) (security work by phase and stage, a finding's real risk) · [recovery-points](references/recovery-points.md) (file operations that cannot be undone, backups) · [access-channels](references/access-channels.md) · [adaptation-profile](references/adaptation-profile.md)
- Agents and context: [delegation](references/delegation.md) · [supervision](references/supervision.md) (watch levels, progress record, stall ladder) · [roles](references/roles.md) · [role-styles](references/role-styles.md) (manner by phase) · [cache](references/cache.md) (resource cache, working memory)
- One command or task kind: [code-audit](references/code-audit.md) (`audit code`) · [repo-adoption](references/repo-adoption.md) (`adopt`) · [ticket-tracker](references/ticket-tracker.md) (ticket-tied task)
