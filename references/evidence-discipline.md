# Evidence Discipline — Name What Fired, Not What Exists

Cross-cutting sub-procedure of [audit](../phases/audit.md) (`rules`/`skills` scopes), the harvest step of [Experience Capture](experience-capture.md), which runs in every phase, and the reports of [test](../phases/testing.md) / [verify](../phases/verify.md) / [review](../phases/review.md) / [audit](../phases/audit.md). Not a pipeline stage and no command. It supplies one vocabulary — **evidence state** — plus the consumers that speak it.

Advisory throughout — no consumer adds a blocking gate.

## Evidence state

Discrete values on a project-knowledge artifact (rule, skill, project tool), ordered by strength — never a numeric score. Recorded as an **optional** `evidence:` key on the artifact's `_index.yaml` entry — for a project tool, in its usage file `.dev_flow/tools/usage/<name>.yaml` ([Project Tools](project-tools.md#use-accounting)); a missing key reads as `unobserved`.

| State | Means | Admissible source |
|-------|-------|-------------------|
| `unobserved` | Observation boundary cannot decide | no source; runtime cannot observe the action; conditional phase never activated |
| `present` | Artifact exists in the catalogue | the write itself |
| `wired` | A relevant action can reach it | its name entered a Pre-Action Marker ([Application Enforcement](application-enforcement.md)) |
| `exercised` | It fired and a result was retained | `tripwire` by-product · `gate-result` · a skill's `check` applied · a tool run's exit code |
| `outcome-supported` | A later comparable window confirmed the benefit | `improved` verdict from ledger reconciliation |

Record fields: `state` · `source` · `observed_at` · `ref` — `source` is one token of `catalogue-write` \| `pre-action-marker` \| `tripwire` \| `gate-result` \| `skill-check` \| `tool-run` \| `ledger-verdict`. A state other than `unobserved` **requires** non-empty `source` + `ref`.

Never lower a state; `RecordEvidence` returns unwritten instead. Ageing belongs to `freshness` in [Procedural Skills](procedural-skills.md). `outcome-supported` is reachable only from reconciliation.

Standing rules:

- **Configured ≠ used.** Presence proves `present` and nothing more.
- **Count ≠ conclusion.** Numbers of rules, skills, or roles route inspection only — never a quality argument, never grounds for a finding.

Orthogonal to `promotion`/`freshness` in [Procedural Skills](procedural-skills.md); its "second convergent use" threshold reads as two recorded `exercised` observations.

## Consumer 1 — the coverage rung

Runs inside [Experience Capture](experience-capture.md)'s harvest, before a durable artifact is written. Rungs: **covered** (name the covering artifact) → **extend** (an existing artifact absorbs it) → **create** → **needs-evidence**.

Directive, not blocking: it recommends and requires a recorded reason; the caller may still create the artifact. `covered` without a named covering artifact is invalid.

Owner menu: the harvest's own ([Experience Capture → Applying experience](experience-capture.md#applying-experience--auto-apply-through-structural-gates)) plus `none` (covered) · `needs-evidence`, which are non-targets. **Narrowest durable owner wins; defaulting to `skill` is forbidden.** The covering artifact may be a tool from `.dev_flow/tools/_index.yaml`.

## Consumer 2 — the skill `check` field

Additive **optional** field on a procedural skill, beside the [Procedural Skills](procedural-skills.md) set: **`check`** — the signal that proves the procedure fired (command, check result, observable artifact). It is the only source of `exercised` for a skill; without it that state stays out of reach.

**No invented evidence.** A command, path, port, version, flag, or filename in `check` is admissible only when its source was **opened in this session** or **explicitly supplied by the user**. Otherwise record an explicit no-evidence marker, never an ecosystem default (`npm test`, `pytest`, `make build`). An L1 working-memory note counts when it records the opening with a reference; a bare mention of the name does not.

## Consumer 3 — the intervention ledger

`.dev_flow/evidence/ledger.yaml`. One entry per harvest that created a durable artifact: `id` · `lesson` · `artifact` · `owner_kind` · `problem_class` · `trigger` · `state` · `verdicts` (append-only) · `observations` (append-only). An entry with `owner_kind: tool` also carries `bypasses` (append-only) — each hand-rolled check the tool covered, with `date` · `task` · `reason` (`unknown` \| `unfit` \| `untrusted` \| `broken` \| `unavailable`) · `note` ([Project Tools](project-tools.md#use-accounting)); a promoted tool opens its entry at promotion, a legacy tool on its first bypass.

An entry with empty `verdicts` is **dormant** — it supports no claim of benefit. A ledger restored in a new session preserves continuity, never synthesizes a verdict. Opening an entry requires a named `trigger`; a second open entry for the same `artifact` + `problem_class` is rejected.

**Observations between reconciliations.** Appended to an existing entry at once — `kind` · `date` · `ref` · `note`; the harvest appends `recurred` and `exercised`, the step that gives a remedy appends `answered` (audit backfills one for an older remedy):

- `recurred` — the coverage rung gave *covered* and the lesson repeats the entry's `problem_class` or a breach of its artifact; `ref` is the task file. The agent's admission is enough: it can only lower a verdict. For a tool entry the bypass is this observation, recorded once ([Project Tools](project-tools.md#use-accounting)).
- `exercised` — the artifact fired on its sanctioned path and left a non-model by-product; `ref` is where the command and its result are recorded (tool output, gate result, tripwire). A claim of compliance without a by-product appends nothing.
- `answered` — a remedy given to the entry's artifact in answer to its recurrences: a tool promoted against its class, named in its `**Check:**` line when the tool is a `check` ([Project Tools → Promote](project-tools.md#promote) step 6), or examples or another edit of the rule by the [rule phase](../phases/rule.md) (step 6, an Example proposal); `date` is the day the remedy was given, `ref` the task file, `note` what was added. It is neither `recurred` nor `exercised`: reconcile reads it as neither; [audit](../phases/audit.md#step-6--revise-rules) Step 6.4 counts the `recurred` dated after the newest one — one of the same date is not counted: a date does not order the records of its day. An entry with none whose rule already names a `Check:` tool, or whose `### Examples` carry its recurrences, gets the `answered` that remedy implies at the next audit `rules` (Step 6.4) — `date` the later of the tool card's `provenance.promoted` and the newest date among the recurrences the Examples carry, `ref` the task file that card's `provenance.task` names or that recurrence's task file, `note` `backfilled: <tool | examples>`.

An observation is not a verdict and changes no `state`. It writes no `evidence:` key and does not count toward the promotion threshold. Several entries for one artifact → the one whose `problem_class` matches, else the newest. No entry → nothing is appended.

**Reconcile** in [audit](../phases/audit.md) `rules`/`skills` scope (entries with `owner_kind: tool` in the `tools` scope, Step 7g): every entry whose trigger is due gets one appended verdict — `improved` · `unchanged` · `regressed` · `still-unobserved` — from the window after its last verdict (after its opening while it has none): its `observations` (for a tool entry also its `bypasses`, each read as `recurred`: a `broken` bypass can give `regressed`, any other bypass at most `unchanged`) plus the artifact's evidence records. A `recurred` in the window gives `regressed` or `unchanged` (a non-`broken` bypass only `unchanged`); `improved` only without one. `state` rises to `outcome-supported` only on `improved`, with no `regressed` in history, and only when the artifact is already `exercised` (a tool: the evidence state in its usage file, or an `exercised` observation of its entry); a `regressed` in history keeps its blocker permanently. An artifact still `present` with no `exercised` ever recorded — evidence record or ledger observation — is reported as a **prune candidate** for [Procedural Skills](procedural-skills.md) curation; a tool is judged instead by the retire candidate of audit Step 7g — no `exercised` in the retention window ([Project Tools](project-tools.md#verification-in-audit)).

Absent `.dev_flow/evidence/` the reconcile step is a no-op.

### Outcome entries

The same file holds a second list, `outcomes:` — one entry per task whose intent carries an [Outcome check](task-intent.md#outcome-check): `id` (`OUT_<YYYYMMDD>_<NN>` — the opening date and the ordinal within it; immutable) · `task` (the Task ID) · `expected` (the Expected result, verbatim) · `signal` · `trigger` (changes only on the developer's word) · `state` (`open` · `closed` · `dropped`) · `verdicts` (append-only: `date` · `verdict` · `ref` · `note`). A new entry is `open` with empty `verdicts`. `closed` and `dropped` are final: a developer's verdict after that is appended, and the state stays. `ref` is a recorded command output or gate result, a file that holds a measurement, or `developer` with the quote in `note`. The list is a separate contract: the fields of an intervention entry do not apply to it, and the ledger reconcile does not read it — opening, verdicts and reconciliation: [Task Intent](task-intent.md#outcome-check). Absent `ledger.yaml`, opening an entry creates the file with `outcomes:` alone.

## Consumer 4 — the report ceiling

Applies to a phase report — [test](../phases/testing.md), [verify](../phases/verify.md), [review](../phases/review.md), [audit](../phases/audit.md).

- **A claim never exceeds its state.** "Covered" / "verified" / "clean" / "safe" require `exercised` or stronger **for the thing claimed**; at `unobserved` the strongest admissible wording is "not verified in this environment". Checked against the achieved state, not against a fixed phrase list — the evidence-conditional counterpart of [Banned Phrases](../phases/concept.md#banned-phrases).
- **`unobserved` is written, with a named reason.** A conditional phase that did not activate, and a criterion this environment cannot verify, produce a report line `unobserved` naming what is missing (no test harness, no CI, no service access, no credentials). The reason is mandatory on the same logic as `source` + `ref`; repeated identical reasons collapse into one. Silence about an unverified criterion never reads as passed.

**Not a gate verdict.** Gate criteria sets are unchanged and nothing here blocks — a form requirement at report-write time.

## Degradation

Where the runtime cannot observe an action, no source for `exercised` exists and the state stays `unobserved`; never simulate the observation ([Application Enforcement](application-enforcement.md) degrades the same way). A conditional phase that never activated is not an observation either: the artifacts it would have exercised stay `unobserved`, and its report says so per Consumer 4 — never read as clean.

Opening a ledger entry can fail (`EVD_NO_TRIGGER`, `EVD_DUPLICATE_ENTRY`) inside a harvest that is otherwise ungated: on either, skip the ledger entry and let the harvest write proceed — the write is never blocked by ledger bookkeeping. Appending an observation can fail the same way (`EVD_NO_ENTRY`, `EVD_NO_BYPRODUCT`): append nothing, the harvest proceeds.

## Where it is wired

| Touchpoint | What it carries |
|------------|-----------------|
| [Experience Capture](experience-capture.md) harvest | The coverage rung, owner menu, ledger entry opening, and observations appended to an existing entry |
| [Procedural Skills](procedural-skills.md) · [skill phase](../phases/skill.md) | The `check` field and its no-invented-evidence rule |
| [Application Enforcement](application-enforcement.md) | Its tripwire by-product is the primary `exercised` source |
| [rule phase](../phases/rule.md) · [skill phase](../phases/skill.md) index format | The optional `evidence:` key |
| [Project Tools](project-tools.md) | A tool's evidence in its usage file; `tool-run` as an `exercised` source; `bypasses` on its ledger entry; audit Step 7g reports tools with no `exercised` in the retention window as retire candidates |
| [audit](../phases/audit.md) `rules`/`skills` scope | Ledger reconciliation and prune candidates |
| [Task Intent](task-intent.md#outcome-check) | The `outcomes:` list — delayed outcome verdicts of tasks |
| [test](../phases/testing.md) · [verify](../phases/verify.md) · [review](../phases/review.md) · [audit](../phases/audit.md) reports | The report ceiling and the written `unobserved` |

## Boundaries

- **No numeric scores.** States are discrete; a confidence or maturity number is rejected.
- **One owner for the vocabulary.** Defined here, cited everywhere; never redefined locally.
- **Same-window validation proves repair state, never later effectiveness.**
