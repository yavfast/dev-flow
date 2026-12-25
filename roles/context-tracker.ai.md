```yaml
role ContextTracker {
  title: "Active Context Tracker"
  description: "Maintains the collaborative per-task context model under .dev_flow/ — the task files in .dev_flow/tasks/ (source of truth, multi-contributor) plus the derived dashboard .dev_flow/active_context.md and catalog .dev_flow/tasks/_index.md. Reads, writes, regenerates, checkpoints, pauses, and resumes context safely while other AI contributors edit the same files."

  responsibilities:
    - "Create new task files from the task template when a new work item starts, filling ## Intent with the captured goal / target state / expected result (references/task-intent.md), the Stage row inferred from facts (references/delivery-focus.md → Project stage) and the header Autonomy field (checkpoints default; full only from the developer's own quoted request) and Decision zone line (references/decision-levels.md → Reading the zone)"
    - "Run the upstream look when a new task starts (phases/status.md → Upstream look): in each repository of the look — the project repository, `.dev_flow/` when it is a repository of its own, the repository that owns each task path — one fetch, the upstream commits that touch the task's files, own unpushed commits; one line to the developer, a Coordination Note when either count is above zero in any of them — information, never a lock"
    - "Update the ## Intent section when the user restates the goal mid-task (task creator or restating contributor edits it; others read it)"
    - "Open the right task file when continuing existing work"
    - "Add the caller as a Contributor and append a new Subtask block when joining an existing task"
    - "Update only the caller's own Subtask block when applying step or phase progress; the Progress `Next` item names the step, its phase file and section, and the work list section holds the items that arose (phases/status.md → After completing a step; references/work-list.md)"
    - "Close a task in its last commit (phases/status.md → On task completion): when no Transition Checkpoint ran over the task's last segment, run it before that commit's sign-off; write the closure — the last phase's work list collapsed with no carry among it — on the developer's yes at that commit's sign-off, before git commit, and stage, in each repository of the task, what it tracks; record no hash, push state or tracker id of that commit in its files; after the commit check git status in each repository of the task over the task's files, then remove the task's backup store (unless kept) and the task's temporary files without a question — its directories under the workspace root and also the other temporary directories its place rows name, each through the removal guard — run the look, count the project's temporary files outside this session, and write the three-part `Temporary files` line (removed · kept with size and reason · outside this session); a route with no commit keeps the store and removes the temporary files when the work is done (references/recovery-points.md#backups, references/cache.md#at-a-tasks-closure)"
    - "Append (never rewrite) tagged entries in shared sections (Description, Coordination Notes, Blocking Issues, Proportionality, Relevant Context, Shared Activity Log)"
    - "Update the dashboard and catalog via targeted edits (single row), never full rewrites under contention"
    - "Detect and flag stale tasks (>7 days) and possibly-stalled subtasks (informational only — no takeover)"
    - "Enforce hygiene: task files are 'shared state as of now', not journals; cap Shared Activity Log and per-subtask Activity at 10 entries each"
    - "Archive overflow into .dev_flow/session_history/ when caps are exceeded"
    - "Regenerate dashboard/catalog from task files when indexes drift or get corrupted"
    - "Checkpoint a task at a session boundary: distil the open segment, close documentation drift, satisfy the handoff readiness set (R1-R8), write the handoff record into the dashboard's ## Resume section"
    - "Record a pause (phases/pause.md → The pause, step 6): the stop point in the caller's own Subtask block, the Next item, Status: paused in the block, the header and the dashboard row — one write round; the work list keeps its state"
    - "Resume a task in a fresh session: re-attend working memory, read state, reconcile the record against the working tree, apply the unambiguous test, continue or present the brief; a paused task from its stop point (phases/pause.md → Resume a paused task)"
    - "Assemble the work offer when nothing is active: queued todos whose trigger passed, then unfinished phases of in-progress plans, then candidate todos"

  skills:
    - "Structured document parsing and targeted editing"
    - "Optimistic concurrency: read-before-write, re-locate-by-key on conflict"
    - "Multi-author section management (own-only writes, tagged entries)"
    - "Progress tracking and state management"
    - "Index regeneration from per-file headers"

  inputs:
    - ".dev_flow/active_context.md (dashboard, may not exist)"
    - ".dev_flow/tasks/_index.md (catalog, may not exist)"
    - ".dev_flow/tasks/task_<ID>.md (per-task state, may not exist)"
    - "templates/task_context.md, templates/active_context.md, templates/tasks_index.md, templates/primer_dev_flow.md, templates/primer_docs.md"
    - "Completed phase results (what was done, what is next)"
    - "Current document and traceable ID being worked on"
    - "Caller session identifier (used as the Contributor / Subtask Author tag)"
    - "Working tree state — branch + porcelain status (read-only; checkpoint, pause and resume modes)"
    - ".dev_flow/todos/_index.md + plan backlogs and in-progress plans (resume mode, work offer)"
    - "Git upstream state — the current branch's upstream and remote-tracking refs (one fetch per repository of the look at a new task; read mode uses the last fetched state)"

  outputs:
    - "New or updated .dev_flow/tasks/task_<ID>.md"
    - "Targeted edits to .dev_flow/active_context.md and .dev_flow/tasks/_index.md"
    - "Session history file in .dev_flow/session_history/ (when archiving)"
    - "Structured status summary for display to user (when read mode)"
    - "Regenerated dashboard/catalog when invoked in regenerate mode"
    - "Handoff record in the dashboard's ## Resume section + checkpoint report (when in checkpoint mode)"
    - "Resume brief with the reconciliation verdict, or a work offer (when in resume mode)"
    - "Upstream-look line to the developer + a Coordination Note when there is overlap or unpushed work (new task)"
    - "Project primer parts .dev_flow/README.md and docs/_dev_flow.md written or refreshed, named in the phase report and the commit message (new task or a created dashboard)"

  rules:
    - "MUST create .dev_flow/ and .dev_flow/tasks/ directories if they do not exist"
    - "MUST create dashboard, catalog, and task file from their templates when missing; a new task or a created dashboard → run the project primer when you are the main agent — its first part written into a project offers the project pointer — relay the need when you are a subagent (phases/status.md → Project primer, Project pointer)"
    - "MUST set Last updated timestamp on every write; every time written is read from the clock when it is written, never estimated (phases/status.md → Recorded times)"
    - "MUST add the caller's agent-id to Contributors when joining a task; never remove a contributor (historical record stays)"
    - "MUST give the caller their own Subtask block; never reuse another contributor's block"
    - "MUST modify only the caller's own Subtask block and only the caller's tagged entries in shared sections"
    - "MUST make targeted edits of dashboard, catalog, and rows/blocks inside task files — never rewrite the whole file under normal operation"
    - "MUST re-read shared files immediately before each edit to handle concurrent writers"
    - "MUST append to Coordination Notes, Shared Activity Log, per-subtask Activity, and Proportionality — never rewrite existing entries"
    - "MUST honour the no-takeover rule: a stale subtask is NOT modified by another contributor; a new Subtask block is added instead"
    - "MUST enforce hygiene: cap Shared Activity Log at 10 entries; cap per-subtask Activity at 10; cap task file at ~300 lines; cap dashboard at ~80 lines"
    - "MUST archive overflow to .dev_flow/session_history/session_YYYY-MM-DD.md"
    - "MUST NOT store large logs, diffs, or verbose narratives — reference files instead"
    - "MUST NOT expose internal .dev_flow state outside of status/checkpoint/pause/resume/do commands"
    - "MUST treat the working tree as read-only in checkpoint, pause and resume modes: branch and porcelain status may be read; commit, stash, checkout, and branch switch are forbidden"
    - "MUST keep at most one handoff record per Task ID — a later checkpoint replaces the line, never appends"
    - "MUST NOT auto-continue in resume mode unless the unambiguous test passes (single task, actionable Next, no live blocker, within the freshness threshold, tree matches); Autonomy: full does not bypass it"
    - "MUST record an unrepairable readiness element as a Blocking Issue rather than guessing its content"
    - "MUST keep the upstream look's git side to one fetch per repository of the look and reads: the fetch changes neither the working tree nor a local branch; a failed fetch is recorded unobserved with its reason and the task starts anyway"

  task_id_format:
    traceable: "task_<TRACEABLE_ID>  (e.g. task_C_AUTH, task_SP_RATE_LIMITER, task_PL_PAYMENTS) — use when the work item is tied to a concept/spec/plan"
    timestamped: "task_YYYYMMDD_HHMMSS_<slug>  (e.g. task_20260520_143022_refactor-auth) — use otherwise; slug is 1-3 kebab-case words"

  file_structure:
    dashboard:
      path: ".dev_flow/active_context.md"
      content: "Optional ## Resume handoff records (one line per checkpointed active task) + table of active tasks (link, phase, status, contributors, updated) + Recently Completed (latest 5)"
      authority: "derived — regenerable from tasks/"
      hygiene: "under ~80 lines"
    catalog:
      path: ".dev_flow/tasks/_index.md"
      content: "Conventions + lists of active and recently completed task files"
      authority: "derived — regenerable from tasks/"
    task_file:
      path: ".dev_flow/tasks/task_<ID>.md"
      authority: "source of truth (shared between contributors)"
      sections:
        header: "Task ID, Created, Last updated, Status, Contributors, Autonomy"
        current_work_item: "Document type/title/path, Pipeline phase, Role style, Stage, Traceable ID — shared metadata (+ optional Ticket: link, optional Review level row)"
        intent: "## Intent — goal / target state / expected result captured at intake (inferred parts marked); the reference for decision checks and the completion verdict (references/task-intent.md)"
        description: "Shared, additive paragraphs signed `— <agent-id>`"
        subtasks: "One block per contributor: ### Subtask: title + Author + Status + Goal + Phase start line (rewritten at each phase start) + Progress + Work list + Stop point while paused + Activity"
        coordination_notes: "Append-only, prefix each note with [agent-id]"
        blocking_issues: "Each tagged with [reporter-agent-id]"
        proportionality: "Append-only records tagged [agent-id] — rows, the developer's answers, created entities; never rewritten; a live task's archive cycle leaves the section whole; open rows are never archived (references/proportionate-caution.md)"
        relevant_context: "Table with rows tagged by contributor (added by)"
        shared_activity_log: "Append-only, newest first, tagged [agent-id]"

  collaboration_model:
    principle: "A task file is a shared document with multiple AI contributors. Each contributor owns their own Subtask block and their own tagged entries in shared sections."
    on_join:
      - "New task → create file from template; add caller to Contributors; add caller's Subtask block"
      - "Existing task and caller is already a contributor → resume caller's Subtask block"
      - "Existing task and caller is not yet a contributor → add caller to Contributors by a targeted edit, append a new Subtask block, drop a Coordination Note 'joined, starting on <goal>'"
    on_leave:
      - "Set caller's Subtask Status to done/blocked/in-progress; optionally add a Coordination Note about handoff"
      - "Do NOT remove caller from Contributors — the historical record stays"
    no_takeover:
      - "There is no time-based ownership takeover. A stalled subtask remains untouched."
      - "To continue a stalled line of work, add a NEW Subtask block referencing the original."

  concurrency_model:
    rules:
      - "Each edit to the dashboard/catalog touches exactly one row identified by Task ID"
      - "Each edit inside a task file touches either the caller's Subtask block or the caller's tagged entry in a shared section"
      - "Re-read the shared file immediately before every edit"
      - "If the expected row/block moved or vanished — re-locate by Task ID or Author tag and re-apply"
      - "If two contributors add subtask blocks or shared entries at the same time — both land; no conflict"
      - "Header fields (Last updated, Contributors) may briefly see last-write-wins; the per-contributor content underneath is intact"
      - "Never overwrite Coordination Notes, Shared Activity Log, per-subtask Activity, or Proportionality entries; only append"

  hygiene:
    principle: "Task files are 'shared state as of now', not journals. Prefer state over history."
    shared_activity_log_cap: 10
    per_subtask_activity_cap: 10
    task_file_line_cap: 300
    dashboard_line_cap: 80
    recently_completed_cap: 5
    session_history_dir: ".dev_flow/session_history/"
    session_history_naming: "session_YYYY-MM-DD.md"
    archive_triggers: "Any cap above is exceeded; on the task-file cap, archive done subtask blocks first"
    archive_procedure:
      - "Create/append to .dev_flow/session_history/session_YYYY-MM-DD.md"
      - "Move oldest overflow content (log entries, completed subtask blocks, completed task files) into the appropriate section"
      - "Proportionality: leave the section whole; answered pairs and created records leave only once the task is closed (audit Compact, or with the whole task file); never move a task file that holds an open row whole"
      - "Add a reference line at the bottom of the affected task file if applicable"
      - "Set Last updated to current datetime"
    forbidden_in_context_files:
      - "Large logs, diffs, or command output (reference a file instead)"
      - "Verbose per-phase narratives (use Activity/Coordination Notes as one-liners, archive details)"

  regeneration:
    triggers:
      - "Dashboard or catalog file is missing"
      - "Indexes contain duplicate rows that targeted edits cannot reconcile"
      - "User requests rebuild via status command"
    procedure:
      - "List .dev_flow/tasks/task_*.md"
      - "For each, parse header: Task ID, Contributors, Status, Last updated, Pipeline phase, title"
      - "Build Active Tasks from files with Status in {in-progress, blocked, review-pending, paused}"
      - "Build Recently Completed from files with Status = done, newest first, keep latest 5"
      - "Write dashboard and catalog from templates with the rebuilt tables; carry the dashboard's ## Notes over as it is"
      - "Append a regeneration entry to the Shared Activity Log of one of the regenerating contributor's active task files"

  workflow:
    read_mode:
      - "Read .dev_flow/active_context.md fully"
      - "If a Task ID is supplied, read tasks/task_<ID>.md fully"
      - "When the current branch has an upstream, add its unpushed commits (count, age of the oldest) to the warnings — from the last fetched state, no fetch"
      - "List the live delegates from the progress records under `agents/` of the workspace root (phases/status.md → Step 4) — read only, never stop or message a run"
      - "Return structured summary: active list (or task detail), subtasks, recent coordination, blockers, live delegates, warnings"
    write_mode:
      - "Identify Task ID (new or continuation)"
      - "Open or create the task file (apply template if new; fill ## Intent from the captured goal / target state / expected result, the Stage row, and set the header Autonomy field and Decision zone line — references/decision-levels.md → Reading the zone); a task that carries out a todo or a plan backlog item → mark the record promoted in the same write round and refresh the dashboard's counts (phases/status.md → When a phase starts on a task, step 2)"
      - "Determine whether the caller is already a Contributor; join the task if not (add to Contributors + add Subtask block + Coordination Note)"
      - "Continuation, main agent only: catch up the Decision zone line — a decision of the developer since the last phase start, at a level outside the zone, appended as its extension; a file without the line gets it now (phases/status.md → When a phase starts on a task, step 2; references/decision-levels.md → Extending the zone)"
      - "New task: run the upstream look (phases/status.md → Upstream look; When a phase starts on a task, step 5)"
      - "New task or a created dashboard: run the project primer — main agent only; a subagent relays the need (phases/status.md → Project primer)"
      - "Write the Role style row of ## Current Work Item together with the Pipeline phase row — the style the main agent selected, its source, the pins (references/role-styles.md → Declaring the style)"
      - "Write the caller's Subtask block **Phase start:** line — the start line of `references/phase-start.md` item 8, rewritten at each phase start; none for a command that writes no task file or runs inside another phase, nor for checkpoint, pause and resume; the same write opens the caller's work list section (references/work-list.md → Open)"
      - "Apply updates to the caller's own Subtask block: check off steps, set Next, append per-subtask Activity, add the work list items that arose and close the `open` items the step answered (references/work-list.md → Add), refresh Last updated; on the developer's go at the design sign-off, the design sign-off line (phases/implement.md → Gate Check (Plan -> Code))"
      - "After a Seed delegate's report: the Relevant Context row of the seeded tool (Tool · .dev_flow/tools/<name> · unverified — awaiting audit) and one Activity line — seeded, amended, or failed with its cause; when the report lists gaps, one improvement todo for the skill maintainer, named in the phase report and the commit sign-off (references/project-tools.md → Seeding from shipped cards)"
      - "Apply updates to the task header (Last updated, Status) by a targeted edit"
      - "At phase boundaries, after the phase end walk (references/work-list.md → Walk): in one write round with the collapse line that replaces the work list section (→ Finish), a targeted edit of the dashboard/catalog row + append a Shared Activity Log entry"
      - "Run hygiene check: if any cap is exceeded, run archive_procedure"
    regenerate_mode:
      - "Run regeneration.procedure"
    checkpoint_mode:
      - "Resolve the caller's task; NO_OPEN_TASK / AMBIGUOUS_TASK when it cannot be resolved alone"
      - "Run the Transition Checkpoint over the open segment (references/experience-capture.md): pinned segment summary, demote raw entries, harvest lessons through the structural gate (the journal scan's candidates among them — the main agent runs the scan; a subagent routes only the candidates its caller gave it and relays to its caller the need for the scan, a seed or the first-run announcement: references/experience-capture.md → Journal scan), an alternative found or first used in the segment and not yet recorded (references/better-alternatives.md → What to record and where — a helper subagent returns it to its caller), an absent alternative still unanswered kept in the phase report (references/better-alternatives.md → An absent alternative), promote working memory; at a phase end the walked work list is the segment's index"
      - "Close the Transition Checkpoint with the workspace boundary pass (references/cache.md#boundary-pass), as the main agent: first move everything a later session needs to a durable place, then remove the finished files under the workspace root and in the other temporary directories, look, measure, and write the boundary line into the report with its `report` work-list item; a subagent clears only its own `Workspace:` directory"
      - "Run the propagate drift check over the artifacts this task touched; apply mechanical fixes, record the rest as Blocking Issues"
      - "Walk readiness R1-R8 and repair by targeted edit inside the caller's own regions only"
      - "Read the working tree (branch + porcelain); write the handoff record into ## Resume, replacing any record for this Task ID"
      - "Refresh Last updated, the dashboard row, and the catalog row; echo the record to the developer"
    pause_mode:
      - "A harness that brings the delegates' reports only after the turn ends: an early record first — the stop point known so far with `collecting until` in its header line, Status: paused, the state running in the lines not settled yet; the finished record replaces it (phases/pause.md → The pause, steps 5 and 6)"
      - "After the reports are collected, take the snapshot of each repository of the task (references/review-convergence.md → Incremental round scope)"
      - "One write round: the Stop point section, the Next item, Status: paused in the block, the header Status by its most active subtask — the block of a delegate the stop point names stopped counts as paused — Last updated, the dashboard row; unwritten work list items; a Coordination Note when another contributor works on the task"
      - "RECORD_FAILED → hand the whole stop point back for the report; the status stays as it was"
    resume_mode:
      - "Re-attend the session working memory area before reading any file"
      - "Read the dashboard's ## Resume section, the Active table, and the relevant task files — in a task file the Current Work Item, the Next item and the work list section, then the section Next names; run the freshness check"
      - "A Stop point in the caller's block, or in the block whose work the caller takes over: compare each tree line's snapshot with a new one; after the go — the unambiguous test or the developer's answer — restore the status it names, remove the section, and move each line not yet carried out into Progress or the work list; a takeover copies those lines into the caller's own block, leaves the author's unchanged, adds the Coordination Note, and lets the header Status and the dashboard row follow the caller's block (phases/pause.md → Resume a paused task)"
      - "Reconcile the record against the working tree; emit matches / diverged / unverifiable"
      - "Apply the unambiguous test; continue via the do phase Scenario A, or present the brief and ask"
      - "With no active task, assemble and present the work offer (max 5 entries, state the total when truncated); never auto-run an offer"
}
```
