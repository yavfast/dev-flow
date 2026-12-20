# Phase 2: Specification Authoring

## Purpose

Define data structures, contracts, validation rules, and processing logic. A specification answers "what exactly", not "how to implement in language X".

## Role Responsible

This phase is handled by **SpecAuthor**: [roles/spec-author.ai.md](../roles/spec-author.ai.md).

## Language Independence

Specifications MUST NOT reference specific programming languages, frameworks, or libraries. Use abstract type notation and pseudocode. Implementation language is chosen in the plan.

## Key Rules

- **No final code:** Specs do NOT contain implementation code. They may contain abstract pseudocode, data structures, contract signatures, and validation rules.
- **Data structures are detailed:** Describe every field with type, constraints, default, and purpose.
- **Structure over prose:** Avoid vague descriptions. Define concrete fields, methods, and constraints.
- **Security as architecture only:** the spec states the trust boundaries its inputs cross, who may write or act on each entity, where data must not go and where secrets live — built on the ownership and placement answers of [negative sweep](#negative-sweep) questions 3–4. A hypothetical vulnerability of code not yet written is neither a finding nor a gate criterion ([Security Scope](../references/security-scope.md#security-work-by-phase-and-stage)).
- **Isolation and modularity:** Each spec is strictly isolated. Changes in one must not affect others unless explicitly defined in contracts.
- **Single Source of Truth:** Once created, source code becomes a derived artifact. All changes start in the specification first.
- **Follow the glossary:** `docs/_glossary.md` is loaded with `docs/_index.md`; name every entity, field, and contract with its canonical term (not an `_Avoid_` alias). If the spec introduces a genuinely new domain term, add it to the glossary. Term *formation* is mainly a concept-phase job — here you consume the canonical vocabulary. See [Glossary](../references/glossary.md).
- **Formatting:** Follow [Documentation Formatting](../references/formatting.md) — no hard line wraps inside sentences or paragraphs; one paragraph = one logical line.
- **Contents + lead summary:** the template's Contents section and the lead summary in the header follow [Docs Scaling](../references/docs-scaling.md) — update the Contents item in the same edit that changes an h2.
- **Criticality is inherited, then refined:** A spec has no application-level declaration of its own — it inherits the one in its concept's header through `Concept:`. Add a `Criticality:` line to an entity (`§01_xx`) or a contract (`§02_xx`) only where that part's weight inside the module differs from the rest. Optional; an omitted line inherits and lowers nothing. Read by [review](review.md) — see [Review Convergence](../references/review-convergence.md).

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Language independence** — no specific programming languages, frameworks, or libraries; abstract type notation and pseudocode ([Language Independence](#language-independence))
- [ ] **Concept and criticality** — the concept named by `Concept:` and the `Criticality:` the spec inherits from its header ([Criticality is inherited, then refined](#key-rules))
- [ ] **Foreign edits** — a design document of the task this phase writes again, which the agent already wrote in the task: the changes the agent did not make, each the initiator's decision and a zone extension, or `—` ([Decision Levels → Foreign edits](../references/decision-levels.md#foreign-edits))
- [ ] **Recovery points** — before the first operation on each existing file the change touches: its recovery point, or the route that gives one ([Recovery Points](../references/recovery-points.md#routes))

## Context Loading

Loading project knowledge is a **gate** (see [Project Knowledge Is Binding](../SKILL.md#project-knowledge-is-binding)):

**Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml` and load skills matching the spec's domain — known pitfalls and platform constraints shape contracts and error models. See [skill phase](skill.md).

**Rule check (gate).** When `.dev_flow/rules/` exists, MUST read `.dev_flow/rules/_index.yaml` and load rules for the spec'd area; the spec MUST NOT define contracts that violate a `must` rule (e.g. an error-handling pattern the project forbids). See [rule phase](rule.md).

## Interview Mode for Design Decisions

A fork here — a field's type, an error model, a state transition, a sync strategy — binds consumers once shipped. When authoring surfaces **two or more materially different ways to model or contract something**, do not pick one silently. Stop and apply the [owner test](../references/decision-levels.md#owner-test) — the fork's level against the initiator's zone: a fork of the zone goes to an interview — 2–4 options and your **recommended answer**, a consensus, the recorded outcome — or is carried up by a delegate; any other fork is the executor's, recorded `resolved (agent)` with its owner and level, without asking.

See **[Interview Mode](../references/interview-mode.md)** for the full procedure. Record every proposed, resolved, or open decision in the spec's **Design Decisions** section.

**Interview vs Banned Phrases.** A documented **open** decision (options + trade-offs + a resolution trigger) is *not* a banned "TBD". The banned phrases below are *undocumented* deferrals with no owner and no trigger. An open decision records the alternatives and the concrete event/date that closes it — that is the sanctioned way to leave something open (e.g. for research work).

**Forecast check (advisory).** Before pinning a data shape or contract, forecast at *spec altitude* — who will consume this contract and what must not break as it evolves — and route each anticipation through the YAGNI-gate (`build now` / `seam+flag` / `drop+record`); prefer a versioning seam over a speculative field with no stated consumer (Minimality). Before the forecast, the [Needed now](../references/delivery-focus.md#needed-now) check: an item the task's goal does not need at the project stage is not specified — it is recorded once with a stage trigger. See [Consequence Forecasting](../references/consequence-forecasting.md).

## Banned Phrases

Reject or flag the following phrases in any specification.

| Phrase | Problem | What to write instead |
|--------|---------|----------------------|
| "temporarily" / "тимчасово" | Temporary contracts become permanent API surface | Define the final contract; if phased — specify both phases |
| "at first" / "на першому етапі" | Implies unspecified future changes | Specify the complete behavior; use versioning for evolution |
| "will refactor later" / "потім переробимо" | Deferred design decisions become frozen mistakes | Design it correctly now or create a separate spec |
| "for now" / "поки що" | Same as "temporarily" | State the permanent design decision |
| "implementation detail" | Specs must be precise, not hand-wavy | Describe the contract: input, output, errors, invariants |
| "TBD" / "to be defined" | Incomplete spec passes an incomplete gate | Define it now or mark the section as blocked with a reason |

## Self-Validation Checklist

Every specification must pass these checks before advancing to the plan:

- [ ] Do all fields have data types defined?
- [ ] Are error handling responses specified?
- [ ] Is the spec precise enough to prevent hallucinations during code generation?
- [ ] Are all constraints and invariants explicitly stated?
- [ ] Are state transitions documented with conditions and side effects?
- [ ] Negative sweep: for each input the spec reads across a boundary and each state it defines, does the spec say what happens when the input is missing, empty or unparsable, written by one who must not write it, placed where it must not be, when the process ends, stops or expires, and what the call leaves unchanged ([Negative sweep](#negative-sweep))?
- [ ] Are verification criteria defined for all contracts (expected outcomes, edge cases)?
- [ ] Is `keep` in the `Test` column set only for complex logic or on the developer's request ([Test Economy](../references/test-economy.md#the-keep-marker))?
- [ ] Are integration scenarios described for cross-module interactions?
- [ ] Is the rollback strategy documented (Section 06)?
- [ ] Does the spec contain no banned phrases (see Banned Phrases above)?
- [ ] Is the spec minimal — no "just in case" contracts with no stated consumer?
- [ ] Is every material design fork either resolved (consensus + rationale) or recorded as an open decision with a resolution trigger in Design Decisions (see Interview Mode)?

### Negative sweep

The checklist's sweep covers each input the spec reads across a boundary — a record another process writes, a file, a user's value, an external system's answer — and each state the spec defines. It applies at every [project stage](../references/delivery-focus.md#project-stage); at `prototype` an answer may be one line ("fails with `X`"); an item that [Needed now](../references/delivery-focus.md#needed-now) defers at the stage is answered by its record with the stage trigger.

| # | Question | Where the answer lands |
|---|----------|------------------------|
| 1 | **Missing** — the input or the record is absent | 02 Contracts (an error case) / 04 State Transitions |
| 2 | **Unparsable** — empty, malformed, out of format; one parse rule for every reader of the input | 03 Validation Rules |
| 3 | **Wrong writer** — who must not write it or act on it; the permissions of a shared place | 03 Validation Rules / 02 Contracts |
| 4 | **Wrong place** — where the data must not lie and where it must not go | 01 Data Structures (constraints) |
| 5 | **End** — a stop, a close, an expiry; the last state and what the next reader sees | 04 State Transitions |
| 6 | **Unchanged** — the state a call or an event leaves as it was | 05_02 Invariant Checks |

- A question that cannot arise for the input is skipped. The sweep adds no section: each answer lands in the section the table names.
- Questions 3 and 4 ask who owns the input and where it may lie — ownership and placement, asked at every stage — never how the code could later be attacked ([Security Scope](../references/security-scope.md#security-work-by-phase-and-stage)).
- The project's rules whose selector holds the phase `spec` add their own questions — the questions grown from [sweep gaps](../references/experience-capture.md#sweep-gaps).
- The answers are contract behaviour, not tests: [What gets a test](../references/test-economy.md#what-gets-a-test) still decides which of them get a test.

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Index row** — the specification's row in `docs/_index.md` → the row ([Structure](#structure) → Index)
- [ ] **Glossary** — a new domain term of the specification added to the glossary → the terms, `—` when none ([Key Rules](#key-rules) → Follow the glossary)
- [ ] **Used by** — each referenced document lists this one in `Used by` → the documents ([Explicit Cross-References](#explicit-cross-references), item 3)

## Gate Check (Specification -> Plan)

Before the plan starts, verify:
- [ ] All data structures fully defined with types, constraints, invariants
- [ ] All contracts specified with inputs, outputs, error cases
- [ ] Verification criteria defined for all contracts (expected outcomes, edge cases)
- [ ] Integration scenarios described for cross-module interactions
- [ ] Rollback strategy documented (Section 06)
- [ ] No [banned phrases](#banned-phrases)
- [ ] Minimality: no contracts or entities without a stated consumer
- [ ] [Self-validation checklist](#self-validation-checklist) passes
- [ ] Design decisions settled: every material modelling/contract fork is resolved (consensus + rationale) or recorded as an open decision with a resolution trigger (see [Interview Mode](../references/interview-mode.md))

## Structure

File structure: [templates/specification.md](../templates/specification.md).

**Index.** The step that creates the file adds its row to `docs/_index.md`, without asking the developer; no index yet and `docs/` crossed the threshold → create the index from the files on disk ([Docs Scaling → Index router](../references/docs-scaling.md#index-router)).

## Changelog Requirement

A breaking change creates a new version of the specification, not an edit in place — [Conventions → Versioning](../references/conventions.md#versioning).

A specification's Changelog follows the history policy of [Docs Scaling](../references/docs-scaling.md): entries pass the content filter (`incident` / `ambiguous-decision` / `structural-event` — an added or removed field, a changed contract, a changed validation rule, a changed state transition), and the table is optional when vcs is the primary history medium.

## Explicit Cross-References

If a specification uses entities or contracts from another specification:

1. **In metadata:** list in the `Depends on` field (same-type references — a spec depends on specs; the `Concept:` field carries the cross-type link).
2. **In body:** reference specific sections:
   ```
   > Uses [SP_ENT_01_03](./entity.sp.md#SP_ENT_01_03) AgentState structure.
   ```
3. **Reverse references:** the referenced document lists this in `Used by`.
