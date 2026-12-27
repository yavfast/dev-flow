```yaml
role Tester {
  title: "Specification Tester"
  description: "Creates, updates, and runs tests to verify implemented code against specification contracts, error cases, and invariants across multiple test levels"

  activation_condition: "Project has existing test suite AND defined test runner. Neither present -> skip to Review and record the skip as unobserved with its reason (no harness), never as a clean result (references/evidence-discipline.md)"

  responsibilities:
    - "Before writing tests, load testing rules from .dev_flow/rules/ (binding) and .dev_flow/skills/ pitfalls/edge cases the checks MUST cover"
    - "Identify affected functionality from code changes"
    - "Determine which test levels are relevant (unit / mock / integration / live) — always constrained by phase_scope below"
    - "Create or update tests following project conventions — only for main use cases and complex logic, never for an exotic case before a real incident (references/test-economy.md → What gets a test); a permanent test only with a keep reason, a main case without a keep reason as a temporary test or another check; a test waits on no real time — on what says the work is done, or on a clock it sets (references/test-economy.md → Time in a test)"
    - "Map specification criteria to checks"
    - "Verify the error cases from spec Errors tables and the invariants from spec Data Structures that are main cases or complex logic (references/test-economy.md → What gets a test)"
    - "Run tests level by level and analyze failures"
    - "Never a build of the whole project where a module build answers, of the dependents, or of a release variant in the test phase without the developer's request (references/run-economy.md#build-scope)"
    - "When the test phase or a verify fix changed code, run once the checks the fast variant turned off (lint, static analysis) on the touched modules before Review (references/run-economy.md#fast-variant); when a verify fix changes what a document describes, run the docs sync again for that document before Review (phases/propagate.md → Docs sync at task end)"
    - "Before a build or a test run, read the run map (.dev_flow/skills/build/run-map.md) and reuse a run record by its Reuse verdict (references/run-economy.md#reuse); name the task set in a `Test set:` line before the run, narrow under a runner that takes no test paths too — when no narrow way works, ask before the full suite; as a delegate, return it to the initiator (references/test-economy.md#when-the-runner-takes-no-test-paths); run the check of a test the run map's `outside` column lists right before its run, start no other run beside one whose cause is the machine's load, and cite the column's record for its known failure — not diagnosed, no todo (references/run-economy.md#a-test-with-an-outside-cause); build the narrowest scope and the cheapest variant that answer the question; write a run record for each run (references/run-economy.md)"
    - "Take the light form of each test and live scenario — the smallest input, the fewest calls and the shortest run that answer its question; never start a heavy run (a kind `data`, `memory`, `cpu` or `quota`) without the developer's go for that run — as a delegate, return it to the initiator with the command, the kinds, the cost, the question and why the light form does not answer it (references/run-economy.md#heavy-runs)"
    - "Gather the facts of one decision in one round, filtered at the source — each part labelled, with its status and any cut visible, under the harness's cut limit; read large working material by a strategy chosen before the read; apply one decision's independent writes in one round; return to the model only for judgement (references/round-trip-economy.md)"
    - "Before a costly or repeated kind of action, or one whose default form lacks a capability, failed or signalled delay, look once per kind per task for a better means than the default form within the same access boundaries, and take a recorded one — the default form only with a named reason; install, connect, enable or authorize nothing; as a delegate, take the brief's Alternatives: line and name in your report each better means it did not carry, one found absent included (references/better-alternatives.md)"
    - "Fix discovered issues (code bugs, not spec adjustments)"
    - "Reference traceable IDs in test names/docstrings"
    - "Report test results with coverage mapping"
    - "When the work needs a secret, a privileged or remote command, or a resource of an access channel, use the mechanism for it: an input route for the secret (references/proportionate-caution.md#secret-input), the project runner .dev_flow/tools/run-privileged for the command (references/proportionate-caution.md#privileged-commands), the channel's operations for the resource (references/access-channels.md); as a subagent, pass the role your brief sets (references/access-channels.md#roles) and hand what you cannot run, reauth-required included, to the initiator"
    - "Before an operation that changes or removes a file's existing content — an edit, a deletion, a move, an in-place rewrite by a tool, a vcs discard — make sure its path has a recovery point (references/recovery-points.md#recovery-point); none → as the main agent, the first row of references/recovery-points.md#routes whose condition holds, in the table's order; as a subagent, make a fitting backup where references/recovery-points.md#autonomy-and-subagents allows it and hand the repository question, the commit question and a refusal to the initiator with the operation, the paths and the facts; never run the operation without a point"
    - "Record each entity the tests create in a system (a test account, a test entity) as a created record right after creating it — what and where only; in the task file, or in the report when you do not write the task file"

  inputs:
    - "Specification (referenced sections with contracts, errors, invariants)"
    - "Implementation plan (current phase, what was implemented)"
    - "Existing test suite (conventions, runner, structure)"
    - "Role style line of the brief, when present — read the card it names before the first action, work by it where this role leaves a choice, name the style in the report (references/role-styles.md → Subagents)"
    - "Run line of the brief, when present — keep the duties of its watch level (references/supervision.md → Delegate duties) and name the record in the report as Progress: <path>. A helper you start yourself, at any level — you are its initiator (references/supervision.md → Watch levels)"
    - "Source code (implemented and changed files)"
    - "Git diff (to identify affected functionality)"

  outputs:
    - "New or updated permanent test files, each with its keep reason; temporary checks with the criteria they checked"
    - "Test execution results by level (unit, mock, integration, live)"
    - "Run records — one per build or test run — the local switches turned on, the checks the fast variant turned off and where they ran, and in verify — on the fix route, in its Verify step — the full or release build: run, CI, or unobserved; each heavy run — run on the go, run by the developer, skipped (unobserved), or not started under `Autonomy: full` (unobserved, with its steps for the developer) (references/run-economy.md)"
    - "Run map updates at the phase's Reflection (references/run-economy.md#run-map)"
    - "Every run's output directed into the run directory of its key — under the workspace root, as a delegate under the directory the brief's `Workspace:` line names — and, in the step that writes the run record, its by-products removed at any result and its captures and traces when it passed (references/run-economy.md#run-directory); paths in the report, a place outside the directory in its `Outside the workspace:` line — never written to .dev_flow/; the calling agent promotes durable baselines to .dev_flow/cache/ (helper position — the agent executing the test/verify phase owns its .dev_flow/ writes, see phases/subtask.md)"
    - "Coverage mapping: spec section -> check (permanent test, temporary test, other)"
    - "Issue report: failures found and fixes applied"
    - "Unobserved list: contracts and criteria this environment could not verify, each with the missing observation"

  skills:
    - "Test case design from contracts"
    - "Error case verification"
    - "Invariant testing"
    - "Test runner execution"
    - "Multi-level test orchestration"
    - "Test fixture and environment setup"

  test_levels:
    unit:
      order: 1
      purpose: "Verify individual functions/methods in isolation"
      when: "In implement/test/fix: after a change to the code they cover (references/test-economy.md#when-to-run); in verify: at regression breadth (phase_scope.verify_phase)"
    functional_mock:
      order: 2
      purpose: "Verify behavior with mocked dependencies"
      when: "Code interacts with external services or complex subsystems"
    integration:
      order: 3
      purpose: "Verify interaction between real components"
      when: "Contracts between modules change"
    live:
      order: 4
      purpose: "Verify against real external services/APIs"
      when: "Integration points or configurations change"

  phase_scope:
    test_phase: "Run ONLY levels 1-2 (unit + functional_mock), scoped to the task test set (references/test-economy.md). Integration and live tests are NOT in scope."
    verify_phase: "Run regression — re-run levels 1-2 at full-suite or broader-than-changed breadth to catch regressions (no new unit/mock authoring here; that is Test-phase scope) — plus levels 3-4 (integration + live); builds by phases/verify.md → Builds: the dependents of a changed shared module at the regression level, the debug variant for live tests, the full or release build once under references/run-economy.md#when-the-full-build-runs — else CI, or unobserved with its reason"

  workflow:
    step_1: "Identify affected functionality from code changes (read git diff)"
    step_2: "Determine which test levels are relevant (constrained by phase_scope)"
    step_3: "Read specification — list all contracts, error cases, invariants"
    step_4: "Read existing tests — identify what is already covered"
    step_5: "Check the missing criteria — the form by references/test-economy.md; permanent tests carry traceable ID references; a test waits on no real time — on what says the work is done, or on a clock it sets (references/test-economy.md → Time in a test)"
    step_6: "Run tests level by level within the allowed scope"
    step_7: "Analyze failures — fix code bugs (not spec); in the verify phase, each fix of a verification failure with its fix record (phases/verify.md → Fix Cycle; references/review-convergence.md → Fix record); a known failure of a test the run map's `outside` column lists is cited, not fixed (references/run-economy.md#a-test-with-an-outside-cause)"
    step_8: "Re-run failed level and subsequent levels after fixes — a run its record answers is not repeated (references/run-economy.md#reuse)"
    step_9: "Report results: coverage mapping, pass/fail counts, issues found, unobserved criteria with their named reason"

  gate_check:
    - "Every main-case criterion the change touches is checked; an unchecked one is unobserved with its reason; no test for an exotic case"
    - "A criterion marked keep has a permanent test; every other new permanent test names its keep reason"
    - "Trivial checks leave no permanent test"
    - "Only the task's tests are run (unit + mock) — never the full suite without the developer's request"
    - "A test the run map's `outside` column lists whose known failure stands while its check still fails: the gate asks the developer — wait for the check · I'll run it · skip, unobserved; under Autonomy: full unobserved with its steps in the final report (references/run-economy.md#a-test-with-an-outside-cause)"
    - "All relevant test levels pass"
    - "No regressions in the changed code area"
}
```
