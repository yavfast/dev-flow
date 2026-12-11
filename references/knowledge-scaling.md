# Knowledge Scaling — Keeping Rules and Skills Cheap to Apply as They Grow

Cross-cutting conventions for `.dev_flow/rules/` and `.dev_flow/skills/`: how a knowledge unit is formed, selected, indexed, activated, consolidated, and audited. Every phase with a knowledge gate applies the activation protocol; the rule, skill, and audit phases apply the rest. Advisory: no gate criterion, no severity semantics, and no precedence rule changes. Thresholds are named here and defined once in [Docs Scaling → Thresholds](docs-scaling.md#thresholds); they are consumed only by mechanical measurement — nobody counts by hand.

## Contents

- [Unit form](#unit-form) — Rule heading template `{id} — {directive} ({severity}) {#id}`, id/directive/severity rules, bounded body order with the optional `Derives from` link, legacy form
- [Selector (`applies_to`)](#selector-applies_to) — `paths`/`phases` selector syntax, the closed phase set, category vs unit narrowing, always-on default, match rule
- [Digest (`## Contents`)](#digest--contents) — Category-file digest line format, when required (`digest_min`), same-edit sync rule, legacy-line handling
- [Index fields](#index-fields) — `rules/_index.yaml` additive fields (summary, applies_to, log, evidence, moved_to, derives_from, principles) with example; derived-router rules
- [Activation protocol](#activation-protocol) — relevant-set computation at every knowledge gate, over-budget behaviour, body-read triggers, degradation
- [Consolidation (rules → skill)](#consolidation-rules--skill) — Signal (`skill-candidate`), agent decision, execution steps for creating the skill and folding rules, skill → rule
- [Principles](#principles) — the named reason two or more rules share: form, `principles.md`, the `Derives from` link, bottom-up birth, read on a trigger, conflict, dissolution, tool signal
- [Write hygiene](#write-hygiene) — the order of every rule/skill write, the principle question, the weighing of a lesson's form, and the refusals (`SELECTOR_WIDENS`, `NARRATIVE_IN_BODY`, `BOUNDARY_MISSING`)
- [Compaction and split](#compaction-and-split) — What compaction keeps and moves to the narrative log, split procedure and its refusals, `<category>.log.md` status
- [Audit verdicts](#audit-verdicts) — Closed verdict table (measure / class / action), apply-propose-advisory semantics, the two judgement signals, severity normalization mapping
- [Legacy migration](#legacy-migration) — Incremental migration: derived layers by audit, headings lazily, content by proposal, selector hints as proposals
- [Where it is wired](#where-it-is-wired) — Touchpoint table: which phase or reference carries each part of this discipline
- [Boundaries](#boundaries) — What stays unchanged (gates, severities, precedence), budget-is-a-signal rule, and what is out of scope

## Unit form

A **rule** is one h2 block in its category file. The heading is the single source of the directive and the severity; the digest and the index are derived from it.

    ## {id} — {directive} ({severity})  {#{id}}

- `id` — immutable: a PascalCase name (`NoMPrefixForFields`) or the project's `PREFIX-NNN` scheme (`WF-011`); the anchor is the id verbatim. No operation (edit, split, move, consolidation, compaction) ever changes an id — the ID_MUTATION refusal of Docs Scaling applies to knowledge catalogues.
- `directive` — one imperative logical line, executable without the body, within `directive_max`. Over the limit → never truncate: split into two units.
- `severity` — `must` | `should` | `prefer`, in the heading. Any other word is normalized (see Severity normalization) and the rename reported.

Body, in order: `**Applies to:**` (one human-readable line) · `**Derives from:**` (the [principle](#principles) the rule is a case of — `[{principle id}](principles.md#{principle id})`; other rules have none) · `### Why` (within `rationale_max`) · `### Examples` (Correct / Incorrect, real file path) · `**Check:**` (the `check` tool promoted against the rule's class, with the arguments the class needs when the tool's defaults do not cover it — a `mixed` class's mechanical half ([Checkability rung](experience-capture.md#checkability-rung)), an audit `tool-candidate` or the task's request — named by [Project Tools → Promote](project-tools.md#promote) step 6; other rules have none) · `**Provenance:**` (task file, ticket, commit, or a narrative-log entry). Whole body within `unit_body_max`. Investigation narrative, log quotes, and "relationship to neighbours" prose do not live in the body — the task file already holds them; overflow goes to `<category>.log.md` (Narrative log).

**Legacy form** (`## Rule: {Name}` + `**Severity:**` line) stays valid until the unit's first substantive edit, which rewrites the heading into the form above; `id` = `{Name}`. Audit never rewrites a legacy heading — it reports `heading-legacy`.

A **skill** keeps its own template ([skill phase](../phases/skill.md)); its directive is the `when_to_use` line of the Applicability Boundary, its id is the file name.

## Selector (`applies_to`)

    applies_to:
      paths: [lib/views/**, test/**/*.dart]     # globs from the project root
      phases: [implement, review]                # closed set below

- `phases` values ⊆ {onboard, research, concept, spec, plan, implement, test, review, verify, propagate, fix, rule, skill, ask, todo, do, subtask, status, audit, adopt}. Any other value → `index-drift`.
- Set on a **category** (default for its units) and optionally on a **unit** (narrows only: unit paths within category paths, unit phases within category phases; a wider unit selector → `index-drift`, fix by widening the category explicitly).
- Absent on a category → the category is `always-on` (loads on every gate; reported `selector-missing`, advisory). Absent on a unit → inherits the category.
- Match: any unit glob covers any touched path, **or** the current phase is in `phases`, **or** the selector is always-on.
- Skills: `topics[]` stays the primary match; `applies_to` on a domain or skill entry is an optional, additive precision.

## Digest (`## Contents`)

First section of a category file, after the file title and its optional one-line lead; a service section (no anchor, no digest line for itself). One line per unit, derived from the headings:

    - [WF-011](#WF-011) (should) — An absence claim must survive an identifier-variant search before it becomes a finding

- Required when the file holds more than `digest_min` units; permitted below.
- Set, order, and text of the lines = the unit headings. Any difference is `digest-drift` — regenerated by audit, and the edit that adds, changes, or removes a heading updates its digest line **in the same edit**.
- A legacy unit gets a line built from its id and the first sentence of its `### Description`, marked `(legacy)` in place of the severity, until its heading migrates.
- A skill file above `full_read_limit` carries a lead summary and a Contents section per [Docs Scaling](docs-scaling.md#contents-and-lead-summary).

## Index fields

`rules/_index.yaml` keeps the `categories[] → rules[]` schema of the [rule phase](../phases/rule.md#index-format) and is a **derived router**, regenerated from the files. Additive fields:

    categories:
      - category: workflow
        file: workflow.md
        summary: How work moves through the pipeline in this project    # one line, the category's scope, within directive_max
        applies_to: { phases: [implement, review, verify] }
        log: workflow.log.md                                             # only if it exists
        rules:
          - name: WF-011                     # = the unit id
            severity: should
            summary: An absence claim must survive an identifier-variant search before it becomes a finding   # = the directive
            applies_to: { phases: [review] }  # optional, narrows
            evidence: { state: exercised, source: gate-result, observed_at: 2026-07-30, ref: .dev_flow/tasks/task_X.md }
            derives_from: EveryFindingIsReproducible   # = the rule's `Derives from` line; only when it has one
          - name: WF-004
            moved_to: skills/old-project/lookup-guide.md   # alias of a moved / folded-away unit — no summary, never activated
    principles:                              # the units of principles.md; absent while the file is absent
      - name: EveryFindingIsReproducible     # = the principle id
        summary: A finding stands only on evidence another reader can reproduce   # = the statement
        file: principles.md

- `summary` of a category (and `description` of a skills domain) is one line about the category's scope, never a list of directives or files, never a growing accumulation → `summary-accumulation` (apply).
- `rules[]` = the units of the file (by id) plus aliases; a difference → `index-drift` (apply). A `moved_to` whose target is missing → defect (reported, never deleted automatically).
- `principles[]` = the units of `principles.md`, outside `categories[]` — no selector, never activated at a gate; a rule's `derives_from` = its `**Derives from:**` line. A difference → `principle-drift` (apply); a `derives_from` whose principle is missing → defect.
- Read the index by category block (list `- category:` lines with positions, read only the matched blocks) when it is above `full_read_limit`; below, read it whole.

## Activation protocol

Runs at every knowledge gate and at every per-burst re-trigger of [Application Enforcement](application-enforcement.md). Input: the touched paths (from the diff, the plan phase, or the request — may be empty) and the current phase.

1. No catalogue → no-op (unchanged). Index above `full_read_limit` → read category blocks by position; otherwise whole.
2. Match category selectors against touched paths ∪ phase; collect always-on categories.
3. Take the matched categories' `rules[]` from the index (the file's `## Contents` carries the same lines for a reader opening the file).
4. Filter units by their own selector (inherited when absent), skipping `moved_to` aliases → the **relevant set**: `id · severity · directive · file#anchor`, ordered `must` → `should` → `prefer`, then skills (index entry + `when_to_use`, with the freshness state from [Procedural Skills](procedural-skills.md)), then tools from `.dev_flow/tools/_index.yaml` whose `applies_to` matches, skipping `state: retired` (`name` · `when_to_use` · `run`, no severity — [Project Tools](project-tools.md#card-binding-router-usage-file)). A matching tool replaces a hand-rolled version of its check after its [trust check](project-tools.md#trust-check).
5. Compare the set size with `activation_budget`. **Over budget drops nothing and lowers no severity**: load the whole set, write one note to the session working memory (`knowledge-overload phase=… n=…`); the durable detector is the audit probe.
6. Read a unit's **body** only on a trigger from this closed list: the directive alone does not decide the concrete action · a violation is suspected or found (review, tripwire) · a Correct/Incorrect example is needed · the unit itself is being edited or consolidated. Read it ranged — from `{#id}` to the next h2 ([Docs Scaling → Reading protocol](docs-scaling.md#reading-protocol-grep-first)). A body read because the directive alone does not decide the action, that shows a `**Derives from:**` line and still leaves the action undecided, leads to that principle — read it the same way; it frames the judgement and adds no obligation ([Principles](#principles)).

Degradation: an index that does not parse as YAML → match by category names and phase name from the text, record `unobserved` with the reason, continue. Only phase known (concept, ask, todo) → phase match plus always-on; paths-only categories stay silent by design.

## Consolidation (rules → skill)

A lesson from an incident is written as a **rule** — a conclusion, regularity, or adaptation to apply in later tasks (its mechanical half as a `check` tool — [checkability rung](experience-capture.md#checkability-rung)). A **skill** is the consolidated form of an accumulated cluster of rules (or knowledge that is not an artifact constraint at all — research findings, tool knowledge, per [Procedural Skills](procedural-skills.md)). Rules never turn into skills one by one at write time.

- **Signal.** Audit groups each category's rules by effective selector (unit `applies_to`, else the category's, else the category itself) and reports `skill-candidate` (advisory) for a group strictly above `consolidation_min` that no skill already lists in full. The agent may also see a cluster while adding the rule that completes it.
- **Decision.** The agent's: does the cluster describe one coherent how-to, do these rules fire together in a typical task, can a boundary be named? No verdict forces or blocks consolidation.
- **Execution** (agent-initiated, no permission prompt — harvest policy of [Experience Capture](experience-capture.md); visible in the commit diff): create the skill — `when_to_use` from the shared selector, body = the order and manner of applying the cluster, the cluster's rule ids as links; `promotion` = `established` when the cluster holds a rule with evidence `exercised` or above, else `candidate`; freshness `current`. The rules stay rules and keep activating by their selectors. A rule the agent judges a pure procedure step may be **folded** into the skill body and retired — body and digest line removed, index entry `name: {id}, moved_to: {skill path}`, one `structural-event` line in the category file. Folding is a deletion: it runs through an independent clean-context review first (`REVIEW_REQUIRED` otherwise — the skill is still created, the rule stays). No `when_to_use` derivable → stop (`BOUNDARY_MISSING`). Never changes an id.
- **Skill → rule.** A skill Pitfall that reads as an artifact constraint ("never X in the code") is written as a rule per Write hygiene; the skill keeps a one-line pointer to the rule id.
- Rules grouped by the reason they share form a [principle](#principles), not a skill.

## Principles

A **principle** is the named reason two or more rules share; the rules point to it as its precedents. It explains and never obliges: no severity, no row in the review's rules table, no intervention-ledger entry, never the covering artifact at the coverage rung of [Experience Capture](experience-capture.md#applying-experience--auto-apply-through-structural-gates). Its value is the class it names — a case no rule decides is judged by the reason its precedents share — and the route to a check tool that covers the class.

    ## {id} — {statement}  {#{id}}

- **File.** `.dev_flow/rules/principles.md` — one owner per principle, whatever categories its precedents sit in. Not a category: no selector, no `rules[]`, never in the relevant set. A `## Contents` digest above `digest_min` principles, one line each: `- [{id}](#{id}) — {statement}`.
- `id` — PascalCase, unique in the catalogue (rules and principles together), immutable like a rule id.
- `statement` — one declarative logical line within `directive_max`: the reason named, not an action.
- Body, in order: `### Why` (what breaks without it, shared by the precedents; within `rationale_max`) · `**Precedents:**` (links to the rules that derive from it — derived, below) · `**Check:**` (the `check` tool that covers the class; omitted otherwise) · `**Provenance:**`. Whole body within `unit_body_max`.
- **The link.** A rule that is a case of a principle carries `**Derives from:**` ([Unit form](#unit-form)). That line is the single source of the link: the principle's `**Precedents:**` line and the index `derives_from` derive from it, as the index `principles[]` and the digest derive from the principle headings, and all of them change in the same edit. A rule written with the link keeps in its `Why` only what is its own — the shared reason lives once, at the principle; an existing rule's `Why` is not rewritten for the link.
- **Birth — bottom-up.** Two or more rules whose `Why` state one reason that no principle names — seen at a harvest, when the lesson's rule completes the pair, or in audit (`principle-candidate`). The agent writes the principle and the rules' links with no permission prompt — it adds no obligation and changes no directive or severity — and the phase report and the commit message name them (`.dev_flow/` may be ignored by git). Never one written with fewer than two precedent rules: such a reason either obliges (a rule) or is general knowledge the model already has; a request for one is answered with that reason and the rule form instead.
- **Read on a trigger, never at a gate:** at a harvest, before a new rule is written — the statements in the index `principles[]`, to ask whether the lesson is a case of a named principle (Write hygiene step 1); in [audit](../phases/audit.md) Step 6; while working, when a matched rule's body, read because its directive does not decide the action, shows the `**Derives from:**` line and still leaves the action undecided ([Activation protocol](#activation-protocol) step 6).
- **Conflict.** A principle has no weight order and never overrides a rule. A rule that contradicts its principle holds; the conflict is named in the phase report as a signal to revise the rule through the [rule phase](../phases/rule.md), never a reason to bypass it.
- **Dissolution.** A principle left with fewer than two precedents (`principle-precedents`) is dissolved on a confirmed proposal: its reason goes back into the remaining rule's `Why`, the rule's link, the principle's block and its digest line go. A deletion: it passes an independent clean-context review first (`REVIEW_REQUIRED` otherwise — the principle stays). Never changes an id.
- **Tool signal.** A principle whose precedents carry a mechanical half of its class — the reason reads "nothing cross-checks …" — and that has no `**Check:**` line → `tool-candidate` for the class in audit Step 6.6, executed by the [tool phase](../phases/tool.md) after confirmation; on promotion the principle's `Check:` line names the tool.

## Write hygiene

Every write — [rule phase](../phases/rule.md), [skill phase](../phases/skill.md), the Experience Capture harvest, onboard Step 5 — in this order:

1. Owner: a lesson from an incident → `rule` or a `check` tool by the [checkability rung](experience-capture.md#checkability-rung) (a `mechanical` class goes to the tool instead, a `mixed` one to both); `skill` only for knowledge that is not an artifact constraint, or as a consolidation (above). In doubt → rule. Before a rule is written, read the principle statements in the index `principles[]`: a lesson that is a case of a named principle → the rule carries its `**Derives from:**` line; a lesson whose reason an existing rule already states and no principle names → the two rules form a [principle](#principles).
2. Heading with an id unique in the catalogue, directive (within `directive_max`, never truncated), severity from the closed set; auto-written severity defaults to `should`, a `must` only through an independent clean-context review.
3. Selector: inherit the category or narrow it; a widening unit selector is refused (`SELECTOR_WIDENS`). A rule costs its directive at every activation and earns it only where it decides something: weigh the share of its activations in which it applies, the cost of the error it prevents and the need to check it — a rare case with a mechanical half → a `check` tool by the [checkability rung](experience-capture.md#checkability-rung), a rare case without one → a narrower selector, a frequent or costly judgement → the rule.
4. Bounded body with provenance; a body over `unit_body_max` at write time is refused (`NARRATIVE_IN_BODY`) — move the narrative to the provenance target or the narrative log, keep `Why` within `rationale_max`.
5. Digest line and index entry updated **in the same edit** — for a rule with a `**Derives from:**` line also the principle's `**Precedents:**` line and the index `derives_from` ([Principles](#principles)); create the digest when the file crosses `digest_min`.

A skill without an Applicability Boundary is refused (`BOUNDARY_MISSING`, [Procedural Skills](procedural-skills.md)); a domain `description` is one scope line within `directive_max`, with no inline file lists or history comments.

## Compaction and split

**Compaction** (`unit-verbosity`, confirmed): keep heading · Applies to · Derives from · `Why` (first lines within `rationale_max`, as statements) · Examples · Check · Provenance; move everything else verbatim to `<category>.log.md` under `## {id} — {date}` and add the log link to Provenance. Directive, the `Derives from` link, examples, and provenance must stay unchanged (`CONTENT_LOSS` refusal).

**Split** (`split-planned` above `full_read_limit`, `split-required` above `soft_split`; confirmed): move units verbatim into a new category file (rules — with its own selector) or a new file in the same domain (skills); no umbrella — the index is the router. Regenerate digests and index blocks, fix the **path part** of every `<file>#<id>` reference inside the catalogue, assert the set of anchors before = after (`ID_MUTATION` refusal), append a `structural-event` line to the source and each new file.

**Narrative log** `<category>.log.md` (skills: `<skill-file>.log.md`) is outside gate loading, outside the relevant set, and outside the audit integrity checks.

## Audit verdicts

Closed set, measured mechanically in the [audit](../phases/audit.md) `rules` / `skills` scopes; each report line carries the measurement (value + method) or is `unobserved`.

| Verdict | Measure | Class | Action |
|---------|---------|-------|--------|
| `digest-drift` | digest lines ≠ headings (set / order / text); sub-class `heading-legacy` | apply | regenerate the digest; legacy lines marked `(legacy)` |
| `index-drift` | `rules[]` ≠ file units; stale `file` / `summary` / `severity`; unit selector wider than its category; `phases` value outside the closed set; missing `moved_to` target | apply (structure) · defect (missing target) | regenerate the category block; report the defect |
| `anchor-coverage` | unit heading without `{#id}`; duplicate anchor in the catalogue | apply (missing) · defect (duplicate) | add `{#id}` from the heading id; report the duplicate |
| `severity-vocab` | severity outside the closed set or outside the heading | apply | normalize per the table below; report every rename |
| `summary-accumulation` | category `summary` / domain `description` over `directive_max`, or a list of directives / files / comments | apply | one scope line |
| `unit-verbosity` | body over `unit_body_max`, `Why` over `rationale_max`, or directive over `directive_max` | propose | compaction; for a directive — split, never truncate |
| `skill-candidate` | per category, rules grouped by effective selector; a group strictly above `consolidation_min` not yet listed in full by a skill | advisory | cluster listed; consolidation at the agent's discretion |
| `knowledge-overload` | probe: per phase of the closed set, rules (aliases excluded) whose `phases` is empty or contains the phase; over `activation_budget` (skills: per domain, advisory) | propose | remedies (closed): narrow selectors · split the category by selector · consolidate the cluster into a skill · merge duplicates · lower to `prefer` — never a `must` |
| `principle-drift` | a principle's `**Precedents:**` line, the index `derives_from` / `principles[]` or the `principles.md` digest ≠ the rules' `**Derives from:**` lines and the principle headings; a `derives_from` whose principle is missing | apply (derived layers) · defect (missing principle) | regenerate from the links and the headings; report the defect |
| `principle-precedents` | a principle with fewer than two rules deriving from it | propose | dissolve ([Principles](#principles)) — through independent review |
| `split-planned` / `split-required` | file words over `full_read_limit` / `soft_split` | propose | split |
| `selector-missing` | category without `applies_to` | advisory | report `always-on` + a selector hint from the category name |

Apply = derived layers regenerated from headings, no confirmation. Propose = content changes, executed by the rule / skill phase only after confirmation. Advisory = reported, acted on at the agent's discretion. `--dry-run` turns every class into a report line. Semantic-duplicate detection stays as the audit already defines it.

Two judgement signals of audit Step 6.6 stay outside the closed set; each report line quotes what it rests on. `principle-candidate` (advisory) — two or more rules whose `Why` state one reason no principle names, the reasons quoted; writing the principle is the agent's call. A principle's `tool-candidate` (propose) — its [tool signal](#principles), the mechanical half named.

**Severity normalization** (applied at write and by audit; each rename reported): `recommended` / "рекомендується" → `should` · `advisory` / `optional` / "бажано" / "краще" → `prefer` · `mandatory` / `required` / `never` / "заборона" → `must` · no mapping → `should` with an `unobserved` note. Normalization never raises an ambiguous value to `must`; a `must` stays `must`.

## Legacy migration

A catalogue written before this discipline migrates without a big bang:

- **Derived layers now, by audit** — digest, index `rules[]`, anchors, severity vocabulary, de-accumulated summaries: regeneration from the existing headings, content untouched.
- **Heading form lazily** — at the unit's first substantive edit; audit lists `heading-legacy`.
- **Content by proposal** — compaction, split, overload remedies; the developer confirms in batches, the rule / skill phase executes. `skill-candidate` clusters are the agent's call.
- **Selector hints** for categories without `applies_to` (e.g. `testing` → `phases: [test, verify]`, `paths: [test/**]`) are proposals only, never written automatically.

## Where it is wired

| Touchpoint | What it carries |
|------------|-----------------|
| [SKILL.md → Project Knowledge Is Binding](../SKILL.md#project-knowledge-is-binding) | "Load what's relevant" is computed by selectors; principles read on a trigger and never override a rule; the unit form and digest in Project Rules |
| [rule phase](../phases/rule.md) | Unit template with the `Derives from` link, principle template, owner rule, same-edit digest/index and precedents, index fields, severity normalization, execution of confirmed proposals (dissolution included) |
| [skill phase](../phases/skill.md) | Consolidation of a rule cluster, one-line domain description, optional `applies_to`, body read on trigger, lead + Contents above `full_read_limit` |
| [audit](../phases/audit.md) Steps 6–7 | The verdict table above with its apply / propose / advisory split, the overload probe, and the two judgement signals of Step 6.6 (`principle-candidate`, a principle's `tool-candidate`) |
| [Application Enforcement](application-enforcement.md) | The relevant set as the pointer source of the Pre-Action Marker where no plan Required Knowledge exists |
| [Experience Capture](experience-capture.md) | Owner at the coverage rung: incident lesson → rule, the principle question before it; consolidation, folding and principles follow its autonomy policy (write freely, delete through review) |
| [implement](../phases/implement.md) · [fix](../phases/fix.md) · [verify](../phases/verify.md) reflection | A rule from reflection that is a case of a named principle carries its `Derives from` link |
| [onboard](../phases/onboard.md) Step 5 · [review](../phases/review.md) | Rules written in the unit form with category selectors; compliance check reads the relevant set |
| [Docs Scaling](docs-scaling.md) | Thresholds table (the only place values live), ranged reading, history content filter, ID_MUTATION, `name.log.md` |

## Boundaries

- Advisory: no gate criterion, no severity semantics, no precedence (current skill > prior) changes; the knowledge gate stays mandatory.
- The budget is an audit signal, never a gate filter: nothing is dropped, no `must` is lowered.
- A principle obliges nothing: no severity, no review row, no ledger entry, never overrides a rule; it is read on a trigger, never at a gate.
- Derived layers are regenerated; compaction and split only by confirmed proposal; consolidation is the agent's decision, folding a rule away goes through independent review.
- Thresholds are consumed only by measurement; a numeric finding without its measurement is `unobserved`.
- Not in scope: `docs/` (Docs Scaling), enforcement tiers (Application Enforcement), evidence states (Evidence Discipline), deciding what a project's rules should say.
