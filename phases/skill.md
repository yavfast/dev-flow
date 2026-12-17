# Phase: Skill — Manage Project Knowledge Base

## Purpose

Add, find, update, or remove skills in `.dev_flow/skills/`. Skills are consolidated project-specific knowledge about technologies, APIs, patterns, and tools — acquired through external research, user explanations, or implementation discoveries — that must be preserved across sessions.

Skills differ from rules and from the cache:
- **Rules** (`.dev_flow/rules/`) — how to write code in this project (naming, style, architecture)
- **Skills** (`.dev_flow/skills/`) — what you need to know about a technology or pattern to do a task well
- **Cache** (`.dev_flow/cache/`) — fetched artifacts (design exports, downloaded documents, baselines): skills capture what you *learned*, the cache keeps what you *fetched*. A skill may link cache entries. See [Resource Cache](../references/cache.md)

## Command

```
/dev-flow skill <request>
```

The request is a freeform description in any language. Interpret the intent and apply the appropriate action to `.dev_flow/skills/`.

### Examples

```
/dev-flow skill REST authentication flow with token refresh
/dev-flow skill save caching patterns discovered during image processing work
/dev-flow skill update message-bus-patterns with new routing example
/dev-flow skill remove obsolete-legacy-sdk
```

## When Skills Are Created Automatically

Skills are created or updated automatically — without an explicit command — when:

| Trigger | Action |
|---------|--------|
| User explains a project-specific pattern | Create or update skill |
| A [research](research.md) run (spike) produced durable findings | The research phase's Step 4 persists them here — this is the primary owner of "external research → consolidated skill" |
| Web/context7 research was needed mid-task (outside a formal spike) | Save consolidated results after task completes |
| Non-obvious pattern discovered during `implement` | Add to relevant skill |
| Bug traced to API/SDK misuse | Add "Pitfalls" entry to relevant skill |
| `onboard` reverse-engineers a non-trivial pattern | Create skill for it |

**Always check for an existing skill BEFORE doing external research.** If a skill exists and is current — use it. If outdated — research and update it.

## Non-Triviality Filter

Only save knowledge that:
- Is **project-specific** (how *this* project uses the technology, not just how the technology works)
- Required **external research** OR was discovered through **debugging/implementation**
- Would **not be obvious** to a senior developer arriving fresh to this project
- Has a **non-zero chance of being needed again** in future tasks

Do NOT save:
- General SDK/framework knowledge well-known to senior devs
- Standard language syntax or build tool basics
- Knowledge fully derivable by reading the codebase
- Information already in `onboard/analysis/`
- A fact about the **developer or the machine** — their language, manner, limits, provider access, hardware, devices, installed tooling. That is `.dev_flow/profile/` under its consent regime, and a category recorded `declined` is dropped rather than re-homed here. See [Adaptation Profile](../references/adaptation-profile.md)

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Request kind** — finding, creating or updating, or removing; removing only when the request explicitly says "remove", "delete", "видалити", "видали" ([Procedure](#procedure))
- [ ] **Owner** — a skill directly only for knowledge that is not an artifact constraint, or from an accumulated cluster of rules; a lesson from an incident → the [rule phase](rule.md) or the [tool phase](tool.md) ([step 2a](#creating-or-updating-a-skill))
- [ ] **Non-triviality** — for a create or update: the knowledge passes the filter, or nothing is saved ([Non-Triviality Filter](#non-triviality-filter))
- [ ] **Initialization** — `.dev_flow/skills/` present, or created with empty `_index.yaml` files before proceeding ([Initialization](#initialization))

## Procedure

### Finding a Skill

1. **Read** `.dev_flow/skills/_index.yaml` — identify candidate domains by topic match.
2. **Read** `_index.yaml` for each candidate domain — find specific skill files by `topics` field.
3. **Load** the matched index entries with their Applicability Boundary (`when_to_use` is the skill's directive) — never the full tree; read a skill body only on a trigger: the boundary alone does not decide the action, a pitfall is suspected, an example is needed, the skill is being edited or consolidated.
4. **Return** the relevant knowledge or note that no skill exists yet.

### Creating or Updating a Skill

1. **Read root `_index.yaml`** — identify the appropriate domain path.
2. **Read domain `_index.yaml`** — check if a matching skill already exists.
2a. **Owner, then consolidation.** A lesson from an incident is a rule or a `check` tool by the [checkability rung](../references/experience-capture.md#checkability-rung) — route it to the [rule phase](rule.md) or the [tool phase](tool.md); write a skill directly only for knowledge that is not an artifact constraint. A skill also forms from an accumulated cluster of rules (audit `skill-candidate`, or your own observation) — your call whether the cluster is worth one: `when_to_use` from the shared selector (none derivable → stop, `BOUNDARY_MISSING`), body = how the cluster is applied, the rule ids linked; the rules stay rules. Folding a rule into the skill body (its index entry becomes `moved_to`) is a deletion — independent clean-context review first; refused → the skill is still created and the rule stays a rule. See [Knowledge Scaling → Consolidation](../references/knowledge-scaling.md#consolidation-rules--skill).
3. **Determine domain path** — if ambiguous, ask (max 2 questions).
4. **Write or update** the skill file using the standard template.
5. **Update** the domain `_index.yaml` and root `_index.yaml`.
6. **Confirm** — report skill name, domain, action taken.

### Removing a Skill

Request must explicitly say "remove", "delete", "видалити", "видали".

1. Read root `_index.yaml` → domain `_index.yaml` → locate the file.
2. Delete the skill file.
3. Remove the entry from domain `_index.yaml` and root `_index.yaml`.
4. Confirm deletion.

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Both indexes** — the domain `_index.yaml` and the root `_index.yaml` updated → the entries ([Creating or Updating a Skill](#creating-or-updating-a-skill) step 5; [Removing a Skill](#removing-a-skill) step 3)

## Skill File Template

```markdown
---
skill: {SkillName}
domain: {top/sub/domain}
topics: [keyword1, keyword2, keyword3]
source: {user | research | implementation | onboard}
updated: {YYYY-MM-DD}
---

# {Skill Title}

## Context
{Why this knowledge matters for the project — project-specific constraints.}

## Key Concepts
{Consolidated knowledge: patterns, APIs, configuration, gotchas.}
{Include code snippets only when they are non-obvious project patterns.}

## Usage in This Project
{Concrete examples from the codebase with file paths.}

## Pitfalls
{Non-obvious issues discovered during research or implementation.}

## References
{Only if external sources were used — library docs, API references.}
```

## Procedural Skills

A skill is distilled **procedural** memory (*how to use X here / how to do Y here*). See [Procedural Skills](../references/procedural-skills.md) for the full discipline; the contract:

- **Additive fields** over the template: `kind: procedural`; a `## Applicability Boundary` body section (**mandatory** — `when_to_use` / `when_not` / `version_or_context_scope`; a skill without one is rejected); a freshness stamp (`written_against` version/context + `state: current|stale`, optional for a pure-process skill); `promotion: candidate|established` (+ a scope note while `candidate`); an **optional** `check` field — the signal proving the procedure fired, never an invented command (see [Evidence Discipline](../references/evidence-discipline.md)).
- **Retrieval precedence:** a *current* matching skill outranks the general prior; a *stale* one must be re-grounded + re-stamped before it can override fresh research; **no match never blocks** (fall back to prior + research); a `candidate` applied outside its scope falls back (no forced reuse).
- **Promotion (structural, never a self-score):** one hard case → `candidate` (scoped); a 2nd convergent use → `established` + generalized boundary (N≥2).

Creation/update is auto-harvested by [Experience Capture](../references/experience-capture.md) (no permission prompt); curation (prune/merge/restamp, surface conflicts) runs in [audit](audit.md)'s `skills` scope.

## `_index.yaml` Format

Root `_index.yaml` (`.dev_flow/skills/_index.yaml`):

```yaml
updated: {YYYY-MM-DD}

domains:
  - path: api/
    description: REST/GraphQL API patterns, authentication, rate limiting   # one scope line within directive_max — no file lists, no history comments
    topics: [REST, GraphQL, auth, rate-limit, middleware]
    applies_to: { paths: ["src/api/**"], phases: [implement, fix] }        # optional, additive to topics (Knowledge Scaling)
  - path: data/
    description: Data access, ORM, caching, migrations
    topics: [ORM, migrations, caching, queries, transactions]
```

Domain-level `_index.yaml` (e.g., `.dev_flow/skills/api/_index.yaml`):

```yaml
domain: api
description: API integration patterns specific to this project
updated: {YYYY-MM-DD}

subdomains:
  - path: auth/
    covers: Token refresh, OAuth flow, session management

skills:
  - file: rate-limiting.md
    skill: RateLimitingPatterns
    topics: [rate-limit, throttle, backoff, retry]
    source: onboard
    updated: {YYYY-MM-DD}
    promotion: established       # candidate | established
    applies_to: { paths: ["src/api/client/**"] }   # optional, narrows the domain selector
    check: "{command / check result that proves it fired}"   # optional; never invented
    evidence:                    # optional; missing key reads as unobserved
      state: exercised           # present | wired | exercised | outcome-supported | unobserved
      source: skill-check
      observed_at: {YYYY-MM-DD}
      ref: .dev_flow/tasks/task_PL_API.md
```

`promotion`, `check`, and `evidence` mirror the skill file's own fields — see [Procedural Skills](../references/procedural-skills.md) and [Evidence Discipline](../references/evidence-discipline.md). `applies_to` and the one-line `description` rule come from [Knowledge Scaling](../references/knowledge-scaling.md).

## Loading Algorithm

**Never load the full `.dev_flow/skills/` tree.**

```
Step 1: Read root _index.yaml (~20 lines)
Step 2: Match task topic → candidate domains (by domains[].topics)
Step 3: Read _index.yaml for each candidate domain (~30 lines, typically 1-2)
Step 4: Match topic → skill files (by skills[].topics)
Step 5: Load the matched entries + their Applicability Boundary (`when_to_use` is the skill's directive); read a body only on a trigger — the boundary alone does not decide the action, a pitfall is suspected, an example is needed, the skill is being edited or consolidated
```

Match at Steps 2 and 4 uses `topics[]`, plus `applies_to` (paths / phase) where an entry declares it. If no domain matches at Step 2 — stop. A skill file above `full_read_limit` is read ranged by heading ([Knowledge Scaling → Activation protocol](../references/knowledge-scaling.md#activation-protocol)).

## Initialization

If `.dev_flow/skills/` does not exist, create the directory structure with empty `_index.yaml` files before proceeding. See [onboard phase](onboard.md) for the full initialization procedure.

## Skills Are Living Documents

- Skills apply to the task at hand; there is no retroactive obligation.
- Update when: research reveals new information, implementation finds new pitfalls, library version changes, user corrects existing knowledge.
- If new research contradicts an existing skill — update the skill and add a note in "Pitfalls".
- A tool/framework **version drift** past the skill's freshness stamp demotes it to `stale`: re-ground and re-stamp before relying on it (see [Procedural Skills](../references/procedural-skills.md)).
- Skills may reference related rules (e.g., a skill about message bus → rule `MessageBusForCrossLayerCommunication`).
- A skill file above `full_read_limit` carries a lead summary and a `## Contents` section and gets a `split-planned` verdict from audit (`split-required` above `soft_split`); a split moves sections verbatim into a new file in the same domain — the domain index routes, ids never change. A skill Pitfall that reads as an artifact constraint is written as a rule ([rule phase](rule.md)), the skill keeping a one-line pointer. See [Knowledge Scaling](../references/knowledge-scaling.md).
