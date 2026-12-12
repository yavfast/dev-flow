# Test Economy — Tests for Main Use Cases and Complex Logic; a Permanent Test Needs a Keep Reason

Cross-cutting sub-procedure of [test](../phases/testing.md), [implement](../phases/implement.md), [plan → Refactoring Protocol](../phases/plan.md#refactoring-protocol), [fix](../phases/fix.md), [specification](../phases/specification.md), [review](../phases/review.md) and [audit](../phases/audit.md). A project rule in `.dev_flow/rules/testing.md` overrides every default in this file ([Project rule](#project-rule)).

## The rule

- Write a test — permanent or temporary — only for a case that [gets a test](#what-gets-a-test): a main use case or `complex` logic. Check other behaviour with a read, a build or a run, or not at all.
- An exotic case gets no test and no record until a real incident in its area; the `fix` of that incident brings the test ([Regression test after a fix](#regression-test-after-a-fix)).
- A permanent test is maintained code. Create one only with a [keep reason](#keep-reasons).
- A test waits on no real time: on what says the work is done, or on a clock it sets ([Time in a test](#time-in-a-test)).
- Check every main-case criterion the change touches. A main-case criterion that is not checked is `unobserved` with its reason ([Evidence Discipline](evidence-discipline.md)). Never drop a main-case criterion to save a test.
- No unit or mock test needs the developer's permission.
- Run only the [task's tests](#task-test-set) — narrow when the runner takes no test paths too ([When the runner takes no test paths](#when-the-runner-takes-no-test-paths)). The full suite runs only in [verify](../phases/verify.md) or on the developer's request.

## What gets a test

| Case | True when | Check |
|------|-----------|-------|
| `main` | A use case the change exists for: its main path, and an error a user meets in normal use | A test; permanent only with a [keep reason](#keep-reasons) |
| `complex` | Logic of class `complex` ([Logic class](#logic-class)) that a read, a build or one run does not verify | A permanent test, reason `complex` |
| `exotic` | A rare input or combination, an unlikely failure of an external system, a boundary value — outside the main use cases and outside `complex` logic, with no observed bug | None until a real incident in its area: no test, no record |
| other | Anything else | A read, a build or a run; or none |

A case named by the developer, a project rule, a `keep` mark, or the pitfalls of a project skill is never `exotic`.

## Keep reasons

Closed set. A permanent test without one is not created.

| Reason | True when | Fact from |
|--------|-----------|-----------|
| `spec` | The test checks a section 05 criterion marked `keep` in the `Test` column | The criterion's traceable ID in the test |
| `complex` | The test checks logic of class `complex` ([Logic class](#logic-class)) | The agent's judgement against the class table |
| `regression` | The test reproduces a bug in `complex` logic, or a bug whose cause the `fix` diagnosis loop found | The `fix` report and the `Keep-Test` trailer |
| `rule` | A project rule requires the test; a project CI coverage threshold counts as a rule | The rule ID or the CI configuration |

The phase report names the keep reason of each new permanent test. The commit that adds the test carries one git trailer per test:

```
Keep-Test: <reason> <path>::<test case>
```

The test code does not name the reason.

A test the developer asks for is permanent: mark its criterion `keep`.

## Logic class

| Class | Signs |
|-------|-------|
| `complex` | A defect survives a careful read of the code: calculation, format parsing or serialization, state machine, ordering or merge, concurrency, timing, retries, cache, transactions; or an area declared `Criticality: critical` |
| `trivial` | Field access, constructors, constants and enums, direct delegation and wiring, framework or library behaviour, data-structure shape, linear mapping, logging; a test that only asserts a mock call |

Doubt between the classes → `complex`. For a new check in `implement`, `test` or `fix`, ask first whether a careful read and one run would catch a defect: yes → `trivial`.

## Choosing the form

For each criterion or behaviour you check in `implement`, `test` or `fix`:

```
if a project rule requires a test       -> permanent, reason rule
elif a 05 row with Test = keep           -> permanent, reason spec
elif complex logic that a read, a build
     or one run does not verify          -> permanent, reason complex
elif main use case                       -> temporary test | other check
elif exotic case                         -> none, no record
else                                     -> other check | none
a main case left unchecked -> record the criterion unobserved with its reason
```

A temporary test that exposes `complex` behaviour moves into the project tree as a permanent test with reason `complex`.

A check that runs takes its light form — the smallest input, the fewest calls and the shortest run that answer its question; a heavy one waits for the developer's go ([Run Economy → Heavy runs](run-economy.md#heavy-runs)).

## Time in a test

A test that sleeps, or waits with a time limit of its own, guesses how long the work takes: it is slow when it passes and fails when the machine is busy. A test the agent writes or changes in `implement`, `test` or `fix`:

- **waits on what says the work is done** — a join, an event, a promise or future, a channel, a callback — with no time limit of its own: the runner's timeout guards a hang;
- **sets the clock the code reads** — a clock passed in as a parameter or a constructor argument, or the framework's fake clock — and moves it; it never reads the real clock.

The code under test gives neither → when that code is in the task's diff, add the seam: a done signal, or a clock passed in. Outside the task's diff, and for a test whose criterion is the speed itself, the test waits on or reads real time, and a comment at that line names why: `real time: <the code> gives no done signal or clock`, or `real time: speed criterion`.

An integration or live test in `verify` that waits on a real service or device is outside this section; a failure it owes to that cause goes to the run map's `outside` column ([Run Economy → A test with an outside cause](run-economy.md#a-test-with-an-outside-cause)).

## Temporary tests

| Place | When | Duty |
|-------|------|------|
| workspace | Default | `/tmp/{project-slug}/scratch/tests/<task-id>/` ([Resource Cache](cache.md#temporary-workspace-tmp-discipline)); run it with the project's runner and an explicit path |
| in-tree | The runner cannot find a test outside the code's package or module | On creation, write the L1 reminder "delete temporary test `<path>`"; delete the test before review |
| rule | A project rule sets another place | As the rule says |

- A temporary test ends with its task. A temporary test in the review diff is a finding.
- Never record a workspace path in a document or a task file.

## Golden capture

A refactor under the [Refactoring Protocol](../phases/plan.md#refactoring-protocol) keeps every output of the code it restructures — what a caller or a user can observe: a return value, printed or written data, a message sent. A `covering` test that passes unchanged proves this only for the outputs it asserts. For each output of the refactored code that no `covering` test asserts, capture a golden from the old code:

1. Before the first edit, run the old code on the inputs its callers pass and on the edge cases the spec names. Save the result as a temporary test whose expected value is that output ([Temporary tests](#temporary-tests)).
2. Write the comparison policy into the Refactor phase's `Goldens:` field ([Refactor Phase Format](../phases/plan.md#refactor-phase-format-in-plan)): exact, or the fields that change between runs (a time, a random ID, the order of an unordered set) with how each is normalized. A field leaves the comparison only with its reason in the policy.
3. After the refactor, run each golden with the task set. A mismatch the policy does not explain means the behaviour changed: restore it, or stop — the change is not a refactor and takes the spec route ([do → Change Classes](../phases/do.md#change-classes)).

A golden ends with its task, like every temporary test; one that exposes complex behaviour moves into the project tree as a permanent test with reason complex ([Choosing the form](#choosing-the-form)). An output that cannot be captured (the old code cannot be run) is `unobserved` with its reason.

## Task test set

| Part | Holds |
|------|-------|
| temp | The task's temporary tests |
| own | Permanent tests created or changed in the task's diff |
| covering | Permanent tests found for the code in the task's diff |

Find `covering` from traceable IDs in tests, code↔test file pairs and imports. No source gives a test → use the tests of the same module. No module → `unobserved` "no tests found". The full suite is never `covering`.

## When the runner takes no test paths

The task set runs narrow when the runner takes only a directory, a package or a project too. Take the first way that works:

1. **Its own selector** — a filter by name or tag, an environment variable, a configuration that lists the files.
2. **A temporary run place** — `/tmp/{project-slug}/tasks/<task-id>/run/` ([Resource Cache](cache.md#temporary-workspace-tmp-discipline)): links to the code under test and to the task set's test files only — copies where the runner does not follow links — run by the same command. It goes with the task's transients at its closure.
3. **Neither works** — the full suite runs only on the developer's request: ask in the options dialog of [Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask) — run the full suite, that run · I'll run the set — its steps · skip — the criterion is `unobserved`: "no narrow run for the runner" ([Evidence Discipline](evidence-discipline.md)). Under `Autonomy: full` the full suite does not start: the criterion is `unobserved` with that reason, and the final report gives the steps. A full suite that includes a known heavy test (the run map's `heavy` column) is a heavy run: the question names its kinds and cost as [Run Economy → Heavy runs](run-economy.md#heavy-runs) asks, and the answer is its go. A delegate does not ask: it returns the case — the runner, the ways tried, the full-suite command — to its initiator, who asks.

The way found goes to the run map's `test` column ([Run Economy → Run map](run-economy.md#run-map)); the next task takes it from there.

## When to run

| Moment | Runs |
|--------|------|
| After an edit | The task-set tests that cover the edited code; an edit without executable code (comment, docs, formatting) runs nothing |
| `test` phase | The whole task set, once, after the edits are complete |
| `fix` verify step | The whole task set, once, after the fix |

A test that passed after the last change to the code it covers is not run again: its [run record](run-economy.md#reuse) answers, at a gate and a sign-off too ([Verification Economy](verification-economy.md)).

**The set named before the run.** Before each test run in `implement`, `test` or `fix`, one line in the chat names the set: `Test set: <files> — <source: temp / own / traceable IDs / file pairs / imports of <modules> / the tests of the same module>`; the run record's `inputs` takes the files ([Run Economy → Run record](run-economy.md#run-record)). A command that names no test file and no selector, and does not run in the task's temporary run place, is not the task set: it runs the full suite.

Never:

- run the full suite in `implement`, `test` or `fix` without the developer's request — under a runner that takes no test paths too ([When the runner takes no test paths](#when-the-runner-takes-no-test-paths));
- run a test again when the code it covers did not change;
- start a heavy run (a kind `data`, `memory`, `cpu` or `quota`) without the developer's go for that run ([Run Economy → Heavy runs](run-economy.md#heavy-runs));
- delete a failing test in `implement`, `test` or `fix` to get a pass — restore it, then update the test or report the failure.

## Regression test after a fix

| Condition | Result |
|-----------|--------|
| The bug is in `complex` logic | Permanent test, reason `regression` |
| The `fix` diagnosis loop found the cause | Permanent test, reason `regression` |
| A `keep` criterion or a project rule covers the bug | Permanent test, reason `spec` or `rule` |
| Otherwise | Temporary test that reproduces the bug; it ends with the task |

## The `keep` marker

The last column of the specification tables `05_01`–`05_04` is `Test` ([template](../templates/specification.md)).

| Value | Meaning |
|-------|---------|
| `keep` | A permanent test is required; reason `spec` |
| `—` or empty | A check when the case is `main` or `complex`, none when it is `exotic` ([What gets a test](#what-gets-a-test)); the agent chooses the form |

Mark `keep` only for `complex` logic or on the developer's request.

## Pruning

Scope `audit tests` ([audit](../phases/audit.md)); part of `all`. Input: the project's test tree, rules, specifications.

**Origin** of a test file, from `git log --follow`:

| Origin | True when |
|--------|-----------|
| `agent` | Every commit that created or changed the file carries an agent attribution: a `Co-Authored-By`, `Assisted-by` or `Generated-by` trailer that names an AI agent or model, or the attribution pattern of a project rule |
| `human` | At least one commit of the file has no agent attribution, an agent commit without an agent attribution trailer included |
| `unknown` | The file is outside git or has no commits |

**Steps:**

1. **Filter** — keep a file only if its origin is `agent`, it is in git and it has no uncommitted changes. Drop all other files without judgement.
2. **Judge** — select a test case only if its logic class is `trivial`, it carries no traceable ID of a `keep` criterion, no `Keep-Test` trailer of a commit of its file names it with reason `spec`, `regression` or `rule`, and no project rule requires it. A `complex` trailer gets no protection: judge the class again.
3. **Delete** — delete the selected cases; delete a file that has no cases left and that no other file uses (imports it or calls a name it defines); delete helper code that only the deleted cases used, only in files that passed step 1.
4. **Control** — run the remaining tests of the changed files and of every test file that uses a changed or deleted file; when a rule or the CI sets a coverage threshold, run the coverage check too. The suite must build and pass. On failure, restore from git the failed test file and every helper file the run changed; list them in the report.
5. **Report** — for each deleted case: file, name, reason `trivial: <sign from Logic class>`.

`--dry-run` runs steps 1, 2 and 5 and deletes nothing.

Never change a file that did not pass step 1. Never delete a `keep` test, a test that a `Keep-Test` trailer protects, or a test a rule requires. A change of this kind is restored from git at once. A rule that disables pruning makes the scope report "disabled by rule `<id>`" and do nothing else.

## Report rows

The `test` phase report has two rows in place of "New tests added":

| Row | Content |
|-----|---------|
| Permanent tests added | Each test with its keep reason |
| Temporary checks | The number of temporary tests and the criteria they checked |

## Review check

Each finding is `should`:

- a new permanent test without a keep reason in the `test` report;
- a temporary test in the diff;
- a test deleted outside `audit tests` while the code it checked stays;
- a test in the diff that sleeps, waits with a time limit of its own or reads the real clock, with no comment at that line whose reason [Time in a test](#time-in-a-test) accepts — an integration or live test that waits on a real service or device excepted.

## Project rule

A rule in `.dev_flow/rules/testing.md` may:

- extend reason `rule` to a class of tests (for example, "a test for each public function");
- disable pruning;
- set the temporary-test place;
- set the agent attribution pattern for origin.

The rule wins over the defaults of this file.
