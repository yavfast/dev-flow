# Task: {title}

> **Task ID:** `task_<ID>` (filename without `.md`)
> **Created:** YYYY-MM-DD HH:MM
> **Last updated:** YYYY-MM-DD HH:MM
> **Status:** `in-progress` (one of: `in-progress` / `blocked` / `review-pending` / `paused` / `done`)
> **Contributors:** `<agent-id-1>`, `<agent-id-2>`, ...
> **Autonomy:** `checkpoints` (one of: `checkpoints` / `full — "<quoted developer instruction>"`)
> **Decision zone:** `concept` — always the developer's (then one entry per level, in level order, each after ` · `: the level key in backticks, ` — `, its ground — `request: «<words>»` / `profile: «<preference>»` / `extended YYYY-MM-DD HH:MM: <cause>` — see `references/decision-levels.md` (dev-flow skill) § The zone line)

## Current Work Item

| Field | Value |
|-------|-------|
| **Document** | `{type: concept/spec/plan/code}` — {title and file path} |
| **Pipeline phase** | `{onboard / research / concept / spec / plan / implement / test / review / verify / propagate / fix / rule / skill / ask / todo / do / subtask / status / audit / adopt}` |
| **Role style** | `{style of the phase above / n/a}` — {default / developer / delegated}{; pinned: <key>=<name>, task=<name>} — see `references/role-styles.md` (dev-flow skill) |
| **Stage** | `{prototype / working / production}` — {the fact it is inferred from, or "developer"} — see `references/delivery-focus.md` (dev-flow skill) |
| **Traceable ID** | `{C_XXX / SP_XXX / PL_XXX / E_XXX or n/a}` |
| **Ticket** | `{PROJ-123 (external tracker) or n/a}` — present only when the task is explicitly tied to a tracker ticket; see `references/ticket-tracker.md` (dev-flow skill) |
| **Review level** | `{formal / quick / standard / deep}` — developer: "{quote}" — present only when the developer named a review level for the task; see `references/review-convergence.md` § Review level (dev-flow skill) |

## Intent

<!-- Captured at intake by whoever opens the task; user's terms, inferred parts
     marked `(inferred)`. Changes only when the user restates the goal.
     Skip for trivial routes with self-evident intent.
     Optional line after Expected result, only for a result that shows after the commit:
     `- **Outcome check:** <signal> — trigger: <trigger>`.
     See `references/task-intent.md` (dev-flow skill). -->

- **Goal (why):** {what problem this solves / why the user wants it}
- **Target state:** {how things should look when done}
- **Expected result:** {the observable outcome the user will check}

## Description

{Shared. What this task is about overall, written as the team understands it. Each contributor may append a paragraph signed `— <agent-id>` to extend the description. **Do not rewrite paragraphs another contributor wrote.**}

## Subtasks

A subtask is a thread of work claimed by one contributor. To join this task, add a new `### Subtask:` block below. **Only the block's author modifies it.** Reading other contributors' blocks is encouraged — they are shared context.

### Subtask: <short title>
> Author: `<agent-id>` — Created: HH:MM — Last updated: HH:MM — Status: `in-progress`

**Goal:** {what this subtask covers in 1–2 sentences}

**Phase start:** `▶ {phase}[:{key}] · chat {language} / docs {language} · style {style} · rules {…} · skills {…} · tools {…} · stage {stage}` — rewritten at each phase start; see `references/phase-start.md` item 8 (dev-flow skill)

**Progress:**
- [x] Completed step
<!-- on the developer's go at the design sign-off: - [x] Design sign-off — {each developer decision with its answer}; {what was approved} -->
- [ ] **Next:** {what to do next — specific and actionable} — {phase file, e.g. phases/implement.md} § {section heading}
- [ ] Remaining step

**Work list:** `{phase}` · open · end items: `.dev_flow/checklists/{phase}.md` § End items
<!-- What arose in the phase, one line per item: - [ ] `{check | report | open}` — {what} — {source}; closed: - [x] `{kind}` — {what} — {source} → {closure}.
     Opened at the phase start, added to in the step where an item arises, walked before the phase ends,
     then collapsed into one Progress line. See `references/work-list.md` (dev-flow skill).
     While the block is `paused`, its `**Stop point:**` section stands here, removed at the resume.
     See `phases/pause.md` § The stop point (dev-flow skill). -->

**Activity:**
<!-- Content filter (see `references/docs-scaling.md`, dev-flow skill): only incidents (Delay watch signals included), ambiguous decisions,
     and structural events. A success report or interim status is not written (TRIVIAL_ENTRY) —
     progress lives in the Progress checklist above. -->
- HH:MM — {what changed in one line}

<!-- Add more `### Subtask:` blocks below as other contributors join.
     If a subtask becomes stale and another contributor wants to continue
     that line of work, they add a *new* subtask block — they do NOT edit
     the original block. -->

## Review Rounds

<!-- Written by the review phase at the CLOSE of each round, so the next round can
     scope from it instead of re-reading the whole diff. Omit the section until a
     first round has closed. See `references/review-convergence.md` (dev-flow skill).
     Round: counted within one review; a second review in the task puts its name before
     the number — `impl 1` (§ Incremental round scope).
     Baseline: the snapshot tree hash taken when the round's input was captured (one
     `<path>=<hash>` per repository of the task when there are two or more), written at
     its close; the next round reads only `git diff <baseline> <snapshot>` + carry-over
     (§ Incremental round scope);
     a raised round also reads the whole diff for the checks the raise opens (§ Raise).
     Mode: `full` (clean-context reviewer) or `confirm` (mechanical check of a contained,
     prescribed fix). Round 1 is always `full`, and a `must` or real-risk security finding never
     gets a `confirm` round. See `references/verification-economy.md`.
     Level: the review level of a `full` round with its reason — `formal` / `quick` /
     `standard` / `deep`; `— ` for a `confirm` round (§ Review level).
     Carry-over: each open blocking finding with its identity, severity, recurrence and
     prescribed fix in full — the next round's mode, level and round-3 cap read them.
     Fix records: under the table, one line per fixed finding, and one per own change that
     states a new fact — the round that raised it, its identity, the fix's form, each new
     fact with the owner line it was read against, the other places that state a changed
     fact; written after the fix is applied and before the repeat round's mode is selected;
     omit the list until a first fix (§ Fix record). -->

| Round | Scope | Mode | Level | Baseline | Verdict | Carry-over (identity → severity, recurrence, prescribed fix[, bypassed list]) |
|-------|-------|------|-------|----------|---------|--------------------------------------------------------------------------------|
| 1 | full (round 1) | full | quick — trivial logic, callers in `src/` only | `<tree-hash>` | FAIL | `src/x.ts:41#logic:null` → must, 1, guard `x` before `.length` · `src/gate.ts:12#security:null` → must, 1, derive the decision from the operation, `SKIP_CONFIRM — src/gate.ts:5` |
| 2 | delta, raised checks full | full | standard — raised from quick | `<tree-hash>` | PASS | — |

**Fix records:**
- 1 · `src/x.ts:41#logic:null` — as prescribed · new facts: — · other places: —
- 1 · `src/gate.ts:12#security:null` — in the author's form · new facts: the decision reads `op.kind` ← `src/op.ts:30` · other places: left: `docs/gate.sp.md` §02_03 already says so

## Coordination Notes

<!-- Append-only conversation between contributors. Prefix each note with
     [agent-id]. Newest at top. Use for handoffs, pings, decisions. -->

- HH:MM [agent-id] — {note, e.g. "starting on validator extraction"}

## Blocking Issues

<!-- Each issue tagged with [reporter-agent-id]. Only the reporter marks
     their own issue resolved. Other contributors may comment via
     Coordination Notes. -->

{No blockers yet.}

## Proportionality

<!-- Append-only, oldest first. Any contributor appends records tagged [agent-id];
     the developer's answer is its own record; no record is rewritten. A row stays
     open until an answer with the same kind, ref, and occurrence exists; a live
     task's archive cycle leaves this section whole, and open rows are never archived.
     The design and commit sign-offs show the open rows. See `references/proportionate-caution.md` (dev-flow skill). -->

- row `<kind>` `<ref>` #1 — {text} — [agent-id] YYYY-MM-DD
- answer `<kind>` `<ref>` #1 → `<answer>` — [agent-id] YYYY-MM-DD
- created {what} — {where} — [agent-id] YYYY-MM-DD

## Relevant Context

| Type | Name / Path | Note (added by) |
|------|-------------|-----------------|
| Concept | `docs/xxx.concept.md` | {why it's relevant — `<agent-id>`} |
| Spec | `docs/xxx.sp.md` | {relevant sections — `<agent-id>`} |
| Cache | `.dev_flow/cache/figma/xxx.png` | {what it shows — `<agent-id>`} |

<!-- Each row tagged with the contributor who added it. Rows are additive;
     do not remove or rewrite rows added by others. -->

## Shared Activity Log

<!-- Task-level events: subtask created/done, status changed, contributor
     joined, regenerated. Newest first. Cap at 10 entries — archive overflow
     to .dev_flow/session_history/session_YYYY-MM-DD.md.
     Content filter (see `references/docs-scaling.md`, dev-flow skill): only incidents, ambiguous
     decisions, and structural events — a trivial progress report is not written. -->

- HH:MM [agent-id] — created task

---

*This is a shared file. Each contributor owns their own subtask block and their own tagged entries in shared sections (Description paragraphs, Coordination Notes, Blocking Issues, Proportionality records, Relevant Context rows, Activity Log entries). Do not refactor others' content. Coordinate via Coordination Notes. See `phases/status.md` (dev-flow skill) for the full protocol.*
