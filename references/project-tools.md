# Project Tools — Contracts, Trust, Adaptation

A **project tool** is a small executable that agents write for agents and keep in `.dev_flow/tools/` of one project: a check that confirms a claim, a converter, a generator of a derived file, a client of a service the project works with. A tool is reused when its documentation is a contract that can be checked faster than the code can be read: a **header contract** that tells an agent seeing the tool for the first time what it is for, how to call it and how to read its answer; **acceptance samples** that pin its behaviour; a **binding**, written by [audit](../phases/audit.md), that proves the code on disk is the code that passed verification and an independent review. With these, a later agent runs the tool without reading it, adapts it instead of forking it, or writes it anew from its **card**. This file owns the tool contract and lifecycle; [Experience Capture](experience-capture.md) owns the harvest trigger, [Evidence Discipline](evidence-discipline.md) owns the evidence vocabulary. Read it before writing, running, changing or revising a tool.

## Contents

- [Catalogue](#catalogue) — the files under `.dev_flow/tools/` and the three regimes
- [Header contract](#header-contract) — the block in the tool header: markers, fields, the exit-code contract, an example
- [Acceptance samples](#acceptance-samples) — the samples manifest; real material for good/bad, constructed only for error, review findings and shipped cards
- [Card, binding, router, usage file](#card-binding-router-usage-file) — the durable copy, the verification record, the derived index, the run-time data
- [Lifecycle](#lifecycle) — states, transitions, and who may move them
- [Promote](#promote) — keeping a script from the session workspace; running a sample
- [Verification in audit](#verification-in-audit) — what audit runs, the independent review, the binding
- [Trust check](#trust-check) — `run`, `read-first` or `unfit`, without writing anything; the key command; a verdict handed in a brief
- [Run](#run) — calling a tool and reading its answer by the contract
- [Adapt](#adapt) — `fix`, `extend`, `port`, `repurpose`, `retire`
- [Regenerate](#regenerate) — a new realization from the card alone
- [Seeding from shipped cards](#seeding-from-shipped-cards) — a project tool made from a card the skill ships: SeedCheck, Seed, its errors
- [Use accounting](#use-accounting) — evidence, run statistics, recent failures, bypasses
- [Legacy tools and the privileged runner](#legacy-tools-and-the-privileged-runner) — what stays outside this lifecycle
- [Edge cases](#edge-cases) — situations with a fixed answer

## Catalogue

```
.dev_flow/tools/
├── _index.yaml                 # tool router — derived from cards (+ legacy and runner entries)
├── <name>.<ext>                # realization; its header carries the contract block
├── samples/<name>/
│   ├── samples.yaml            # samples manifest
│   └── …                       # sample material referenced by the manifest
├── cards/<name>.yaml           # tool card
├── usage/<name>.yaml           # usage file — evidence state, run statistics, recent failures
└── prev/<name>.<ext>           # the realization an Adapt fix/extend (the last bound one) or a Seed reseed/retry/amend replaced, kept until audit binds the tool
```

Each router entry has a `regime`: `contract` — a tool with a header contract, governed by this file; `harvested` — a tool kept before this file, governed as before (see [Legacy tools](#legacy-tools-and-the-privileged-runner)); `developer-word` — the privileged runner, owned by [Proportionate Caution](proportionate-caution.md#privileged-commands).

The skill ships cards of its own under `<skill>/tools/` — contracts and samples, no realization; a project makes its tool from one at the first need ([Seeding from shipped cards](#seeding-from-shipped-cards)). The skill's shipped cards are the only tools from outside the project.

A one-off script is not a project tool: it lives in `tools/` under the workspace root and goes at the stage boundary after the step that needed it ([Resource Cache → Layout by owner](cache.md#layout-by-owner)). The project's own scripts and build tooling are project code and go through the pipeline.

What a tool may do — its access, and which of its actions need the developer's confirmation — is set by the project rules and the agent's system instructions, and a file operation that cannot be undone needs its [recovery point](recovery-points.md), as for any other action of the agent. This file defines the process; the declared effects in the contract describe what the tool does, so that an agent can choose it and a reviewer can check the code against it.

## Header contract

The contract is a delimited block of YAML inside comment lines at the top of the realization. It is written with the code, every change of the tool starts with it, and the card is a mechanical copy of it.

- The **begin line** contains `dev-flow:tool-contract v1` and nothing after it but whitespace; everything before the marker on that line is the **prefix** — the comment leader with its trailing space (`# `, `// `, `-- `, `REM `).
- The begin line lies within the first 40 lines (a shebang or encoding line may precede it).
- Every line up to the **end line** (prefix + `dev-flow:end`) starts with the prefix; a blank contract line may carry the prefix without its trailing space.
- Removing the prefix from every line between begin and end yields one YAML mapping — the **contract**. One block per file.

| Field | Type | Req. | Constraints | Meaning |
|-------|------|------|-------------|---------|
| `name` | string | yes | `^[a-z0-9]+(-[a-z0-9]+)*$`; the file name without extension; unique in the router | Identity |
| `purpose` | string | yes | one line, ≤ 160 characters | What the tool does; becomes the router's `when_to_use` |
| `kind` | `check` \| `operation` | yes | — | Selects the exit-code contract |
| `range_of_use` | list of `{case, description}` | yes | ≥ 1; `case` matches `^[a-z0-9-]+$`, unique | The cases the tool is for; each pinned by ≥ 1 sample |
| `not_for` | list of string | yes | may be empty | Needs the tool must not be used for |
| `applies_to` | `{paths: [glob], phases: [phase]}` | no | absent = always-on; `phases` are dev-flow phase names (`implement`, `fix`, `testing`, `verify`, `review`, `research`, `propagate`, `audit`, …) | Selector the knowledge gate matches, as for a rule |
| `limits` | list of string | yes | may be empty | What the tool does not see or cannot decide |
| `inputs` | list of Input | yes | may be empty; names unique | Named typed inputs |
| `invocation` | list of string | yes | argv array, never a shell string; the realization path is relative to the project root; placeholders `{<input>}` only for declared inputs | How to call it |
| `output` | `{format: text\|lines\|json\|files, shape, size_class: small\|large}` | yes | `small` = read in context; `large` = may exceed ~50 lines, always redirected | How to read the answer |
| `behavior` | string | yes | precise enough to write a new realization from it and the samples | What the tool computes |
| `effects` | `{reads, writes, network, env, replay_input?}` | yes | `reads`: globs relative to the project root or a stated description, may be empty; `writes`: globs relative to the project root — a place a run's snapshot does not observe (outside the project tree, under a `.git/` directory) may be a stated description; empty = writes nothing; `network`: hosts or services, empty = none; `env`: variable names; `replay_input`: required when `network` is non-empty — a declared `path` input through which a sample supplies a recorded response or dry-run material instead of the network | What the tool touches |
| `environment` | `{platforms: [linux\|darwin\|windows\|any], requires: [{program, version_cmd, min?}]}` | yes | `platforms` ≥ 1; `version_cmd` is an argv that prints the version | Where it runs |
| `provenance` | `{task, promoted}` | yes | `task` = task file path relative to `.dev_flow/tasks/`; `promoted` = ISO date | Where it was kept |

**The platform's part.** `effects` names what the realization and the programs it starts do. What the operating system does for every process is the platform's, and no contract declares it: the dynamic loader (its variables, `LD_*` and the like, its cache, the libraries a program links), the C library (`TZ`, `LOCPATH`, `GCONV_PATH`, locale, time-zone and conversion data, `/proc/self`, its memory settings) and the name service the machine's `nsswitch.conf` routes, with the services its modules reach — a lookup a program makes for a file it reads (a `~user/` path) among them; on Windows, the loader's search path and the system's own libraries. A tool that sets or changes any of these, or reaches one for a purpose of its own (a host-name lookup its function needs), declares that part.

**Input:** `name` (`^[a-z][a-z0-9_]*$`) · `type` (`string` \| `path` \| `path-list` \| `int` \| `bool` \| `enum`) · `required` · `default` (only when not required) · `values` (for `enum`, ≥ 2) · `description` (one line). Every required input appears as a placeholder in `invocation`; every placeholder names a declared input; an omitted optional input without a default removes the whole `invocation` element that holds its placeholder — so a flag and its value go into one element (`--exclude={exclude}`), not two.

**Exit-code contract**, fixed by `kind`:

| kind | `0` | `1` | `2` | other non-zero |
|------|-----|-----|-----|----------------|
| `check` | clean | findings reported | cannot decide | failure of the tool |
| `operation` | done | — | cannot decide; nothing written | failure of the tool |

A "cannot decide" exit `2` comes with a stderr line `cannot-decide: <reason>`; an exit `2` without that line is a failure of the tool — interpreters and argument parsers also exit `2`, so a missing file or a usage error can never pass as a deliberate refusal. A `check` writes nothing: its `effects.writes` is empty.

Example (a Python check; the same block works behind `//`, `--` or any other comment leader):

```
#!/usr/bin/env python3
# dev-flow:tool-contract v1
# name: dangling-anchors
# purpose: Report links to {#ID} anchors that the target document does not define
# kind: check
# range_of_use:
#   - {case: md-local, description: "links of the form (#ID) inside one file"}
#   - {case: md-cross, description: "links of the form (./file.md#ID) between files"}
# not_for: ["HTML anchors", "links to external URLs"]
# applies_to: {paths: ["docs/**"], phases: [review, propagate]}
# limits: ["anchors generated by a renderer from headings are not seen"]
# inputs:
#   - {name: root, type: path, required: true, description: "directory to scan"}
# invocation: [python3, .dev_flow/tools/dangling-anchors.py, "{root}"]
# output: {format: lines, shape: "<file>:<line>: <link>", size_class: small}
# behavior: >
#   Collect every {#ID} defined in *.md under root; report each (#ID) or
#   (./f.md#ID) link whose ID is not defined in the target file. Exit 2 when
#   root holds no *.md file, printing "cannot-decide: no markdown under root" to stderr.
# effects: {reads: ["{root}/**/*.md"], writes: [], network: [], env: []}
# environment: {platforms: [any], requires: [{program: python3, version_cmd: [python3, --version]}]}
# provenance: {task: task_C_PTL.md, promoted: 2026-11-06}
# dev-flow:end
```

## Acceptance samples

`samples/<name>/samples.yaml` holds the key `samples`, a list, and for a tool seeded from a shipped card the key `material`, the recipe a sample run builds ([Sample recipe](#seeding-from-shipped-cards)); any other material the samples use lies beside it, so the samples hash covers expectations and material together.

| Field | Req. | Constraints | Meaning |
|-------|------|-------------|---------|
| `id` | yes | `^[a-z0-9-]+$`, unique | Identity |
| `case` | yes | a `range_of_use[].case` | The case it pins |
| `kind` | yes | `good` \| `bad` \| `error` | `good` — clean / done; `bad` — the expected report; `error` — input the tool cannot decide on, which it must say instead of reporting clean |
| `inputs` | yes | every required input; `path` / `path-list` values relative to `samples/<name>/` | The call |
| `expect` | yes | `{exit, output_contains: [], writes: []}`; `exit` 0 for `good`, 1 for `bad`, 2 for `error`; `writes` relative to the work copy — in a sample run the tool writes only inside the work copy, because its inputs point there; `effects.writes` is checked on real runs ([Run](#run)) | Expected result |
| `source` | yes | names the real material it was reduced from; `constructed — <why>` only for an `error` sample, a sample pinning a review finding, or every sample of a shipped card | Provenance |

- A `check` has ≥ 1 `good`, ≥ 1 `bad`, ≥ 1 `error`; an `operation` has ≥ 1 `good`, ≥ 1 `error`, no `bad`.
- Every `range_of_use` case is the `case` of ≥ 1 sample. A case without a sample lies outside the range of use.
- `good` and `bad` samples are real project material reduced to the minimal case — never invented from the author's model of the input. An `error` sample, and a sample that pins a review finding, may be constructed when no real material exists; it says so in `source`. A shipped card's samples are all constructed: a file the skill ships carries no project's material ([Sample recipe](#seeding-from-shipped-cards)).
- A tool with `effects.network` reaches no network in any sample: every sample sets the input named by `effects.replay_input`; what a replay cannot show goes into `limits`.

## Card, binding, router, usage file

**Card** — `cards/<name>.yaml`, the durable copy that outlives the realization; never edited by hand.

| Field | Meaning |
|-------|---------|
| `card_version` | `1` |
| `name` | equals `contract.name` |
| `state` | `unverified` \| `active` \| `failing` \| `retired` ([Lifecycle](#lifecycle)) |
| `contract` | copy of the header contract at the last copy — the parsed YAML mapping |
| `samples` | copy of the `samples` list of `samples.yaml` at the last copy — parsed |
| `binding` | Binding or `null`; written only by audit |
| `failure` | `{date, reason, environment, ref, realization_sha256, samples_sha256}` while `failing`, and on an `unverified` card that left `failing` by Adapt, Regenerate or Seed `amend` until its next audit pass ([Lifecycle](#lifecycle)) — the hashes of the failing realization and samples — else `null` |
| `retired` | `{date, reason, replaced_by, review}` once `retired`, else `null` |
| `seeded_from` | `{name, version}` of the shipped card the tool was seeded from, else `null` or absent; set only by [Seed](#seeding-from-shipped-cards). `card_version` stays `1` — the field is additive. Not `null` → the tool's behaviour belongs to the shipped card ([Adapt](#adapt)) |

`state: active` always has a binding. An `unverified` card keeps its previous binding, if any, until audit replaces it — the diff review needs it — except a seeded one: [Seed](#seeding-from-shipped-cards) writes `binding: null`, so audit reviews its realization `full` — after a Seed `amend`, `diff` against the realization the failed review read ([Full verification](#verification-in-audit) step 3). "Header ≠ card" and "manifest ≠ card" compare the parsed YAML, never the text, so reformatting alone is not a change.

**Binding** — the verification record: `realization` (path relative to the project root) · `realization_sha256` · `samples_sha256` · `environments` (≥ 1) · `verified_at` (ISO date) · `commit` (project HEAD, `null` outside git — the code state the tool was verified against) · `samples_passed` (every sample id) · `review` (the Review Verdict, `pass`).

- **Hash** — sha256, lowercase hex (`sha256sum` or `shasum -a 256`).
- **Samples hash** — sha256 of the text built from every regular file under `samples/<name>/`: one line per file, `<sha256>  <path relative to samples/<name>/, '/'-separated, no './'>`, sorted bytewise by path, each line ending in `\n`.
- **Environment** — `platform` · `arch` (as `uname -m` prints it; `platform.machine()` elsewhere) · `programs` (each `requires[].program` → the version its `version_cmd` prints).
- **Environment match** — the current environment matches a recorded one when `platform` and `arch` are equal and every program has the same major version (the first run of digits in its version output — `3` in `Python 3.14.7`).

**Router** — `_index.yaml`, one key `tools`, rebuilt from the cards: for each card, `name` · `when_to_use` (= `purpose`) · `applies_to` · `run` (= `invocation`) · `regime: contract` · `state` · `card: cards/<name>.yaml` · `seeded_from` (copied from the card when not `null`). Entries of the `harvested` and `developer-word` regimes without a card are carried over untouched; their shape is `name` · `when_to_use` · `applies_to` (absent = always-on) · `run` · `regime` · `self_test: {good, bad, expect}` (`null` for the runner) · `provenance`. A legacy entry whose tool has received a card is replaced by the card's entry, and a legacy `evidence:` field, if any, moves to the tool's usage file. Entries are sorted by name. A `retired` card keeps its router entry (with `state: retired`, no realization), so the name stays reserved and the gate skips it. **Every write of a card is followed by a router rebuild**, so the router's `state` always equals the card's. The router holds no run-time data, so it can always be rebuilt.

**Usage file** — `usage/<name>.yaml`, the run-time data of one tool. Outside trust: never hashed, never bound, never read by the trust check. Created on the first use event; kept with the card on retire. Read by audit, by `fix`, and by `/dev-flow tool`.

| Field | Meaning |
|-------|---------|
| `name` | the tool |
| `evidence` | the evidence record of [Evidence Discipline](evidence-discipline.md) — `state` · `source` · `observed_at` · `ref`; missing = `unobserved` |
| `runs` | `{total, by_verdict: {<run verdict>: count}, last_run}` |
| `recent_failures` | the newest 5, newest first: `{date, task, verdict, exit, environment, inputs, excerpt}` — `verdict` ∈ `cannot-decide` \| `tool-failure` \| `undeclared-write` \| `implausible`; `exit` is `null` when the run did not start; a value the agent knows to be a secret is written `<redacted>`; `excerpt` is ≤ 20 lines of the output or error tail, verbatim — never a session-workspace path, which does not outlive the session |

Re-read the usage file immediately before writing it; append a failure, then trim to 5. A lost counter increment between two sessions is tolerated.

## Lifecycle

| From | To | When | Side effects |
|------|----|------|--------------|
| — | `unverified` | [Promote](#promote) succeeds | realization, samples, card, router entry, ledger entry |
| `unverified` | `active` | audit: samples pass in a clean environment and the independent review passes | binding written; card re-copied; `prev/` deleted |
| `unverified` | `failing` | audit: contract invalid, a sample fails, or the review fails | `failure` written |
| `active` | `unverified` | [Adapt](#adapt) `fix` / `extend` / `port`, [Regenerate](#regenerate), or audit finds the header ≠ card or a hash ≠ binding | `prev/` keeps the last bound realization (Adapt) |
| `active` | `active` | audit: the current environment is new and the samples pass in it | environment appended; no review — the code is unchanged |
| `active` | `failing` | audit: a forced verification (`/dev-flow tool verify <name>`) fails; or a [run](#run) changes the tree outside `effects.writes` | `failure` written |
| `failing` | `unverified` | Adapt or Regenerate | `failure` cleared at the next audit pass |
| any but `retired` | `retired` | [retire](#adapt) confirmed by the independent review | realization and `prev/` deleted; card, samples and usage file kept |
| — | `unverified` | [Seed](#seeding-from-shipped-cards) `first` passed | realization, samples, card with `seeded_from`, router entry — no ledger entry; named in the phase report and the commit message |
| — | `failing` | Seed `first` failed | card and samples, no realization; `failure` written; an Activity line |
| `unverified` / `active` / `failing` | `unverified` | Seed `reseed` passed (a newer shipped card) | the old realization → `prev/`; `seeded_from.version` raised |
| `unverified` / `active` / `failing` | `failing` | Seed `reseed` failed | the old realization → `prev/`; card of the new version; `failure` written |
| `failing`, or a seeded tool whose realization is missing | `unverified` | Seed `retry` passed (audit: a failed seed or a missing realization; `/dev-flow tool regenerate`: any `failing` one) | as `first`; a realization present → `prev/` |
| `failing`, or a seeded tool whose realization is missing | `failing` | Seed `retry` failed | a realization present → `prev/`; `failure` written |
| `failing` on an independent review, its realization present | `unverified` | Seed `amend` passed (audit; past the tripwire or a failed amend, the developer's word) | the realization → `prev/`; `failure` kept until the review passes |
| `failing` on an independent review, its realization present | `failing` | Seed `amend` failed | nothing moves; `failure.reason` → `amend failed: <code> — <cause>`; the developer decides |

`retired` is terminal; a retired name is never reused. A retired seeded tool is the project's opt-out: [SeedCheck](#seeding-from-shipped-cards) answers `manual` for its name for good.

**Write discipline.**

- **Trust is raised only by audit.** Only the audit tools step writes a binding, sets `active`, or appends an environment.
- **Anyone in the lifecycle may lower trust.** Promote, Adapt and Regenerate set `unverified`; a run with an undeclared write sets `failing`.
- The card's `contract` and `samples` are only ever copies of the header and the manifest.
- Only Adapt (`fix`, `extend`, `retire`), Regenerate and Seed change or delete a realization; audit never does — a seed audit starts is the Seed delegate's write.
- `prev/<name>.<ext>` is written only by Adapt `fix` / `extend` and by Seed `reseed` / `retry` / `amend` (the realization it replaces), and deleted only by audit on binding, by `retire`, or by Regenerate (including `port`), whose review is always `full`.
- Only Seed sets `seeded_from`; only Seed writes a realization of a seeded tool, except Adapt `port`. Seed never overwrites a tool with `seeded_from` `null` or a retired one, and re-reads the router immediately before its write (two sessions).
- `.dev_flow/` may be ignored by git: every Promote, Seed, Adapt, Regenerate and retire names the tool in the phase report and the commit message.

## Promote

Every tool starts as a script in the session workspace, written for the current task. A one-off stays there. **Promote** it when you judge it worth reusing, and when the [checkability rung](experience-capture.md#checkability-rung) gives a lesson a `mechanical` or `mixed` class (kind `check`; with no script yet, write one in the session workspace first); you **must consider** promoting it when the structural trigger of [Experience Capture](experience-capture.md#applying-experience--auto-apply-through-structural-gates) fires — the same check or operation hand-rolled in at least two tasks, or hand-rolled wrong (name those records).

1. **Search first** ([Code Reuse](code-reuse.md)). The need lies in a router entry's `range_of_use` → use that tool (`PTL_COVERED`), nothing is written. A neighbouring case that changes for the same reason → [Adapt](#adapt) `extend` that tool (`PTL_NEAR_MATCH`).
2. **Generalize** to the stated range of use and no further: hard-coded paths and values become inputs, the cases met in the session become samples.
3. **Write the header contract** — valid per [Header contract](#header-contract); `provenance.task` = this task (`PTL_CONTRACT_INVALID` otherwise). The name must be new, retired names included (`PTL_NAME_TAKEN`).
4. **Write the samples** — `good` and `bad` from real runs; an `error` sample may be constructed (`source: constructed — <why>`) when no real material exists — valid per [Acceptance samples](#acceptance-samples) (`PTL_SAMPLES_INVALID` otherwise).
5. **Run every sample yourself** ([Running a sample](#running-a-sample)) with the draft in the session workspace: the invocation's realization path is replaced by the draft's path, nothing else changes. A failure → fix the script (`PTL_SAMPLES_FAIL`). This run is part of writing; it gives no trust to other sessions.
6. **Write** the realization, `samples/<name>/`, the card (`state: unverified`, `binding: null`); rebuild the router; open a ledger entry (`id: tool-<name>` · `lesson`: the `purpose` · `artifact`: the realization path · `owner_kind: tool` · `problem_class: tool:<name>` · `trigger`: the ISO date 30 days after promotion, read by the first `/dev-flow audit tools` on or after it · `state: present`) — a ledger failure skips the entry, never the write. When the route that promotes the tool names a rule or a principle whose class it covers — an audit `tool-candidate`, a `mixed` class at the harvest, the task's request — a `check` tool is named in that unit's `**Check:**` line, with the arguments the class needs when the tool's defaults do not cover it, and an `answered` observation ([Evidence Discipline](evidence-discipline.md#consumer-3--the-intervention-ledger); `ref` the task file, `note` the tool) is appended to the ledger entry of that rule, or of each precedent of that principle, that has one — a failed write skips it, never the tool's.
7. **Name** the tool — and the `Check:` line and the `answered` observations step 6 wrote — in the phase report and the commit message, and add a row to the task file's Relevant Context (`Tool` · `.dev_flow/tools/<name>` · `unverified — awaiting audit`); the task-completion report offers `/dev-flow audit tools`.

Any failure writes nothing to `.dev_flow/tools/` and records the reason in the task file. The authoring session may use the tool before audit — it knows the code; other sessions read it first ([Trust check](#trust-check)).

### Running a sample

Shared by the author's own run and by audit:

1. Copy `samples/<name>/` to a fresh work copy in `tools/` under the workspace root, removed once the run's result is read; when `samples.yaml` holds `material`, build that [recipe](#seeding-from-shipped-cards) into the work copy.
2. Substitute the sample's inputs into `invocation`; sample-relative paths resolve inside the work copy.
3. Snapshot the project tree and the work copy: every file except under `.git/`, ignored files included, as path · size · mtime · type. (`git status --porcelain` alone misses writes to ignored paths, `.dev_flow/` among them, and a second change to an already dirty file.)
4. Run from the project root with a process environment holding only `PATH`, `HOME`, `LC_ALL=C.UTF-8` (`C` where that locale is missing), on Windows also `SystemRoot` and `TEMP`, and the variables in `effects.env` — the literal invocation, in that clean environment.
5. Pass ⇔ the exit equals `expect.exit`, every `output_contains` string appears in stdout or stderr, the work copy changed exactly in `expect.writes`, and the project tree is unchanged.
6. Remove the work copy.

## Verification in audit

Trust is established in one place: the tools step of [audit](../phases/audit.md) (Step 7g, scope `all` or `tools`), also run by `/dev-flow tool verify <names>`. A session that needs an unverified tool mid-task reads it first or offers `/dev-flow audit tools` to the developer; it does not verify the tool itself.

First, once per entry of the skill's shipped index (`<skill>/tools/_index.yaml`), before what is due:

| Router state of the name | Action | Report row `reason` |
|--------------------------|--------|---------------------|
| absent | none | `not seeded — seeded on its first need` |
| `retired` | none | — (no row) |
| `seeded_from` `null` | none | `shadowed by a project tool` |
| `seeded_from.version` < the shipped version | [Seed](#seeding-from-shipped-cards) `reseed`, then the full verification | `reseed v<n> → v<m>` |
| `failing` with no realization (a failed seed), or a seeded tool whose realization is missing | Seed `retry`, then the full verification | `retry seed: <previous cause, or realization missing>` |
| `failing` on an independent review — `failure.ref` holds its verdict — with its realization present and a `failure.reason` that starts with neither `tripwire:` nor `amend failed:` | Seed `amend`, then the full verification | `amend: <n> blocking findings of <failure.date>` |
| `failing` on an independent review whose verdict fired the tripwire (`failure.reason` starts with `tripwire:`) or whose amend failed (`amend failed:`) | none — the developer decides: an `amend` on their word (`/dev-flow tool verify <name>` with the word in the request), then the full verification; a `retry` (`/dev-flow tool regenerate`); a newer card; or `retire` | `<failure.reason> — the developer decides` |

The rows are tried in this order, SeedCheck's; the first that matches decides.

A `retry` probes the machine's programs again: it is the path for a program that appeared on the machine after a seed failed.

Then, for each `contract`-regime tool not `retired`, compute what is **due**:

| Condition | Due |
|-----------|-----|
| realization missing (and not `retired`) | report row; [Regenerate](#regenerate) candidate — a seeded tool: the seeding row's Seed `retry`; nothing else runs |
| `unverified` | full verification |
| `failing` and the realization or samples hash differs from the one recorded in `failure` | full verification |
| `active` and the realization or samples hash ≠ binding, or the header ≠ `card.contract`, or the manifest ≠ `card.samples` | full verification (treated as an adaptation) — first write `state: unverified` (not under `--dry-run`) |
| `active` and the current environment matches none in the binding | new-environment verification |
| `active`, named in `/dev-flow tool verify <name>` | full verification of that tool (the developer's explicit request is the entry condition) |
| otherwise | nothing — no sample runs, no review ([Verification Economy](verification-economy.md)) |

**Full verification:**

1. Validate the header contract and the manifest; invalid → `failing`.
2. Run every sample ([Running a sample](#running-a-sample)); any failure → `failing`.
3. **Independent review** — `diff` scope when `prev/<name>.<ext>` exists and its sha256 equals the binding's `realization_sha256` — or, after a Seed `amend`, the `realization_sha256` of the `failure` it amended: the diff then holds the fixes of that verdict's findings and the card's changed text — else `full`. A hash mismatch with no `prev/` base is reviewed `full`; passing samples alone never re-bind a tool, because samples cannot show an undeclared effect.
4. Pass → re-copy the card from the header and manifest, write the binding (keep the recorded environments when the realization is unchanged, else the current one), `state: active`, clear `failure`, delete `prev/<name>.<ext>`. Fail → `state: failing`, `failure` with the reason, a report row.

**New-environment verification** — run every sample in this environment: pass → append it to `binding.environments`; fail → report it, leave the state and the binding as they are (that environment stays `read-first`; the row names a `port` candidate). No review: the code is unchanged.

**Independent review.** A clean-context subagent in the reviewer role's tool-review mode ([reviewer role](../roles/reviewer.ai.md)) — never the session that wrote the realization, never the auditor's own context. Its brief opens with `Skill root: <absolute path of the skill>` and `Read first: roles/reviewer.ai.md — blocks: tool_review` ([Delegation for Focus → How](delegation.md#how)). Besides these lines, the `Shell:`, `Cut limit:` and `Alternatives:` lines, the read request and the friction line of [Delegation for Focus → How](delegation.md#how) it receives only the realization, its header contract, the samples manifest and material, and for `diff` the `prev/` realization — after a Seed `amend` also the ids of the samples added, removed or changed since the failed verdict, when the samples hash differs from `failure.samples_sha256` (the replaced `samples.yaml` is in its recovery point); framing is adversarial. Checks:

| Check | Finding when |
|-------|------------|
| `effects` | any read, write, network call, environment read or child process the contract does not declare — the platform's part ([Header contract](#header-contract)) excepted |
| `contract` | an agent seeing the tool for the first time could not choose it, call it, or read its answer from the header alone |
| `range` | a `range_of_use` case without a sample, or code serving cases outside the range |
| `behavior` | the code departs from `behavior` on inputs the samples do not pin |

**Severity.** `blocking` — any `effects` finding; a `contract` an agent could not use; a `range_of_use` case without a sample; a departure from `behavior` on input inside the range of use. `limit` — code that serves cases outside the range; behaviour on input outside the range of use, or that no sample can pin (special files, permissions, encodings). Trust covers the declared range of use; robustness outside it is documented, not required.

Review Verdict: `{date, scope: full|diff, verdict: pass|fail, findings: [{check, severity, detail}]}`; `pass` ⇔ no `blocking` finding. On pass it is stored as `binding.review`, and its `limit` findings are read with `contract.limits` as known limits; the audit report proposes them for the next `fix`, which moves each into the header's `limits` or pins it by a sample. On fail the verdict goes into `failure.ref`. Repeated fail rounds follow the recurrence limit of [Review Convergence](review-convergence.md#recurrence-limit--the-review-non-convergence-tripwire) — the same blocking finding raised a second time unresolved fires the tripwire; past it the tool stays `failing`, its `failure.reason` starts with `tripwire:`, and the developer decides — the seeding rows above start no Seed `amend` for it. A runtime that cannot spawn a subagent → the tool keeps its state and the row is `unobserved` (`PTL_REVIEW_UNAVAILABLE`).

**Also in the step:** router ↔ cards ↔ realizations ↔ samples directories — a router entry without its card or (unless `retired`) its realization, or a card, realization or samples directory without a router entry, is a report row (`PTL_ORPHAN`), never deleted. Ledger entries with `owner_kind: tool` whose trigger is due are reconciled here ([Evidence Discipline](evidence-discipline.md#consumer-3--the-intervention-ledger)). `harvested` tools: run their self-test as before and propose a contract through Adapt (`PTL_LEGACY`). `developer-word` entries: not run, not reviewed (`PTL_RUNNER`). Report retire candidates (no `exercised` for ~30 days — neither in the usage file nor as an `exercised` observation of the tool's ledger entry), recent failures per tool, and bypass reasons per tool. Under `--dry-run` nothing runs and nothing is written: each due action is listed as `unobserved` (`PTL_DRY_RUN`). After the per-tool rows, rebuild the router from the cards.

Audit never edits, moves, or deletes a realization or a sample; a `reseed`, `retry` or `amend` it starts is the Seed delegate's write.

## Trust check

Before the first use of a tool in a session decide, without writing anything, whether it can run without its code being read. The verdict lives in session working memory ([Resource Cache](cache.md#session-working-memory-l1)) keyed by the realization hash, the samples hash and the environment; it holds until one of the three changes.

| Step | Answer |
|------|--------|
| Router entry is not `contract` regime | `read-first` (`legacy`); for `developer-word`, [Proportionate Caution](proportionate-caution.md#privileged-commands) decides |
| Card `state: retired` | `unfit` (`retired`) |
| Realization missing | `unfit` (`missing-realization`) — Regenerate it (a seeded tool: Seed `retry`), or hand-roll |
| The need matches a `not_for` item | `unfit` (`not-for`) |
| The need fits no `range_of_use` case | `unfit` (`out-of-range`) |
| A required input is not available | `unfit` (`missing-input`) |
| `unverified` / `failing` | `read-first` (`state-unverified` / `state-failing`) |
| Realization or samples hash ≠ binding | `read-first` (`hash-mismatch`) |
| Current environment matches none in the binding | `read-first` (`new-environment`) |
| Otherwise | `run` (`ok`) |

`run` — call the tool without reading its code. `read-first` — read the realization, then use it as before this file existed; the discrepancy waits for the next audit. `unfit` — do not use the tool for this need. The trust check verifies nothing — it only reads the binding audit wrote; whether the tool's action is allowed is decided by the project rules and the agent's system instructions, and a file operation that cannot be undone also by [Recovery Points](recovery-points.md).

**Key command** — one shell command, run from the root of the project tree the agent works in, that prints the key of one tool or several and writes nothing:

```
(cd .dev_flow/tools && for t in <name>.<ext> …; do sha256sum "$t"; (cd "samples/${t%.*}" && find . -type f | sed 's|^\./||' | LC_ALL=C sort | while IFS= read -r p; do sha256sum "$p"; done) | sha256sum; done); uname -sm; <version_cmd of each required program>
```

It prints two lines per tool, the realization hash and the samples hash ([Binding](#card-binding-router-usage-file)), then the environment. On a machine without `sha256sum`, write `shasum -a 256` in its place. Take the key of your own trust check with it and compare the values with the card's `binding`.

### A verdict handed in a brief

An initiator whose brief names a project tool to run holds a verdict for the use the brief gives the tool — from its working memory, else by the trust check before the brief is written — and writes it into the brief:

```
Tool trust: <name> · <verdict> (<reason>)[; …][ — read-first, unfit: act as references/project-tools.md § A verdict handed in a brief says][ — key, once before the first run: `<command>` → <output>; the same → no trust check of your own, else references/project-tools.md § Trust check]
```

- `run` goes with the key: the key command as it was run and what it printed, its lines joined by ` / `; one key serves all `run` tools of the line. `read-first` and `unfit` go with their reason alone; a line that holds one carries the form's part for them.
- The initiator hands over what the table answers. A tool it wrote or changed and audit has not bound is `read-first (state-unverified)` for the subagent, which has not seen its code.

| The brief says | The subagent |
|----------------|--------------|
| `run`, and the key command, run once before the first run of a tool, prints the same | runs the tools with no trust check of its own and holds the verdict as its own |
| `run`, and the command prints something else or fails | makes its own trust check |
| `read-first` | reads the realization, then runs the tool |
| `unfit` | does the check without the tool |
| no line, a line that does not name the tool or does not parse, or `run` with no key | makes its own trust check |

For a use other than the brief's the subagent makes the trust check itself.

## Run

1. Build argv from `invocation` and the input values — an argument array, never a shell string.
2. A tool with `effects.writes` → every existing file its `writes` match gets its [recovery point](recovery-points.md#operations) (an `in-place run`); then snapshot the project tree.
3. `output.size_class: large` → redirect the output to `tools/<name>_YYYYMMDD_HHMMSS.out` under the workspace root and read it by path.
4. Read the exit by the [exit-code contract](#header-contract). The run verdict is `clean` \| `findings` \| `done` \| `cannot-decide` \| `tool-failure`, or `undeclared-write` when step 5 fails.
5. A tool with `effects.writes` → the paths changed by the run must all match `effects.writes`; anything else → the run failed, set the card `state: failing` with `failure`, report it to the developer (`PTL_UNDECLARED_WRITE`).
6. Record the run ([Use accounting](#use-accounting)).

**Reading the answer.**

- Exit `2` with a `cannot-decide:` stderr line is "cannot decide" (`PTL_CANNOT_DECIDE`) — never read as clean; exit `2` without that line is `tool-failure`. Record a `broken` bypass and do the check another way, or, when the refusal was right, add the input as an `error` sample through `fix`.
- An empty or clean result on material whose content you have already seen is a claim about the tool, not about the material (`PTL_IMPLAUSIBLE`): stop, confirm another way; if the tool was wrong, record an `implausible` failure and `fix` it with that material as a sample.
- An exit outside the contract → `tool-failure` (`PTL_TOOL_FAILURE`): record it and a `broken` bypass; hand-roll the check if the work needs it.
- The program a tool needs is missing → the run does not start: record an `unavailable` bypass; nothing is installed — a new dependency is a plan decision; when the need recurs, `port`.

## Adapt

Every class except `retire` starts with the header contract and ends with the card re-copied from the header and manifest and `state: unverified`; audit verifies and reviews it. `retire` ends in `state: retired`. Before a `fix` or `extend` changes a realization that has a binding, copy it to `prev/<name>.<ext>` when no `prev/` copy exists and its hash equals `binding.realization_sha256` — the copy always holds the last bound version; otherwise audit reviews `full`.

| Class | When | Contract change | Samples | Review at audit |
|-------|------|-----------------|---------|-----------------|
| `fix` | a case inside the range gets a wrong answer | `limits`, `behavior` wording only | add the failing real case (the usage file's `recent_failures` is the first place to look); it fails before the change (`PTL_FIX_NOT_REPRODUCED` otherwise) and passes after — both runs noted in the task file; no sample removed or changed. A `fix` that changes only `limits` or `behavior` wording, not the realization, needs no new sample | `diff` |
| `extend` | a near case: a new input, file type, option or output field | additive only — a new case, optional input (with its own `invocation` element), enum value or output field (`PTL_NOT_ADDITIVE` otherwise → `repurpose`) | ≥ 1 new sample per new case and per new optional input; every old sample unchanged and passing — the proof that existing users are unaffected | `diff` |
| `port` | the realization does not run here: a missing program, another platform | `environment` and `invocation` only | unchanged; all pass in the target environment | `full` |
| `repurpose` | the purpose changes; old samples no longer express the intent | — a new tool | Promote under a new name; retire the old one or leave it | `full` |
| `retire` | replaced, merged, or no `exercised` in the retention window (~30 days; usage file or ledger observation) | — | kept | independent review of the deletion |

**A seeded tool** (`seeded_from` not `null`) — its behaviour belongs to the shipped card:

| Class | Result |
|-------|--------|
| `fix`, `extend` | refused, `RTE_SEEDED_BEHAVIOR`: nothing changes; a bypass `broken` (note: seeded card `<name>` v`<n>`, the case); an `improvement` todo for the skill maintainer — card, version, input, excerpt, expected ([Experience Capture](experience-capture.md#applying-experience--auto-apply-through-structural-gates)); the facts by hand |
| `port` | as above: `environment` and `invocation` only, samples unchanged, Regenerate; `seeded_from` kept |
| `repurpose` | as above: a new tool under a new name, `seeded_from` `null` |
| `retire` | as above; SeedCheck answers `manual` for the name from then on (opt-out) |

Code Reuse restraint: a near case that changes for a different reason than the tool is not `extend` but a new tool (`PTL_DIFFERENT_REASON`).

**Retire.** The deletion is a doubtful write ([Experience Capture](experience-capture.md#applying-experience--auto-apply-through-structural-gates)): an independent clean-context review of the reason, briefed as the [Independent review](#verification-in-audit): `Read first: roles/reviewer.ai.md — blocks: tool_review`. Confirmed → delete the realization and any `prev/` copy, set `state: retired` and `retired` (`replaced_by` when replaced), keep the card, samples and usage file, rebuild the router; the ledger entry stays and gets no further verdicts. Not confirmed → nothing deleted, report the reviewer's reason (`PTL_RETIRE_REJECTED`).

Two sessions adapting the same tool: the contract, samples and card change together at the end of each adaptation; a session that sees the tool change mid-task runs the trust check again (the hash changed, so its cached verdict no longer holds).

## Regenerate

When the realization is missing (lost or deleted while the card remains), broken beyond `fix`, or unfit for this machine (`port`), write a new one **from the card alone** — `contract` and `samples` plus the sample material — without reading the old code. Its header block is the card's `contract` (for `port`, with the changed `environment` / `invocation`). Run every sample yourself; delete any `prev/<name>.<ext>` copy; the tool becomes `unverified`; audit accepts it with a `full` review and writes a new binding.

- No card (a `harvested` tool) → not regenerable; give it a contract through Adapt first (`PTL_NO_CARD`).
- A seeded tool (`seeded_from` not `null`) → only `port` regenerates it; a lost realization, or a `failing` one on `/dev-flow tool regenerate`, is written by Seed `retry` ([Seeding from shipped cards](#seeding-from-shipped-cards)).
- List in the task file every behaviour you had to guess because the card does not state it. The new realization fails a sample, or the list is not empty → the contract is incomplete (`PTL_CONTRACT_INCOMPLETE`): close each gap in the header — `behavior`, `limits`, or a new sample — before the new realization lands; the card is re-copied from that header, and audit reviews the regenerated tool `full` together with the contract change.

The card is complete when a fresh agent, given only the card and the samples, writes a realization that passes them; every regeneration tests exactly that.

## Seeding from shipped cards

The skill ships cards for tools every project needs — the gather tools of [Round-Trip Economy](round-trip-economy.md#gather-tools): `gate-facts`, and `journal-scan`, whose first need is the harvest of a Transition Checkpoint ([Experience Capture → Journal scan](experience-capture.md#journal-scan)) — and the check `arch-check`, whose first need is the first need check of dependencies that does not answer off ([Architecture Check → Need check](architecture-check.md#need-check)) — but never their code: each project writes its own realization, in a program its machine has, from the card alone.

**Shipped catalogue** — `<skill>/tools/`: an index and the cards, nothing else — no realization, no sample tree, no repository:

```
<skill>/tools/
├── _index.yaml                 # shipped index: shipped_cards — name, version, card, purpose
└── cards/<name>.yaml           # shipped card: shipped_card 1, name, version, contract, samples, material
```

A shipped card's `contract` is the [header contract](#header-contract) with three differences: `invocation` holds only the arguments after the program and the realization path, which Seed prepends; `environment` is absent, Seed fills it for the machine; `applies_to` is `{paths: [], phases: []}`, so no selector lists a shipped tool — the procedure that needs it calls it by name. Its `samples` are [manifest](#acceptance-samples) entries, each `source` `constructed — <why>`. The index entry and the card agree on `name` and `version`; any change of the contract, the samples or the material raises `version` in the same change.

**Sample recipe** — the card's `material`, the small tree its samples run on, as data:

| Key | Content |
|-----|---------|
| `files` | map path → text. The path is relative to the work copy, `/`-separated, never absolute, with no empty, `.` or `..` segment, no `.git` segment in any letter case and no segment holding `:`, `*`, `?`, `"`, `<`, `>`, `\|` or `\` (names a Windows file system refuses); the text is written as UTF-8 with `\n` line ends, mode 0644 |
| `git` | list of steps, each the arguments of one `git` command, run in order in the work copy after every file is written, in the clean environment of [Running a sample](#running-a-sample) step 4 plus: author and committer `dev <dev@example.invalid>`, both dates `2026-01-01T00:00:00+00:00`, no global or system configuration and no global ignore file (`GIT_CONFIG_GLOBAL` an empty file outside the work copy, `GIT_CONFIG_NOSYSTEM=1`, `XDG_CONFIG_HOME` an empty directory); a step names every option its result depends on (`init -b`, `--object-format`, `--template=`); git ≥ 2.32, an older one fails the sample |

The recipe is built only in a sample run's work copy ([Running a sample](#running-a-sample)), never in the catalogue: nothing derived is kept, the samples hash covers `samples.yaml` alone, and no repository lands among a project's files. The tool itself still runs with the machine's `HOME`, so a step sets in the repository's own configuration what its result must not take from the machine — `config core.excludesFile ""` against a global ignore file. A path the table forbids makes the card invalid (`RTE_NO_SHIPPED_CARD`); a step that exits non-zero fails the sample.

**SeedCheck** — before a shipped tool is used, decide whether to use it, gather by hand, or seed it. Nothing is written.

| Router entry for the name | Answer |
|---------------------------|--------|
| the shipped index or its entry is missing or does not parse | `manual` |
| absent | `seed` (`first`) |
| `retired` | `manual` — the project opted out |
| `seeded_from` `null` | `manual` — a project tool holds the name; audit reports it `shadowed` |
| `seeded_from.version` < the shipped version | `seed` (`reseed`) |
| `failing` | `manual` — the same version failed; audit retries a failed seed or amends a review failure ([Verification in audit](#verification-in-audit)), `/dev-flow tool regenerate` retries it |
| otherwise | `use` — then the [trust check](#trust-check) |

The rows are checked in this order and the first that holds decides; the shipped-index rows of [Verification in audit](#verification-in-audit) take the same order.

`seed` → the facts by hand now; Seed runs as a background delegate and the next need uses the tool.

**Seed** — a delegate of the same session; its brief carries `Skill root:` and `Read first: roles/implementer.ai.md` ([Delegation for Focus → How](delegation.md#how)), the name, the reason (`first`, `reseed`, `retry`, `amend`) and the task that needed the tool.

1. Re-read the router; refuse with nothing written per the errors below.
2. Copy the shipped card to the session workspace and write `samples.yaml` there from its `samples` and `material`.
3. Choose the program: one the machine has — the environment profile first, then a probe. None → fail `RTE_NO_PROGRAM`.
4. Write the realization from the card alone, by the rules of [Regenerate](#regenerate): the header is the card's `contract` plus the `environment` for this machine and the invocation prefix `[program, realization path]` — between the two, the program's flags the card's `behavior` names for it (`[python3, -I, -B, <realization>]`). A behaviour the card does not pin is a gap: the realization makes a choice, and the report lists the gap with that choice; the header never changes. On `amend` the realization stays: its header is re-copied as above, and its code changes only where the verdict in `failure.ref` names a departure from the card, or where the card's text differs from the header it replaces — a fix toward the card, never past it; a finding the card does not decide is a gap, reported with the choice made. A rewrite from the card alone would put new code, with departures of its own, before every review round; an amend lets the rounds converge on one code.
5. Run every sample yourself ([Running a sample](#running-a-sample)); a failure the delegate cannot fix against the card → fail `PTL_SAMPLES_FAIL`.
6. Write, re-reading the router first. Each existing file this step moves or replaces — the realization, `prev/<name>.<ext>`, the card, `samples/<name>/samples.yaml` — first gets its [recovery point](recovery-points.md#operations) by [Recovery Points → Autonomy and subagents](recovery-points.md#autonomy-and-subagents), unless the brief's `Recovery points:` line names one; the router rebuild is a derived view (`dev-flow-state`). On `reseed`, `retry` or `amend` with a realization present, it moves to `prev/<name>.<ext>`; the realization; `samples/<name>/` replaced by that `samples.yaml`; the card — `card_version 1`, `name`, `state: unverified`, `contract`, `samples`, `binding: null`, `failure: null`, `retired: null`, `seeded_from: {name, version}`; rebuild the router. `binding: null` holds for every Seed write; a `first`, `reseed` or `retry` writes the realization from the card alone, never edited from the previous one, so audit reviews it `full` — the previous binding is not kept for a diff review. On `amend` the card keeps its `failure` — it names the verdict and the realization that verdict read — until the review passes, and audit reviews the amended realization `diff` against that `prev/` copy. No ledger entry: the intervention is the skill's, not a lesson of the project; [use accounting](#use-accounting) runs as for any tool.
7. On a fail, after the same recovery points: on `amend` nothing moves — the realization, `samples/<name>/` and the card stay, except `failure.reason`, which becomes `amend failed: <code> — <cause>` (`failure.ref` and the hashes kept); rebuild the router; no amend starts by itself after it ([Verification in audit](#verification-in-audit)). Otherwise — `first`, `reseed` or `retry` — on `reseed` or `retry` with a realization present, it moves to `prev/<name>.<ext>`; the card as in step 6 with `state: failing` and `failure` `{date, reason: "seed: <code> — <cause>", environment, ref: <task>, realization_sha256: null, samples_sha256}`, no realization; rebuild the router; on `RTE_NO_PROGRAM` the card holds the contract as shipped — no `environment`, the invocation without a prefix (the router's `run` holds those arguments) — and `failure.environment` is `{platform, arch, programs: {}}`.
8. Report: `outcome` (`seeded`, `amended`, `failed`, `refused`), `state`, `program`, `samples` (`<passed>/<total>`), `gaps`, `code`.

| Code | Condition | Result |
|------|-----------|--------|
| `RTE_NO_SHIPPED_CARD` | the shipped index or card is missing or does not parse | nothing written; the facts by hand |
| `RTE_SEEDED_ELSEWHERE` | on re-read, the router holds the name with `seeded_from.version` ≥ the shipped version — on `retry` or `amend`, only once the entry is no longer `failing` and its realization exists | nothing written; another session seeded it |
| `RTE_NAME_SHADOWED` | the router holds the name with `seeded_from` `null` | nothing written; audit reports it |
| `RTE_RETIRED` | the router holds the name retired | nothing written |
| `RTE_NO_PROGRAM` | no program on the machine can carry the realization | card written `failing` |
| `PTL_SAMPLES_FAIL` | a sample still fails when the delegate stops | card written `failing` |
| `RTE_SEEDED_BEHAVIOR` | `fix` or `extend` asked on a seeded tool ([Adapt](#adapt)) | nothing changes; an `improvement` todo for the skill maintainer — a departure from the card that a review found is fixed by audit's Seed `amend` — past the tripwire or after a failed amend, on the developer's word (`/dev-flow tool verify <name>`) |

After the report, the initiator names the tool in the phase report and the commit message, adds the Relevant Context row (`Tool` · `.dev_flow/tools/<name>` · `unverified — awaiting audit`), and writes one Activity line — seeded, amended, or failed with its cause. When the report lists `gaps`, the initiator files them as one `improvement` [todo](../phases/todo.md) for the skill maintainer — the card, its version, each gap with the realization's choice — in the project's register, trigger `the next version of shipped card <name>`, and names it in the phase report and the commit sign-off; the developer carries it to the skill maintainer. At that reseed the todo is `promoted` when the new card pins each gap; otherwise it keeps the gaps still open. A `failed` seed leaves this and later starts manual until a newer card, a retry (by audit after a failed `first`, `reseed` or `retry`, or on request — `/dev-flow tool regenerate`), or, after a failed `amend`, the developer's word ([SeedCheck](#seeding-from-shipped-cards)).

## Use accounting

| Event | Write |
|-------|-------|
| The tool's name enters a Pre-Action Marker ([Application Enforcement](application-enforcement.md)) | usage file `evidence` → `wired` (when lower), source `pre-action-marker` |
| A run returns | usage file `evidence` → `exercised`, source `tool-run` (the exit code is a non-model by-product), `observed_at` refreshed; `runs` counters; on `cannot-decide`, `tool-failure`, `undeclared-write` or `implausible`, a `recent_failures` entry |
| The Transition Checkpoint's coverage rung ([Evidence Discipline](evidence-discipline.md#consumer-1--the-coverage-rung)) finds a hand-rolled check whose covering artifact is a tool | a **bypass** appended to the tool's ledger entry, unless a run of the tool already recorded one for this check ([Run](#run)) |

**Bypass** — `{date, task, reason, note}` in the ledger entry's append-only `bypasses` list; a tool without a ledger entry (legacy, or seeded) gets one on its first bypass, with the same `artifact`, `problem_class` and `trigger` as at Promote; a seeded tool, which has no promotion, takes as `trigger` the ISO date 30 days after that bypass. A bypass is the entry's `recurred` observation — the hand-rolled check repeated its `problem_class` — so it is recorded once, as the bypass, and reconciliation reads it as `recurred` — a `broken` bypass can give `regressed`, any other at most `unchanged` ([Evidence Discipline](evidence-discipline.md#consumer-3--the-intervention-ledger)). The reason names the adaptation it points to:

| Reason | Means | Leads to |
|--------|-------|----------|
| `unknown` | the tool was not found | reword `purpose`, `applies_to` or `range_of_use` |
| `unfit` | the case lies outside the range | `extend` |
| `untrusted` | the trust check answered `read-first` and reading did not pay | audit, or more samples |
| `broken` | wrong answer or cannot decide | `fix` |
| `unavailable` | does not run on this machine | `port` |

The bypass record is both the measurement of reuse and the work list that raises it. A failed write of the usage file or the ledger is noted in the task file and never blocks the work.

## Legacy tools and the privileged runner

- **`harvested` tools** — kept before this file, without a header contract: read first, then trust, as before; audit keeps running their self-test and proposes a contract; they receive one through Adapt.
- **`developer-word` — the privileged runner** — stays outside this lifecycle and is owned by [Proportionate Caution](proportionate-caution.md#privileged-commands). The trust check answers `read-first (legacy)` and defers to it; audit does not run or review it; Adapt, Regenerate and `/dev-flow tool` refuse it except for list / show / find (`PTL_RUNNER`).

## Edge cases

| Case | Answer |
|------|--------|
| Realization edited outside Adapt, `.dev_flow/` ignored by git | trust check `read-first (hash-mismatch)`; audit reviews it `full` as an adaptation; never re-binds on passing samples alone |
| Header edited outside Adapt | hash mismatch → `read-first`; audit sees header ≠ card and reviews the change as an adaptation |
| Tool needed by another session before audit | `read-first (state-unverified)`; read it, or offer `/dev-flow audit tools`; do not verify it mid-task |
| Tool reaches an external service | every sample sets `effects.replay_input`; what a replay cannot show is in `limits` |
| Samples pass but the tool is wrong on a case without a sample | the samples are the contract: add the case (`fix`); if it lies outside the purpose, record it in `limits` |
| Usage file missing or unreadable | treated as `unobserved` with zero runs; recreated on the next event; trust unaffected |
| Promote with a retired name | `PTL_NAME_TAKEN` |
