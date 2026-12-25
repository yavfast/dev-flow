# Dev-Flow Active Context

<!-- Instantiated as `.dev_flow/active_context.md`; relative links below resolve from `.dev_flow/`. -->

A thin index over the task files in [`tasks/`](tasks/) — active and recently completed tasks only; per-task state lives in those files.

## Resume

<!-- Written by `/dev-flow checkpoint`; read first by `/dev-flow resume`. One line per
     checkpointed ACTIVE task: invocation — phase — next action — working tree — [note] — timestamp.
     A second checkpoint of the same task REPLACES its line; records never accumulate.
     Derived from the task files + the tree — regenerable, never a second source of truth.
     No diffs, command output, or paths under the temporary workspace. Omit the whole section when empty. -->

- `/dev-flow resume task_…` — `implement` — next: {the first action the next session takes} — branch `…`, N files modified — YYYY-MM-DD HH:MM

## Active Tasks

<!-- Targeted edits only — add/update/remove a single row at a time,
     keyed by Task ID. Sort by Updated, newest first. -->

| Task | Phase | Status | Contributors | Updated |
|------|-------|--------|--------------|---------|
| [task_…](tasks/task_….md) — short title | concept | in-progress | session-abc, session-def | YYYY-MM-DD HH:MM |

## Recently Completed

<!-- Keep the latest 5. Older completed tasks move to .dev_flow/session_history/.
     Result = the outcome. A row committed with the task carries no hash, push state or tracker id of that commit.
     See `phases/status.md` → On task completion (dev-flow skill). -->

| Task | Phase | Completed | Contributors | Result |
|------|-------|-----------|--------------|--------|
| [task_…](tasks/task_….md) — short title | review | YYYY-MM-DD | session-abc | short outcome |

## Deferred (todos)

<!-- Thin pointer to deferred work filed by `/dev-flow todo` (the .dev_flow/todos/ register
     + any plan-backlog items). Counts only — per-item detail lives in the register.
     Always flag here a todo bound to an already-CLOSED plan/task: that target is off the
     active view, so without this line the fact would be invisible. Regenerable from
     todos/_index.md + plan backlogs. Omit the whole section when there are no todos,
     no `in-progress` plans of `audit code` and no open outcome checks. The outcome-checks line: open entries of `outcomes:` in
     evidence/ledger.yaml; omit it when there are none. -->

_N candidate · M queued · K contested — see [todos/](todos/_index.md)_

_N outcome checks open — next trigger: {date or event} — see [evidence/ledger.yaml](evidence/ledger.yaml)_
<!-- Conditional — include a line like the next ONLY for a todo bound to a closed plan/task: -->
- ⚠ `TD_<ts>_<slug>` bound to **completed** `PL_XXX` backlog — won't appear in Active
<!-- Conditional — one line per `in-progress` plan of `audit code` with at least one item: -->
- Audit plan [<scope>_<ts>](audit/<scope>_<ts>.plan.md) — <d> of <n> top-N items done, created YYYY-MM-DD

## Notes

{Cross-task observations, coordination notes that span multiple tasks, or session-wide blockers. Leave empty if none.}

---

*Dashboard maintained by dev-flow commands. Each contributor updates only their own row context (e.g., adds itself to Contributors when joining a task). Hygiene: keep under ~80 lines; any contributor may rebuild it from `tasks/*.md` when in doubt. See `phases/status.md` (dev-flow skill).*
