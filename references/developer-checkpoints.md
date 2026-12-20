# Developer Checkpoints

Bound to two moments: holding a design sign-off and holding a commit sign-off. `SKILL.md` → [Developer Checkpoints](../SKILL.md#developer-checkpoints) holds one directive per stop — design sign-off, commit sign-off, batch, Autonomy — and the read step that sends here ([Round-Trip Economy → Standing text](round-trip-economy.md#standing-text)).

## Contents

- [The stops](#the-stops) — what the design sign-off and the commit sign-off present, what they take from the work list, and the batch
- [Autonomy](#autonomy) — when the stops are skipped, and the Autonomy record

## The stops

Stops in every route where the main agent presents its work to the developer and waits. Stops, not gate criteria.

- **Design sign-off** — after the last design document, before the first edit to code or shipped files. Present: the decision zone and the executor's decisions and revisions, one line each with owner and level ([Decision Levels → The design sign-off lines](decision-levels.md#the-design-sign-off-lines)), the developer's Design Decisions (question → options → recommendation), the documents created or changed, the files implementation will touch (with no repository: the [repository recommendation](recovery-points.md#repository-recommendation), or its recorded answer when it was made before), the project stage (with the open records [the first external exposure](delivery-focus.md#project-stage) lists, when it applies), the [proportionality block](proportionate-caution.md#proportionality-block). A developer's decision not yet answered, and a record whose `Flaw` line awaits re-confirmation, is asked in the options dialog of [Interview Mode → Ask](interview-mode.md#4-ask--and-how-to-ask), never as prose. A record the developer has not answered is `proposed` ([Interview Mode](interview-mode.md)); implementation never starts on one. An objection to an executor's decision makes it the developer's and adds its level to the zone ([Decision Levels → Extending the zone](decision-levels.md#extending-the-zone)). A Trivial change has no design documents — no stop.
- **Commit sign-off** — after review passes, before `git commit`. Present: changed files by [repository of the task](git-workflow.md), the `Docs sync:` line when the project repository ignores `docs/` ([propagate → Docs Sync at Task End](../phases/propagate.md#docs-sync-at-task-end)), review verdict with open advisories, intent verdict (+ pending [outcome check](task-intent.md#outcome-check)), the proportionality block, the `access` needs and `improvement` proposals the harvest made ([Experience Capture](experience-capture.md#applying-experience--auto-apply-through-structural-gates)), the open records [the first external exposure](delivery-focus.md#project-stage) lists when the `Stage` row became `production` after the design sign-off, unpushed commits by repository. Ask "Ready to commit?"; at the commit that completes the work, offer the push as its own question ([Git Workflow Integration](git-workflow.md) rule 6); wait — never on an inferred yes.
- **From the work list** — a design or commit sign-off takes what it presents of the agent's own — its decisions, auto-writes, skipped steps, `unobserved` claims, workarounds — from the `report` items of the walked work list of the phase that ends ([Work List → Report](work-list.md#report)); what earlier phases decided or wrote comes from their records — DEC records, the task file; which elements a stop presents stays in the bullets above.
- **Batch** — several tasks named in one request hold each stop once; one commit per approved task in each repository of that task ([do](../phases/do.md#batch-of-tasks)).

## Autonomy

**Autonomy.** Skipped only when the request itself orders it ("автономно", "без зупинок", "commit without asking"); a harness or system autonomy setting does not count. Record `Autonomy: full — "<quote>"` in the task header at intake; absent → `checkpoints`. Task-scoped; a decision settled under `full` is `resolved (delegated)`. Subagents never hold a checkpoint — only the main agent talks to the developer.
