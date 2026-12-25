# Phase: Subtask — Delegate a Secondary Task to a Subagent

## Contents

- [Purpose](#purpose) — Subagent as full participant with delegated rights; the context economy; one contributor model
- [Command](#command) — `/dev-flow subtask` syntax and example invocations
- [Role Responsible](#role-responsible) — SubtaskExecutor combined with the executed phase's base role and overlay
- [Delegation Shapes](#delegation-shapes) — focus vs task delegation table: writes, dialogue, report, rule of thumb
- [When to Use](#when-to-use) — side bugs, off-plan side tasks, context-heavy research, peripheral changes
- [When NOT to Use](#when-not-to-use) — main task, dialogue-heavy work, file conflicts (use todo), trivial tasks
- [Delegated Rights & Boundaries](#delegated-rights--boundaries) — code/task-file/skills rights, read-only phases prevail, no commits, scope narrowing
- [Talking to the Initiator](#talking-to-the-initiator) — what to escalate, Interview-Mode discipline, checkpoint dialogue default, the `note` early signal
- [Start Checklist](#start-checklist) — initiator: task delegation fits; subagent: watch duties, rights and boundaries of the executed phase
- [Procedure](#procedure) — Steps 1–5: pick phase (table), formulate brief (watch level), spawn (prompt template, run bounds, agent type, model), while it runs (watcher, continue or fresh), integrate
- [Full Report Contract](#full-report-contract) — required report sections: Result, Decisions, Changes, Verification, Open items, Materials
- [Parallel Subtasks](#parallel-subtasks) — launching independent subtasks together; disjoint source scopes
- [Output Style](#output-style) — task-description language for the subagent, chat register for the relayed report

## Purpose

Offload a secondary task to a subagent so the main conversation keeps its context and focus on the primary work. The subagent is a **full dev-flow participant with delegated rights**: the initiator hands it the task, a role, and context *hints* — the subagent assembles its own working context from there, executes the matching phase protocol end to end, talks to its initiator when a real decision needs one, and returns a **full report**.

The initiator does not pre-chew and the subagent does not dump: the brief is a few lines of pointers, the noisy assembly happens in the subagent's context, and what comes back is the condensed, complete result.

**One contributor model for everyone.** A task-delegated subagent follows the same [multi-contributor rules](status.md#collaboration-model-read-first) as any peer AI session: it owns its own Subtask block and its tagged entries, never rewrites others' content, uses targeted edits and read-before-write on shared files. The `/dev-flow subtask` command and the "Subtask block" in a task file are two ends of the same concept — the command spawns a contributor; the block is where that contributor's thread lives.

## Command

```
/dev-flow subtask <task description>
```

The description is freeform, in any language. It should clearly state what the subagent must accomplish. If the task maps to a dev-flow phase, name it explicitly (e.g., "fix ...", "write tests for ...", "research ...").

### Examples

```
/dev-flow subtask fix: NPE в UserService.getProfile() коли user.avatar == null
/dev-flow subtask fix: Upload progress bar freezes at 99% on slow connections — see src/upload/ProgressTracker.ts
/dev-flow subtask Напиши unit-тести для класу TokenBucket згідно зі специфікацією docs/rate_limiter.sp.md
/dev-flow subtask ask: які модулі будуть зачеплені, якщо замінити OldClient на NewClient?
/dev-flow subtask research how other projects implement retry backoff for gRPC — summarize top 3 approaches
/dev-flow subtask Зрефактори ініціалізацію логера в src/utils/logger.ts — винеси конфіг в окремий файл
```

## Role Responsible

This command is handled by **SubtaskExecutor**: [roles/subtask-executor.ai.md](../roles/subtask-executor.ai.md) — combined with the base role (and project overlay, if any) of the phase being executed.

## Delegation Shapes

Not every delegation is a subtask. The rights follow the shape:

| | **Focus delegation** | **Task delegation (this phase)** |
|--|---------------------|----------------------------------|
| What | One noisy step inside the initiator's own phase run (run tests, parse logs, wide search) | A self-contained secondary task (fix, research, tests, propagate, …) |
| Protocol | [Delegation for Focus](../references/delegation.md) | This phase |
| Context writes | None — stage artifacts under the brief's `Workspace:` directory, report paths | Own Subtask block + tagged entries, per the contributor rules |
| `.dev_flow/` writes (skills, cache, rules, tools) | Stage + report; the initiator persists | Directly, by executing the owning phase's protocol (its gates, filters, and index discipline) |
| Dialogue | None beyond the supervision channels of its watch level — returns a verdict | Escalates real questions to the initiator mid-task |
| Report | Conclusion, not the dump | Full report (below) — complete in coverage, conclusion in style |

Rule of thumb: the moment delegated work outgrows one exchange — multi-step, may pause on a question, produces durable artifacts — it is a **task delegation** and the subagent joins as a contributor. A one-shot mechanical step stays focus delegation and never touches `.dev_flow/`.

## When to Use

- A bug or small defect is noticed during work on a different task (concept, spec, plan) and can be fixed without blocking the main flow
- A side task appears during implementation that is **not** part of the current plan phase
- You need research or analysis that would consume significant context
- A peripheral change (tests, docs, config, refactoring) can be described by a goal and a few pointers
- The result is needed to continue the main task, but the *process* of getting it is not

## When NOT to Use

- The task **is** the main task — just do it directly
- The task is mostly a conversation with the developer — escalation can relay single decisions, but work that is all dialogue belongs in the main context
- The task modifies the same files the main context is actively editing (conflict risk) — if it is a fix to run *after* the current task, capture it as a `queued` follow-up via [todo](todo.md) instead of delegating it
- The task is trivial (< 2 minutes of work) — the overhead of delegation is not worth it

## Delegated Rights & Boundaries

A task-delegated subagent has the **same functional rights as the initiating agent**, bounded by the same protocols — not by blanket bans:

- **Code, tests, docs** — full read/write within the brief's scope, following the executed phase's gates. Running the skills/rules/cache checks is the *subagent's own* job, not the initiator's.
- **Task context** — joins the initiator's task file as a **Contributor**: adds itself to the header's `Contributors`, adds its own `### Subtask:` block, keeps it current, appends Coordination Notes and tagged entries in shared sections. Dashboard/catalog rows — targeted edits at phase boundaries, per the [rules for all phases](../SKILL.md#rules-for-all-phases). Do not create a separate task file — the subtask lives in the calling task. A read-only subtask skips the join (next bullet).
- **Phase constraints prevail over delegated rights.** A read-only phase keeps its guarantees regardless of delegation — an `ask` subtask writes **nothing**, context files included. Likewise, a base role read in the executor seat contributes its craft (how to investigate, how to test); its *helper-position* constraints ("stage and report", "never write `.dev_flow/`") describe focus delegation and do **not** bind the phase executor. On any other genuine role conflict — ask the initiator (see [Roles](../references/roles.md)).
- **Skills / cache / rules / tools** — written directly by executing the owning phase's protocol: the [skill](skill.md) non-triviality filter, the [cache](../references/cache.md) worth-caching filter + entry-by-entry index discipline, the [rule](rule.md) severity model, promotion of a tool per [Project Tools](../references/project-tools.md#promote) (header contract, real samples, `unverified` until audit). Everything persisted is listed in the report.
- **Profile — read yes, consent no.** `.dev_flow/profile/` is read as part of the phase's gates, and an `environmental` fact observed in the run is recorded there — never before the store is verified git-ignored (a non-git project has nothing to verify and the write proceeds). Every `environmental` write carries its announcement into the report. A `sensitive` fact is **not** recorded and consent is **never** requested — the consent dialog needs the developer channel, which the subagent does not hold. Hand the observation to the initiator in the report and let it decide whether the occasion has come. A category recorded `declined` is never re-raised, in the report or anywhere else. See [Adaptation Profile](../references/adaptation-profile.md).
- **Secrets, privileged commands, channels.** A needed secret, a privileged or remote command, or a channel resource goes through the mechanisms of [Proportionate Caution](../references/proportionate-caution.md) and [Access Channels](../references/access-channels.md#roles), with the role the brief sets; what the subagent cannot run there goes to the initiator, with `argv`, target, reason, and impact for a command. Proportionality rows and created records go into the task file; a subtask that does not write it carries them in its report.
- **Commits — no.** Not a capability gap but the approval chain: commits require the developer's approval, and the developer channel lives with the main context. The subagent leaves the work commit-ready; the initiator runs the pre-commit review and asks the developer.
- **Scope narrowing** — the brief may still restrict files or areas; this is what keeps **parallel** subtasks from colliding. An explicit restriction in the brief overrides the defaults above. When the scope conflicts with the task — ask the initiator, don't guess.

## Talking to the Initiator

The subagent's escalation channel is its **initiator** — the developer channel stays with the main context:

- **Escalate what Interview Mode would surface:** a material fork (2+ viable, hard-to-reverse options) whose level is in the brief's decision zone — a fork outside it is yours, recorded `resolved (agent)` and listed in the report ([Decision Levels → Delegation links](../references/decision-levels.md#delegation-links)) — missing access, a scope conflict, or evidence that the brief's premise is wrong ([Upstream Escalation](../references/escalation.md) applies inside subtasks too).
- **Same discipline as [Interview Mode](../references/interview-mode.md):** exhaust your own context assembly first — anything answerable from code, docs, or indexes is homework, not a question. Batch independent questions; attach a recommended answer to each.
- **The initiator decides:** it answers a carried fork whose level is outside its own initiator zone and carries the rest up — the main agent to the developer ([Decision Levels → A carried fork](../references/decision-levels.md#a-carried-fork)) — or re-scopes the task.
- **Checkpoint dialogue is the default.** In most runtimes the end-of-turn report IS the channel: finish everything the question does not block, put the questions under the report's *Open items* (markered options + recommendation, Interview-Mode style); the initiator answers and **continues the same subagent** so its assembled context survives. Never stall mid-run waiting for an answer. Live mid-task dialogue is the exception, used when the harness supports it. A subagent with no continuation channel at all records open decisions exactly like a delegated subagent in Interview Mode — options, recommendation, resolution trigger.
- **Early signal.** At watch level `record` or `watched`, a wrong premise or a conflict that blocks the rest is also a `note` line in the progress record, which wakes a watching initiator; the run goes on with what it does not block ([Supervising a Delegate → Delegate duties](../references/supervision.md#delegate-duties)).

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Initiator — task delegation** — a task delegation by [Delegation Shapes](#delegation-shapes) and none of the cases of When NOT to Use; a fix to run *after* the current task → a `queued` follow-up via [todo](todo.md) ([When NOT to Use](#when-not-to-use))
- [ ] **Subagent — watch duties** — the watch level and run id of the brief's `Run:` line, with [Delegate duties](../references/supervision.md#delegate-duties), [Progress record](../references/supervision.md#progress-record) and [Inbox](../references/supervision.md#inbox) read before the first action; `none` without the line ([Step 3](#step-3-spawn-the-subagent))
- [ ] **Subagent — rights and boundaries** — the executed phase (a read-only phase's no-write constraints prevail), the brief's scope restrictions, no commit ([Delegated Rights & Boundaries](#delegated-rights--boundaries))

## Procedure

### Step 1: Determine the dev-flow phase

Analyze the task description to identify which dev-flow phase protocol the subagent should follow:

| Task pattern | Phase | Notes |
|-------------|-------|-------|
| Bug report, error, "fix" | `fix` | Full fix protocol: analyze → plan → implement → verify |
| "Write tests", "add tests" | `test` | Follow testing phase protocol |
| "Find out", "where is", "ask" — answerable from the codebase | `ask` | Read-only — the phase's no-write constraints prevail: no contributor join, report only |
| "Research", "investigate", "compare approaches" — needs external sources or experiments | `research` | Full research protocol incl. Step 4 persistence (skills + cache) |
| "Analyze repo X", "what to borrow from X" — a named *external* repository | `adopt` | Full adoption procedure incl. the writable-area boundary ([External Repo Adoption](../references/repo-adoption.md)) |
| "Refactor", "extract", "rename" | `implement` | Code changes following plan |
| "Update spec", "update docs" | `propagate` | Documentation updates |
| General / no clear phase | — | Freeform execution with scope boundaries |

The subagent executing a phase holds that phase's "main agent" duties — gates, verification steps, persistence, except the role style — it comes in the brief ([Role Styles → Subagents](../references/role-styles.md#subagents)). Helper roles it spawns inside its own run (a noisy test pass, a wide search) follow focus delegation, as anywhere else: before doing a recurring noisy step inline it checks `.dev_flow/roles/_index.yaml` for a matching specialist and **prefers it over an inline pass**, then treats that helper's conclusion as load-bearing — spot-checking the specific claim against primary evidence before acting on it, per [Delegation for Focus](../references/delegation.md).

### Step 2: Formulate the brief — keys, not content

The brief hands over pointers; the subagent assembles its own context:

1. **Task** — the goal and its done-criteria, in 1–3 sentences. Include the *why*: the initiating task's recorded intent (or the slice of it this subtask serves), so the subagent optimizes for the same goal as the initiator — see [Task Intent](../references/task-intent.md).
2. **Role(s)** — `roles/subtask-executor.ai.md` and the phase's base role; a project overlay listed in `.dev_flow/roles/_index.yaml` is added after the base role (see [Roles](../references/roles.md)). They go into the brief's `Read first:` line, separated by `; `. When the phase has a [role style](../references/role-styles.md#subagents), its `Role style:` line follows.
3. **Context hints** — the task file path (for the contributor join), relevant doc/spec traceable IDs, file paths, known constraints, applicable `.dev_flow/rules/` / `skills/` / `cache/` entries worth starting from. *Hints, not excerpts* — do not paste what the subagent can read itself.
4. **Scope** — only the genuine restrictions: parallel-conflict areas, forbidden targets, plus the standing boundary (no commits). Name the subagent's role when it needs an [access channel](../references/access-channels.md#roles); never `main`.
5. **Report expectations** — anything needed beyond the standard full report.
6. **Supervision** — the watch level by the run's type and complexity, and at `record` or `watched` the run id, reserved before the spawn, and the expected duration ([Supervising a Delegate → Watch levels](../references/supervision.md#watch-levels), [The brief](../references/supervision.md#the-brief)); the run bounds when the subagent will execute shell commands beyond a read-only search.

### Step 3: Spawn the subagent

Start the delegate with a brief structured as:

```
## Subtask
<task + done-criteria + the intent it serves (goal / expected result)>

## Role
Skill root: <absolute path to the dev-flow skill> — skill paths below are
relative to it; expand them yourself (your cwd is the project, not the skill).
Read first: roles/subtask-executor.ai.md; <phase role file path(s)>
Role style: <name> — before your first action read <card file> § <name>; work by it and name the style in your report
Run: <run id> · Watch: <record|watched> · Expected: <N>m
Progress: <root>/agents/<run id>.progress
Inbox: <root>/agents/<run id>.inbox
Duties: before your first action read references/supervision.md § Delegate duties, § Progress record and § Inbox; keep the duties of your watch level
Shell: <name>[ — <notes>]
Workspace: <absolute path> — write every file you create under it, direct your runs there and remove their by-products (references/run-economy.md § Run directory); remove nothing outside it, leave the directory itself
Cut limit: <N> <unit>
Alternatives: <kind> — `<means>` · works: <form>[ · differs: <scope>][; …] — use these in place of the default form; name in your report each better means you used that this line does not carry
Tool trust: <name> · <verdict> (<reason>)[; …][ — read-first, unfit: act as references/project-tools.md § A verdict handed in a brief says][ — key, once before the first run: `<command>` → <output>; the same → no trust check of your own, else references/project-tools.md § Trust check]
Recovery points: <path> · <point>[; …]
Decision zone: <level>[, <level>]… — <level>: <ground>[; <level>: <ground>]…
Follow the `<phase>` phase protocol (phases/<phase>.md). You are a full
dev-flow participant with delegated rights — see phases/subtask.md →
Delegated Rights & Boundaries. A base role's
helper-position constraints do not bind you as the phase executor; a read-only
phase's no-write constraints DO prevail.

## Context assembly (yours — do first)
- Join the task file as a Contributor (skip for read-only phases like `ask`; for `audit` — after its Step 0, and not at all when the run writes nothing):
  <.dev_flow/tasks/task_<ID>.md> — add yourself to `Contributors`, add your own
  `### Subtask:` block; never edit other contributors' content.
- Run the phase's own gates: .dev_flow/rules/, skills/, cache/, roles/ indexes and profile/,
  docs/_glossary.md, the docs named below.
- Read whatever else the task needs from the codebase — do not ask for what
  you can read.

## Context hints
<paths, traceable IDs, constraints — pointers, not excerpts>

## Scope
<genuine restrictions for this run; parallel-conflict areas>
- Do NOT commit — leave the work commit-ready; the initiator owns the approval chain.

## Run bounds
<the block from references/supervision.md → The brief>

## Communication
A material fork whose level is in the Decision zone line above, a hard-floor
question / missing access / wrong premise → escalate to me: markered options +
your recommendation and the fork's level, independent questions batched. A
material fork outside that zone is yours: decide it, record it `resolved (agent)`
and list it in your report. The default
channel is the checkpoint: finish what the question does not block, put the
questions under "Open items" in your report — I will answer and continue you.
Never stall mid-run waiting for an answer. A wrong premise or a conflict that
blocks the rest is also a `note` in your progress record.

## Report
Full report per phases/subtask.md → Full Report Contract. Raw output stays
under the Workspace directory, referenced by path.
<the read request from references/delegation.md → How>
<the friction line from references/delegation.md → How>
```

Omit the `Role style:` line when the phase has no style. Omit the `Run:`, `Progress:`, `Inbox:` and `Duties:` lines at watch level `none`, and the `## Run bounds` block when the subagent executes no shell commands beyond a read-only search; drop the `note` sentence at `none`. `<root>` is the initiator's workspace root ([Resource Cache → The root](../references/cache.md#the-root)), written out in full. Omit `Workspace:` only when the subagent can neither run a command nor write a file ([Delegation for Focus → How](../references/delegation.md#how)). Omit `Shell:` when the subagent runs no shell command, `Cut limit:` while the session knows no limit, `Alternatives:` when the profile records no better alternative, available to the subagent, for a kind of action its step will run, `Tool trust:` when the brief names no project tool to run, and `Recovery points:` when you made no recovery point for the files the subagent changes ([Delegation for Focus → How](../references/delegation.md#how)). The `Shell:` notes carry each profile entry about a command the step will run — its failing form and its `works:` form, in the entry's words, or its symptom alone when it has no `works:` ([Delegation for Focus → How](../references/delegation.md#how)). The lines and the block: [Supervising a Delegate → The brief](../references/supervision.md#the-brief).

Choose the delegate's permission class:
- **read-only delegate** — for `ask` (read-only search and analysis)
- **delegate that may write** — for everything that writes: `fix`, `implement`, `test`, `propagate`, `research`, freeform

**Pick the model to fit the task** by its nature, not a fixed name — fast/cheap for mechanical, narrow-output work; stronger when it needs judgment; when unsure, the stronger one. See **[Delegation for Focus](../references/delegation.md)**.

### Step 4: While it runs

At `watched`, start the subagent in the background, arm one watcher after the spawn and handle its events ([Supervising a Delegate → The watcher](../references/supervision.md#the-watcher), [Handling a watcher event](../references/supervision.md#handling-a-watcher-event)); a `stall` goes down [the stall ladder](../references/supervision.md#the-stall-ladder).

When the subagent escalates, answer with the same care as an Interview-Mode reply, by [Decision Levels → A carried fork](../references/decision-levels.md#a-carried-fork): a fork whose level is outside your own initiator zone you decide — pick a marker or amend — recorded `resolved (agent)` with your role as the owner; a hard-floor fork and a fork of your zone you carry up — the main agent to the developer through Interview Mode. Continue the same subagent rather than respawning — its assembled context is the asset — unless [Running a delegate](../references/delegation.md#running-a-delegate) says to start fresh.

The developer pauses the work → the running subagents are paused with it ([Pausing delegates](pause.md#pausing-delegates)); one that ended `paused` comes back at the resume ([Resume a paused task](pause.md#resume-a-paused-task)).

### Step 5: Receive the full report and integrate

1. Read the report; spot-check the changes it claims (diff, key files); hold each `resolved (agent)` decision of the report against your initiator zone — one at a level of that zone is a carried fork ([Decision Levels → A carried fork](../references/decision-levels.md#a-carried-fork)). Write each run record the report returns into your working memory `runs` ([Run Economy → Run record](../references/run-economy.md#run-record)); a claimed pass is checked against its record — `state` equals your snapshot, `log` shows the exit ([Reuse](../references/run-economy.md#reuse)).
2. The subagent has already updated **its own** Subtask block and any shared entries it owns — verify the task file reflects reality; do not rewrite the subagent's block. (A read-only subtask made no context writes — record its outcome yourself in step 3.)
3. Record the outcome in **your own** Subtask block / Shared Activity Log: `subtask completed (<phase>): <one line> — <key result>`.
4. Carry *Open items* into the main flow: answer, escalate to the developer, or convert to tracked items (backlog with trigger, Blocking Issue, DEC record). A todo record the subagent filed of its own accord, listed under *Changes*, goes into the message that ends your turn — into your own report when you are a subagent yourself ([todo → Step 5](todo.md#step-5-report)). A `Spotted:` item of the report — a finding the subagent did not file — is a finding of your own work from this step ([todo → Step 0](todo.md#step-0-delegation-check)). An item not answered in this step is an `open` item of your work list, a claim of the report still to check a `check` item ([Work List → Add](../references/work-list.md#add)); a participant keeps its own list in its own block.
5. Clear the delegate's files ([Delegation for Focus → How](../references/delegation.md#how)): take from its `Workspace:` directory what the work still needs — the result carrier a run record of step 1 names moves to the task's run directory and the record's `log` follows; write a place row with the ground `delegate` for each `Outside the workspace:` item not marked `removed`; remove the directory — unless the delegate is to be continued, then after its last report.
6. Write each `Friction:` item as an Activity line of your task, and name each `workaround` item to the developer in your next message and write it as a `report` item of your work list; a cut an item reports with the size the harness returned is kept as a cut the session has seen ([Round-Trip Economy → Volume](../references/round-trip-economy.md#volume)); no line after a run that ended `blocked` or `stopped`, wrapped up, went down a step of the stall ladder, passed its run bounds, named a fact or an access it lacked, or was the third run of the same kind in the task → continue the subagent once and ask for it ([Delay watch → A delegate's run](../references/delivery-focus.md#a-delegates-run)). Write each `Alternatives:` item the subagent did not record itself as an alternative entry of the profile and name it in your phase report ([Better Alternatives → Reaching the executor](../references/better-alternatives.md#reaching-the-executor)); an `absent` item becomes your proposal ([Better Alternatives → An absent alternative](../references/better-alternatives.md#an-absent-alternative)).
7. Continue the main task using the results.

## Full Report Contract

Complete in **coverage**, conclusion in **style** — every section present, raw material referenced by path, never inlined; a run its initiator paused returns the pause report in its place ([A delegate on pause](pause.md#a-delegate-on-pause)):

```
▶ <phase>[:<key>] · …  — the start line (`references/phase-start.md`, item 8), the first line
## Result        — outcome vs the task goal (met / partially / blocked + why)
## Decisions     — choices made (incl. DEC records added), escalations and answers
## Changes       — files created/modified: code, tests, docs; own Subtask block
                   (if joined); persisted skills/cache/rules entries (paths);
                   todo records filed (id, what it is, return trigger)
## Verification  — build / test / review status, per the phase's protocol,
                   with the run record of each build or test run
## Open items    — questions (markered options + recommendation), follow-ups, risks
## Materials     — paths under the brief's `Workspace:` directory to raw logs, dumps,
                   captures; at `record` / `watched` the line `Progress: <record path>`
Outside the workspace: <path> — <what wrote it>[ — removed]; …
                 — only when a command of yours wrote outside the `Workspace:` directory
Spotted: <what to change> — <where: file:line or section>[ — <why>]; …
                 — only for a finding outside the brief that you did not file as a todo
Alternatives: <kind> — `<means>` · works: <form> · in place of <default form>[ · differs: <scope>];
              <kind> — `<means>` · absent · gives: <gain> · needs: <install | authorize | enable>: <what>; …
                 — only for a better means used or found absent that the brief did not carry
Friction: <signal — cause; …> | none   — the last line
```

## Parallel Subtasks

Multiple subtasks can be spawned simultaneously when they are **independent**. Start them in one gathering round ([Round-Trip Economy](../references/round-trip-economy.md)).

Shared `.dev_flow/` files tolerate this by design. Source files do not — use the brief's **Scope** to give parallel subtasks disjoint file areas, and keep work that touches the initiator's active files out of delegation entirely.

Subtasks of a [batch](do.md#batch-of-tasks) hold no checkpoint and make no commit — the main agent holds the batch stops.

## Output Style

The subagent works in the **same language** as the task description; the relayed report follows the `chat` register of the main conversation. See [Output Styles](../references/output-styles.md) — the brief carries the register, as it carries the intent.
