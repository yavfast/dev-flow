# Phase: Rule — Manage Project Coding Rules

## Purpose

Add, edit, or remove coding rules in `.dev_flow/rules/`. Rules define naming conventions, code structure patterns, architectural constraints, and style requirements that all new code must follow. The review phase validates code against these rules.

## Command

```
/dev-flow rule <request>
```

The request is a freeform description in any language. Interpret the intent and apply the appropriate changes to `.dev_flow/rules/`.

### Examples

```
/dev-flow rule Не використовувати префікс m для полів
/dev-flow rule Use ReadonlyConfig<T> instead of MutableConfig<T> when only get() needed
/dev-flow rule Для нового коду використовувати Enum замість списку констант
/dev-flow rule Видалити правило SomeObsoleteRule
/dev-flow rule Змінити severity для NoMPrefixForFields на must
```

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Request kind** — adding, editing, removing, or listing/showing, of a rule or a principle; listing/showing is read-only and writes nothing ([step 2](#procedure))
- [ ] **Owner** — a rule, a `check` tool for a `mechanical` class ([tool phase](tool.md)), both for a `mixed` one, or the [skill phase](skill.md) only for knowledge that is not an artifact constraint, or a consolidation of an accumulated rule cluster; a principle only over two or more rules that share its reason; in doubt — a rule ([step 2a](#procedure))
- [ ] **Audit proposal** — for a proposal of the audit `rules` scope: the developer's confirmation, otherwise `NOT_CONFIRMED`; `n/a` for another request ([Executing Confirmed Audit Proposals](#executing-confirmed-audit-proposals))
- [ ] **Initialization** — `.dev_flow/rules/` present, or created with empty category files and `_index.yaml` before proceeding ([Initialization](#initialization))

## Procedure

1. **Read** `.dev_flow/rules/_index.yaml` to understand existing rules — by category block when the index is above `full_read_limit`; a rule body only on a trigger — the unit you edit, a suspected violation, an example needed, a directive that does not decide the case (see [Knowledge Scaling](../references/knowledge-scaling.md)).

2. **Interpret the request:**
   - Adding a new rule — no matching rule exists.
   - Editing an existing rule — a matching rule is found by name or by semantics.
   - Removing a rule — request explicitly says "remove", "delete", "видалити".
   - Listing/showing rules — request says "list", "show", "покажи": read-only — print the matching rules from `_index.yaml` and the category files, write nothing (skip steps 4-7).
   - A principle — the request names a reason several rules share, or edits or removes a principle: step 5a with the derived layers of step 6 (steps 3–5 only for the rules it links).

2a. **Owner.** A lesson from an incident is a rule or a `check` tool by the [checkability rung](../references/experience-capture.md#checkability-rung) — a `mechanical` class goes to the [tool phase](tool.md) instead, a `mixed` one to both. Route to the [skill phase](skill.md) only knowledge that is not an artifact constraint, or a consolidation of an accumulated rule cluster ([Knowledge Scaling → Consolidation](../references/knowledge-scaling.md#consolidation-rules--skill)). A principle names the reason of two or more rules and obliges nothing; one with fewer precedents is not written — answer with the reason and offer the rule form ([Knowledge Scaling → Principles](../references/knowledge-scaling.md#principles)). In doubt — a rule.

3. **Determine rule properties:**
   - **Category:** naming | structure | architecture | error-handling | style — or an additional category (concurrency / performance / security / testing / ui / data / spec-sweep; see [Rule Categories](#rule-categories) below)
   - **Severity:** must | should | prefer — closed set; normalize any other word (see [Severity Normalization](#severity-normalization)); never auto-write a `must` (an independent clean-context review confirms it first)
   - **Rule id:** PascalCase, concise (e.g., `NoMPrefixForFields`, `EnumOverConstants`), or the project's `PREFIX-NNN` scheme when one exists; unique in the catalogue, immutable once written
   - **Directive:** one imperative logical line, within `directive_max`; over the limit → split into two rules (never truncate)
   - **Selector:** inherit the category's `applies_to` (`paths` globs / `phases`) or narrow it; a unit selector never widens its category
   - **Principle:** read the principle statements in the `principles` block of `_index.yaml` — a principle whose statement the rule is a case of → the rule's `**Derives from:**` line, and its `Why` keeps only its own part; the rule's reason already stated by an existing rule that no principle names → write that principle (step 5a); otherwise no line
   - If ambiguous, ask the user (max 2 questions).

4. **Find code examples** — search the codebase for 1-2 real examples matching the rule.

4a. **Index format:** `.dev_flow/rules/_index.yaml` is YAML (not Markdown). If the file is still in Markdown from an older onboard, convert it on first edit. Move the "Key Patterns Quick Reference" section to `.dev_flow/rules/quick-reference.md`.

5. **Write the rule** to `.dev_flow/rules/{category}.md` using the standard template — the heading is the single source of the directive and severity:

```markdown
## {RuleId} — {directive, one imperative line} ({must | should | prefer})  {#{RuleId}}

**Applies to:** {scope, one line}

**Derives from:** [{PrincipleId}](principles.md#{PrincipleId}) {— the principle the rule is a case of; omit otherwise}

### Why
{Within `rationale_max` logical lines.}

### Examples

**Correct:**
\```
// {file path}
{code}
\```

**Incorrect:**
\```
{code}
\```

**Check:** {the `check` tool promoted against the rule's class — a `mixed` class, an audit `tool-candidate`, the task's request ([Promote](../references/project-tools.md#promote) step 6); omit otherwise}

**Provenance:** {task file / ticket / commit / `{category}.log.md` entry}
```

   Whole body within `unit_body_max`; the investigation narrative stays in the task file or goes to `{category}.log.md`, never into the body. A legacy `## Rule: {Name}` block is rewritten into this form at its first substantive edit (`id` = `{Name}`).

5a. **Write a principle** to `.dev_flow/rules/principles.md` (created with its first principle; not a category) — with two or more precedent rules, each given its `**Derives from:**` line in the same edit; no severity:

```markdown
## {PrincipleId} — {statement, one declarative line}  {#{PrincipleId}}

### Why
{What breaks without it, shared by the precedents — within `rationale_max` logical lines.}

**Precedents:** [{RuleId}]({category}.md#{RuleId}) · [{RuleId}]({category}.md#{RuleId})

**Check:** {the `check` tool that covers the class; omit otherwise}

**Provenance:** {task file / commit / the rules it was formed from}
```

   Editing a principle never changes its id; removing one is a dissolution — a confirmed `principle-precedents` proposal or the developer's request, through an independent clean-context review ([Executing Confirmed Audit Proposals](#executing-confirmed-audit-proposals)).

6. **Update the derived layers in the same edit** — the `## Contents` digest line of the category file (`- [{RuleId}](#{RuleId}) ({severity}) — {directive}`; create the digest when the file holds more than `digest_min` rules) and the entry in `categories[].rules` of `_index.yaml` (see [Index Format](#index-format)); when a `**Derives from:**` line or a principle is added, changed or removed — the principle's `**Precedents:**` line, the `principles.md` digest line (`- [{PrincipleId}](#{PrincipleId}) — {statement}`, the digest created above `digest_min` principles), the rule's `derives_from` and the `principles` block of `_index.yaml`. An edit made in answer to the rule's recurrences — the `recurred` observations of its ledger entry — appends an `answered` observation to that entry, `note` what changed ([Evidence Discipline](../references/evidence-discipline.md#consumer-3--the-intervention-ledger)).

7. **Confirm** — report what was done: rule id, category, severity, action taken, and an `answered` observation step 6 appended.

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Derived layers** — the derived layers of the edited rule or principle updated in the same edit → the layers ([Procedure](#procedure) step 6)

## Index Format

`.dev_flow/rules/_index.yaml` is grouped by category and is a **derived router** — regenerated from the category files, never the source of truth. Each category entry carries the backing `file`, a one-line `summary` of the category's scope (within `directive_max`, never an accumulating list of directives), an optional `applies_to` selector (`paths` globs / `phases` from the closed set) that is the default for its rules, and an optional `log`; each rule under it carries `name` (= the rule id), `severity`, `summary` (= the heading directive), an optional narrowing `applies_to`, an **optional** `evidence` record (a missing key reads as `unobserved`; a state other than `unobserved` requires `source` + `ref` — see [Evidence Discipline](../references/evidence-discipline.md)), or — for a moved or folded-away rule — `moved_to` in place of `summary` (an alias: keeps the id resolvable, never activated), and an optional `derives_from` (= the rule's `**Derives from:**` line). A top-level `principles` list, outside `categories`, carries each principle of `principles.md` — `name` (= the principle id), `summary` (= the statement), `file`; never activated at a gate. See [Knowledge Scaling → Index fields](../references/knowledge-scaling.md#index-fields).

```yaml
categories:
  - category: naming
    file: naming.md
    summary: Names of classes, methods, variables, constants, packages
    applies_to: { paths: ["src/**"], phases: [implement, review] }
    rules:
      - name: NoMPrefixForFields
        severity: must
        summary: Do not prefix instance fields with `m`
        evidence:
          state: exercised          # present | wired | exercised | outcome-supported | unobserved
          source: tripwire
          observed_at: 2026-07-30
          ref: .dev_flow/tasks/task_C_AUTH.md
      - name: EnumOverConstants
        severity: prefer
        summary: Use an enum instead of a list of integer constants
  - category: error-handling
    file: error-handling.md
    summary: Exceptions, logging, null safety, lifecycle
    rules:
      - name: WrapCheckedExceptions
        severity: should
        summary: Wrap checked exceptions in a domain exception at the boundary
      - name: RetryWithBackoff
        moved_to: skills/api/retry-procedure.md   # folded into a consolidated skill; id kept as an alias
      - name: TranslateAtTheBoundary
        severity: should
        summary: Translate a third-party exception into a domain one where the call leaves the adapter
        derives_from: FailuresSpeakTheDomain      # the rule's Derives from line
principles:
  - name: FailuresSpeakTheDomain
    summary: A failure reaches a caller in the caller's terms, never in a library's
    file: principles.md
```

## Severity Normalization

Closed set: `must` | `should` | `prefer`. Any other word is mapped at write time and by audit, each rename reported: `recommended` / "рекомендується" → `should`; `advisory` / `optional` / "бажано" / "краще" → `prefer`; `mandatory` / `required` / `never` / "заборона" → `must`; no mapping → `should` with an `unobserved` note. Normalization never raises an ambiguous value to `must`; an existing `must` stays `must`.

## Executing Confirmed Audit Proposals

The [audit](audit.md) `rules` scope proposes; this phase executes — **only with the developer's confirmation** (`NOT_CONFIRMED` otherwise), and never changing a rule id (`ID_MUTATION` refusal):

- **Consolidation is not a proposal** — a `skill-candidate` cluster is the agent's call, executed through the [skill phase](skill.md); folding a rule into the skill body (removing it, `moved_to` alias) is a deletion and passes an independent clean-context review first.
- **Compact** (`unit-verbosity`): keep heading · Applies to · Derives from · Why (within `rationale_max`) · Examples · Check · Provenance; move the rest verbatim to `{category}.log.md` under `## {id} — {date}`; link it from Provenance. Directive, the `Derives from` link, examples, and provenance never change (`CONTENT_LOSS` refusal).
- **Split** (`split-planned` / `split-required`): move rules verbatim into a new category file with its own selector; regenerate digests and index blocks; fix the path part of every `<file>#<id>` reference; the set of anchors before = after. No umbrella — the index is the router.
- **Example** (`example-candidate`): add the recurrences the proposal names to the rule's `### Examples` (Incorrect, real file path) and its Provenance; directive and severity unchanged; the `answered` observation is step 6's, `note` the examples added.
- **Check** (`tool-candidate`): the [tool phase](tool.md) promotes the tool with the rule or principle the proposal names; [Promote](../references/project-tools.md#promote) step 6 writes the `Check:` line and the `answered` observations.
- **Dissolve** (`principle-precedents`): the principle's reason goes back into the remaining rule's `Why`; the rule's `**Derives from:**` line, the principle's block, its digest line and its index entry go. A deletion — an independent clean-context review first (`REVIEW_REQUIRED` otherwise); never an id change.
- **Overload remedies** (`knowledge-overload`): narrow selectors · split the category by selector · consolidate the cluster into a skill · merge duplicates · lower to `prefer` — never a `must`.

## Rule Categories

Standard categories (created during onboard):

| Category | File | Scope |
|----------|------|-------|
| naming | `naming.md` | Names of classes, methods, variables, constants, packages |
| structure | `structure.md` | Code organization, class layout, module structure |
| architecture | `architecture.md` | Layer boundaries, dependency direction, communication |
| error-handling | `error-handling.md` | Exceptions, logging, null safety, lifecycle |
| style | `style.md` | Formatting, utility usage, code idioms, documentation |

Additional categories (created on demand when rules don't fit standard ones):

| Category | File | Scope |
|----------|------|-------|
| concurrency | `concurrency.md` | Threading, executors, synchronization, race conditions |
| performance | `performance.md` | Memory, allocations, lazy init, caching, batch operations |
| security | `security.md` | Permissions, data exposure, encryption, token handling |
| testing | `testing.md` | Test patterns, mocking, assertions, test naming |
| ui | `ui.md` | View patterns, layouts, animations, accessibility |
| data | `data.md` | DB operations, ORM, queries, migrations |
| spec-sweep | `spec-sweep.md` | Negative sweep questions grown from spec escalations — `applies_to: { phases: [spec] }` ([Sweep gaps](../references/experience-capture.md#sweep-gaps)) |

New category files are created automatically when the first rule for that category is added. `principles.md` is not a category — it holds the [principles](../references/knowledge-scaling.md#principles) of the whole catalogue. **No category holds a fact about the developer or the machine** — that is `.dev_flow/profile/`, written under its consent regime; a category recorded `declined` there is dropped, never re-homed as a rule ([Adaptation Profile](../references/adaptation-profile.md)).

## Severity Levels

| Severity | Meaning | Review action |
|----------|---------|---------------|
| `must` | Mandatory | Blocks review |
| `should` | Recommended | Warning, acceptable if justified |
| `prefer` | Advisory | Informational |

## Initialization

If `.dev_flow/rules/` does not exist, create the directory with empty category files and `_index.yaml` before proceeding.

## Rules Are Living Documents

Rules apply to **new code only** — no retroactive refactoring required. Updated during: onboard, implement, review, propagate, or by user request. Reading a rules catalogue at a gate follows the [Knowledge Scaling](../references/knowledge-scaling.md) activation protocol: category blocks by selector → digests → the relevant set of directives; a body only on a trigger.
