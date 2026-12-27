# Phase 7: Verify — Regression, Integration & Live Testing

## Contents

- [Purpose](#purpose) — what Verify covers beyond unit tests: regression, integration, live end-to-end checks
- [Delegation](#delegation) — run verification in a clean-context subagent; where run logs/screenshots go and what is promoted to cache
- [Command](#command) — `/dev-flow verify [target]` syntax and target examples (module, integration, live, regression)
- [Role Responsible](#role-responsible) — The Tester role, here at the regression/integration/live levels
- [Activation Condition](#activation-condition) — the triggers that activate the phase; skip recorded as `unobserved`, never clean
- [Verification Categories](#verification-categories) — levels 1–3 table (regression/integration/live), live-test kinds, design compliance check for UI
- [Start Checklist](#start-checklist) — activation, the plan phase's `Verify:` and the intent, safe testing, heavy runs, the run map
- [Context Loading](#context-loading) — skill/rule/profile gates for the verified area plus per-burst re-activation with Pre-Action Marker
- [Safe Testing Principle](#safe-testing-principle) — never damage user data: test accounts/entities, ask before real data, what counts as destructive
- [Verification Workflow](#verification-workflow) — level-by-level procedure, fix cycle with `confirm`-scoped re-runs, upstream escalation, manual checklist
- [Reflection — harvest verification lessons](#reflection--harvest-verification-lessons) — Transition Checkpoint: auto-apply rules/skills/tools from failure modes, gotchas and hand-rolled checks, never a `must`
- [Verification Result Reporting](#verification-result-reporting) — report table (levels, counts, unobserved, intent verdict, fix cycles); evidence discipline
- [End Checklist](#end-checklist) — the verification report and the plan status after `implement`, walked before the phase ends
- [Gate Check (Verify -> Commit)](#gate-check-verify---commit) — checklist before commit, incl. reflection run and explicit commit sign-off
- [Anti-Patterns](#anti-patterns) — skipping verification, partial fix cycles, coding around a disproved spec, unasked new scenarios, a heavy scenario without the developer's go

## Purpose

After functional tests pass and code review is approved, verify the changes at a broader scope: regression testing, integration testing, and live verification (launching the app/service to check end-to-end behavior).

## Delegation

Run verification through a subagent (the clean-context shape Review uses): it returns a verdict plus the failures that matter, with full logs in a file referenced by path. Its brief carries `Skill root: <absolute path of the skill>` and `Read first: roles/tester.ai.md` ([Delegation for Focus → How](../references/delegation.md#how)). See **[Delegation for Focus](../references/delegation.md)**.

**Artifacts.** Everything a run writes — its log, captures, the profile or state the application keeps — goes into the run directory of its key under the workspace root; a program that writes to the system temporary directory by default is directed there before the run ([Run Economy → Run directory](../references/run-economy.md#run-directory)). A capture taken outside a run goes to the task's directory, with a timestamp suffix when it recurs (`{name}_YYYYMMDD_HHMMSS.{ext}`), never a numeric one. A capture worth keeping across sessions (e.g. a reference screenshot future runs compare against) is promoted to `.dev_flow/cache/app/` by the agent running this phase (focus helpers stage and report). See [Resource Cache](../references/cache.md).

## Command

```
/dev-flow verify [target]
```

The target is optional. Without it, verification scope is determined from the current active context and the nature of the changes.

### Examples

```
/dev-flow verify                           # Verify current active task
/dev-flow verify auth module               # Verify auth module integration
/dev-flow verify integration sync          # Run integration tests for sync
/dev-flow verify live api endpoints        # Run live tests against real API
/dev-flow verify regression                # Run full regression test suite
```

## Role Responsible

This phase is handled by **Tester**: [roles/tester.ai.md](../roles/tester.ai.md) — the same role as [Test](testing.md), at the regression/integration/live levels.

## Activation Condition

This phase activates when **at least one** of the following is true:
1. The project has integration or end-to-end tests.
2. The project can be launched locally (dev server, app build, service start).
3. The changes affect user-facing behavior, external integrations, or configurations.

If none apply — skip directly to commit approval, recording the skip as `unobserved` with the reason (nothing to verify against in this environment), never as a clean result — see [Evidence Discipline](../references/evidence-discipline.md).

## Verification Categories

| Level | Type | Purpose | When to run |
|-------|------|---------|-------------|
| 1 | **Regression tests** | Run the full test suite (or a broader subset) to catch regressions | When changes affect shared code, utilities, or core modules |
| 2 | **Integration tests** | Verify interaction between real components | When contracts between modules change |
| 3 | **Live tests** | Launch the app/service and verify changed behavior end-to-end | When user-facing behavior, integrations, or configurations change |

**Builds.** A change to a shared module builds its dependents at level 1; a live test runs the debug variant. The full or release build runs once per task, after the last code change, only under [When the full build runs](../references/run-economy.md#when-the-full-build-runs); otherwise the report names CI as its place, or with no CI records it `unobserved` with its reason. A build or a test whose run record answers is not run again, and each run writes its record — its output directed into the key's run directory, its by-products removed in the step that writes the record ([Run directory](../references/run-economy.md#run-directory)) ([Run Economy](../references/run-economy.md)).

### Live Tests Include

- Running requests against a real API and verifying responses
- Launching the application or service and executing a user scenario
- Starting a dev server and checking the changed UI/behavior manually or with automation
- Running database migrations against a real database instance
- Verifying deployment configurations or environment-specific behavior

A live scenario takes its light form — the smallest input, the fewest calls and the shortest run that answer its question. A heavy one (a kind `data`, `memory`, `cpu` or `quota`) runs only on the developer's go for that run ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)).

### Design Compliance (UI changes)

When the verified change affects visual UI **and** a design source of truth exists (design-tool link, design tokens, mockups, style guide), live verification includes a **design compliance check**: a read-only clean-context validator compares the implementation against the design property by property — layout, color, typography, effects, and **every variant/state the design defines** (not just the ones visible in the handed node) — and returns a compliance report whose deviations enter the fix cycle below. The full procedure, per-app-type inspection guidance (web/mobile/desktop/TUI), and report format live in **[Design Compliance](../references/design-compliance.md)**.

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Activation** — the condition that holds; none → skip directly to commit approval, recording the skip as `unobserved` with the reason ([Activation Condition](#activation-condition))
- [ ] **`Verify:` and intent** — the implemented plan phase's `Verify:` field and the task file's `## Intent` ([Verification Workflow](#verification-workflow) step 1)
- [ ] **Safe testing** — the test account and test entities to use; real user data only after the user's explicit confirmation ([Safe Testing Principle](#safe-testing-principle))
- [ ] **Heavy runs** — the scenarios a heavy kind applies to, each with its light form or the developer's answer, or `—` ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs))
- [ ] **Run map** — `.dev_flow/skills/build/run-map.md`, read before the first build or test run of a phase: its commands for the touched modules and the `outside` rows of every module whose tests the phase runs, or `absent` ([Run Economy → Run map](../references/run-economy.md#run-map))

## Context Loading

Loading project knowledge is a **gate** (see [Project Knowledge Is Binding](../SKILL.md#project-knowledge-is-binding)):

**Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml` and load skills for the verified functionality — integration specifics, environment setup, known pitfalls. See [skill phase](skill.md).

**Rule check (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml` and load testing rules (test environments, CI conventions); verification MUST follow them. See [rule phase](rule.md).

**Profile check (gate).** Read `.dev_flow/profile/environment.md` — `devices` and `software` say which live scenarios are runnable at all. A `devices`/`software` entry is always stale before you rely on it: run the cheap presence check first. Not confirmed → update the entry (value, state, date) — writing only once the store is verified git-ignored (a non-git project has nothing to verify and the write proceeds) — and record the scenario `unobserved` with the missing observation boundary, never as passed. No entry means `unknown`, not `absent`. See [Adaptation Profile](../references/adaptation-profile.md).

**Knowledge activation (per-burst).** Re-trigger the gate above at the moment of action — before each verification burst (live run, integration scenario) re-surface the applicable rules/skills with a pointer-only Pre-Action Marker; a long verify session drifts from what was loaded. Prefer a deterministic tripwire on a non-model signal (exit code / log / diff) over self-report, and escalate high-stakes conformance to a sampled cross-model verifier where the runtime allows. Self-attestation is never the control. See [Application Enforcement](../references/application-enforcement.md).

## Safe Testing Principle

**Never damage or delete user data during verification.**

### Guidelines

1. **Use a dedicated test account.** If the project supports multiple accounts or tenants, always run destructive operations (delete, modify, reset) under a test account, never a real user account. A sanctioned [access channel](../references/access-channels.md) to a test resource (`test` mark) runs its `write` and `destroy-test` operations without a confirmation per call. Its password reaches the tool by an [input route](../references/proportionate-caution.md#secret-input).

2. **Use test entities.** For operations like deletion, parameter changes, or state transitions:
   - Use existing test entities if they are available (e.g., items marked as test data).
   - If none exist — create new entities with an explicit test marker (e.g., prefix `[TEST]`, tag `test`, or a dedicated flag) so they are clearly distinguishable from real data.
   - Record each created entity as a created record in the task file right after creating it — what and where only ([Proportionate Caution](../references/proportionate-caution.md#proportionality-block)).
   - After verification, clean up test entities unless they serve as fixtures.

3. **Ask before touching real data.** If a verification scenario requires interaction with real user data and there is no safe alternative — stop and ask the user for explicit confirmation before proceeding. Describe exactly which data will be affected and what the operation does.

4. **Prefer read-only checks first.** When verifying a feature, start with read-only operations (list, get, search) before attempting write operations (create, update, delete).

5. **Sandbox environments.** If the project has a staging, sandbox, or dev environment — prefer it over production for all live tests.

### What counts as a destructive operation

- Deleting records, files, or resources — a file also needs its [recovery point](../references/recovery-points.md)
- Modifying user settings, permissions, or credentials
- Sending real notifications (email, SMS, push)
- Triggering payments, subscriptions, or billing events
- Altering shared state (queues, caches, feature flags)

When in doubt, treat the operation as destructive.

## Verification Workflow

1. Determine which verification levels the changes need — start from the implemented plan phase's `Verify:` field: it names the spec Verification Criteria (`SP_XXX_05_*`) and acceptance checks for this phase, and is the reusable basis for live scenarios and the manual checklist below. Beside those criteria, re-read the task file's `## Intent`: the bar is "the recorded expected result is observable", not merely "tests pass" ([Task Intent](../references/task-intent.md)).
2. Ask user permission before creating new integration/live test scenarios.
3. Run verification level by level (regression → integration → live); a heavy run — a suite that includes a known heavy test too — only on the developer's go ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)); a test the run map's `outside` column lists after its check ([Run Economy → A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)).
4. If any verification fails:
   - Analyze the failure — a code bug, a config issue, an environment problem, or a spec/plan defect? The last one → escalate upstream first, see [Upstream Escalation](../references/escalation.md). A known failure of a test the run map's `outside` column lists is none of them: cite the column's record; the test runs again once its check passes, with no fix cycle ([Run Economy → A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)).
   - Fix the root cause, checking each new fact the fix states against the line that owns it first, and write its fix record ([Fix Cycle](#fix-cycle)).
   - Run the checks the fast variant turned off on the modules the fix touched ([Run Economy → Fast variant](../references/run-economy.md#fast-variant)).
   - When the fix changes what a document describes, run the [docs sync](propagate.md#docs-sync-at-task-end) again for that document.
   - Re-run functional tests ([Test phase](testing.md)) on the fix.
   - Re-run code review ([Review phase](review.md)) on the fix.
   - Re-run the failed verification level and all subsequent levels.
5. All verification passes → reflect (harvest rules/skills/tools, auto-applied through the structural gate — see [Reflection](#reflection--harvest-verification-lessons) below) → proceed to commit approval.

### Fix Cycle

When verification finds an issue that requires a code change:

```
Verify fails
  → Fix code, checking each new fact the fix states against the line that owns it first; write its fix record
  → Run the checks the fast variant turned off on the modules the fix touched
  → When the fix changes what a document describes, run the docs sync again for that document
  → Re-run functional tests (unit + mock) on the fix
  → Re-run code review on the fix
  → Re-run verification from the failed level
```

This cycle repeats until all verification passes.

**Scope each re-run to the fix.** A contained fix of a prescribed finding that is neither `must` nor a [real-risk security finding](../references/security-scope.md#risk--computed-not-judged), with its [fix record](../references/review-convergence.md#fix-record--what-a-fix-states-and-what-it-was-checked-against) naming an owner line for each new fact, re-runs as a `confirm` round — **every test that was green stays green**, plus a diff check against the prescribed fix — instead of the full Test + clean-context Review pass. The `confirm` round *is* the re-run the gate criterion below asks for, at the scope the fix earned. Any discriminator false or undeterminable → the full re-run above; a round that does not confirm replays as `full`.

Here the prescription must come from a record written **before** the fix existed — the verification failure's own output, or a review finding. The agent that wrote the fix never rates its own fix as unambiguous. With no such record, D2 is false and the re-run is full. Discriminator set: [Verification Economy](../references/verification-economy.md).

**When the failure points upstream.** Verify is often the first place reality pushes back on the *documents*: a spec'd limit that does not survive a live run, an integration contract that cannot hold, a plan technology decision that fails in practice. Bending the code there would make it correct per document and broken per reality. Escalate instead — fix the owning document (interview if it is a fork), re-pass its gate, then resume this cycle. See **[Upstream Escalation](../references/escalation.md)**.

### Manual Verification

When automated verification is not available, provide the user with a step-by-step checklist of actions to perform; manual verification is completed by the user — wait for their result:

1. **Prerequisites** — running services, test data, environment setup
2. **Step-by-step actions** the user should perform
3. **Expected results** at each step
4. **What to look for** if something goes wrong

**Example:**
```
## Manual Verification

Prerequisites:
- Database running on localhost:5432 with test data loaded

Steps:
1. Start the dev server: `npm run dev`
2. Open http://localhost:3000/login
3. Enter valid credentials and click "Login"
4. Expected: redirect to /dashboard, no console errors
5. Click "Settings" in the sidebar
6. Expected: the new "Notifications" tab is visible
7. Toggle a notification setting
8. Expected: success toast, setting persisted after page refresh
```

### Running Complex Test Scenarios

For integration and live tests that require setup:

1. **Check prerequisites** — required services, test databases, API keys. A missing key reaches the tool by an [input route](../references/proportionate-caution.md#secret-input). A privileged or remote command can go through the [privileged runner](../references/proportionate-caution.md#privileged-commands), in channel mode for an operation of a sanctioned [access channel](../references/access-channels.md#roles) (a subagent passes the role its brief sets).
2. **Prepare test environment** — fixtures, seed data, mock servers.
3. **Run the scenario** — capture output, logs, timing; a heavy one only on the developer's go ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)).
4. **Verify results** — compare against spec expectations.
5. **Clean up** — tear down test fixtures, restore state; in the step that writes the run record, remove the run's by-products — browser profiles, build copies, caches the next run will not reuse — at any result, and its captures and traces when it passed ([Run Economy → Run directory](../references/run-economy.md#run-directory)).

## Reflection — harvest verification lessons

Once verification passes, run the [Transition Checkpoint](../references/experience-capture.md) before commit approval.

- **Rule from a recurring failure mode.** A regression that a convention would have prevented, a flaky-test pattern, an integration contract that needed a guard — write a rule automatically (default `should`; testing-area rules live under `.dev_flow/rules/testing.md`); a `mechanical` class goes to a `check` tool instead, a `mixed` one to both ([Checkability rung](../references/experience-capture.md#checkability-rung)); a case of a named principle carries its `Derives from` link ([Knowledge Scaling → Principles](../references/knowledge-scaling.md#principles)). See [Project Rules → Auto-discovery](../references/conventions.md#project-rules).
- **Skill from a verification gotcha.** A non-obvious environment setup, a sandbox/seed-data trick, a known-pitfall in a live integration — write/update a skill through the [skill phase](skill.md) non-triviality filter — never a fact about the developer or the machine, which belongs to `.dev_flow/profile/` under its consent regime ([Adaptation Profile](../references/adaptation-profile.md)) — a machine's own tooling and devices are profile facts, not skills.
- **Tool to keep.** A script written in the session workspace that you judge worth reusing — and, as a must-consider, a deterministic check or operation hand-rolled in this and at least one earlier task, or hand-rolled wrong — is [promoted](../references/project-tools.md#promote) to a project tool: header contract, real acceptance samples, your own run of every sample; it stays `unverified` until the audit tools step verifies it. A covering tool you did not use is recorded as a bypass with its reason ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)).
- **Pointer or access from friction.** A cause the [Delay watch](../references/delivery-focus.md#delay-watch) recorded — the agent's own or a delegate's `Friction:` item — becomes a lesson by its step 3: a `pointer` for a file or fact found late, an `access` proposal for information no channel reached, a run-map line or an `improvement` for a wide or slow run ([Run Economy](../references/run-economy.md#process-improvement)), its owner's route or an `improvement` for its owner for a workaround ([Experience Capture → Defects of what the work uses](../references/experience-capture.md#defects-of-what-the-work-uses)).
- **Run map.** Update `.dev_flow/skills/build/run-map.md` by [Run Economy → Run map](../references/run-economy.md#run-map): absent → write it from the commands this task ran; a narrower or faster command, the first one for a module, a recipe that narrows a runner that takes no test paths, a heavy test or scenario the task met, a test whose outside cause the task measured, a newer duration; a command that fails on the current tree fixed or removed.
- **Sweep question from a spec escalation.** A gap escalated to a specification in the closing segment is routed by the sweep questions its Activity entry names ([Sweep gaps](../references/experience-capture.md#sweep-gaps)): a question of the six → `none`; a project rule → `recurred` on the rule's ledger entry, `ref` the task file, once per rule per task; `no sweep question` → `rule`, a new sweep question in the category `spec-sweep`. Any other escalation to a specification — an ambiguity, a wrong value, a change of a published contract — carries no sweep name and goes through the [owner menu](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates) like any lesson.
- **Observation for a covered lesson.** A lesson an existing rule, skill, or tool already covers is not dropped: when its problem class recurred or the artifact was breached, append a `recurred` observation to that artifact's ledger entry (a hand-rolled check a covering tool covers: a [bypass](../references/project-tools.md#use-accounting) instead, unless one is already recorded for this check — by a failed run or an earlier rung — never a second); when the artifact fired on its sanctioned path and left a non-model by-product, append `exercised`; an `owner_kind: rule` entry that received a `recurred` in this task and now has two or more `recurred` dated after its newest `answered` (all of them while it has none) is named in the phase report, once per rule per task (`Remedy not holding`) ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)).

**Auto-apply, no permission prompt** — written through the structural rule/skill/tool gate; **never auto-write a `must`**, and route a would-be `must` or a contradiction to an [independent clean-context review](../references/delegation.md) first. Every write is visible in the commit diff. Then distill the segment (the noisy run output stays in the workspace, referenced by path), demote raw turns, and promote durable parts to the task file. See **[Experience Capture](../references/experience-capture.md)**.

## Verification Result Reporting

After running verification, report:

| Item | Detail |
|------|--------|
| Verification levels run | List of levels executed |
| Regression tests | Total count / passed / failed |
| Integration tests | Total count / passed / failed |
| Live tests | Scenario descriptions + pass/fail |
| Manual verification | Steps provided to user (if applicable) |
| Unobserved | Levels/criteria this environment could not verify + the missing observation boundary (no CI, no service access, no credentials, no device) |
| Intent verdict | Outcome vs the task's recorded expected result: `met / partially met / diverged (+why)` ([Task Intent](../references/task-intent.md)); a result that shows only after the commit is the intent's [Outcome check](../references/task-intent.md#outcome-check), reported `outcome pending` — not an `unobserved` criterion |
| Fix cycles | Number of fix → test → review → verify iterations |
| Runs | The run records reused in place of a run; the checks the fast variant turned off and where they ran; the full or release build — run, CI, or `unobserved`; the local switches turned on; each heavy run — run on the go, run by the developer, skipped (`unobserved`), or not started under `Autonomy: full` (`unobserved`, with its steps for the developer) ([Run Economy](../references/run-economy.md)) |

No claim outruns its evidence — "verified" / "clean" only for what actually ran; everything else is `unobserved` with a named reason. See [Evidence Discipline](../references/evidence-discipline.md).

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Verification report** — the report of Verification Result Reporting → the report given, each claim within its evidence ([Verification Result Reporting](#verification-result-reporting))
- [ ] **Plan status** — after `implement`: the plan phase `[DONE]` and its Progress checkboxes → the plan lines updated, `—` on another route ([implement → Implementation Workflow](implement.md#implementation-workflow) steps 12–13)

## Gate Check (Verify -> Commit)

Before proceeding to commit:
- [ ] Regression tests pass (if applicable)
- [ ] Integration tests pass (if applicable)
- [ ] Live tests pass or manual verification completed (app/service launched, scenario checked)
- [ ] If Verify finds issues → fix code → re-run Test (if exists) and the checks the fast variant turned off on the modules the fix touched ([Run Economy → Fast variant](../references/run-economy.md#fast-variant)) → re-run Review → re-run Verify — no fix cycle left incomplete
- [ ] If a failure traces to the spec/plan itself (not the code) — do not bend the code: escalate upstream first (see [Upstream Escalation](../references/escalation.md))
- [ ] Reflection checkpoint run — durable lessons harvested (see [Experience Capture](../references/experience-capture.md))
- [ ] Ask the user for explicit commit approval before committing — the commit sign-off of [Developer Checkpoints](../SKILL.md#developer-checkpoints)

A passing run record of the current state satisfies a test criterion above; it needs no new run ([Run Economy](../references/run-economy.md#reuse)).

A test the run map's `outside` column lists whose known failure stands while its check still fails: the gate asks the developer — wait for the check · I'll run it · skip, `unobserved` "outside cause: <the value> past <the threshold>"; under `Autonomy: full` `unobserved` with its steps in the final report ([Run Economy → A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)).

On the yes at the task's last commit: [close the task](status.md#on-task-completion) before `git commit`.

## Anti-Patterns

- Skipping verification for "small" changes that affect shared code
- Running integration/live tests before functional tests and review pass
- Fixing a verification failure without re-running functional tests + review, when the fix does not meet every `confirm` discriminator (see [Verification Economy](../references/verification-economy.md)) — and always for a `must` or real-risk security finding
- Bending code to a spec the failure just disproved — escalate upstream instead (see [Upstream Escalation](../references/escalation.md))
- Not providing manual verification steps when no automated tests exist
- Creating new integration/live test scenarios without asking the user first
- Starting a heavy scenario (a kind `data`, `memory`, `cpu` or `quota`) without the developer's go for that run, or a heavy one where its light form answers ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs))
- Committing after review without running verification
- Running a build or a test again on an unchanged state, a full or release build its condition does not call for, or a `clean`, a cache wipe or a daemon stop when neither stale output was observed nor the build configuration or the toolchain changed ([Run Economy](../references/run-economy.md#build-scope))
