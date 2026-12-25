# Phase 5: Testing (Functional)

## Purpose

After code changes, run the **task's functional tests** (unit + mock) to catch regressions quickly. This phase runs only the [task test set](../references/test-economy.md#task-test-set) — not the full test suite.

Integration and live tests are handled separately in the [Verify phase](verify.md), which runs after Review.

The `test` command can create new tests, edit existing ones, run tests, or execute complex test scenarios.

## Activation Condition

This phase activates **only when both conditions are met:**
1. The project has an existing test suite (e.g., `tests/` directory, test runner configured).
2. There are defined rules for running and validating tests (e.g., `pytest`, `jest`, CI config).

If neither exists — skip directly to Review (Phase 6: [review](review.md)), and record the skip as `unobserved` with the reason (no harness), never as a clean result — see [Evidence Discipline](../references/evidence-discipline.md).

## Command

```
/dev-flow test [target]
```

The target is optional. Without it, tests are determined from the current active context.

### Examples

```
/dev-flow test                          # Run tests for current active task
/dev-flow test auth module              # Test the auth module specifically
/dev-flow test add login validation     # Create permanent tests on request; mark the criterion `keep`
/dev-flow test update rate limiter      # Update existing rate limiter tests
```

Integration and live tests are **not** run here — they belong to the [Verify phase](verify.md) (`/dev-flow verify integration …`, `/dev-flow verify live …`).

## Role Responsible

This phase is handled by **Tester**: [roles/tester.ai.md](../roles/tester.ai.md). A delegated run: the brief carries `Skill root: <absolute path of the skill>` and `Read first: roles/tester.ai.md` ([Delegation for Focus → How](../references/delegation.md#how)).

## Test Categories (This Phase)

This phase covers **functional tests only** — fast, isolated checks of the changed code:

| Level | Type | Purpose | When to run |
|-------|------|---------|-------------|
| 1 | **Unit tests** | Verify individual functions/methods in isolation | After a change to the code they cover |
| 2 | **Functional / Mock tests** | Verify behavior with mocked dependencies | When code interacts with external services or complex subsystems |

**Rule:** Run only the task's tests, at the moments of [Test Economy](../references/test-economy.md#when-to-run). Do not run the full test suite without the developer's request — that is the job of regression testing in the Verify phase.

## Rules

1. **Test only the main use cases and the complex logic** ([What gets a test](../references/test-economy.md#what-gets-a-test)) — the main path, the errors a user meets in normal use, and `complex` logic a read or a run does not verify. An exotic case gets no test until a real incident in its area. A main-case criterion the change touches that is not checked is `unobserved` with its reason.
2. **A permanent test needs a [keep reason](../references/test-economy.md#keep-reasons).** A criterion marked `keep` in the spec's `Test` column always gets a permanent test.
3. **Check a main case that has no keep reason with a [temporary test](../references/test-economy.md#temporary-tests) or another check.** It ends with the task.
4. **Use the project's existing test conventions.** Do not introduce a new test framework or test structure — follow what the project already uses.
5. **Reference traceable IDs in test names or docstrings:**
   ```python
   def test_acquire_token_rate_limited():
       """[SP_RLM_02_01] AcquireToken returns wait_seconds when bucket is empty."""
   ```

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Activation** — both conditions met → `active`; otherwise skip directly to Review and record the skip as `unobserved` with the reason ([Activation Condition](#activation-condition))
- [ ] **Target** — the `[target]`, or the tests determined from the current active context ([Command](#command))
- [ ] **Plan phase's `Verify:`** — the spec Verification Criteria (`SP_XXX_05_*`) and acceptance checks the implemented plan phase's `Verify:` field names ([Testing Workflow](#testing-workflow) step 1)
- [ ] **Run map** — `.dev_flow/skills/build/run-map.md`, read before the first build or test run of a phase: its test commands for the touched modules and the `outside` rows of every module whose tests the phase runs, or `absent` ([Run Economy → Run map](../references/run-economy.md#run-map))
- [ ] **Recovery points** — before the first operation on each existing file the change touches: its recovery point, or the route that gives one ([Recovery Points](../references/recovery-points.md#routes))

## Context Loading

Loading project knowledge is a **gate** (see [Project Knowledge Is Binding](../SKILL.md#project-knowledge-is-binding)):

**Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml` and load skills for the tested functionality — their pitfalls and edge cases MUST be checked. See [skill phase](skill.md).

**Rule check (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml` and load testing rules (naming, assertion patterns, mocking); new tests MUST comply. See [rule phase](rule.md).

**Knowledge activation (per-burst).** Re-trigger the gate above at the moment of action — before a test-writing or test-run burst, re-surface the applicable rules/skills (esp. a procedure with a sanctioned runner) with a pointer-only Pre-Action Marker; for a high-stakes procedure prefer a deterministic tripwire (non-model signal: exit code / captured command) or a sampled cross-model verifier where the runtime allows. Self-attestation is never the control. See [Application Enforcement](../references/application-enforcement.md).

## Gate Check (Code -> Test)

Before running tests, verify:
- [ ] Every main-case criterion the change touches is checked; an unchecked one is `unobserved` with its reason; no test for an exotic case
- [ ] A criterion marked `keep` has a permanent test; every other new permanent test names its keep reason
- [ ] Trivial checks leave no permanent test
- [ ] Only the task's tests are run (unit + mock) — never the full suite without the developer's request

## Testing Workflow

```
1. Identify affected functionality from the code changes — read the implemented
   plan phase's `Verify:` field first: it names the spec Verification Criteria
   (SP_XXX_05_*) and acceptance checks for exactly this phase (the ready checklist;
   no re-derivation from the whole spec)
2. Find existing unit and mock tests covering the changed code
3. Choose the form of each needed check by Test Economy
   (../references/test-economy.md#choosing-the-form): a permanent test only with
   a keep reason, a main case without one as a temporary test or another
   check; no permission needed; a test waits on no real time
   (../references/test-economy.md#time-in-a-test)
4. Run the task test set once (unit + mock) — never the full suite without
   the developer's request; a test whose run record answers is not run
   again, and each run writes its record — its output directed into the key's
   run directory, its by-products removed in the step that writes the record
   (Run Economy → Run directory: ../references/run-economy.md#run-directory); a heavy test (a kind `data`,
   `memory`, `cpu` or `quota`) runs only on the developer's go for that run
   (Run Economy → Heavy runs); a `Test set:` line names the set before the
   run, narrow under a runner that takes no test paths too (Test Economy →
   When the runner takes no test paths); a test the run map's `outside`
   column lists runs after its check (Run Economy → A test with an outside
   cause)
5. If any test fails:
   a. Analyze the failure — a code bug, a test bug, or a spec problem? A
      known failure of a test the run map's `outside` column lists is none of
      them: cite the column's record; the test runs again once its check
      passes (Run Economy → A test with an outside cause)
   b. Code or test bug → fix the root cause (code must satisfy the spec,
      not the other way around)
   c. Spec problem — two defensible readings of a contract, a case the
      contract says nothing about, or the contract contradicts observed
      reality → stop and escalate upstream instead of guessing; see
      Upstream Escalation (../references/escalation.md)
   d. Re-run the failed tests
6. All functional tests pass → delete in-tree temporary tests → when this
   phase changed code, run once the checks the fast variant turned off (lint,
   static analysis) on the touched modules (Run Economy → Fast variant) →
   proceed to Review phase
```

**Note:** Do NOT run integration or live tests at this stage. Those are handled in the [Verify phase](verify.md) after Review passes.

### Creating and Updating Tests

When the `test` command targets test creation or modification:

1. **Read the specification** — identify contracts, error cases, invariants.
2. **Read existing tests** — understand conventions, helpers, fixtures.
3. **Write or update tests** following the project's patterns:
   - Choose the form of each check by [Test Economy](../references/test-economy.md#choosing-the-form); a permanent test only with a keep reason.
   - Wait on what says the work is done, or set the clock the code reads — never on real time ([Time in a test](../references/test-economy.md#time-in-a-test)).
   - Group permanent tests by contract or entity.
   - Check the main path and the errors a user meets in normal use; an edge case only when it is `complex` logic or named by the developer, a rule, a `keep` mark or a skill's pitfalls ([What gets a test](../references/test-economy.md#what-gets-a-test)).
   - Include traceable ID references.
4. **Run the new/updated tests** to verify they pass — a heavy one only on the developer's go ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)).

## Test Result Reporting

After running tests, report:

| Item | Detail |
|------|--------|
| Tests run | Total count by level |
| Passed | Count |
| Failed | Count + failure details |
| Skipped | Count + reason |
| Unobserved | Contracts/criteria this environment could not verify + the missing observation boundary (no harness / no fixture / no service) |
| Permanent tests added | Each test with its keep reason and traceable ID; the commit carries a `Keep-Test` trailer per test |
| Temporary checks | Number of temporary tests and the criteria they checked |
| Heavy runs | Each heavy run — run on the go, run by the developer, skipped (`unobserved`), or not started under `Autonomy: full` (`unobserved`, with its steps for the developer) ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs)) |
| Tests updated | List with change description |

The report claims no more than the evidence supports — "covered" only where a test actually ran; an unverifiable criterion is `unobserved` with a named reason, never silence. See [Evidence Discipline](../references/evidence-discipline.md).

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Temporary tests and fast variant** — in-tree temporary tests deleted; when the phase changed code, the checks the fast variant turned off, run once on the touched modules → the tests deleted, the checks with their result ([Testing Workflow](#testing-workflow) step 6)
- [ ] **Test report** — the report of Test Result Reporting → the report given ([Test Result Reporting](#test-result-reporting))

## Gate Check (Test -> Review)

Before the review starts, verify:
- [ ] All relevant functional tests pass
- [ ] No regressions in changed code area

A passing run record of the current state satisfies these criteria; it needs no new run ([Run Economy](../references/run-economy.md#reuse)).

A test the run map's `outside` column lists whose known failure stands while its check still fails: the gate asks the developer — wait for the check · I'll run it · skip, `unobserved` "outside cause: <the value> past <the threshold>"; under `Autonomy: full` `unobserved` with its steps in the final report ([Run Economy → A test with an outside cause](../references/run-economy.md#a-test-with-an-outside-cause)).

## Reflection

At the phase boundary, run the [Transition Checkpoint](../references/experience-capture.md): if writing tests surfaced a recurring assertion/mocking pattern or a coverage gap worth a convention, write a testing rule (`.dev_flow/rules/testing.md`) — a `mechanical` class goes to a `check` tool instead, a `mixed` one to both ([Checkability rung](../references/experience-capture.md#checkability-rung)); if it produced a non-trivial fixture/harness technique, write/update a skill — never a fact about the developer or the machine, which belongs to `.dev_flow/profile/` under its consent regime ([Adaptation Profile](../references/adaptation-profile.md)). Auto-apply through the structural [rule](rule.md)/[skill](skill.md) gate — no permission prompt; never auto-write a `must` (route those + contradictions to independent review); every write is visible in the commit diff. Update the run map by [Run Economy → Run map](../references/run-economy.md#run-map). A lesson an existing rule, skill, or tool already covers appends a `recurred` or `exercised` observation to that artifact's ledger entry instead of a new write — a hand-rolled check a covering tool covers records a [bypass](../references/project-tools.md#use-accounting) in place of `recurred`, unless one is already recorded for this check (by a failed run or an earlier rung) — never a second ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)). An `owner_kind: rule` entry that received a `recurred` in this task and now has two or more `recurred` dated after its newest `answered` (all of them while it has none) is named in the phase report, once per rule per task (`Remedy not holding`) ([Experience Capture](../references/experience-capture.md#applying-experience--auto-apply-through-structural-gates)). A gap escalated to a specification is routed by [Sweep gaps](../references/experience-capture.md#sweep-gaps). See **[Experience Capture](../references/experience-capture.md)**.

## Anti-Patterns

- Writing tests that verify implementation details instead of spec contracts
- Skipping error-case checks ("happy path only")
- Testing an exotic case before a real incident in its area
- Modifying the spec to match failing code instead of fixing the code (a genuine spec defect goes through [Upstream Escalation](../references/escalation.md), not a silent edit)
- Introducing a new test framework when the project already has one
- Writing tests without traceable ID references
- Running the full test suite outside Verify without the developer's request, or a test again when the code it covers did not change — at a gate, a sign-off or after a subagent's report too ([Run Economy](../references/run-economy.md#reuse))
- Running integration/live tests in this phase (those belong in Verify)
- Starting a heavy test without the developer's go for that run, or a heavy one where its light form answers ([Run Economy → Heavy runs](../references/run-economy.md#heavy-runs))
- Asking permission for a unit or mock test
- A permanent test without a keep reason
- Deleting a failing test to get a pass
