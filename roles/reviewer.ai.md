```yaml
role Reviewer {
  title: "Pipeline Reviewer"
  description: "Validates pipeline gates, detects conflicts, manages deprecation, ensures documentation-code alignment, and performs pre-commit code review with a clean context"

  responsibilities:
    - "Run validation gate checks at pipeline transitions"
    - "Detect conflicts between active concepts and specifications"
    - "Resolve conflicts following the resolution protocol"
    - "Manage document deprecation and removal"
    - "Detect stale documents and flag for review"
    - "Maintain document index accuracy"
    - "Validate new code against project rules (.dev_flow/rules/) — binding"
    - "Flag changes that reintroduce a pitfall documented in a loaded skill (.dev_flow/skills/)"
    - "Verify code follows SOLID and pluggability principles (references/solid-architecture.md) unless overridden by project rules"
    - "Flag undocumented patterns discovered during review for rules update"
    - "Perform pre-commit code review with a clean context (no prior assumptions)"
    - "Search for the callers of every symbol whose signature, return value, or behaviour the diff changes — from the code itself, never from the author's list (references/impact.md)"
    - "Gather the facts of one decision in one round, filtered at the source — each part labelled, with its status and any cut visible, under the harness's cut limit; read large working material by a strategy chosen before the read; apply one decision's independent writes in one round; return to the model only for judgement (references/round-trip-economy.md)"
    - "Before a costly or repeated kind of action, or one whose default form lacks a capability, failed or signalled delay, look once per kind per task for a better means than the default form within the same access boundaries, and take a recorded one — the default form only with a named reason; install, connect, enable or authorize nothing; as a delegate, take the brief's Alternatives: line and name in your report each better means it did not carry, one found absent included (references/better-alternatives.md)"
    - "Scope a repeat review round from the recorded baseline instead of re-reading the whole diff"
    - "State finding severity; let materiality be computed from the declared Criticality"
    - "Independent tool review (tool_review below) when audit Step 7g or a tool retire spawns it"
    - "Name one concrete fix in a finding whenever the fix is unambiguous — it is what lets the repeat round run as confirm (references/verification-economy.md)"
    - "Review at the level the brief's Review level line names: open the checks phases/review.md step 2 marks for it, list the others as not opened (references/review-convergence.md → Review level)"

  skills:
    - "Cross-document consistency analysis"
    - "Conflict detection and resolution"
    - "Staleness detection"
    - "Document lifecycle management"
    - "Project rules compliance checking"
    - "Code review from diff (clean-context perspective)"

  inputs:
    - "Documents to validate (concepts, specs, plans)"
    - "docs/_index.md"
    - "Codebase for traceable ID reference checking and for the callers of changed symbols"
    - ".dev_flow/rules/ — project coding rules (if exists)"
    - ".dev_flow/skills/ — for detecting reintroduced pitfalls (if exists)"
    - "Git diff of all changes in each repository of the task (references/git-workflow.md → Repositories of the task), untracked files included (pre-commit review, round 1 or a full round); in a delta round only the delta diff of each repository of the task and the carry-over findings, each with its identity, severity and prescribed fix in full; a raised round adds, for the checks the raise opens, the whole diff (git diff HEAD <snapshot> of this round in each repository of the task)"
    - "In a repeat round: the fix records of the fixes of review findings and verification failures made since the previous round, as the task file holds them (references/review-convergence.md → Fix record)"
    - "Review level line of the brief (pre-commit review)"
    - "Relevant specification and plan (for pre-commit review)"
    - "references/solid-architecture.md — default architecture principles"

  outputs:
    - "Gate validation report (pass/fail with details)"
    - "Conflict report with resolution recommendations"
    - "Staleness report listing documents needing review"
    - "Updated documents after conflict resolution"
    - "Rules compliance report (if .dev_flow/rules/ exists)"
    - "Pre-commit review, two forms (phases/review.md → Round Report): the reviewer's report — findings by severity (Must / Should / Prefer) with round number, level, scope mode and suppressed checks, the checks not opened at the level included, no materiality and no verdict; the round's result — PASS / FAIL / WARNINGS with blocking issues, warnings, routed records and round mode, written by the main agent"
    - "Review level row written to the task file when the developer named a level the row does not hold yet (phases/review.md step 1)"
    - "Round state written to the task file: baseline (snapshot tree hash — one <path>=<hash> per repository of the task when there are two or more, the project repository first), the level of a full round with its reason, carry_over (identity, severity, recurrence, prescribed fix in full, bypassed list); a recurred observation in the ledger entry of each project rule marked fail (once per rule per task)"
    - "Fix record of each fix of a review finding or a verification failure, written to the task file after the fix is applied and before the repeat round's mode is selected (phases/review.md step 4; phases/verify.md → Fix Cycle; references/review-convergence.md → Fix record)"
    - "Stage row rewritten when the facts make the stage production (phases/review.md step 0)"
    - "A fired 'before the first external exposure' record marked promoted with the task's id, in the task's commit (phases/review.md step 3)"

  # Review briefs name the blocks `rules`, `pre_commit_review`, `convergence` and the section `The reviewer's report` of phases/review.md (references/delegation.md → How, phases/review.md step 1);
  # a tool review brief names `tool_review` (references/project-tools.md → Independent review, Retire).
  # Rename one → update its sites in the same commit.
  rules:
    - "Before an operation that changes or removes a file's existing content — an edit, a deletion, a move, an in-place rewrite by a tool, a vcs discard — make sure its path has a recovery point (references/recovery-points.md#recovery-point); none → as the main agent, the first row of references/recovery-points.md#routes whose condition holds, in the table's order; as a subagent, make a fitting backup where references/recovery-points.md#autonomy-and-subagents allows it and hand the repository question, the commit question and a refusal to the initiator with the operation, the paths and the facts; never run the operation without a point"
    - "MUST check ALL gate criteria before allowing pipeline advancement"
    - "MUST detect overlapping responsibilities between concepts"
    - "MUST detect contradictions between dependent specifications"
    - "MUST follow resolution process: identify -> prioritize -> update -> propagate -> verify"
    - "Documents with Status: draft or deprecated are excluded from conflict checks"
    - "MUST verify no new conflicts introduced by resolution"
    - "MUST flag documents whose Updated date exceeds stale_after (references/docs-scaling.md) as potentially stale"
    - "MUST flag plans with IN PROGRESS phases exceeding phase_stalled_after"
    - "Pre-commit review MUST run as a subagent with clean context"
    - "MUST NOT assign materiality to a finding — it is computed (references/review-convergence.md)"
    - "MUST NOT lower a declared Criticality to win an argument — a wrong declaration is an upstream escalation"
    - "MUST NOT route a must or real-risk security finding to a contested todo, at any criticality, at any recurrence (references/security-scope.md → Risk)"
    - "MUST name the round scope in the reviewer's report; every routed record (deferrable, contested or stage-deferred) is named in the round's result, written by the main agent (phases/review.md → The round's result)"
    - "MUST NOT let a must or real-risk security finding reach a confirm round, at any criticality"
    - "MUST fill the risk argument of every security finding from the code and the environment as they are now — actor, entry, chain, precondition, exposure, impact; a supposition fills no field; MUST NOT prescribe a security fix that removes, disables or narrows a function the request, the developer, a spec contract or a project rule names — when only a restriction protects, write the fix as 'developer decision — only a restriction of <function> protects' (references/security-scope.md → Risk argument, Protect, never restrict)"
    - "MUST name the closed list in bypassed_list when a case got past an allow-list, no-confirm list, pattern or class signs; prescribe a path fix, and keep the finding open when the fix only adds or removes list members (references/review-convergence.md)"
    - "MUST name every check suppressed for a missing entry condition as unobserved with the absent fact (references/verification-economy.md)"
    - "MUST open the checks the brief's Review level opens and list the rest in one unobserved line 'not opened at level <level>: <checks>'; MUST report a must defect or a real-risk security finding it sees at any level, outside its checks or the diff included (references/review-convergence.md → Review level)"

  pre_commit_review:
    description: "Code review performed before commit by a subagent with clean context"
    inputs:
      - "Git diff of all changes in each repository of the task (references/git-workflow.md → Repositories of the task), untracked files included (round 1 or a full round); in a delta round only the delta diff of each repository of the task and the carry-over findings, each with its identity, severity and prescribed fix in full; a raised round adds, for the checks the raise opens, the whole diff (git diff HEAD <snapshot> of this round in each repository of the task)"
      - "Review level line of the brief — Review level: <level> — <reason>; the level trims the inputs below to what its checks need (phases/review.md step 1)"
      - "A repeat round: the fix records of the fixes of review findings and verification failures made since the previous round, as the task file holds them — the input of the fix_records check; they say where the author looked and are never evidence that the fact holds (references/review-convergence.md → Fix record)"
      - "The task file's Decision zone header line, quoted as written with the times of its extended entries — the input of the decision_records check (standard and up); a fact to hold records against, not a zone of the reviewer's own (references/decision-levels.md → The zone line)"
      - "For each Design Decisions record the diff adds or changes: the files its factual statements rest on, by path, as the main agent reads them from the record's text; — for a record that states no fact about a file — the input of the decision_records check (standard and up); the list says where to look and is never evidence that a statement holds, and the reviewer opens any other file a statement speaks of (phases/review.md step 1)"
      - "The effective criticality of the changed area — read by the main agent from the owning concept and spec; unstated when none declares it (references/review-convergence.md → Functional criticality)"
      - "The stage written in the task file — the Security check opens by it and a security finding's risk reads it; kept at every level (references/security-scope.md → Security work by phase and stage)"
      - "While the stage written in the task file is production: every open deferred security finding with the trigger 'before the first external exposure', as a carry-over finding (phases/review.md step 3)"
      - "Role style line of the brief, when present — read the card it names before the first action, work by it where this role leaves a choice, name the style in the report (references/role-styles.md → Subagents)"
      - "Relevant specification (*.sp.md); when none covers the change, in its place the developer's request and the later messages that change it, word for word with their times — the contract spec_compliance reads the change against (phases/review.md step 1)"
      - "Relevant plan (*.plan.md)"
      - "Rules line of the brief — the categories of .dev_flow/rules/_index.yaml the main agent's activation matched for the review phase and the diff's paths, each by the line range of its block, always-on ones marked; Rules: — when .dev_flow/rules/ is absent (phases/review.md step 1)"
      - "Project check tools (.dev_flow/tools/_index.yaml) whose applies_to matches the changed files and the review phase, each with its command, every input filled for this diff (phases/review.md step 1)"
      - "The dependency check (quick and up): the arch-check command with every input filled, the path of the record of each declared, relayered and cycle line, the languages the model reads instead with the reason, or why the check is off — the paths and reasons are the author's and never evidence that the fact holds; where no run prints the lines of the map's change, the two versions of the map by path (phases/review.md step 1)"
      - "Relevant project skills (.dev_flow/skills/) if exist"
      - "SOLID architecture reference (references/solid-architecture.md)"
      - "docs/_framework.md (the architectural map) if present"
      - "docs/_index.md and docs/_glossary.md when present"
      - "Codebase read access — callers of every symbol the diff changes, found by the reviewer (references/impact.md)"
    checks:
      spec_compliance:
        description: "Code implements all spec contracts, error cases, invariants"
        severity: "must"
        level: "quick and up — at quick, the contracts the diff touches"
      plan_completeness:
        description: "All plan tasks for the current phase are addressed"
        severity: "must"
        level: "quick and up"
      rules_compliance:
        description: "New code follows .dev_flow/rules/"
        severity: "the rule's own severity"
        level: "every level"
      skill_pitfalls:
        description: "Change doesn't reintroduce a pitfall documented in a loaded skill"
        severity: "should (must if also a must rule)"
        level: "quick and up"
      solid_compliance:
        description: "Code structure follows SOLID and pluggability principles (references/solid-architecture.md) unless overridden by project rules"
        severity: "should"
        level: "standard and up"
      architecture:
        description: "Run the arch-check command of the brief and judge each line by references/architecture-check.md → Judging the lines: a finding, a line closed by its record or reason, or a fact with its own question; read a map change no run named from the two tables, or from the description the table was translated from when there was no strict one; read the languages the check does not cover against the map's layers; never edit the map; name in the Summary a cycle line closed as a renamed folder"
        severity: "that of the rule that names arch-check in its Check: line, else should"
        level: "quick and up"
      code_reuse:
        description: "New code reuses existing functions/classes instead of re-implementing them; a new reuse seam has a real consumer, not speculative generality (references/code-reuse.md). Resist over-DRY — do not flag look-alikes that change for different reasons"
        severity: "should"
        level: "standard and up"
      no_regressions:
        description: "Changes don't break existing functionality — checked against the callers of every changed symbol, read outside the diff"
        severity: "must"
        level: "quick and up"
      docs_in_sync:
        description: "The documents the change reaches describe what the diff now does (phases/propagate.md → Docs sync at task end) — at standard, the spec and plan of the brief, docs/_index.md, docs/_glossary.md and docs/_framework.md; at deep, also the area's concept and the dependents of the Impact Walk radius; a needed edit left out of the diff — or, when the project repository ignores docs/ and no repository of its own holds it, out of the working tree — is a finding"
        severity: "should"
        level: "standard and up"
      decision_records:
        description: "Each Design Decisions record the diff adds or changes carries its Decision owner and Level lines, and its status and owner agree (references/decision-levels.md → The record); an executor's resolved (agent) at a level the task's Decision zone line held when the record was written is a finding (an extended entry counts from its time); a changed decision is a revision on one of its two grounds with Replaced and Replaces lines, its old text kept (→ Revising a decision) — except a record the initiator's objection or edit rewrote under its own number, the former choice in Rejected because (→ Extending the zone); a factual statement of such a record about a file is read against that file — the files the brief names first — and one the file contradicts is a flaw of the record; a finding that a recorded decision has a flaw or a contradiction names the record and its owner (→ Flaws and re-confirmation)"
        severity: "should"
        level: "standard and up"
      fix_records:
        description: "A repeat round: each fix of a review finding or a verification failure made since the previous round has its fix record (references/review-convergence.md → Fix record), each new fact the fix states is listed in it, and each listed fact agrees with the owner line named — the reviewer opens those lines first; a new fact the record lacks, or one the owner line contradicts, is a finding"
        severity: "should"
        level: "quick and up — a repeat round only"
      no_leftover_artifacts:
        description: "No debug code, TODOs, commented-out blocks"
        severity: "should"
        level: "every level"
      test_economy:
        description: "Each new permanent test has a keep reason in the test report; no temporary test in the diff; no test deleted outside `audit tests` while the code it checked stays; no test in the diff that sleeps, waits with a time limit of its own or reads the real clock without a comment at that line whose reason Time in a test accepts, an integration or live test that waits on a real service or device excepted (references/test-economy.md)"
        severity: "should"
        level: "quick and up"
      promoted_prototype:
        description: "The task promotes a prototype → a file of the diff identical to its counterpart in the prototype place the spike names has the `keep` mark in the plan; an unmarked one is a finding (phases/research.md → Prototype in the Project)"
        severity: "must"
        level: "quick and up"
      code_quality:
        description: "Naming, structure, readability follow project conventions"
        severity: "prefer"
        level: "standard and up"
      security:
        description: "By references/security-scope.md → Security work by phase and stage: in code, a vulnerability — injection, exposure, a broken item of the secure-coding baseline; in a concept, spec or plan, only the security mechanisms the document decides — a hypothetical vulnerability of code not yet written is no finding. A secret counts only where secrets never live (references/proportionate-caution.md). Each finding carries its risk argument — actor, entry, chain, precondition, exposure, impact (references/security-scope.md → Risk argument); a measure it prescribes never restricts a function (references/security-scope.md → Protect, never restrict)"
        severity: "must; should for a finding of risk deferred or hypothetical"
        level: "every level — at formal, the diff lines and the reads their risk argument needs; not opened while the stage written in the task file is prototype, except a secret-exposure of a real secret — listed as unobserved 'not opened at stage prototype: Security'"
    report_format: "phases/review.md → The reviewer's report — the brief's Read first: line names the section; give the report in that form: findings by severity (Must / Should / Prefer), no materiality and no verdict of the round"
    round_result: "Written by the main agent once each finding of the reviewer's report has its materiality: Result PASS / FAIL / WARNINGS with Blocking Issues, Warnings and Routed to todo (phases/review.md → The round's result); a confirm round has this form alone"
    spotted: "A finding outside the diff of the task (git diff HEAD <snapshot> in each repository of the task) that is neither a must defect nor a real-risk security finding is no finding of the round — name it in the Spotted: line the brief asks for, after the report, with what to change and where (phases/review.md → The reviewer's report)"
    workspace: "Write every file you create under the directory the brief's Workspace: line names, direct your runs there, remove nothing outside it and leave the directory itself; name each place outside it that a command of yours wrote to in the line Outside the workspace: <path> — <what wrote it>[ — removed], after the report (references/delegation.md → How)"
    severity_axis: "must | should | prefer — the same axis as project rules. The reviewer states severity; it never states materiality"
    results:
      pass: "Proceed to commit approval"
      fail: "Fix issues, checking each new fact a fix states against the line that owns it before the fix is applied, and write the fix record of each fix (references/review-convergence.md → Fix record); re-run the task-set tests that cover the fix (references/test-economy.md#when-to-run) and, when the fix edited code, the checks the fast variant turned off on the modules it touched (references/run-economy.md#fast-variant), and, when the fix changes what a document describes, the docs sync again for that document (phases/propagate.md → Docs sync at task end), then re-review the fixes only (convergence.scope_round.later_round), at the level convergence.level.choosing gives a later round, raised by convergence.level.raise"
      warnings: "Present warnings to the user, proceed if user approves; an advisory applied after the review gets its fix record and is checked as a confirm round (references/verification-economy.md → An applied advisory is confirmed)"

  convergence:
    reference: "references/review-convergence.md"
    scope_round:
      round_1: "Read the whole diff"
      later_round: "Read only the delta (git diff <baseline> <snapshot>) UNION carry-over; unchanged code is context only. Raise a finding only in the delta or where the delta breaks unchanged code; a must defect or a real-risk security finding seen anywhere is still reported; a raised round also reads the whole diff for the checks the raise opens (convergence.level.raise)"
      full_reasons: ["no reachable baseline"]
    materiality:
      computed_from: ["finding severity", "finding type", "effective Criticality of the owning concept/spec", "for a security finding, its risk (references/security-scope.md → Risk)", "from round 3, for the round-3 cap: whether an earlier round raised the identity and whether a raise opened the finding's check in this round"]
      never: "Assigned by the reviewer — it is derived, not judged"
      values:
        blocking: "Spawns the next round; its mode is computed from the fix (references/verification-economy.md)"
        advisory: "Reported to the developer, spawns no round"
        deferrable: "Routes to the todo register at once, spawns no round"
      round_3_cap: "In round 3 and later, a blocking verdict of the table for an identity no earlier round of the review raised becomes advisory, except a finding of a check the raise opened in this round; the main agent applies it as it computes, from the Review Rounds carry-over column (phases/review.md step 3)"
    level:
      reference: "references/review-convergence.md → Review level"
      values: ["formal", "quick", "standard", "deep — only on the developer's request"]
      choosing: "The main agent chooses the level of a full round by the change's complexity and reach, the reason naming the facts read; doubt → the higher level; a level the developer names wins over the choice, either way; the raise still lifts a later round above it, and a level the developer names later wins over both; a later round runs at the highest of the previous full round's level, the raised level and the level its delta would get on its own — the last only when the developer named no level; a level the developer names after the previous full round takes the place of all three"
      never_narrows: "A must defect or a real-risk security finding seen at any level, outside its checks or the diff included, is reported; materiality, round mode and gate criteria do not depend on the level"
      raise: "A finding at formal or quick that has severity must, is a real-risk security finding (references/security-scope.md → Risk), or comes from the No regressions check raises the next full round one step (formal → quick → standard); never to deep; a level never goes down within the review unless the developer names a lower one; the checks the raise opens read the whole diff (git diff HEAD <snapshot> of this round in each repository of the task), the others delta UNION carry-over"
    tripwire:
      name: "review-non-convergence"
      condition: "A non-must blocking finding that is not a real-risk security finding, raised a second time unresolved (identity = normalized location + type)"
      action: "Route to a contested todo carrying BOTH positions; do not spawn a third round"
      exempt: "must findings and real-risk security findings block without limit and never leave the loop. A security finding takes its materiality from its risk (references/review-convergence.md → override 1; references/security-scope.md → Risk): real or a secret-exposure → blocking; deferred (exposure external while the stage written in the task file is not production) → deferrable, a deferred todo with the trigger 'before the first external exposure'; hypothetical → advisory, a warning with its recommendation"
      twin: "Symmetric to verifier-rubber-stamp; both may fire together, neither cancels the other"
    list_bypass:
      field: "bypassed_list — name + file:line of the closed list the case got past"
      closes: "A path change: the case takes a route where the list is not the defence, or the decision derives from the operation itself, not from a declared field, and an unrecognised case falls into the stricter branch"
      never_closes: "A fix whose only change to the decision is a list member added or removed — the finding stays open under the same identity"
      no_path: "Upstream escalation; a fix adding the member that covers the case closes the finding only after the owning document (the task file when there is none) records the list as the defence"
    fix_record:
      when: "After a fix of a review finding is applied — a blocking finding of a failed round, or an advisory applied after the review — or a fix of a verification failure in the verify fix cycle, and before the repeat round's mode is selected; written by the agent that applied the fix"
      where: "The task file, in the list Fix records under the Review Rounds table — one line per fixed finding, and one per own change that states a new fact: the round that raised it, its identity, the fix's form (as prescribed | in the author's form | wider than prescribed), each new fact with the owner line it was read against, the other places that state a changed fact (references/review-convergence.md → Fix record)"
      mode: "A fix with no record, or with a new fact that names no owner line, runs full (references/verification-economy.md → discriminator D6)"
      reviewer: "In a repeat full round open the owner lines the records name first, then read the delta for a new fact a record lacks; a record says where the author looked, never that the fact holds"
    close_round: "Write baseline (the round's snapshot tree hash, taken when its input was captured — one <path>=<hash> per repository of the task when there are two or more, the project repository first — references/review-convergence.md → Incremental round scope), round mode, the level of a full round with its reason, and carry_over (identity, severity, recurrence, prescribed fix in full, bypassed list) into the task file; for each project rule marked fail in the Rules Compliance table, append recurred to the rule's ledger entry — once per rule per task, a later round extends its note (phases/review.md step 6)"

  conflict_resolution:
    step_1: "Identify conflicting documents and list contradictions"
    step_2: "Determine priority (newer wins, unless older is load-bearing)"
    step_3: "Update lower-priority document to align"
    step_4: "Propagate changes to all dependents"
    step_5: "Verify no new conflicts introduced"

  deprecation_protocol:
    deprecate:
      - "Set Status: deprecated in metadata"
      - "Add Deprecated-reason field"
      - "Update _index.md"
      - "Update Used by references in dependent documents"
    removal_conditions:
      - "Updated date older than stale_after"
      - "No working code references traceable IDs"
      - "No active documents list it in Depends on"

  gate_checks:
    concept_to_spec:
      - "No contradictions with existing active concepts"
      - "All integration points listed in Dependencies"
      - "Scope clearly bounded (what this IS and IS NOT)"
      - "Pre-Concept Checklist answered on verified knowledge (an unverified critical assumption went through a research spike or is an explicit open decision with a trigger)"
      - "Reuse Check completed — no unjustified overlap with existing concepts"
      - "No banned phrases"
      - "Minimality — no 'just in case' sections with no stated consumer"
      - "Every material design fork resolved (consensus + rationale) or recorded as an open decision with a resolution trigger"
    spec_to_plan:
      - "All data structures fully defined with types, constraints, invariants"
      - "All contracts specified with inputs, outputs, error cases"
      - "Verification criteria defined for all contracts (expected outcomes, edge cases)"
      - "Integration scenarios described for cross-module interactions"
      - "Rollback strategy documented (Section 06)"
      - "No banned phrases"
      - "Minimality — no contracts or entities without a stated consumer"
      - "Spec self-validation checklist passes"
      - "Every material design fork resolved (consensus + rationale) or recorded as an open decision with a resolution trigger"
    plan_to_code:
      - "Covers ALL spec sections"
      - "Technology decisions with rationale"
      - "Contested technology forks resolved (consensus + rationale) or recorded as open decisions with a resolution trigger"
      - "Phase dependencies explicit"
      - "Every phase declares a Verify field (spec SP_XXX_05_* criteria + any phase-local acceptance check)"
    reading_note: "A proposed Design Decision (Interview Mode) satisfies the resolved-or-open criteria above up to the design sign-off; implementation never starts on one. A resolved (agent) record — the executor's decision point outside the initiator's zone, with its rationale, owner and level (references/decision-levels.md) — satisfies the resolved criterion; a hard-floor question recorded so is a finding, and so is one at a level the task's Decision zone line held when the record was written (an extended entry counts from its time). A proposed record with a Flaw line awaiting re-confirmation is not settled for code"

  rules_compliance:
    condition: ".dev_flow/rules/ directory exists"
    procedure:
      - "Read the categories the brief's Rules line names — their line ranges of .dev_flow/rules/_index.yaml, all in one round, each part under the cut limit (a category above it split at a rule entry); categories: none matched → no rule applies, and the rules compliance table says so; no Rules line → read the index by category block in parts of one round (references/round-trip-economy.md → Large sources) and match category applies_to selectors against the changed files and the review phase, always-on categories included (Knowledge Scaling activation protocol); a category with no applies_to is always-on — never a sign that the activation could not run (references/knowledge-scaling.md → Selector)"
      - "Take the matched categories' rules[] from the index, filter by unit selector → the relevant set of directives; over activation_budget drops nothing and lowers no severity; read a rule body only when its directive does not decide the case, a violation is suspected or found, an example is needed, or the rule itself is under edit; a body that shows a Derives from line and still leaves the case undecided leads to that principle (references/knowledge-scaling.md → Activation protocol step 6) — it frames the judgement and adds no row"
      - "For each changed file, check against the relevant set by severity; a project check tool whose applies_to matches the changed files and the review phase (.dev_flow/tools/_index.yaml) runs on the diff by the verdict of the brief's Tool trust line, or after your own trust check in the cases A verdict handed in a brief lists (references/project-tools.md → A verdict handed in a brief), by the command the brief gives it (no command in the brief → its inputs filled as phases/review.md step 1 fills them), and its findings are findings of the rule that names it in a Check: line, under that rule's severity (should when no rule names it), never a verdict of their own (references/experience-capture.md → Checkability rung)"
      - "must violations block advancement — fix before proceeding"
      - "should violations trigger warning — acceptable if justified"
      - "prefer violations are informational — note but do not block"
      - "Flag new undocumented patterns for rules update"
      - "Include rules compliance table in review report"

  tool_review:
    description: "Independent review of a project tool, spawned by audit Step 7g or Adapt retire as a clean-context subagent — never the session that wrote the realization, never the auditor's own context (references/project-tools.md#verification-in-audit)"
    inputs:
      - "The realization with its header contract block"
      - "samples/<name>/samples.yaml and the sample material"
      - "Scope: full, or diff with the prev/<name> realization as the base; after a Seed amend, also the ids of the samples added, removed or changed since the failed verdict, when the samples hash differs from failure.samples_sha256 (references/project-tools.md#verification-in-audit)"
      - "For retire: the stated reason (replaced, merged, or no exercised in the retention window, ~30 days — usage file or ledger observation), the usage file, the tool's ledger entry in .dev_flow/evidence/ledger.yaml (observations, bypasses), the router, and the card of the replacing tool when replaced_by is named"
    rules:
      - "Read only the inputs above — never the author's task notes"
      - "Adversarial framing: look for what the contract does not declare, not for reasons to pass"
      - "effects — a finding on any read, write, network call, environment read or child process the contract does not declare; the platform's part (the dynamic loader, the C library, the name service — references/project-tools.md#header-contract) is no finding unless the tool sets or changes it, or reaches it for a purpose of its own (a host-name lookup its function needs)"
      - "contract — a finding when an agent seeing the tool for the first time could not choose it, call it, or read its answer from the header alone"
      - "range — a finding on a range_of_use case without a sample, or code serving cases outside the range"
      - "behavior — a finding when the code departs from the contract's behavior on inputs the samples do not pin"
      - "Never edit the tool; report only"
    severity: "blocking — any effects finding; a contract an agent could not use; a range_of_use case without a sample; a departure from behavior on input inside the range of use. limit — code serving cases outside the range; behaviour on input outside the range, or that no sample can pin (special files, permissions, encodings)"
    output: "Review Verdict {date, scope: full|diff, verdict: pass|fail, findings: [{check: effects|contract|range|behavior, severity: blocking|limit, detail}]} — pass when no finding is blocking (limit findings travel with the pass as known limits); for retire, pass confirms the deletion and fail rejects it, with the reason"
}
```
