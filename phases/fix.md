# Phase: Fix — Bug Investigation and Resolution

## Contents

- [Purpose](#purpose) — Streamlined investigate → plan → implement → verify path for bugs that need no new concept or spec
- [Command](#command) — `/dev-flow fix <problem description>` syntax (freeform, any language) with example invocations
- [Role Responsible](#role-responsible) — The Implementer role used for the implementation step
- [Start Checklist](#start-checklist) — Role-style key of the step, the evidence in hand, fix vs the full pipeline, the run map before `fix:verify`
- [Procedure](#procedure) — Steps 0–6: skills/ticket check, analyze (confidence gate), plan + design sign-off, implement, verify, docs, reflect
- [End Checklist](#end-checklist) — the exit checks of each key, walked at the end of its steps
- [Diagnosis (optional)](#diagnosis-optional) — When the confidence gate fails: cost gate options A/B/C, the diagnosis loop, missing-seam finding, delegation, artifacts
- [Interview Mode in Fix](#interview-mode-in-fix) — Root-cause and fix-strategy forks, sanctioned stop-gap, where decisions are recorded, advisory checks, spotted findings
- [Rule Detection](#rule-detection) — Trigger words per language, severity mapping (must/should/prefer), examples, merge into an existing rule, no duplicates
- [When NOT to Use Fix](#when-not-to-use-fix) — Routes to the full pipeline: new feature, contract/data-structure change, architectural change
- [Relation to Other Phases](#relation-to-other-phases) — Step 5 docs sync, rule suggestion, task-file/dashboard touch rule and fresh task file for a standalone fix

## Purpose

Investigate a reported problem, plan the fix, implement it, and verify the result. Unlike the full concept-spec-plan pipeline, `fix` is a streamlined path for bug fixes and corrections that do not require new concepts or specifications.

## Command

```
/dev-flow fix <problem description>
```

The description is freeform, in any language. It can be a bug report, error message, user-visible symptom, or a reference to a specific class/method.

### Examples

```
/dev-flow fix Падає NPE при відкритті файлу без розширення
/dev-flow fix Upload progress bar freezes at 99% on slow connections
/dev-flow fix UserService не оновлює кеш після зміни профілю
/dev-flow fix ClassCastException in EventHandler.onInit when payload is null
```

## Role Responsible

This phase is handled by **Implementer**: [roles/implementer.ai.md](../roles/implementer.ai.md) for the implementation step; analysis and planning stay with the orchestrating agent. A delegated implementation step: the brief carries `Skill root: <absolute path of the skill>` and `Read first: roles/implementer.ai.md` ([Delegation for Focus → How](../references/delegation.md#how)).

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Role-style key** — the key of the step: `fix:analysis` for Steps 0–2, `fix:implement` for Step 3, `fix:verify` for Steps 4–6; each change of key runs the Phase start checklist again ([Procedure](#procedure))
- [ ] **Evidence in hand** — the evidence: a description, screenshot, stack trace, or error message ([Step 1](#step-1-analyze))
- [ ] **Fix, not the full pipeline** — none of the cases of When NOT to Use Fix holds, or the route it names ([When NOT to Use Fix](#when-not-to-use-fix))
- [ ] **Run map (`fix:verify`)** — `.dev_flow/skills/build/run-map.md`, read before the first build or test run of a phase: its commands for the touched modules and the `outside` rows of every module whose tests the phase runs, or `absent` ([Run Economy → Run map](../references/run-economy.md#run-map))

## Procedure

**Role style.** Steps 0–2 run under the key `fix:analysis`, Step 3 under `fix:implement`, Steps 4–6 under `fix:verify` ([phase → style map](../references/role-styles.md#phase--style-map)); the `Role style` row is rewritten at each change of key.

### Step 0: Check skills and roles

Before analyzing, MUST read `.dev_flow/skills/_index.yaml` and load any skill for the bug's technology area (networking, storage, UI, event bus, …) — their "Pitfalls" often explain the bug. If research is needed, save results to `.dev_flow/skills/` after the fix. See [skill phase](skill.md).

If you'll delegate the diagnosis loop or verification (see the **Delegation** note below) to a subagent, also check `.dev_flow/roles/_index.yaml` and reuse a fitting role rather than re-deriving one. See [Roles](../references/roles.md).

**Ticket check.** If the problem report **explicitly** names a tracker ticket (a `--ticket PROJ-123` flag, a tracker word + key, or a ticket URL), run [Ticket Tracker Integration](../references/ticket-tracker.md) — discover the integration, pull the ticket for the real symptom/context, and link it in the task file (`Ticket:`). A bare `KEY-123`-looking token does not activate it.

### Step 1: Analyze

1. **Understand the symptom** — parse the problem description. Capture the [Task Intent](../references/task-intent.md) alongside it: the **expected behavior** the user actually wants (the fix's expected result), not just the symptom to silence — record it in the task file's `## Intent`. A fix that removes the symptom but not the user's problem is not done.
2. **Locate the code** — search the text or read the relevant files to find the area of the codebase where the problem likely originates.
3. **Confirm the cause from the evidence** — `fix` is normally invoked with evidence already in hand (a description, screenshot, stack trace, error message). Trace the execution path and check whether that evidence **corroborates** a specific located cause (does the stack / screenshot line up with the code site?). The goal here is confirmation from what you already have — not reproduction.
4. **Identify root cause** — distinguish root cause from symptoms. If the root cause is unclear, list hypotheses ranked by probability. If two or more hypotheses are *materially different* — they lead to different fixes — and the developer likely holds the deciding context, surface them as marked options instead of betting on the top-ranked one (see [Interview Mode in Fix](#interview-mode-in-fix)).
5. **Find every caller** — grep every caller of the function the fix changes ([Symbol reach](../references/impact.md#symbol-reach)). A defect in a shared function is fixed once, in that function — not per caller and not only in the path the report named.
6. **Check related code** — look for the same pattern elsewhere that may have the same bug (if it's a pattern-level issue, not a one-off).

**Confidence gate — diagnose only when you must.** After analysis:
- **Confident, located cause** corroborated by the provided evidence → go straight to Step 2. Do **not** reproduce or build a feedback loop — the evidence already establishes the bug. (Correctness is still confirmed at Step 4 Verify.)
- **No confident cause** — you cannot locate it, cannot tell a real bug from expected behavior, or several causes stay equally plausible → enter the optional [Diagnosis](#diagnosis-optional) sub-step.

### Step 2: Plan the fix

1. **Describe the root cause** — one paragraph explaining what goes wrong and why.
2. **Propose the fix** — list specific changes (files, methods, what changes and why). If the same root cause admits *materially different* strategies — a quick **band-aid**, a **structural** fix, a **workaround** — with different long-term cost, the owner test settles it: a fork of the decision zone is surfaced as marked options with a recommendation, any other is recorded by the executor — never a single silent pick (see [Interview Mode in Fix](#interview-mode-in-fix)).
3. **Assess impact** — note if the fix touches shared code that other features depend on; the callers found in Step 1 are its reach.
4. **Check rules (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml` and load rules for the code you'll change; the fix MUST comply (`must` = blocks).
5. **Present to user** — show the analysis, the fix option(s), the decision zone and the executor's decisions and revisions, one line each with owner and level ([Decision Levels → The design sign-off lines](../references/decision-levels.md#the-design-sign-off-lines)), the files the fix will touch (with no repository: the [repository recommendation](../references/recovery-points.md#repository-recommendation), or its recorded answer when it was made before), the project stage, and the [proportionality block](../references/proportionate-caution.md#proportionality-block); a developer's decision among the options, and a record whose `Flaw` line awaits re-confirmation, is asked in the dialog of [Interview Mode → Ask](../references/interview-mode.md#4-ask--and-how-to-ask). Wait for approval (or the developer's chosen/composed option) before proceeding to implementation. This is the fix route's design sign-off ([SKILL.md → Developer Checkpoints](../SKILL.md#developer-checkpoints)).

### Step 3: Implement

1. Apply the fix following the approved plan; before the first operation on each existing file, its [recovery point](../references/recovery-points.md#recovery-point) ([implement → Recovery check](implement.md#gate-check-plan---code)).
2. Comply with `.dev_flow/rules/` (`must` = blocks), and write code by the [secure-coding baseline](../references/security-scope.md#secure-coding-baseline); a security fix never removes, disables or narrows a function the request, the developer, a spec contract or a project rule names; when only a restriction would protect, the developer decides ([Protect, never restrict](../references/security-scope.md#protect-never-restrict)).
3. If the fix reveals a pattern-level issue, fix all occurrences found in Step 1.
4. Add comments referencing the problem only if the fix is non-obvious.
5. **Auto-extract rules** — if the problem description contains an explicit directive (see Rule Detection below), add or update the corresponding rule in `.dev_flow/rules/` using the [rule phase](rule.md) procedure. Report the added rule in the result.

### Step 4: Verify

Verify runs on **every** fix — including the fast path that skipped Diagnosis. A confident cause is not proof the fix is correct; build/test/observe must still confirm it. Where no automated test exists (e.g. a UI symptom), "observe" can be a cheap re-check — re-run and confirm the symptom is gone (an adb screenshot, a log line).

1. **Build** — build the narrowest scope and the cheapest variant that answer the question, usually the compile or debug build of the touched module, incremental, with the commands of the run map. A build its run record answers is not run again; each run writes its record — its output directed into the key's run directory, its by-products removed in the step that writes the record ([Run directory](../references/run-economy.md#run-directory)). See [Run Economy](../references/run-economy.md).

2. **Test** — if applicable tests exist, run the [task test set](../references/test-economy.md#task-test-set) once with the project's test runner and explicit test paths (e.g., `pytest tests/test_x.py`, `go test ./pkg/x`, `cargo test x`) or the run map's recipe for a runner that takes no test paths — never the full suite without the developer's request, not a test its [run record](../references/run-economy.md#reuse) answers, and a heavy test only on the developer's go ([Heavy runs](../references/run-economy.md#heavy-runs)); a `Test set:` line names the set before the run, narrow under a runner that takes no test paths too ([When the runner takes no test paths](../references/test-economy.md#when-the-runner-takes-no-test-paths)); a test the run map's `outside` column lists runs after its check, and its known failure is cited, not fixed ([A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)); gates around the run: [Code -> Test](testing.md#gate-check-code---test), [Test -> Review](testing.md#gate-check-test---review). Keep a regression test only as [Test Economy](../references/test-economy.md#regression-test-after-a-fix) says: permanent for a bug in `complex` logic, a cause the diagnosis loop found, or a bug a `keep` criterion or a project rule covers; otherwise temporary. A regression test waits on no real time ([Time in a test](../references/test-economy.md#time-in-a-test)).

3. **Review the diff** — re-read all changed files to check for regressions, missed edge cases, or rule violations. If a Diagnosis sub-step added `[DEBUG-xxxx]` instrumentation or a throwaway harness, remove it now — one `grep` on the tag — and confirm none survives. Delete in-tree temporary tests too. Then run once the checks the fast variant turned off (lint, static analysis) on the touched modules, after this last code edit ([Run Economy → Fast variant](../references/run-economy.md#fast-variant)). Then, for a change of code or of the map, the dependency check by [Architecture Check → Run on a change](../references/architecture-check.md#run-on-a-change), each of its lines taken to the exit its table names. Then the full or release build once, under [When the full build runs](../references/run-economy.md#when-the-full-build-runs) — otherwise CI as its place or, with no CI, `unobserved` with its reason.

4. **Report result** — summarize to the user:
   - Root cause (one sentence)
   - What was changed (files and methods)
   - Verification result (build/test status; the run records reused; the checks the fast variant turned off and where they ran; the full or release build — run, CI, or `unobserved`; the local switches turned on; each heavy run — run on the go, run by the developer, skipped (`unobserved`), or not started under `Autonomy: full` (`unobserved`, with its steps for the developer) — [Run Economy](../references/run-economy.md))
   - Intent verdict — outcome vs the recorded expected behavior: `met / partially met / diverged (+why)` ([Task Intent](../references/task-intent.md))
   - Any remaining concerns or follow-up items

### Step 5: Check documentation impact

After the fix is verified and before the pre-commit review, run the [docs sync](propagate.md#docs-sync-at-task-end) over the fix's change — every needed update is applied now, without asking, never flagged for the developer to decide:

1. **Specifications** — does the fix change behavior described in any `*.sp.md`? (e.g., different error handling, changed contract, new edge case).
2. **Concepts** — does the fix affect architectural assumptions in any `*.concept.md`? (rare for bug fixes, but possible if the root cause reveals a design flaw).
3. **Plans** — does the fix invalidate or complete tasks in any `*.plan.md`?
4. **Service files** — `docs/_index.md`, `docs/_glossary.md`, `docs/_framework.md`: created or updated by the sync's items 4–6.
5. **Tests** — do existing tests need updating? A new permanent test needs a keep reason and a `Keep-Test` trailer ([Test Economy](../references/test-economy.md#keep-reasons)).
6. **Rules** — does the fix expose a missing rule? (already covered in Step 3 Rule Detection).

Add the sync's `Docs sync:` line to the result report.

When root-cause analysis shows the **document itself is defective** — the spec is ambiguous or contradicts reality, not merely lagging behind the fix — do not patch it silently as "impact": follow [Upstream Escalation](../references/escalation.md) (surface the correction or fork to the developer, update the owning document, re-pass its gate).

### Step 6: Reflect — harvest the lesson

A fix is the highest-yield **rule auto-discovery** moment: a bug just proved a gap. At the close of the fix (the [Transition Checkpoint](../references/experience-capture.md)), harvest what the root cause taught so the same bug *class* is prevented next time:

- **Rule from a violated invariant.** If the root cause was a violated invariant or convention with no matching rule in `.dev_flow/rules/` — write the rule automatically (default `should`), even when the problem text carried no explicit directive; a `mechanical` class goes to a `check` tool instead, a `mixed` one to both ([Checkability rung](../references/experience-capture.md#checkability-rung)); a case of a named principle carries its `Derives from` link ([Knowledge Scaling → Principles](../references/knowledge-scaling.md#principles)). (That explicit-directive path is Step 3's [Rule Detection](#rule-detection); this one fires on what the *analysis* revealed.) See [Project Rules → Auto-discovery](../references/conventions.md#project-rules).
- **Skill from a non-obvious diagnosis.** If diagnosis produced broadly-useful, non-trivial knowledge — a stack-specific pitfall, a debugging technique that paid off — write/update a skill through the [skill phase](skill.md) non-triviality filter — never a fact about the developer or the machine, which belongs to `.dev_flow/profile/` under its consent regime ([Adaptation Profile](../references/adaptation-profile.md)).
- **Tool to keep.** A script written in the session workspace that you judge worth reusing — and, as a must-consider, a deterministic check or operation hand-rolled in this and at least one earlier task, or hand-rolled wrong — is [promoted](../references/project-tools.md#promote) to a project tool: header contract, real acceptance samples, your own run of every sample; it stays `unverified` until the audit tools step verifies it. A covering tool you did not use is recorded as a bypass with its reason ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)).
- **Pointer or access from friction.** A cause the [Delay watch](../references/delivery-focus.md#delay-watch) recorded — the agent's own or a delegate's `Friction:` item — becomes a lesson by its step 3: a `pointer` for a file or fact found late, an `access` proposal for information no channel reached, a run-map line or an `improvement` for a wide or slow run ([Run Economy](../references/run-economy.md#process-improvement)), its owner's route or an `improvement` for its owner for a workaround ([Experience Capture → Defects of what the work uses](../references/experience-capture.md#defects-of-what-the-work-uses)).
- **Run map.** Update `.dev_flow/skills/build/run-map.md` by [Run Economy → Run map](../references/run-economy.md#run-map): absent → write it from the commands this task ran; a narrower or faster command, the first one for a module, a recipe that narrows a runner that takes no test paths, a heavy test or scenario the task met, a test whose outside cause the task measured, a newer duration; a command that fails on the current tree fixed or removed.
- **Sweep question from a spec escalation.** A gap escalated to a specification in the closing segment is routed by the sweep questions its Activity entry names ([Sweep gaps](../references/experience-capture.md#sweep-gaps)): a question of the six → `none`; a project rule → `recurred` on the rule's ledger entry, `ref` the task file, once per rule per task; `no sweep question` → `rule`, a new sweep question in the category `spec-sweep`. Any other escalation to a specification — an ambiguity, a wrong value, a change of a published contract — carries no sweep name and goes through the [owner menu](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates) like any lesson.
- **Observation for a covered lesson.** A lesson an existing rule, skill, or tool already covers is not dropped: when its problem class recurred or the artifact was breached, append a `recurred` observation to that artifact's ledger entry (a hand-rolled check a covering tool covers: a [bypass](../references/project-tools.md#use-accounting) instead, unless one is already recorded for this check — by a failed run or an earlier rung — never a second); when the artifact fired on its sanctioned path and left a non-model by-product, append `exercised`; an `owner_kind: rule` entry that received a `recurred` in this task and now has two or more `recurred` dated after its newest `answered` (all of them while it has none) is named in the phase report, once per rule per task (`Remedy not holding`) ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)).

**Auto-apply, no permission prompt** — written through the structural rule/skill/tool gate; **never auto-write a `must`**, and route a would-be `must` or a contradiction with an existing rule to an [independent clean-context review](../references/delegation.md) first. Every write is visible in the commit diff. Then distill the segment, demote the raw diagnosis turns, and promote durable parts to the fix's task file. See **[Experience Capture](../references/experience-capture.md)**. (For a code-only fix, the auto-written rule and any open decision are recorded as in [Interview Mode in Fix](#interview-mode-in-fix).)

**Commit sign-off.** Before `git commit`: changed files by repository of the task, the `Docs sync:` line when the project repository ignores `docs/`, the `Map:` lines of a change that altered the map's layers or accepted a ring, review verdict with open advisories, intent verdict (+ pending outcome check), the proportionality block, the `access` needs and `improvement` proposals the harvest made, the open records the first external exposure lists when the `Stage` row became `production` after the design sign-off, unpushed commits by repository; "Ready to commit?"; at the commit that completes the work, offer the push as its own question ([Git Workflow Integration](../references/git-workflow.md#commit-rules) rule 6); wait ([SKILL.md → Developer Checkpoints](../SKILL.md#developer-checkpoints)). On the yes at the task's last commit: [close the task](status.md#on-task-completion) before `git commit`. The commit message carries one `Keep-Test` trailer per new permanent test ([Test Economy](../references/test-economy.md#keep-reasons)).

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2; a key's items at the end of its steps ([Keys](../references/work-list.md#reopen-keys-and-a-nested-phase)):

### fix:analysis

- [ ] **Intent** — the expected behavior recorded in the task file's `## Intent` → the line ([Step 1](#step-1-analyze) item 1)

### fix:implement

- [ ] **Every occurrence** — a pattern-level issue fixed at every occurrence Step 1 found → the places, `—` for a one-off ([Step 3](#step-3-implement) item 3)
- [ ] **Auto-extracted rule** — the rule added or updated from an explicit directive, named in the result → the rule id, `—` when none ([Step 3](#step-3-implement) item 5)

### fix:verify

- [ ] **Diff re-read and cleanup** — changed files re-read; debug instrumentation, throwaway harnesses and in-tree temporary tests removed; the checks the fast variant turned off, run once after the last code edit; the dependency check → what was removed, the checks with their result, each line of the dependency check with its exit or why it did not run ([Step 4](#step-4-verify) item 3)
- [ ] **Docs sync** — the docs sync over the fix's change, its `Docs sync:` line in the result report → the line ([Step 5](#step-5-check-documentation-impact))

## Diagnosis (optional)

An optional sub-step of **Step 1**, entered only when the confidence gate fails — you have no confident, evidence-corroborated cause. Skipping is the default; *entering* is the justified choice.

**Before diagnosing — get context and a plan.** Do not start reproducing blindly. First gather the context the diagnosis needs. When the symptom involves something the project did not write — a library, a tool, a platform, a service, a format — that context takes in, after what the project holds and before any probe, its official documentation, for the version in use, and reports of the same symptom or error text; a cause named there is a hypothesis to check against this project's evidence ([research → Step 2](research.md#step-2-investigate-delegated), Order of sources). Then decide *how* you will obtain a pass/fail signal and roughly what it will cost, and apply the cost gate.

**Cost gate (surface as a decision — [Interview Mode](../references/interview-mode.md)).** When a reliable signal is expensive or uncertain to build, present the options instead of silently sinking tokens into reproduction:
- `A` — **Diagnose (Recommended when feasible)** — run the loop below; when a signal is cheap to build.
- `B` — **Fix on the best hypothesis** and rely on Step 4 Verify — when reproduction is clearly costlier than the fix and the top hypothesis is well-supported.
- `C` — **Request an artifact** from the developer — repro steps, a HAR/log/crash dump, a timestamped screen recording, or environment access — rather than reconstructing it. (For a manual/UI repro, a structured human-in-the-loop script keeps the signal usable.)

**The diagnosis loop (path A):**
1. **Build a feedback loop** — a fast, deterministic pass/fail signal for the bug. It need **not** be a unit test: a failing test, a CLI/curl diff, a replayed trace, a throwaway harness, or — where a human must act — an adb/live check are all valid.
2. **Reproduce** — run the loop; confirm it shows the **user's** symptom, not a nearby one (wrong bug → wrong fix). A heavy reproduction (a kind `data`, `memory`, `cpu` or `quota`) runs only on the developer's go ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)). A known failure of a test the run map's `outside` column lists is not reproduced: cite the column's record — unless the task's request is that test or the record its row names: then its failure is diagnosed like any other ([Run Economy → A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)). For flaky bugs, raise the reproduction *rate* until it is debuggable rather than chasing a clean repro.
3. **Falsifiable hypotheses** — 3–5, ranked, each stating a prediction ("if X is the cause, changing Y makes it disappear"). A hypothesis with no prediction is sharpened or dropped. Show the ranked list to the developer when they hold deciding context (a cheap checkpoint); proceed on your ranking if they are away.
4. **Instrument** — one variable at a time; debugger / REPL over logs, logs over "log everything and grep". Tag every temporary log with a unique prefix (`[DEBUG-a4f2]`) so cleanup is a single `grep` (removed at Step 4). For performance regressions, measure first (baseline / profiler), then fix.

**No correct test seam is itself a finding.** If the bug cannot be locked down because the code has no seam exercising the real bug pattern (tangled callers, hidden coupling), do not fake it with a shallow test that gives false confidence — **record the missing seam** as a finding and route it upward (Step 5 → a `*.concept.md` note or a rule), the same way an architectural decision would be surfaced.

**Delegation.** The diagnosis loop (reproduce, instrument, parse output) and the build/test in Step 4 are the noisy work that erodes focus — delegate either to a subagent and keep the *fix decision* in the main context. The brief carries `Skill root: <absolute path of the skill>` and `Read first: roles/tester.ai.md`. See **[Delegation for Focus](../references/delegation.md)**.

**Diagnosis artifacts** (instrumented logs, repro dumps, screen captures) are the diagnosis material of their run: they lie in its run directory under the workspace root, stay while the failure is diagnosed, and go with the next run of the key or with the decision not to fix it ([Run Economy → Run directory](../references/run-economy.md#run-directory)); one taken outside a run lies in the task's directory and goes at the stage boundary once the fix is confirmed. Promote to `.dev_flow/cache/` only what stays valuable past the fix (e.g. a HAR or recording a document references). See [Resource Cache](../references/cache.md).

## Interview Mode in Fix

A bug fix hides forks that are easy to resolve silently and expensive to get wrong. When one of them is *material* — the options lead to genuinely different code or different long-term cost — do **not** pick one quietly. Its owner comes from the [owner test](../references/decision-levels.md#owner-test): a fork whose level is in the decision zone is surfaced with marked options (`A`/`B`/`C`) and a recommended answer, per [Interview Mode](../references/interview-mode.md); any other fork is the executor's, recorded `resolved (agent)` with its owner and level, without asking. Most bugs have one obvious fix, so the over-asking discipline applies hard here: trigger this only on a real fork.

- **Root cause (Step 1).** When several plausible causes lead to *different* fixes and the developer likely holds the deciding context ("does it happen only after re-login?"), present the ranked hypotheses as options and let them confirm — rather than betting on the top-ranked one. This asks for a fact only the developer holds, not for a decision, so the zone does not limit it.
- **Fix strategy (Step 2).** The same cause often admits a quick **band-aid**, a **structural** fix, and a **workaround**, with very different long-term cost. The fork's [level](../references/decision-levels.md#levels) decides: a strategy that changes a level of the zone is surfaced with a recommendation; one within the code is the executor's.

**The sanctioned stop-gap.** The Banned Phrases rule forbids silent "temporary" fixes — but sometimes you genuinely must ship a stop-gap *now* (prod is down). Interview Mode's **open decision with a resolution trigger** is exactly how: record the band-aid as the chosen action **and** the proper fix as OPEN with a concrete trigger ("resolve by #123 / next sprint").

**Where the decision is recorded** (a code fix usually has no design document of its own):
- Fix **changes a contract** → it propagates (Step 5) to the affected `*.sp.md` / `*.concept.md`; record the decision in that document's **Design Decisions** section.
- **Code-only** fix → record it, with its owner and level lines ([Decision Levels → The record](../references/decision-levels.md#the-record)), in the **fix report** (Step 4) and the fix's **task file** under `.dev_flow/tasks/`. An OPEN decision's resolution trigger MUST become a tracked item (a plan/backlog entry, a rule, or a Blocking Issue in the task context) so it cannot quietly expire.

**Verification economy.** Diagnosis widens fast. A comparison outside this fix and unasked for runs only on a signal, and a re-read of what is already in context needs an invalidator; a skipped check is written as `unobserved` with the absent fact, and a substantive remaining suspicion is filed as a `todo`. A signal you cannot compute is not a false one — run the check in full. See [Verification Economy](../references/verification-economy.md).

**Knowledge activation (per-burst).** Re-trigger the skill/rule gate at the moment of action — before each fix/diagnosis burst re-surface the applicable rules/skills (a relevant skill's pitfalls, the violated invariant's rule) with a pointer-only Pre-Action Marker. For a high-stakes change escalate to a deterministic tripwire or sampled cross-model verifier where the runtime allows; self-attestation is never the control. See [Application Enforcement](../references/application-enforcement.md).

**Reuse check (advisory).** If the fix adds a helper, validator, or constant, search for an existing one before creating it (the `docs/_framework.md` map, `.dev_flow/skills/`, a codebase symbol/behaviour search, the standard library and platform, then an already-installed dependency) — call an exact match, extend a near-match rather than fork it, escalate if reuse needs a contract change. See [Code Reuse](../references/code-reuse.md).

**Forecast check (advisory).** Forecast the consequences of the fix at *implement/fix altitude* — what else this change touches — and keep the free one-step check on the diagnosis loop (does the next probe/edit undo the last?). The gate is **strict**: expanding the fix's scope to speculative nearby improvements with no trigger defaults to `drop + record` (a backlog note), not into this fix — never a never-cut requirement ([Consequence Forecasting](../references/consequence-forecasting.md#the-yagni-gate)). Before the forecast, the [Needed now](../references/delivery-focus.md#needed-now) check: an item the task's goal does not need at the project stage is not built — it is recorded once with a stage trigger. See [Consequence Forecasting](../references/consequence-forecasting.md).

**Spotted-finding reflex.** Root-causing routinely surfaces a *separate, unrelated* finding — a defect or a problem, a remark, an idea, a variant of an optimization or of a refactoring — distinct from scope-creep of *this* fix (forecast → `drop+record`) and from a defective spec (→ [Upstream Escalation](../references/escalation.md)). If it names what to change and where, is out-of-scope here and deferrable, don't fold it in and don't lose it: file an agent-initiated [`todo`](todo.md) without a question to the developer (cheap subagent, or inline if trivial) and name the record in the message that ends the turn. If it is urgent, surface it now instead.

## Rule Detection

When the problem description contains an explicit coding directive — not just a bug symptom — automatically extract it as a project rule.

**Trigger words (any language):**

| Language | Prohibition | Recommendation | Preference |
|----------|-------------|----------------|------------|
| UK | "заборонено", "не можна", "ніколи" | "рекомендується", "слід", "потрібно" | "бажано", "краще", "пріоритетно" |
| EN | "forbidden", "never", "must not", "prohibited" | "should", "recommended", "required" | "prefer", "better to", "advisable" |

**Severity mapping:**
- Prohibition → `must`
- Recommendation → `should`
- Preference → `prefer`

**Examples:**

```
/dev-flow fix використовувати `IOException ignored` заборонено, завжди логувати через Log.w
→ Fix: знайти та виправити всі `catch (IOException ignored)`
→ Rule added: NoIgnoredException (must, error-handling)

/dev-flow fix бажано використовувати вбудовані колекційні методи замість ручних циклів для перетворення списків
→ Fix: замінити ручні цикли на стандартні map/filter/reduce
→ Rule added: PreferCollectionMethods (prefer, style) — merged with existing CollectionOperationsStyle
```

When the directive matches an existing rule semantically, update that rule instead of creating a duplicate.

## When NOT to Use Fix

Route to the full pipeline instead when:
- The "fix" is actually a new feature → `/dev-flow do <description>`
- The fix requires changing data structures or contracts → update spec first
- The fix requires architectural changes → concept → spec → plan → implement

## Relation to Other Phases

| Phase | Relation |
|-------|----------|
| [propagate](propagate.md) | **Step 5** runs its [docs sync](propagate.md#docs-sync-at-task-end) — the documents the fix reaches, `docs/_framework.md` included, updated without asking |
| [rule](rule.md) | If the fix reveals an undocumented pattern, suggest adding a rule |
| [status](status.md) | The fix does **NOT** touch any file under `.dev_flow/tasks/` or the dashboard `active_context.md` unless this agent is already a contributor on the task (it has its own Subtask block there). Running `/dev-flow fix` standalone → create a fresh task file and add yourself as the first contributor |
