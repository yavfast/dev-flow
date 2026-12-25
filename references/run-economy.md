# Run Economy — A Build or Test Runs Once per State, at the Narrowest Scope and the Cheapest Variant

Cross-cutting sub-procedure of [implement](../phases/implement.md), [test](../phases/testing.md), [fix](../phases/fix.md), [review](../phases/review.md) (the `confirm` round, the fix of a failed round), [verify](../phases/verify.md) and of every delegate that builds or tests. Not a pipeline stage and no command. Which tests run is [Test Economy](test-economy.md#task-test-set); this file decides when a build or a test run repeats, how wide a build is, which variant it builds, and when a heavy run may start. A project rule in `.dev_flow/rules/` overrides its defaults.

## Contents

- [Why this exists](#why-this-exists) — a run on an unchanged state repeats a known answer; a full build answers a question nobody asked
- [The rule](#the-rule) — once per state, the narrowest scope, the cheapest variant, a record read in place of a run, the light form of a scenario, a heavy run only on the developer's go
- [Run record](#run-record) — what each run writes to the session working memory
- [Run directory](#run-directory) — one directory a run key under the workspace root, how a program's output is directed there, the three parts of a run's output and when each is removed
- [Reuse](#reuse) — when a record answers in place of a run; gates, sign-offs and delegates read it; a failure is not re-run on the same state; a test with an outside cause runs after its check, and its known failure is cited, not diagnosed
- [Build scope](#build-scope) — the question picks the build; when the full or release build runs
- [Fast variant](#fast-variant) — what a test or debug build turns off, and where those checks run
- [Heavy runs](#heavy-runs) — a run that spends much data, memory, CPU or a limited quota beyond the light form: its light form first, a heavy run only on the developer's go
- [Run map](#run-map) — the project's commands per module, where each directs its output, its heavy tests and its tests with an outside cause, a procedural project skill
- [Local switches](#local-switches) — speed switches the agent turns on without asking, and what is not one
- [Process improvement](#process-improvement) — a wide or slow run becomes a run-map line, a tool, or an `improvement` for the developer
- [Boundaries](#boundaries) — what the economy never skips

## Why this exists

A build or a test run costs the developer minutes and the context the tokens of its output. A run on a state that has already passed repeats a known answer. A full or release build after a change in one module answers a question the change did not ask. Neither adds quality; both delay the result. A heavy scenario — a large file downloaded to a device, a load run, a loop of calls on a metered account — spends what the developer pays for or has little of, to answer a question a light one answers.

## The rule

- A build or a test runs only when no result is recorded, something the run reads changed since its last result, or the outside cause a failed result named changed ([Reuse](#reuse)).
- A run answers one question: take the narrowest scope that answers it ([Build scope](#build-scope)), the cheapest variant ([Fast variant](#fast-variant)) and the light form of a scenario; a heavy run starts only on the developer's go ([Heavy runs](#heavy-runs)).
- Each run writes a [run record](#run-record). A gate, a sign-off, a report, a `confirm` round and a delegate's claim read the record; none of them is a reason to run again.
- A run the economy leaves out is named where it runs instead (verify, CI) or written `unobserved` with its reason ([Evidence Discipline](evidence-discipline.md)).

## Run record

One row per run key in the `runs` file of the [session working memory](cache.md#session-working-memory-l1), replaced by key — one JSON object per line, the fields below as its keys (`result` as `{exit, passed, failed, cause, check}`, `null` for what does not apply), so a tool reads it without guessing; a line that does not parse is reported, the other lines still read:

| Field | Holds |
|-------|-------|
| `key` | The command line and its working directory |
| `inputs` | The paths the run reads: the module directories it builds or tests and the modules they depend on, the build files and build logic of the root and of those modules (settings, version catalogs, `buildSrc`, included builds), the test files it runs |
| `state` | The working-tree snapshot taken right before the run — the tree hash of [Incremental round scope](review-convergence.md#incremental-round-scope) |
| `variant` | `type-check` / `debug` / `release`; the switches that turned checks off; the [local switches](#local-switches) on; the toolchain version |
| `result` | The exit code; for tests, the counts passed and failed; for a failure whose log names a cause outside the inputs — a device or a service down, the network, a local switch — that cause; for a run of a test the run map's `outside` column lists, the value its check measured right before the run, in `check`; copied into `cause` only past the threshold ([A test with an outside cause](#a-test-with-an-outside-cause)) |
| `duration` | Wall time |
| `count` | How many times this key ran in the session; carried over when the row is replaced |
| `log` | The full output, at a path inside the key's [run directory](#run-directory) |

Run with the output written to the `log` path; read the exit code and the failing lines, never the whole log ([Delegation for Focus](delegation.md#the-habit-that-makes-it-pay-off)). Write the row right after the run, pass or fail; the same step removes the run's by-products ([Run directory](#run-directory)). A delegate that builds or tests returns the row of each run in its report; the initiator writes them into its own working memory ([subtask → Step 5](../phases/subtask.md#step-5-receive-the-full-report-and-integrate)).

## Run directory

Every file a build, a test or a run of the application writes lands in one **run directory** under the [workspace root](cache.md#the-root), and nothing a run needed only for itself outlives it — a browser profile or a build copy left after each of tens of runs is what fills a machine's temporary filesystem.

**Where a run writes** — before the run starts:

1. The run directory is `<root>/tasks/<task-id>/out/<run-name>/` (`out/<run-name>/` of the session's area — [Resource Cache → Layout by owner](cache.md#layout-by-owner) — for a run outside a task; for a delegate, `out/<run-name>/` under the directory its brief's `Workspace:` line names). `<run-name>` is 1–4 kebab-case words, `[a-z0-9-]`, at most 32 characters, one name per run key: the same key always takes the same name. A run of the same key writes into the same directory, emptied before the run starts — its `cache/` excepted: on disk lies the output of one run of a key.
2. A program that writes to the system temporary directory by default gets its place explicitly — by its own parameter or setting for the output, the profile, the cache; where it has none, by the temporary-directory variable set for that one command to `<run directory>/tmp/`.
3. A run gets a directory of its own — `<run-name>_<YYYYMMDD>_<HHMMSS>/` beside the key's — only when runs of one key go in parallel or their outputs are compared. Whoever gives it removes it once its result is read or the comparison is made.
4. A wrapper script the agent writes to start a run removes the run's by-products itself at its end, at any exit — an interrupted one included.
5. A place the program writes to that neither means of step 2 can move is a place row with the ground `not-directable` ([Resource Cache → Also the other temporary directories](cache.md#also-the-other-temporary-directories)).
6. A cache the program writes into the project tree and no means of step 2 can move — a bytecode or build cache — is the project's build place, not a temporary file: it gets no place row and is not removed as one; when the project's ignore rules do not cover it, the phase report names it once and offers an ignore entry.

**What a run wrote**, in three parts — decided by purpose, never by size or type:

| Part | Is | Examples | Goes |
|------|----|----------|------|
| result carrier | What the run record is read from | the full log, a report file | replaced by the next run of the key; removed with the run directory |
| diagnosis material | What a failure is diagnosed from | captures, traces, dumps, the state at the failure | the run passed → in the step that writes its run record; the run failed → with the next run of the key, which empties the run directory, or with the decision not to fix the failure |
| by-product | Everything else the run wrote — needed by the run alone | browser profiles, build copies, caches, components the run downloaded | in the step that writes the run record, at any result |

A file no result is read from and no failure is diagnosed from is a by-product. A cache that the next run of the same key reuses is needed beyond the run and is no by-product of it: it lies in `<run directory>/cache/`, survives the emptying of the directory, enters the workspace measurement, and goes at the stage boundary after the last planned run of the key — at the latest with the run directory.

**After a run**, in this order, in the step that writes the run record:

1. Read the result and write the run record.
2. Remove the by-products — at any result, also when the run was interrupted or killed: then in the step where the agent learns that it ended.
3. Remove the diagnosis material when the run passed. After a failure it stays while the failure is diagnosed; it goes with the next run of the key, or in the step that records the decision not to fix the failure — what a later diagnosis needs is first written into the run record's `cause` or into a todo.
4. The result carrier stays — until the next run of the key, the [boundary pass](cache.md#boundary-pass) for a run outside a task, or the task's closure.

Each removal goes through the [removal guard](cache.md#removal-guard). A capture worth keeping across sessions is promoted to the cache first ([Resource Cache](cache.md)).

## Reuse

Before a build or a test run, take a snapshot and look up the record of the same key:

| Verdict | True when | Action |
|---------|-----------|--------|
| `reuse` | The record passed, nothing in the `run` row below holds, and every path `git diff --name-only <record state> <snapshot>` lists lies outside the run's reach — in a module the run neither builds, tests nor depends on, and outside the root build logic — or holds no executable code: comments, docs, formatting ([When to run](test-economy.md#when-to-run)). The no-executable-code exemption holds only for a compile or a test run, whose result cannot depend on them; any other run (lint, formatting, static analysis, documentation generation) reuses only when no path in its reach changed. A path neither placed outside the reach nor exempted counts as a change | Do not run; cite the record — key, state, log |
| `known-failure` | The record failed and nothing in the `run` row holds | Do not run; the failure stands — fix it; a failed test the run map's `outside` column lists, its check past the threshold as the record's `check` names it, is a known failure: cite the column's record — no diagnosis, no todo; every other failed test of the record stands ([A test with an outside cause](#a-test-with-an-outside-cause)); a failure suspected flaky goes to the [diagnosis loop](../phases/fix.md#diagnosis-optional) (see [Boundaries](#boundaries)) |
| `run` | No record; a path in the run's reach changed that the `reuse` row does not exempt; a git-ignored or out-of-tree file the run reads, an environment variable, a local switch or the toolchain changed since the record — the snapshot does not hold them; or the outside cause a failed record names changed — a measured one when its check now passes | Run; write the record |
| `undeterminable` | No git, or the snapshot fails | Run — absence of a fact favours the run ([Verification Economy](verification-economy.md#the-rule)) |

A passing record of a wider run on the same state — the module's whole test task, the full suite — answers a narrower one too.

**Where a record answers in place of a run.** The gate criteria that tests pass ([Test -> Review](../phases/testing.md#gate-check-test---review), [Verify -> Commit](../phases/verify.md#gate-check-verify---commit)), the D5 discriminator of a `confirm` round ([Verification Economy](verification-economy.md#discriminator--re-verifying-a-known-fix)), the phase reports and the commit sign-off read the passing record whose verdict for the current state is `reuse`. A delegate's claim is checked against its record — its `state` equals the initiator's snapshot and its `log` shows the exit — never by a run of the initiator's own.

**A failed run is not repeated on the same state** — unless the cause outside the inputs its record names changed since. A result that changes with no change of its inputs or of such a cause is a flaky test or build: report it and file a [todo](../phases/todo.md); never re-run until green. Before you call a failure flaky, diagnose it or file a todo for it, read the run map's `outside` column: a test it lists for the cause its record names is a known failure — cite the column's record, file nothing again. For a test the column does not list, the machine's load is no cause: the failure stands — fix it or diagnose it; a cause the diagnosis measures goes to the column ([Run map](#run-map)).

### A test with an outside cause

A test the run map's `outside` column lists has a result that depends on a cause outside its inputs — the machine's load, the network, a device or a service:

- **Check first.** Right before its run, run the column's check and write the value into the run record's `result` as `check`. Past the threshold, that value is the cause of a failure of the test: it goes into `cause` too.
- **No run beside it.** While a test whose cause is the machine's load runs, start no other run of your own or of a delegate you start — a type-check, a build, another test run.
- **Run, then cite.** A check past the threshold does not stop the run. A failure of a listed test with its check past the threshold is a known failure: not flaky, not diagnosed, no todo — cite the column's record. The failed listed tests run again on their own once their check passes — the `run` verdict.
- **The gate asks.** A gate that needs their result while the check still fails asks the developer in the options dialog of [Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask): wait for the check · I'll run it — the steps of [verify → Manual Verification](../phases/verify.md#manual-verification) · skip — the criterion is `unobserved`: "outside cause: <the value> past <the threshold>" ([Evidence Discipline](evidence-discipline.md)). Under `Autonomy: full` it is `unobserved` with that reason, and the final report gives the steps.
- A failure of a listed test with its check under the threshold is an ordinary failure: fix it, or report it as flaky by the rule above.
- A task whose request is that test or the record its row names diagnoses its failure like any other: the citing above does not apply to it.

## Build scope

The question picks the build. Take the first row that answers it:

| Question | Build |
|----------|-------|
| Does the edited code compile? | The compile or type-check task of the touched modules — `cargo check -p <crate>`, `tsc --noEmit -p <package>`, `./gradlew :<module>:compileDebugKotlin`, `go build ./<package>/...`, `mvn -pl <module> compile` |
| Do the task's tests pass? | The test task of the touched modules with explicit test paths; the runner builds what they need |
| Does the changed behaviour work in the running app? | The debug variant of the app module |
| Does the change break the modules that use a changed shared module? | The build of its dependents — `./gradlew :<module>:buildDependents`, `mvn -pl <module> -amd` — in verify, at the regression level |
| Does the shipped artifact work? | The full or release build, under [When the full build runs](#when-the-full-build-runs) |

Builds are incremental: no `clean`, no cache wipe, no daemon stop — unless the failure observed is stale output, or the build configuration or the toolchain changed.

Never in `implement` or `test`, nor in `fix` outside [its Verify step](../phases/fix.md#step-4-verify), without the developer's request: a build of the whole project where a module build answers, of the dependents, or of a release variant.

### When the full build runs

Once per task, in [verify](../phases/verify.md) — on the `fix` route, in [its Verify step](../phases/fix.md#step-4-verify) — after the last code change, when the diff touches what the full or release build changes:

- the build configuration, the dependencies, the toolchain version;
- shrinking or obfuscation rules;
- code reached by name — reflection, serialization, dependency injection by string, native bindings;
- code or resources of the release variant only.

Or when the developer asks. Otherwise the verify report — on the `fix` route, its result report — names CI as its place; with no CI it is `unobserved`: "release build not run: the diff touches none of what it changes".

## Fast variant

A test or debug build turns off what its question does not need:

- shrinking, obfuscation and release optimization;
- release signing;
- lint, static analysis, documentation generation;
- variants, flavors and ABIs the check does not use.

Use what the build already offers — a debug variant, a one-flavor task, a task exclusion (`-x lint`), a property the build reads — or a [local switch](#local-switches).

**Checks turned off run after the last code edit.** Lint and static analysis run once on the touched modules, after the last code edit and before the review; a failure is fixed like a failing test. A fix of a review or a verify finding that edits code runs them again on the modules it touched, unless their record's [Reuse](#reuse) verdict is `reuse`. Shrinking and obfuscation run with the full build when [it runs](#when-the-full-build-runs). A check with no run is named in the verify report — on the `fix` route, its result report — with CI as its place, or `unobserved` with its reason.

## Heavy runs

A **heavy run** is a test or a verification run — a test, a live scenario, a script, the fixture it generates — of one of these kinds:

| Kind | The run |
|------|---------|
| `data` | Downloads, uploads, generates, stores or processes a large volume of data: a large file, a large data set, many files |
| `memory` | Holds a large share of the memory of the machine or the device it runs on |
| `cpu` | Keeps the processors busy for long: a load, stress, soak or fuzzing run, a benchmark |
| `quota` | Spends a limited resource of an account, a device or a service — storage, traffic, API calls, messages, paid usage — beyond its light form |

This file fixes no number. Before the run, name the cost of each kind against the machine, the device and the account the run uses — what it moves, holds or spends, and the limit you know — and judge it. A cost you cannot judge before the run — the size of what it downloads, a limit of the account or the device you cannot rule out — makes its kind apply. A project rule in `.dev_flow/rules/` may set thresholds or add a kind; the rule wins. A build is not a heavy run: [Build scope](#build-scope) sets its width.

**Light form first.** A scenario takes the smallest input, the fewest calls and the shortest run that answer its question — a small file when the question is "does the download work", one request when it is "does the call succeed". A heavier form only when the question is about the scale itself: a size limit, the resume of a large transfer, a memory ceiling, behaviour under load.

**Only on the developer's go.** A heavy run the question needs never starts by default. Before it, ask the developer in the options dialog of [Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask), naming the run (the command or the scenario), its kinds with their cost, the question it answers, and why the light form does not answer it:

| Answer | Then |
|--------|------|
| run it | You run it — that run only |
| I'll run it | Give the steps of [verify → Manual Verification](../phases/verify.md#manual-verification), its cost among the prerequisites, and wait for the developer's result |
| skip | Not run: its criterion is `unobserved` — "heavy run skipped by the developer" ([Evidence Discipline](evidence-discipline.md)) |

- The go covers the run it names; a repeat, after a fix too, asks again unless the go named repeats. A request of the developer that names the run is its go.
- A suite or a test task that includes a known heavy test — its tag, its name, the run map's `heavy` column — is a heavy run: exclude that test by the runner's selector and ask for it on its own.
- A delegate never starts a heavy run whose go its brief does not carry: it returns the run — the command, the kinds, the cost, the question, why the light form does not answer it — to its initiator, who asks.
- Under `Autonomy: full` a heavy run with no go does not start: its criterion is `unobserved`, and the final report gives its steps for the developer.
- A run that triggers a payment, a subscription, or billing is `money` on the [hard floor](proportionate-caution.md#hard-floor): asked there, under any `Autonomy`.
- Write one Activity line per heavy run — the run, its kinds with their cost, the question it answers, why the light form does not answer it, and the developer's answer; the phase report names each heavy run — run on the go, run by the developer, skipped, or not started under `Autonomy: full` (with its steps for the developer).

## Run map

The project's commands, so that no task works them out again: a procedural project skill `.dev_flow/skills/build/run-map.md` ([Procedural Skills](procedural-skills.md)), domain `build/` in `.dev_flow/skills/_index.yaml` with topics `build`, `test`, `run` and `applies_to: { phases: [implement, test, fix, verify] }`. It is project-specific usage, not build-tool basics ([Non-Triviality Filter](../phases/skill.md#non-triviality-filter)). One row per module:

| Column | Holds |
|--------|-------|
| `module` | Its path |
| `check` | The compile or type-check command |
| `build` | The narrow build command, with the fast-variant switches |
| `test` | The command that runs given test files, with a placeholder for them; for a runner that takes no test paths, the recipe that narrows it — its selector, or the temporary run place ([When the runner takes no test paths](test-economy.md#when-the-runner-takes-no-test-paths)) |
| `suite` | The full suite command — in verify, or on the developer's request ([When to run](test-economy.md#when-to-run)) |
| `full` | The full or release build command |
| `off` | The checks the fast variant turns off, and where each runs |
| `heavy` | The module's tests and scenarios that are [heavy runs](#heavy-runs), their kinds and cost, and the runner's selector that excludes them |
| `outside` | The module's tests whose result depends on a cause outside the inputs — the machine's load, the network, a device or a service: the cause, the command that checks it and the threshold past which the tests fail, and the todo or plan backlog item that tracks them ([A test with an outside cause](#a-test-with-an-outside-cause)) |
| `output` | How each command's output is directed into the run directory — its parameter or setting, or the temporary-directory variable; what the command leaves as by-product; a place it writes that cannot be directed ([Run directory](#run-directory)) |
| `time` | The duration of each command from the run records, with the date |

Its `version_or_context_scope` names the build tool and its version.

- **Read** before the first build or test run of a phase — its `outside` rows for every module whose tests the run includes too; the skills gate finds it by its phases.
- **Write** at the [Transition Checkpoint](experience-capture.md#transition-checkpoint--the-primary-cadence), without asking, as owner `skill`: a command narrower or faster than the map holds, or the first one for a module — a recipe that narrows a runner that takes no test paths too; a heavy test or scenario the task met; what the task learned of a command's output — how it is directed, its by-products, a place that cannot be directed; a test whose outside cause the task measured — failed with its check past the threshold and passed with it under, on one state — with both values and the record that tracks it: the one the todo Dedup finds, else a todo filed then and named in the phase report ([todo](../phases/todo.md)) — for the machine's load and a test whose criterion is not the speed itself and that itself sleeps, waits with a time limit of its own or reads the real clock, that record is the rewrite of the test by [Test Economy → Time in a test](test-economy.md#time-in-a-test): in the todo filed then, or merged into the one the Dedup finds; a newer duration replaces an older one; a command that fails on the current tree is fixed or removed.
- **Absent** → the first task that builds or tests writes it from the commands it ran; no separate pass.

## Local switches

A switch that changes only the speed of the agent's own runs — never what the committed build produces or checks when CI or another person runs it — is turned on without asking:

- a flag or an environment variable of the run: build cache, parallel execution, configuration cache, a kept daemon, offline mode while the dependencies are unchanged, memory;
- a line in a project-local file git ignores (`local.properties`);
- a line in a user-level build configuration (`~/.gradle/gradle.properties`) — it changes every project on the machine.

A switch written to a file is recorded as a `software` entry of `.dev_flow/profile/environment.md` — the file and the key, the new value and the old one, the measured effect ([Adaptation Profile](adaptation-profile.md#entry-form)) — and named in the phase report, so the developer can revert it.

Not a local switch: a change of a committed file or of the CI configuration — that is an [`improvement`](#process-improvement). A flag of the agent's own run that skips a check (`-x lint`) is the [fast variant](#fast-variant); the check runs as that section says.

## Process improvement

The run records measure the process. Two [Delay watch](delivery-focus.md#delay-watch) signals read them, `wide-run` and `slow-run`:

| Signal | Correction now | Lesson at the Transition Checkpoint |
|--------|----------------|--------------------------------------|
| `wide-run` | Narrow the run by [Build scope](#build-scope) and [Fast variant](#fast-variant); a scenario heavier than its question → its light form; a heavy run started with no go → stop it and delete the large files it created ([Heavy runs](#heavy-runs)) | The narrow command → the run map; a heavy test or scenario → its `heavy` column |
| `slow-run` | Look for a faster route the build offers — a narrower task, a fast variant, a [local switch](#local-switches); found → use it | Found → the run map; changed paths mapped to commands by hand in this task and an earlier one → a `tool` of kind `operation` ([Promote](project-tools.md#promote)); a route that needs a committed change → `improvement` |

**`improvement`** — a change of the project's committed build, test or CI setup that removes a measured delay: a debug variant without obfuscation, module-level tasks, a build cache, test sharding. A todo names the change, its measured cost (duration × `count`, from the records) and the expected saving; the phase report and the commit sign-off name it ([Developer Checkpoints](developer-checkpoints.md)). It is built only after the developer's yes, as its own task through the pipeline.

## Boundaries

- A run with a path in its reach changed that the `reuse` row does not exempt is never skipped; a run a project rule requires runs; a heavy one of either waits for the developer's go ([Heavy runs](#heavy-runs)); no gate criterion and no developer checkpoint moves.
- The scope follows the question, never the cost: a question the narrow run cannot answer gets the wider run — a heavy one on the developer's go ([Heavy runs](#heavy-runs)).
- A missing fact favours the run: a fresh session with no records runs once. Not a heavy run: a cost you cannot judge makes its kind apply ([Heavy runs](#heavy-runs)).
- A [diagnosis loop](../phases/fix.md#diagnosis-optional) runs its reproduction on one state as often as the diagnosis needs — the reuse verdict and the failed-run rule do not apply to it; a heavy reproduction still waits for the developer's go ([Heavy runs](#heavy-runs)); a known failure of a test the `outside` column lists does not enter it — unless the task's request is that test or the record its row names: then its failure is diagnosed like any other ([A test with an outside cause](#a-test-with-an-outside-cause)).
