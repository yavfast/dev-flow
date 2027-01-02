# dev-flow

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that enforces **concept-driven development** — a structured pipeline where every code change traces back to a concept and specification, preventing architectural drift and ensuring living documentation.

## Contents

- [Why dev-flow?](#why-dev-flow) — the drift problem and the principles the pipeline answers it with
- [The Pipeline](#the-pipeline) — phase chain with gates, the command per phase, the service commands
- [Installation](#installation) — where the skill directory goes
- [Quick Start](#quick-start) — first commands for a greenfield project and for taking over an existing codebase
- [How It Works](#how-it-works) — the mechanisms behind the pipeline: IDs, gates, the phase start checklist and the phase end walk, review and its bounds, delivery focus, proportionate caution, design decisions, role styles, research, todos, adoption, intent, escalation, cache, tickets, continuity, profile
- [File Structure](#file-structure) — what dev-flow creates inside a project (`docs/`, `.dev_flow/`)
- [Skill Structure](#skill-structure) — the layout of this skill: `SKILL.md`, phases, references, templates, roles
- [Key Principles](#key-principles) — the standing rules in one list
- [Requirements](#requirements) — runtime prerequisites
- [License](#license) — MIT license terms

## Why dev-flow?

Most projects suffer from a common pattern: documentation is written once and forgotten, specs diverge from code, and architectural decisions get lost in commit history. dev-flow solves this by making documentation a **first-class artifact** in the development pipeline, not an afterthought.

- **Ideas before code** — concepts and specs are written before implementation, catching design flaws early; a prototype may come first, but only in a separate worktree, and it enters the project through the same pipeline
- **End-to-end traceability** — every code section links back to its concept/spec via immutable IDs
- **Living documentation** — change propagation keeps docs in sync with code: a docs sync at the end of every task that changes code updates the documents the change reaches, the architectural map `docs/_framework.md` included, without asking
- **Validation gates** — prevent incomplete specs from becoming buggy code
- **Unbiased code review** — pre-commit review by a clean-context subagent (no implementer blind spots)
- **Session continuity** — pick up where you left off across conversations
- **Works for new and existing projects** — greenfield pipeline or reverse-engineer docs from existing code

## The Pipeline

```
Concept → [Gate] → Spec → [Gate] → Plan → [Gate] → Code → [Gate] → Test → [Gate] → Review → [Gate] → Verify → Commit → Propagate
```

Each transition has a **validation gate** that checks completeness before advancing. Test and Verify are **conditional** — they run when the project has tests and a defined way to run them. Review is always performed by a clean-context subagent.

| Phase | Command | What it does |
|-------|---------|-------------|
| Onboard | `/dev-flow onboard` | Reverse-engineer docs from existing code (run once) |
| Concept | `/dev-flow concept` | Define the idea — philosophy, domain model, mechanisms |
| Spec | `/dev-flow spec` | Define data structures, contracts, validation rules |
| Plan | `/dev-flow plan` | Break spec into actionable implementation phases |
| Implement | `/dev-flow implement` | Write code following the plan |
| Test | `/dev-flow test` | Run functional tests (unit + mock) |
| Review | `/dev-flow review` | Pre-commit code review by clean-context subagent |
| Verify | `/dev-flow verify` | Regression, integration, and live testing |
| Propagate | `/dev-flow propagate` | Update docs when code changes |

Additional commands:

| Command | Purpose |
|---------|---------|
| `/dev-flow research <topic>` | Time-boxed investigation (spike) when knowledge is missing; can build a prototype in a separate worktree |
| `/dev-flow fix <problem>` | Investigate and fix a bug |
| `/dev-flow adopt <repo>` | Analyze an external repository (path or URL) at concept altitude and produce the adoption document — what to borrow, what to skip, in what order |
| `/dev-flow ask <question>` | Read-only Q&A — no file changes |
| `/dev-flow todo <description>` | Capture future work — find relevant docs, assess feasibility, file a planning record with a return trigger (builds nothing) |
| `/dev-flow rule <request>` | Manage project coding rules |
| `/dev-flow skill <request>` | Manage project technology knowledge |
| `/dev-flow tool <request>` | Manage project tools — list, find, create, adapt, regenerate, verify, retire |
| `/dev-flow subtask <task>` | Delegate a secondary task to a subagent — a full dev-flow participant that builds its own context and reports fully |
| `/dev-flow status` | Show current state — report only, changes nothing |
| `/dev-flow checkpoint [note]` | Fix the current task into durable state at a session boundary — distil, close doc drift, make the task handoff-ready, record how to resume |
| `/dev-flow pause [note]` | Halt the session's work on the task — the agent, its subagents and their commands — at the next safe boundary, with a stop point `resume` goes on from |
| `/dev-flow resume [task_id]` | Re-enter in a fresh session or after a pause — establish state, continue when the picture is unambiguous, else offer the next work |
| `/dev-flow audit [scope] [--dry-run]` | Revise `.dev_flow/` and `docs/` — reconcile state, trim context, compact closed tasks, groom rules/skills/cache, verify project tools, check docs integrity, prune trivial agent tests |
| `/dev-flow audit code <intent>` | Opt-in whole-codebase audit (architecture/SOLID/DRY/security via parallel lenses) → prioritized refactoring plan + run report (timestamped, in `.dev_flow/audit/`) + framework map; read-only, hands off to the pipeline |
| `/dev-flow do <request>` / `/dev-flow <anything>` | Freeform — interprets intent and auto-routes to the right phase (the default command) |

## Installation

Copy the skill into your Claude Code skills directory:

```bash
# Clone the repository
git clone https://github.com/yavfast/dev-flow.git

# Copy to Claude Code skills directory
cp -r dev-flow ~/.claude/skills/dev-flow
```

Or add as a git submodule in your project:

```bash
git submodule add https://github.com/yavfast/dev-flow.git .claude/skills/dev-flow
```

## Quick Start

### New project (greenfield)

```
> /dev-flow concept rate limiter for API calls

Creating concept: docs/rate_limiter.concept.md
- Philosophy: per-agent token bucket, delay instead of reject
- Domain model: Agent → RateBucket { capacity, tokens, refill_rate }
- Data flows: Agent calls API → Limiter checks bucket → proceed / wait

Gate check: ✓ No conflicts. Scope clear. Ready for spec.
```

```
> /dev-flow spec

Creating specification: docs/rate_limiter.sp.md
- Data structures: RateBucket (all fields typed with constraints)
- Contracts: AcquireToken (input/output/errors/pseudocode)
- Validation rules, state transitions, verification criteria

Gate check: ✓ All fields typed. Error cases specified. Proceed to plan.
```

```
> /dev-flow plan

Creating plan: docs/rate_limiter.plan.md
- Technology: Python 3.12, token bucket algorithm
- Phase 1: RateBucket data model
- Phase 2: Integration with LLMRouter

Gate check: ✓ All spec sections covered. Dependencies stated.
```

```
> /dev-flow implement

Implementing Phase 1...
- Created engine/rate_limiter.py
- Added # [SP_RLM_01_01] traceable ID comments
- Following SOLID principles (DIP: injectable storage)
Updated plan: Phase 1 [TODO] → [DONE]
```

### Existing project (takeover)

```
> /dev-flow onboard

Analyzing project structure...
- Layer 0: utils/, helpers/ (no internal dependencies)
- Layer 1: models/ (depends on utils)
- Layer 2: services/ (depends on models)
- Layer 3: api/ (depends on services)

Generating documentation...
- Created docs/utils.concept.md
- Created docs/models.concept.md
- Created docs/services.concept.md
- Extracted 12 coding rules to .dev_flow/rules/
```

### Day-to-day workflow

```
> /dev-flow fix login fails when email has uppercase letters

Investigating...
- Found: email comparison in auth_service.py:42 is case-sensitive
- Spec SP_AUTH_02_01 says: "email matching is case-insensitive"
- Fix: normalize email to lowercase before comparison
- Tests pass. Review pass. Verify pass.
Ready to commit?
```

```
> /dev-flow add dark mode toggle to settings page

Routing to: concept → spec → plan → implement
(walks you through the full pipeline)
```

```
> /dev-flow ask can we replace Redis with SQLite for rate limiting?

Read-only analysis:
- RateLimiter depends on BucketStorage interface (DIP)
- Current impl: RedisBucketStorage
- SQLite would work for single-instance deployments
- Impact: 1 new class, 0 spec changes, 0 concept changes
- Risk: no distributed locking — won't work with multiple instances
```

## How It Works

### Traceable IDs

Every document section gets an immutable identifier:

| Document | Format | Example |
|----------|--------|---------|
| Concept | `C_XXX_NN_NN` | `C_RLM_01_01` |
| Specification | `SP_XXX_NN_NN` | `SP_RLM_02_01` |
| Plan | `PL_XXX` | `PL_RLM` |
| Epic | `E_XXX` | `E_ACM` |

Design decisions get their own IDs (`C_XXX_DEC_01`, `SP_XXX_DEC_02`, …). Full set: [Conventions → Traceable Identifiers](references/conventions.md#traceable-identifiers).

These IDs appear as comments in code, linking implementation back to design:

```python
# [SP_RLM_01_01] RateBucket — token bucket data model
@dataclass
class RateBucket:
    agent_id: str
    capacity: int = 10
    ...

# [C_RLM_02_01] RateLimiter — per-agent token bucket management
# [SP_RLM_02_01] AcquireToken contract
class RateLimiter:
    ...
```

### Validation Gates

| Gate | Checks |
|------|--------|
| Concept → Spec | No contradictions, dependencies listed, scope bounded |
| Spec → Plan | All fields typed, error cases specified, constraints explicit |
| Plan → Code | All spec sections covered, technology decisions documented |
| Code → Test | Every touched main-case criterion checked, no test for an exotic case; permanent tests only with a keep reason; only the task's tests run |
| Test → Review | All relevant functional tests pass, no regressions in the changed code area |
| Review → Verify | Clean-context review passes, no blocking issues |
| Verify → Commit | All verification levels pass, user approval |

> This table is an at-a-glance summary. The **authoritative, complete** gate criteria
> (Pre-Concept Checklist, Reuse Check, banned phrases, minimality, design-decision
> settlement, rollback strategy, self-validation) live in the phase file where each
> gate is checked; [SKILL.md → Validation Gates](SKILL.md#validation-gates) names it.

### Phase Start Checklist

A rule nobody opened is not followed. Every phase starts with a short checklist: the common items of the [phase start checklist](references/phase-start.md) — read at each phase start by the step `SKILL.md` gives — the task and its next step, the project's rules, skills and tools, the phase file and the gate into it, the chat and documentation language, the role style, the profile, the docs — then the few preconditions of the phase itself, listed in its file. The agent writes these items, with the project's rules, skills and tools for the phase, into one checklist file per phase (`.dev_flow/checklists/<phase>.md`) the first time the phase starts, walks it at every start, and writes it again when the skill or the project's indexes change — no script, a list the model makes and checks itself. Each item answers with a fact, and the start ends with one line you see in the chat (and the task file keeps): what was loaded, in which language and style. A wrong language or a missing rule shows up at the start, not hours later. dev-flow ships no harness hook; when a project keeps missing a start item, the agent may propose a hook for that project, installed only on your yes.

### Phase End Walk

What a phase owes is easy to lose by its end: a check put off, a decision the agent took alone, a question still open. Each phase keeps a short work list in the task file: the start opens it, and each step adds what arose — a check still owed, an event the report must name, an open question. Before the phase ends the agent walks the end items of the same checklist file — the phase's own exit checks, the list, the Transition Checkpoint, the gate into the next phase as a self-check, the report — and answers each with a fact. The walked list is the source of the phase report and of the stop you see; its open items close by their answer or go to the next phase, a todo, a decision record or a blocking issue, and the list then folds into one Progress line. `checkpoint` and `resume` read it, so a fresh session sees what is still owed, and `audit` repairs a list that no longer matches the task ([Work List](references/work-list.md)).

### Pre-Commit Review

Code review is performed by a **clean-context subagent** — a fresh AI instance that hasn't seen the implementation process. This eliminates implementer blind spots and catches issues the original author would miss: spec compliance, plan completeness, project rules, SOLID, and the usual security/naming/quality dimensions. The check matrix is in [`phases/review.md`](phases/review.md).

### Review Convergence

Two agents can disagree forever about a detail that does not matter — on a large project that turns the review loop into an infinite ping-pong over, say, the states of a button that carries no weight in the module at all. dev-flow bounds the loop: a document declares its **criticality** once, when the question is cheap; the reviewer states a finding's severity and never decides whether it blocks — that verdict is **computed** from the two, so "this does not matter here" stops being one agent's opinion. A non-`must` finding raised twice unresolved leaves the loop as a **`contested`** todo carrying both readings, while a `must` finding or a security finding with a real risk blocks **without limit** — a security finding names its path from an actor outside the team to the harm; one whose attack needs users outside the team or a deployment others reach waits as a todo for the first external exposure while the project has neither, and one whose path cannot be named from the code is a recommendation (a leaked secret always blocks); the mechanism terminates arguments, never defects. A repeat round reads only the fixes — the diff since the snapshot of the tree the previous round reviewed — plus the open findings; each fix leaves a **fix record** — the new facts it states and the owner line each was checked against — so a fix does not seed the next round's finding unseen; an advisory applied after the review is confirmed mechanically when its fix matches the prescribed one.

A `full` round also has a **review level** — `formal`, `quick`, `standard` or `deep` — that sets which checks the reviewer opens: a typo fix does not pay for the architecture checks a new module needs. The agent chooses the level by the change's complexity and reach and names the facts behind it; `deep` runs only when you ask for it. A `must`, real-risk security or No regressions finding at `formal` or `quick` raises the next round one step ([Raise](references/review-convergence.md#raise)), and from round 3 a finding no earlier round raised blocks only when it is a `must` or real-risk security finding or comes from a check a raise opened in that round ([round-3 cap](references/review-convergence.md#finding-materiality--computed-not-judged)).

Criticality values, materiality verdicts, the tripwire and the review levels: [`references/review-convergence.md`](references/review-convergence.md).

### Verification Economy

The opposite failure of a missed check is a check with no subject: comparing code comments against docs when nothing suggests they diverge, re-reading a document already in context, re-reviewing a one-line fix the reviewer itself prescribed. That is not free caution — it spends the context the plan and the spec need, and its findings dilute the real ones. So every check carries an **entry condition**: a **signal** that gives it a subject, an **invalidator** that justifies a re-read, and **confirm discriminators** that let a contained fix be checked mechanically instead of re-reviewed.

Each condition is computed from a fact outside the agent's own prose — a diff, a file state, an exit code — never from "it looks fine to me". When the fact cannot be computed, the check runs in full; a check that does not run is **written down** as `unobserved` with the missing fact. `must` findings, real-risk security findings, `read-before-write` on shared files and the mandatory knowledge gates are never economized.

The conditions in full: [`references/verification-economy.md`](references/verification-economy.md).

### Delivery Focus

Work that is not needed now delays the work that is: a threat model for a product that does not run yet, a test for a case nobody has met, a third review round over a detail that changes nothing. Each task records the project **stage** — `prototype`, `working`, `production` — inferred from facts and shown at the design sign-off. Before an item enters a plan or the work, the agent asks whether the task's goal needs it at that stage; if not, it records the item once with a stage trigger ("before the first external exposure") instead of building it. Tests cover the main use cases and complex logic; an exotic case waits for a real incident. The agent also watches its own process — a third review round, a repeated check, rework, a check bigger than the change, a long search, a returned result cut short, facts gathered over more rounds than needed, missing access, a defect of a skill, plugin, tool or script it had to go around — names the cause and corrects it, and a defect of what it uses is named to the developer and proposed for a fix to its owner, never worked around in silence; a subagent ends its report with a `Friction:` line ([A delegate's run](references/delivery-focus.md#a-delegates-run)), so its struggles reach the initiator's lessons.

Stages, the needed-now check and the delay watch: [`references/delivery-focus.md`](references/delivery-focus.md).

### Security Scope

A product that does not exist yet cannot be attacked, so security work follows the phase and the project stage: a prototype checks its idea with no security work beyond keeping a real secret out of the places where secrets never live; a concept treats security only when security is its subject; a spec and a plan treat it only as architecture — trust boundaries, who may write, where data must not go; code follows a short secure-coding baseline at every stage — parameterized queries, argument-list commands, no secret in source or logs, platform safe defaults left on. Every security finding of review and audit names its **risk argument** — the actor outside the team, the entry point, the chain to the harm, the precondition, the exposure, the impact — and its risk is computed from it: `real` blocks, `deferred` waits for the first external exposure, `hypothetical` (a known CVE whose vulnerable function the project never reaches with outside input among them) is a recommendation, never a blocker. The main rule: security protects functions, it never restricts them — a protection that only restricts a named function is the developer's decision.

Phases, the baseline, the risk argument and its classes: [`references/security-scope.md`](references/security-scope.md).

### Run Economy

A test run on code that has not changed repeats a known answer; a full project build after a change in one module answers a question nobody asked. Each build or test run writes a **run record** — command, inputs, the working-tree snapshot, exit code, duration, log — and a run with nothing changed in its reach since a passing record is not repeated: gates, sign-offs, `confirm` rounds and a subagent's claim read the record instead. A build takes the narrowest scope that answers its question (type-check, module, debug app) and a fast variant without shrinking, obfuscation, signing or lint; lint runs after the last code edit, before the review, and the full or release build runs once in verify, only when the diff touches what it changes or you ask. The project's commands per module, with measured durations, live in a **run map** — a project skill — and the agent turns on local speed switches (build cache, parallelism) without asking. The task's tests run narrow when the runner takes only a directory too — its own selector or a temporary run place, the recipe kept in the run map; the full suite runs in verify or on your request, and a `Test set:` line names the files before each test run in implement, test and fix. A test whose result depends on a cause outside its inputs — the machine's load, the network, a device or a service — is listed in the run map's `outside` column with a check and a threshold: the check runs right before it, and a failure past the threshold is a known one — cited, run again only once the check passes, never diagnosed or filed again as a todo. A test or a live scenario takes its light form — the smallest input, the fewest calls and the shortest run that answer its question; a **heavy run** (a kind `data`, `memory`, `cpu` or `quota`) starts only on your go for that run, or you run it from the steps the agent gives; skipped, it is `unobserved`. A wide or slow run is a delay signal: it becomes a run-map line, a project tool, or an `improvement` proposal for the developer, with its measured cost.

Records, build scope, fast variant, heavy runs, tests with an outside cause, run map and local switches: [`references/run-economy.md`](references/run-economy.md); the narrow task set under any runner: [`references/test-economy.md`](references/test-economy.md#when-the-runner-takes-no-test-paths); a test that waits on no real time: [`references/test-economy.md`](references/test-economy.md#time-in-a-test).

### Round-Trip Economy

Every model round-trip re-reads the conversation, so dev-flow counts cost in round-trips per decision and in the volume they bring back, not in tool calls: the facts of one decision are gathered in one round and filtered at the source — one scan that returns a summary instead of many reads — in the classic tool mode and in a code mode alike: [`references/round-trip-economy.md`](references/round-trip-economy.md). The same reference keeps `SKILL.md` small: it holds routing, the gates and checkpoints, and the rules that apply at any moment; what applies at one moment — a phase start, a sign-off, a commit — lives in a reference that `SKILL.md` tells the agent to read at that moment.

The skill ships `tools/` — an index and the cards of two gather tools, `gate-facts` and `journal-scan` (the friction candidates of the project's session journals, read at the harvest of a Transition Checkpoint, and the reads of a skill's files), and of one check, `arch-check` ([Architecture Check](#architecture-check)), each card carrying its acceptance samples and the recipe of the small tree they run on; no code, no sample files. A project writes its own realization from a card, in a program its machine has, the first time a gate check, a harvest or a dependency check needs one; until then and whenever the tool is missing, untrusted or failing, the items are gathered by hand, the harvest goes without the scan and the reviewer reads the dependencies: [`references/project-tools.md`](references/project-tools.md#seeding-from-shipped-cards).

### Architecture Check

The layers of your project and what each may depend on stand in one table of `docs/_framework.md`. A new dependency the table does not permit, or a new cycle, shows up as soon as the code is written and again at the review — found by a script that compares a list of file dependencies with the table, not by a model that happens to notice it. A change answers only for what it adds; the debt that was there before goes to the refactoring plan of `audit code`.

The agent may permit a new dependency when the design needs it, but never in silence: it writes a decision record with the reason, the reviewer judges that reason, and the commit sign-off shows you one line for each permission. The script that lists the dependencies is written for the languages of your project in the background, the first time it is needed; until it exists the reviewer reads the imports, and the report says so. Links the code does not name — events, network calls, dependency injection — stay with the reviewer: [`references/architecture-check.md`](references/architecture-check.md).

### Proportionate Caution

Access levels and safety rules come from your project rules and the agent's own system instructions, not from dev-flow — except the recovery points below; dev-flow adds the mechanisms for working inside them. When the agent needs a password or a token, it offers a way for you to type it outside the chat — a hidden-input dialog, a small wrapper script, or your own terminal — and sees only the result. A privileged or remote command (`sudo`, `ssh` to a server, `kubectl`, a cloud CLI) can go through a small runner script in your project that checks the target against a declared boundary and shows you the command and its impact before it runs. Access that your project needs is an **access channel**: you sanction it once, at the design sign-off of the concept that needs it, and then the agents run its operations — remote reads, test deploys, the routine of a firmware or device project — without asking again; a release to production still shows you HEAD and the diff since the last release to confirm. You re-authorize only when the resource itself asks (an expired token), and a journal and a report show you afterwards what ran. When a discipline that owns a row kind relaxes caution, it leaves a row in one **proportionality block** that the design and commit sign-offs show you; an unanswered row stays open, because silence is never consent.

Secret input, the runner, and the block: [`references/proportionate-caution.md`](references/proportionate-caution.md); access channels: [`references/access-channels.md`](references/access-channels.md).

### Recovery Points

An edit, a deletion, a rename or an in-place rewrite of a file whose current content nothing holds cannot be undone. Before such an operation, the agent makes sure the path has a **recovery point**: a declared exception class (temporary files, build output, caches, installed dependencies, process lock files, generated configs, dev-flow's own working state), a file the task created, a repository that holds the file unchanged, or a verified backup in `.dev_flow/backups/<task>/` with a sha256 manifest (a stash entry: a ref under `refs/dev-flow/<task>/`). In a project with no repository, it recommends one — `git init`, a `.gitignore` written first, and a baseline commit with secrets left out. When you decline, or a repository cannot be created, a backup is made when it fits ([Backups](references/recovery-points.md#backups)); otherwise the operation is refused. The refusal says what would be lost, which routes were checked and why each failed, and gives the exact command if you want to run it yourself. Your project rules can add exception classes.

Operations, routes, backups and the exception list: [`references/recovery-points.md`](references/recovery-points.md).

### Interview Mode

The biggest architectural mistakes are made silently. When authoring a **concept**, **specification**, **plan**, or a **fix** hits a real fork — two or more viable, hard-to-reverse options (including the classic "band-aid vs proper fix") — dev-flow does **not** quietly pick one and bury it where no reviewer will catch it. Instead it records the fork. Who decides depends on the fork's **level** — concept, specification, plan, code: you decide at the levels at which you set the task (the concept always), dev-flow at every other level it plans or implements. A fork of your zone goes to a short **interview**: 2–4 marked options (A/B/C) and a **recommended answer**, and you decide. Any other fork dev-flow decides itself, records with its owner, level and reasons, and lists in one line at the design sign-off, where you can overrule it — an overruling, like your own edit of a specification or a plan, takes that level into your zone for the rest of the task. A recorded decision changes only on new circumstances or an unexpected result, with the change documented; a known flaw in a decision comes back to its owner to re-confirm.

Why ask the developer at all? Because the developer holds the full context (roadmap, business constraints, team) and owns the consequences — yet is not asked about technical details outside their zone. A fork ends **resolved** — your choice, or the agent's for a fork outside your zone, recorded with its rationale and the rejected alternatives — or **open**, with a **resolution trigger** naming the event or date by which it must close. An open decision without a trigger is a hidden "TBD" and is rejected.

Every fork lands in a traceable **Design Decisions** (ADR-style) section, and the validation gates will not pass while a material decision is open without a trigger. See [`references/interview-mode.md`](references/interview-mode.md) and [`references/decision-levels.md`](references/decision-levels.md).

### Role Styles

A role says what an agent must do; a **role style** says how it works while doing it. The agent sets it at the start of each styled phase, declares it in one line, and hands it to subagents in their brief.

| Style | Manner | Default for |
|-------|--------|-------------|
| `exploratory` | ambitious, ideas of its own before the sources | research, prototypes |
| `deliberate` | options, their cost, a recorded choice | concept, spec, plan, adopt, ask |
| `formal` | the approved document is the instruction | implement, propagate, onboard |
| `investigative` | competing hypotheses, the check that tells them apart | bug analysis |
| `meticulous` | a defect is assumed until the check shows otherwise | test, review, verify, audit |

The developer can name a style at any time; a project adds its own in `.dev_flow/role_styles.md`. A style changes the manner, never an obligation, a rule or a gate. See [Role Styles](references/role-styles.md).

### Research Spikes

Interview Mode chooses among *known* options — but sometimes the options themselves are unknown: an unfamiliar domain, an unverified library capability, an unexplored solution space. That is the **research phase** (`/dev-flow research <topic>`, alias `spike`): a time-boxed, cost-gated investigation that produces a `docs/*.spike.md` artifact (questions → exploration log → alternatives → verdict) and persists durable findings to `.dev_flow/skills/`. Spikes are throwaway research — they feed the concept, never replace it, and they are the sanctioned way to close an open Design Decision that waits on facts. When the question is "will this work at all", the spike can build a **prototype** in a separate worktree, with no documents or review. It is built in the scratch area of the temporary workspace; once it works, it moves into the project (git-ignored), so it does not disappear while it waits for you. You see it run and decide what happens to it — and a promoted prototype enters the project as a normal task, with design documents, a sign-off, and review. See [`phases/research.md`](phases/research.md).

### Capturing Future Work

Not every change is ready to start. The **todo phase** (`/dev-flow todo <description>`) captures one without starting it: it finds the documentation the work would touch, assesses feasibility, and files a single planning record with a **return trigger** — into an owning plan's backlog if one exists, otherwise into `.dev_flow/todos/`. It works out the flavor, the urgency and the trigger from the state of the relevant plans and tasks, not from how you phrased it, and may well tell you to just do it now. It builds nothing; a later `do`/`plan` run executes it.

Agents file todos too, without a question to the developer, so an out-of-scope finding spotted mid-work that names what to change and where — a defect or a problem, a remark, an idea, a variant of an optimization or of a refactoring — is captured instead of chased, and is named in the message that ends the turn; a delegate that may not write to `.dev_flow/` names such a finding in its report, and its initiator files the eligible one; a finished task offers the relevant ones as next work. This completes the routing triad — `ask` analyzes and writes nothing, **`todo` analyzes and files for later**, `do` analyzes and acts now. See [`phases/todo.md`](phases/todo.md).

### Learning From External Repositories

The concept phase's Reuse Check asks "what already exists?" — and looks only inside your project. But genuinely new ideas usually come from someone else's engineering. **`/dev-flow adopt <repo>`** is the sanctioned way in. Give it a local path or a URL (a remote repo is cloned into `ext_repos/` at your project root, which the run adds to `.gitignore`), and it analyzes the repository at **concept altitude** — ideas, mental models, architectural trade-offs, not APIs — into `docs/ext_adoption/<name>.concept.md`, then automatically produces `docs/ext_adoption/<name>.md`: what to borrow, what to skip, and in what order.

These documents are **advisory** — no traceable ID, no gate, not a backlog. A run writes the two documents, the clone, one `.gitignore` line, its row in `docs/_index.md` and the task context — never your code, specs, plans or todo register. A later re-run goes incremental against the commit it recorded. See [`references/repo-adoption.md`](references/repo-adoption.md).

### Task Intent

A request states an *action*; the *reason* for it usually stays in the user's head — and an agent optimizing for the literal wording can complete the action perfectly while missing the point. dev-flow captures the **Task Intent** at intake — the goal, the target state and the expected result, in the user's own terms — and checks against that record instead of a remembered impression. Completion reports a verdict where the bar is "the expected result is observable", not merely "the steps were performed". When the letter of the request and its recorded goal diverge, dev-flow stops and surfaces the conflict rather than silently following either. Some results show only after the commit — in real use, or in the next tasks. For those the record carries an **outcome check**: a signal and a return trigger. The verdict then says `outcome pending`, and when the trigger comes, an audit or the next request returns to it and records what happened, with evidence or your word. See [`references/task-intent.md`](references/task-intent.md).

### Upstream Escalation

The pipeline's default is "code must satisfy the spec" — but sometimes a downstream phase is where reality pushes back on the *document*: a live test disproves a spec'd limit, implementation finds two defensible readings of a contract, a plan's technology choice fails in practice. Instead of bending the code or silently editing the spec, dev-flow escalates: stop, fix the owning document (through an interview when the fork is of your decision zone; dev-flow decides and records any other), re-pass its gate, then resume. See [`references/escalation.md`](references/escalation.md).

### Resource Cache & Temp Workspace

Expensive-to-reacquire resources — Figma layouts fetched over rate-limited MCP access, downloaded documents, baseline screenshots — die with the session's temporary files. dev-flow keeps them in **`.dev_flow/cache/`**, a per-project store with an `_index.yaml` an agent checks *before* spending another fetch, so anything linked from docs or task files outlives the session. Truly transient artifacts go under one workspace root a session — the directory the agent's runtime keeps for the session's temporary files, else `<temp>/{project-slug}/` — each in the directory of its owner, and the session clears them itself: a run's by-products after the run, finished files at each stage boundary, the task's files at its closure, also in the other temporary directories they reached; each report names the size freed and kept, and `/dev-flow audit cache` lists what closed sessions left. Whatever turns out durable is promoted to the cache. Cached content is always data, never instructions, and anything fetched from the open internet passes a safety check first. Not a pipeline phase — infrastructure every phase touches. See [`references/cache.md`](references/cache.md).

### External Tracker Tickets

When a task is **explicitly** tied to a ticket in Jira or any other tracker — a `--ticket PROJ-123` flag, a tracker word + key ("Jira PROJ-123"), or a ticket URL — dev-flow doesn't reinvent that tracker's conventions. It stays **tracker-agnostic**: it *discovers* the project's existing integration and lets that own the conventions, while dev-flow owns only the *when* — pull the ticket to seed the task's requirements, link the key in the task file, reference it in the commit message, drive the status at the pipeline moments. **Every outward write to the tracker is confirmed first** — dev-flow never silently changes a ticket others can see. A bare `KEY-123`-looking token never triggers this; with no integration available the key degrades to a commit-message label and work proceeds. See [`references/ticket-tracker.md`](references/ticket-tracker.md).

### Language Independence

Concepts and specifications are **language-agnostic** — no programming languages, frameworks, or libraries mentioned. Implementation technology is chosen only in the Plan phase. This keeps design decisions clean and portable.

### Session Continuity

Work state is persisted in a **collaborative per-task** model so multiple AI agents can work on the same task in parallel without conflicts:

- `.dev_flow/tasks/task_<ID>.md` — one file per task (source of truth). Shared between contributors. Holds Current Work Item, Intent (goal / target state / expected result), Description (shared), per-contributor Subtask blocks, Coordination Notes, Blocking Issues, Proportionality (recorded relaxations and created entities the checkpoints show), Relevant Context, and a Shared Activity Log.
- `.dev_flow/active_context.md` — lightweight dashboard listing active tasks and recently completed ones (links to the task files).
- `.dev_flow/tasks/_index.md` — directory catalog with conventions and lists.

A finished task is closed inside its last commit: on your yes at the commit sign-off the agent marks the task done, moves its dashboard and catalog rows, and stages those files with the code — in every repository the task changed, a nested one such as `docs/` or `.dev_flow/` kept as a repository of its own included; no state file trails the commit, and the agent ends by checking that the task left nothing uncommitted.

Inspect state with `/dev-flow status` (lists active tasks) or `/dev-flow status <task_id>` (details for one task); pick the work back up with `/dev-flow resume`.

**What the agent loads, and how it finds its place again.** Each `/dev-flow` call loads `SKILL.md` — the rules that hold on every route; the agent reads the command's phase file before its first action, and a subagent gets its role file by path in its brief. After a context compaction or in a new session the agent reads the task file: the `Next` item of its progress list names the step, the phase file, and the section to read. dev-flow also keeps a **project primer** — two short files, copies of shipped templates, that explain dev-flow to an agent working on a machine where the skill is not installed: `.dev_flow/README.md` — the structure of `.dev_flow/` and what each part is for; `docs/_dev_flow.md` — the development process in general and the rules of `docs/`. They are written on a new task when absent and replaced when the skill ships a newer version, without a question, and each write is named in the report and the commit message. When the first of them lands in a project, dev-flow offers to add a short `## dev-flow` section to the project's `CLAUDE.md` or `AGENTS.md` — what the method is, and links to both files — so that a session that never called the skill, or has no skill to call, still finds them; it is written only on your yes ([status → Project primer](phases/status.md#project-primer)).

**Ending a session deliberately.** When a context or usage limit is closing in, run `/dev-flow checkpoint` — it distils the open segment, closes documentation drift, makes the task file answer *what / where / why / next* on its own, and writes a one-line handoff record into the dashboard's `## Resume` section. In the fresh session, `/dev-flow resume` reads that record back, reconciles it against the working tree, and continues the work when the picture is unambiguous; with nothing active it offers the next work from the todo register and the unfinished phases of in-progress plans. Neither command commits, writes the working tree, or triggers the runtime's own compaction.

**Pausing the work.** To stop without leaving — to look at the changes, free the machine, think over the direction — run `/dev-flow pause`, or just write "pause" while the agent works: a message can reach it between two actions, where a command may wait for the end of the turn. The agent begins nothing new, passes the pause to every running subagent, and finishes only the operation whose half would leave files inconsistent; a command close to its end is waited for, a long one is stopped and noted to run again, and a subagent that has not stopped within three minutes is stopped by force, its work marked unverified — except while it or a helper of its runs an operation unsafe to cut, such as a migration or an installation, which is waited for. The task file then holds the **stop point** — what was interrupted, what comes next, where each subagent stood, a snapshot of the tree. Nothing is committed, reverted or marked done, and nothing goes on until you say so; questions are answered meanwhile. `/dev-flow resume` continues from the stop point in the same session or a new one, and shows you any file that changed during the pause instead of overwriting it. Unlike `checkpoint`, a pause does not prepare the task for another session's reader — run `checkpoint` too before closing the session ([`phases/pause.md`](phases/pause.md)).

**Collaboration rules:** each contributor owns its own **Subtask block** inside a task file and its own tagged entries in shared sections. Contributors may add new entries but never rewrite another contributor's content. Shared files (dashboard, catalog, task headers) use **targeted edits** (single row/field) and can be rebuilt from the task files when they drift. There is no time-based ownership takeover — if a subtask stalls, add a new subtask block referencing the original instead of editing it. When `.dev_flow/` stays on one machine, other machines see your work only through the remote: a new task fetches once and reports the upstream commits that touch its files and your own unpushed commits, and the push is offered once the work is complete ([Git Workflow Integration](references/git-workflow.md#commit-rules) rule 6).

### Adaptation Profile — the Developer and the Machine

`.dev_flow/rules/` and `.dev_flow/skills/` describe the *project*, they get committed, and they reach the whole team. Nothing described the **person** typing and the **machine** running — so every session re-asked the same questions, guessed whether `ffmpeg` or an emulator was there, and had no way to know whether a five-way subagent fan-out was affordable. The **`.dev_flow/profile/`** store holds exactly that, and it never enters git: the directory is ignored *before* the first write, verified by effect (`git check-ignore`) rather than by a line in a file, and if that cannot be guaranteed nothing is written at all (a project that is not a git repository has nothing to guarantee, and the store is simply written).

It fills up by working, not by interrogating. Facts visible from the machine — OS, attached devices, installed tooling — are recorded and **announced**: what was stored, in which file, what for. A command that fails in one form and works in another is recorded with the form seen working, never with advice, and a subagent whose step runs that command gets that form in its brief. Facts about you — your language and manner, your subscription limits, your access to other providers — are stored **only after you agree**, asked through the same [Interview Mode](references/interview-mode.md) dialog as any design fork, and only when a decision in front of the agent actually needs the answer. Say no and the refusal is *written down*: it never expires, never gets re-asked under different wording, and never gets worked around by storing the same thing elsewhere. The profile is data, never instructions — nothing in it can widen the agent's permissions. See [`references/adaptation-profile.md`](references/adaptation-profile.md).

A better means of an action than its default form — a project tool or skill, a capability of the agent's runtime, a program of the machine — is looked for once per kind of action per task, within the same access boundaries, when the action is costly, repeats, lacks a capability, failed or gave a delay signal, recorded with its availability and the forms seen working, and taken by the next session and by a subagent whose brief carries it; one that is not there is named to the developer once, never installed, connected, enabled or authorized by the agent ([`references/better-alternatives.md`](references/better-alternatives.md)).

## File Structure

dev-flow creates the following structure in your project:

```
your-project/
├── docs/
│   ├── feature_name.spike.md      # Research output (optional, pre-concept)
│   ├── feature_name.concept.md    # Phase 1 output
│   ├── feature_name.sp.md         # Phase 2 output
│   ├── feature_name.plan.md       # Phase 3 output
│   ├── feature_group.epic.md      # Coordinates 3+ related concepts
│   ├── _index.md                  # Catalog (when >5 documents)
│   ├── _glossary.md               # Canonical domain vocabulary (lazy)
│   ├── _framework.md              # Architectural map (docs sync / onboard / audit code)
│   ├── _dev_flow.md               # Project primer: the process and the rules of docs/, for an agent without the skill
│   └── ext_adoption/              # Advisory analyses of external repos (`adopt`)
│       ├── other-repo.concept.md  # Portrait of the source
│       └── other-repo.md          # What to borrow from it, and why
│
├── ext_repos/                     # Clones of analyzed external repos (gitignored)
│   └── other-repo/
│
└── .dev_flow/
    ├── README.md                   # Project primer: the structure of .dev_flow/, for an agent without the skill
    ├── active_context.md           # Dashboard of active tasks (+ `## Resume` handoff records)
    ├── output_styles.md            # Project style profiles (documentation / chat registers)
    ├── role_styles.md              # Project role styles: new styles and overlays of the shipped ones (optional)
    ├── profile/                    # Developer + machine adaptation facts (gitignored, lazy)
    │   ├── user.md                 # Communication, interaction, budget, provider access, misc — consent required
    │   └── environment.md          # OS/hardware, devices, available software and better alternatives — announced, not asked
    ├── tasks/                      # Per-task context files (source of truth)
    │   ├── _index.md
    │   ├── task_C_AUTH.md
    │   ├── task_20260520_143022_refactor-login.md
    │   └── ...
    ├── todos/                      # Deferred future work filed by `todo`
    │   └── _index.md
    ├── proto/                      # Working prototypes kept for your verdict (gitignored worktrees)
    ├── backups/                    # Recovery-point backups per task + sha256 manifest (gitignored, removed after the task's last commit)
    ├── session_history/            # Archived completed tasks
    ├── rules/                      # Project coding rules — directive-first units, `## Contents` digest, `applies_to` selectors
    │   ├── _index.yaml             # Derived router (category summary + selector + rules[])
    │   ├── naming.md
    │   ├── naming.log.md           # Narrative moved out of compacted rules (optional, outside gate loading)
    │   ├── structure.md
    │   ├── principles.md           # The reasons rules share — rules link to them, no severity, read on a trigger
    │   └── ...
    ├── skills/                     # Project technology knowledge
    │   ├── _index.yaml
    │   └── {domain}/
    │       └── {skill}.md
    ├── checklists/                 # Phase checklists the agent generates, one per phase: start items walked at each start, end items before the phase ends
    ├── tools/                      # Project tools: header contract, samples, card, binding written by audit (+ usage/) + run-privileged; gate-facts, journal-scan, arch-check seeded from the skill's shipped cards
    │   ├── _index.yaml             # Tool router — derived from the cards
    │   ├── samples/{tool}/         # Acceptance samples (samples.yaml + material)
    │   ├── cards/                  # Tool cards — contract copy, state, binding
    │   ├── usage/                  # Evidence state, run statistics, recent failures per tool
    │   └── prev/                   # Realization an Adapt fix/extend or a Seed reseed/retry/amend replaced, kept until audit binds the tool
    ├── arch_sources.yaml           # Which graph source lists the dependencies of each language, or why none
    ├── roles/                      # Project role overlays & specialists (optional)
    │   └── _index.yaml
    ├── evidence/                   # Intervention ledger (absent → reconcile no-op)
    │   └── ledger.yaml
    ├── onboard/                    # Intermediate onboard state (supports --resume)
    ├── audit/                      # `audit code` run reports and refactoring plans
    └── cache/                      # Durable resources (gitignore by default)
        ├── _index.yaml
        ├── figma/                  # Design exports
        ├── web/                    # Downloaded documents
        ├── app/                    # Baseline screenshots
        └── data/                   # Samples, fixtures
```

## Skill Structure

```
dev-flow/
├── SKILL.md        # Pipeline, gates, checkpoints, commit rules, context protocol
├── README.md       # This file
├── phases/         # One file per pipeline and service phase
├── roles/          # AI-DSL subagent role definitions
├── templates/      # Document templates — concept, spec, plan, epic, spike, framework map, context files, project primer
├── references/     # Cross-cutting procedures and conventions
├── tools/          # Shipped index and cards of the gather tools and of the dependency check, samples inline — no code
└── examples/       # End-to-end walkthrough
```

Index of phases, references, templates and the example: [SKILL.md → Files](SKILL.md#files). Roles are catalogued in [`references/roles.md`](references/roles.md).

## Key Principles

1. **Code is a derived artifact** — it flows from concepts and specs, not the other way around
2. **No undocumented changes** — every modification traces back to a design decision
3. **Gates prevent drift** — incomplete specs can't become incomplete code
4. **Fresh eyes before commit** — clean-context review catches what you missed
5. **Living docs, not dead docs** — propagation keeps documentation current
6. **Rules and skills accumulate** — project knowledge is captured and reused across sessions
7. **The developer signs off before code and before commit** — a design sign-off after the design documents, a commit sign-off before `git commit`; skipped only when the request itself says so; several tasks named in one request share each sign-off, and every task still gets its own commit on your yes

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI or IDE extension

## License

MIT
