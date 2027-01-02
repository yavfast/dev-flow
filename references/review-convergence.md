# Review Convergence — Terminate the Argument, Never the Defect

Cross-cutting sub-procedure of [review](../phases/review.md) (reads, writes the fix record), [implement](../phases/implement.md) and [verify](../phases/verify.md) (write the fix record), [concept](../phases/concept.md) and [specification](../phases/specification.md) (declare), [todo](../phases/todo.md) (receives), and [audit](../phases/audit.md) (grooms). Not a pipeline stage and no command.

It bounds the `Review → fix → re-Review` loop with a **declared criticality** the reviewer reads instead of judging, a **recurrence limit** on a single finding and a **round-3 cap** on new ones, a **path rule** for a finding that got past a closed list, and an **incremental round scope**: a repeat round reads only the fixes. A **fix record** keeps what each fix states and which owner line it was checked against. A **review level** sets how deep a round looks: the checks the reviewer opens follow the change's complexity and reach.

Advisory throughout — the Review→Verify gate criteria are unchanged. What changes is which findings can reach `blocking`.

## Functional criticality — declared upstream, read downstream

Discrete, author-declared, optional. Never a number, never a score, never assigned by the reviewer.

| Value | Means |
|-------|-------|
| `peripheral` | Cosmetics, conveniences, rare paths with no effect on the result |
| `supporting` | Failure degrades convenience, not the result |
| `core` | The functionality the area exists for |
| `critical` | Failure breaks the application or violates security or data integrity |

Declaration levels, each optional:

- **application** — `Criticality:` in the concept header. The weight of this module inside the whole application. One per concept. A spec inherits its concept's line through `Concept:`.
- **module** — `Criticality:` under a concept mechanism section (`§3.x`) or a spec entity/contract section (`§01_xx`, `§02_xx`). The weight of this part inside its own module.

**Effective criticality** = the weakest among the **declared** levels. An undeclared level does not join the comparison — a silent section inherits its document's line. `unstated` only when no level declares anywhere.

Absence is valid, is never a documentation finding, and never lowers a severity.

## Finding materiality — computed, not judged

The reviewer assigns `severity` (`must` / `should` / `prefer`) as before, and does **not** assign materiality: its report lists findings by severity, and the main agent computes materiality from it and writes the round's result ([review → Round Report](../phases/review.md#round-report)). Materiality is a pure function of `severity`, finding `type`, effective criticality and, for a security finding, its [risk](security-scope.md#risk--computed-not-judged); from round 3 the round-3 cap below also reads whether an earlier round raised the identity and whether a raise opened the finding's check in this round.

Overrides first, in order:

1. A security finding — the Security check, or a type in a security class (`vuln:*`, `missing-authz`, `secret-exposure`) — by its risk ([Security Scope](security-scope.md#risk--computed-not-judged)): `real` → `blocking`; `deferred` → `deferrable`, routed as a todo of flavor `deferred` with the trigger "before the first external exposure", not the `contested` route; `hypothetical` → `advisory`, whatever its severity. `secret-exposure` — only a real secret in a place where secrets never live ([Proportionate Caution](proportionate-caution.md#secrets)) — is `blocking` at every stage.
2. `severity: must` → `blocking`

Then the table (so `severity` is `should` or `prefer`):

| severity ↓ \ criticality → | `critical` | `core` | `supporting` | `peripheral` | unstated |
|---|---|---|---|---|---|
| `should` | blocking | blocking | advisory | deferrable | blocking |
| `prefer` | advisory | advisory | advisory | deferrable | advisory |

- **blocking** — spawns the next round. The round's **mode** (`full` / `confirm`) is computed from the fix, not from the finding — see [Verification Economy](verification-economy.md).
- **advisory** — reported to the developer, spawns no round.
- **deferrable** — routes to the todo register at once, spawns no round.

**Round-3 cap.** In round 3 and later, a `blocking` verdict of the table for an identity no earlier round of the review raised becomes `advisory`, except a finding of a check the [raise](#raise) opened in this round — that check reads the original change for the first time. Overrides 1–2 still make a `must` finding or a [real-risk security finding](security-scope.md#risk--computed-not-judged) `blocking` in every round; a finding an earlier round raised keeps its verdict and its [recurrence limit](#recurrence-limit--the-review-non-convergence-tripwire). A fix in round 3 that creates a new minor defect is reported, not argued over in round 4.

The unstated column equals the `core` column: silence never lowers a severity. `critical` reads like `core` here; it differs in [Test Economy](test-economy.md#logic-class), where a `critical` area counts as `complex` logic.

**A reviewer who holds the declaration wrong does not argue and does not lower it** — that is an evidence ↔ doc conflict for [Upstream Escalation](escalation.md).

## Recurrence limit — the `review-non-convergence` tripwire

Finding identity is `(normalized location + type)` — the dedup key of the audit `Finding`, reused unchanged.

- `must` findings and real-risk security findings block **without limit**. They must be fixed; no exit exists — except the developer's answer when the only protection restricts a function ([Security Scope → Protect, never restrict](security-scope.md#protect-never-restrict)).
- Any other `blocking` finding gets at most two rounds. The same identity raised a second time unresolved fires the tripwire.
- `deferrable` spawns no round; it routes immediately.

Symmetric twin of the `verifier-rubber-stamp` tripwire in [Application Enforcement](application-enforcement.md), opposite failure direction. Both fire together when both hold; neither cancels the other.

The limit keys on identity, so alone it does not stop a stream of new findings that each fix creates in a new location; the [round-3 cap](#finding-materiality--computed-not-judged) does. From round 3 on, only a `must` or real-risk security finding, or a finding of the checks a raise opened in that round, spawns a round, so the round count is bounded by (distinct `must` + real-risk security findings, each of which someone must fix) + 3 + the number of raises (at most two).

## List bypass — fix the path, not the list

A finding where a case got past a closed list — allow-list, no-confirm operation list, pattern, class signs — names that list in `bypassed_list` (name + `file:line` of its definition).

The fix the reviewer prescribes, and the only fix that closes the finding, **changes the path**:

- the case takes a route where the list is not the defence — a secret through an [input route](proportionate-caution.md#secret-input), a privileged command through the [project runner](proportionate-caution.md#privileged-commands); or
- the decision derives from the operation itself (`argv`, target, actual content), not from a declared field, and a case the list does not recognise falls into the stricter branch.

A fix whose only change to the decision is a member added to or removed from the list does not close the finding: it stays open under the same identity. A member beside a path change is fine — the list stays a signal. No path outside the list → [Upstream Escalation](escalation.md): the developer changes the design or declares the list the defence in a decision record of the owning document (the task file when there is none); only then does a fix that adds the member covering the case close the finding.

## The `contested` route

A tripped or `deferrable` finding — except a security finding of risk `deferred` (override 1) — leaves the loop as a todo record of flavor `contested`, beside `candidate` and `queued`. It carries **both** readings, the reviewer's and the author's, so the next session does not re-derive the argument.

- Not speculative — the YAGNI-gate does not drop it.
- Does not surface when the originating task completes — that would reopen the argument right after the commit.
- Trigger = the next deliberate change to the owning file.

**Refuse the route** when: an override fired (`must` / security), or a `blocking` finding has not tripped the tripwire, or either position is empty. A finding stays blocking when the register cannot be written.

Name every routed record in the round's result. Silent deferral is a report-ceiling violation ([Evidence Discipline](evidence-discipline.md)).

## Incremental round scope

A repeat round reviews the fixes, not the whole task again.

**Baseline.** Take a snapshot of the working tree when the round's input is captured, before the reviewer starts. Round 1 and a full round read `git diff HEAD <snapshot>`, untracked files included (no commit yet: `git diff $(git hash-object -t tree /dev/null) <snapshot>`). At the **close** of the round, write that snapshot into the task file as `baseline`, with `carry_over` — the open blocking findings, each with its identity, severity, recurrence, prescribed fix in full and bypassed list; the next round's brief passes them so, never abbreviated — the next mode and level read the severity. The snapshot is a git tree object; taking it changes no index, branch or working-tree file (it writes only unreachable objects into `.git`):

```
( i="$(mktemp "<root>/tasks/<task-id>/index.XXXXXX")" || exit 1; trap 'rm -f "$i"' EXIT
  command cp -p "$(git rev-parse --git-path index)" "$i" 2>/dev/null || rm -f "$i"
  GIT_INDEX_FILE="$i" git add -A && GIT_INDEX_FILE="$i" git write-tree )
```

It prints the tree hash; untracked files are in it, ignored files are not. `<root>/tasks/<task-id>/` is the task's directory under the [workspace root](cache.md#layout-by-owner), written out in full and created before the command — no temporary file lies loose in the system temporary directory. Its one temporary file is the copy of the index, removed by itself — never a directory: a harness may refuse a recursive removal whose target is a variable. `command` passes by an alias such as `cp -i`, which would wait for an answer before it writes over the file. The next round takes its own snapshot and reads the delta as `git diff <baseline> <snapshot>`.

**Several repositories.** With two or more [repositories of the task](git-workflow.md#repositories-of-the-task), each takes its own snapshot by the command above run in it, and every diff of this section is read in each; `baseline` holds one tree hash per repository, as `<path>=<hash>` — `<path>` its top level relative to the project root, `.` for the project repository — the project repository first. A file the project repository ignores and a nested one does not ignore is in the nested one's snapshot. A repository with no entry in the baseline reads `git diff HEAD <snapshot>` as its delta (no commit yet: `git diff $(git hash-object -t tree /dev/null) <snapshot>`).

**A second review in one task.** Rounds are counted within a review, not within the task. A review closes with a round that leaves no open `blocking` finding; until then every later round belongs to it, whatever files were added since. After it closes, a later round over the change set it read — an applied advisory, a fix the developer asks for, a change after a declined commit — goes on with its count. After it closes, a round over a change set it did not hold — the specification, the plan and the shipped files after a review of the concept alone — opens a new review: its first round is round 1 in every rule of this file, except that an identity the closed review routed to a todo stays with that record and its trigger; its rows in the Review Rounds table carry the review's name before the number (`impl 1`).

Round 1 reads everything, and so does a round with no reachable baseline (no git, or the baseline object is gone) — its one full reason.

Otherwise the round reads **delta ∪ carry-over**:

- **delta** — everything changed since the baseline: the fixes and any other edit since, so a regression introduced into an already-reviewed file stays in scope. A changed spec, plan or rule is in the delta like any other file; one no snapshot holds (a `docs/` or `.dev_flow/` that every repository of the task ignores) that changed since the baseline is named in the brief with its changed sections, and code it breaks is in scope like code a changed function breaks.
- **carry-over** — previously open findings, whether or not their file changed, so moving code cannot close a finding.

The reviewer reads unchanged code only as the context of the delta. It raises a finding only in the delta, or in unchanged code the delta breaks (a caller of a changed function). One exception: a `must` defect or a real-risk security finding it sees outside the delta is still reported, and classified as usual.

An empty delta with a non-empty carry-over is a legitimate round. Every part empty means no round is needed.

The reviewer's report names the round's scope — `delta` with its baseline, or `full` with its reason; the round's result adds the round mode. A full round with no named reason, or a delta round with no recorded baseline, violates the no-silent-truncation rule.

Scope and mode are independent: scope says **what the round reads**, mode says **who performs it**. A `confirm` round reads the fix diff against the prescribed fix; `must` and real-risk security findings never reach it (discriminator D1). The [level](#review-level--how-deep-a-round-looks) of a `full` round says **which checks the reviewer opens**.

## Fix record — what a fix states and what it was checked against

A reviewer writes a prescribed fix from the delta, not from every file the new sentence touches, and the author of a fix writes it from the finding. A fix that states a fact of its own can contradict an owner neither of them opened: it closes one finding and seeds the next round's. The fix record makes the check of that fact a written step.

**When.** After a fix of a review finding is applied — a `blocking` finding of a failed round, or an advisory applied after the review — or a fix of a verification failure in the [verify fix cycle](../phases/verify.md#fix-cycle), and before the repeat round's mode is selected ([Verification Economy](verification-economy.md#discriminator--re-verifying-a-known-fix)). The agent that applied the fix writes it, in the write round of the fix step. A change of the agent's own in that round that states a new fact gets a line too, its identity `own change <file>:<line>`.

**Where.** The task file, in the list `**Fix records:**` under the Review Rounds table — one line per fixed finding, and one per own change that states a new fact:

```
- <round> · <identity> — <form> · new facts: <fact> ← <owner file>:<line>; … | — · other places: <changed | left: reason> | —
```

- **round** — the round that raised the finding; `verify` for a verification failure, its identity the failed check.
- **form** — `as prescribed`: the diff is the prescribed text; `in the author's form`: the same fix in other words or in another place; `wider than prescribed`: the fix changes more than the finding named.
- **new facts** — each fact the fix states that the text before it did not: an order, a moment, an anchor, an owner, a condition, a number, a record a step now reads. Each names the line of the file that owns the fact, read before the fix was applied. Where the owner and the prescription disagree, the fix states the fact as the owner holds it and its form is `in the author's form`. A fact the fixed line itself owns is written `← own`: it names no owner line, so the round runs `full` and the reviewer reads that fact in the delta. `—` when the fix states none.
- **other places** — the other lines that state a fact the fix changed: `changed`, or `left` with the reason; `—` when no other line states it.

The list stays in the task file with the table. A record holds no output, diff or narrative ([Context Hygiene](../phases/status.md#context-hygiene)).

**Who reads it.**

- The mode selection: a fix with no record, or with a new fact that names no owner line, runs `full` (discriminator D6).
- The brief of a repeat `full` round carries the records of the fixes of review findings and verification failures made since the previous round. The reviewer opens the owner lines they name first, then reads the delta for a new fact a record lacks. A record says where the author looked; it is never evidence that the fact holds.

A new fact of a fix that its record lacks, or one the owner line contradicts, is a finding of the Fix records check ([review step 2](../phases/review.md#pre-commit-review-procedure)).

## Review level — how deep a round looks

A `full` round runs at a level. It sets which checks of the [pre-commit review](../phases/review.md#pre-commit-review-procedure) the reviewer opens — step 2 marks the levels of each check — and how far the reviewer reads past the diff.

| Level | Reads past the diff | Fits a change that |
|-------|---------------------|--------------------|
| `formal` | nothing — except the reads a security finding's risk argument needs ([Security Scope → Risk argument](security-scope.md#risk-argument)) | holds no executable code and changes no contract, data structure or mechanism — comments, docs, formatting, text ([When to run](test-economy.md#when-to-run)) |
| `quick` | the callers of every changed symbol ([Symbol reach](impact.md#symbol-reach)) | changes logic of class `trivial` ([Logic class](test-economy.md#logic-class)) whose callers lie in one module, and no contract, data structure or mechanism |
| `standard` | as step 1 of the review lists | anything else: `complex` logic, callers in several modules, a changed contract, data structure or mechanism, a new entity, an area of effective criticality `critical` |
| `deep` | each changed file whole; the [Impact Walk](impact.md) radius — dependent documents, code bindings, active tasks; the consistency of the area's concept, spec, plan and code ([Detecting Conflicts](../phases/review.md#detecting-conflicts)); the [negative sweep](../phases/specification.md#negative-sweep) of each changed contract | the developer asks for it |

**Choosing.** Before a `full` round the main agent chooses its level by the change's complexity and reach, with the last column as the guide. The reason names the facts read — whether the diff holds executable code, the logic class, the modules the callers lie in, a changed contract, the effective criticality; "it looks simple" is not a reason ([Application Enforcement](application-enforcement.md)). Doubt between two levels → the higher one. A change of the map's Layers table or of its `Not mapped yet` list is at least `quick`: the [Architecture check](architecture-check.md#judging-the-lines) opens from there. A level the developer names for the task wins over the choice, either way; the [raise](#raise) still lifts a later round above it, and a level the developer names later wins over both. `deep` comes only from the developer. A later round runs at the highest of the previous `full` round's level, the [raised](#raise) level, and the level its delta would get on its own — the last only when the developer named no level; a level the developer names after the previous `full` round takes the place of all three.

**What a level never narrows.** A round at any level reports a `must` defect or a real-risk security finding it sees, outside its checks or the diff included, as a delta round reports one outside the delta. Materiality, the round mode and the gate criteria do not depend on the level. A check the level does not open is listed in the report's `Unobserved` section in one line — `not opened at level <level>: <checks>` — never omitted ([Verification Economy](verification-economy.md#suppression-is-written-never-silent)).

### Raise

A finding at `formal` or `quick` that has `severity: must`, is a [real-risk security finding](security-scope.md#risk--computed-not-judged), or comes from the No regressions check raises the next `full` round one step: `formal` → `quick` → `standard`. Such a finding shows the change reaches further than its level assumed. A raise never reaches `deep`, and a level never goes down within the review unless the developer names a lower one. A `should` finding of another check raises nothing; its fix goes to the round mode selection as usual ([Verification Economy](verification-economy.md#discriminator--re-verifying-a-known-fix)).

The checks the raise opens never ran over the task's change, so they read the whole diff — `git diff HEAD <snapshot>` of this round, as round 1 reads it, untracked files included (no commit yet: `git diff $(git hash-object -t tree /dev/null) <snapshot>`) — while the checks the previous level opened read delta ∪ carry-over. The report names the scope `delta, raised checks full`.

## Degradation

A project that declares nothing runs every area as `unstated`: criticality and materiality become no-ops, and the recurrence limit alone carries convergence. The procedure uses documentation when it exists; it does not require it.
