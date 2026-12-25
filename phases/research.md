# Phase: Research — Time-Boxed Investigation (Spike)

## Contents

- [Purpose](#purpose) — What a spike is, its outputs (spike file + durable skills), and its on-demand, non-pipeline status
- [Command](#command) — `/dev-flow research` / `spike` syntax and example invocations
- [Role Responsible](#role-responsible) — Researcher subagent vs main agent duties; panel fan-out for many-sided topics
- [Entry Points](#entry-points) — table of triggering phases (do, concept, interview, ask, audit) and their signals
- [When NOT to Use](#when-not-to-use) — cases that belong to skills, ask, interview, or a normal task instead
- [Start Checklist](#start-checklist) — research vs another route, the framed spike and its cost fork, the target concept or open `DEC_NN`
- [Context Loading](#context-loading) — skill check and cache check gates, glossary load before investigating
- [Cost Gate](#cost-gate) — framing fields (questions, scope, time-box, single/panel mode) and the A/B/C fork
- [Procedure](#procedure) — Steps 1–6: frame, investigate (the order of sources; single or panel + synthesis), conclude, persist, close, hand off
- [End Checklist](#end-checklist) — durable knowledge and what the spike unblocks, walked before the phase ends
- [Prototype in the Project](#prototype-in-the-project) — the scratch place, build exemptions, the move of a working prototype into the project, show, the developer's verdict, promotion steps
- [Spike Rules](#spike-rules) — throwaway status, binding time-box, no design decisions, prototypes kept out of the working tree
- [Relation to Other Phases](#relation-to-other-phases) — table mapping research to concept, interview, ask, skill, cache, subtask, audit, do/plan
- [Anti-Patterns](#anti-patterns) — unframed spikes, prototype creep, deciding in the spike, panel misuse, lens theater
- [Output Style](#output-style) — documentation register for the spike file, chat register for findings; formatting rule

## Purpose

Close a knowledge gap **before** committing to a design. Research is the phase for situations where a concept, specification, or plan cannot be confidently authored because data or context is missing: an unfamiliar domain, an unverified library capability, an unknown solution space, or an open Design Decision waiting on facts.

The output is a **spike** — a time-boxed, throwaway investigation recorded in `docs/{name}.spike.md` — plus durable findings persisted to `.dev_flow/skills/`. Research produces *knowledge and candidate options*, never designs: the concept still decides, the interview still chooses.

Research is **not** a numbered pipeline stage. It is an on-demand service phase, invoked before or during Concept/Spec/Plan whenever proceeding would mean building on a guess.

## Command

```
/dev-flow research <question or topic>

# alias:
/dev-flow spike <question or topic>
```

### Examples

```
/dev-flow research can library X handle streaming uploads over 2GB?
/dev-flow research порівняй підходи до rate limiting: token bucket vs sliding window
/dev-flow research what sync strategies exist for offline-first mobile clients?
/dev-flow research closing C_SYNC_DEC_02 — measure baseline latency of approach A
```

## Role Responsible

Investigation is delegated to **Researcher**: [roles/researcher.ai.md](../roles/researcher.ai.md)

The main agent frames the spike, receives the conclusion, persists durable knowledge, and updates decision records. The researcher subagent does the noisy exploration — see [Delegation for Focus](../references/delegation.md). For a complex, many-sided topic the framing fans the same questions out to a **panel** of Researcher instances, one per perspective, and the main agent synthesizes their conclusions into one spike (Steps 2b–2c).

## Entry Points

| Triggered from | Signal |
|----------------|--------|
| **Explicit call** | User runs `/dev-flow research` / `spike` |
| **[Do router](do.md)** | Request contains "дослідити", "research", "spike", "compare approaches", "не знаю, який підхід", or the answer requires external sources / experiments |
| **[Concept phase](concept.md)** | A Pre-Concept Checklist answer rests on an unverified assumption — research before authoring on a guess |
| **[Interview Mode](../references/interview-mode.md)** | The solution space is unknown (no options to interview on yet), or an **open** Design Decision's resolution trigger names missing information ("resolve once load-test numbers exist") |
| **[Ask phase](ask.md)** | The question cannot be answered from the codebase and docs alone — ask stays read-only and suggests escalating here |
| **[Audit phase](audit.md)** | An open decision's trigger has expired and the missing information is researchable |

## When NOT to Use

- The answer is already in `.dev_flow/skills/` — the skill check below catches this.
- The answer is derivable from the codebase or docs — that is [ask](ask.md), not research.
- The options are already known and only a choice is needed — that is an [interview](../references/interview-mode.md), not a spike.
- The "research" is actually the main task (e.g. a performance investigation that *is* the deliverable) — run it as a normal task, not a spike.

## Start Checklist

Before the first action: the [Phase start checklist](../SKILL.md#phase-start-checklist), then:

- [ ] **Research, not another route** — none of the cases of When NOT to Use holds, or the route it names ([When NOT to Use](#when-not-to-use))
- [ ] **Spike framed** — questions, scope, time-box, mode; the A/B/C fork when the expected cost is non-trivial ([Cost Gate](#cost-gate))
- [ ] **Target** — the target concept (or "to be created"), or the open `DEC_NN` the spike serves ([Step 1](#step-1-frame-the-spike))

## Context Loading

**Skill check (gate).** MUST read `.dev_flow/skills/_index.yaml` and load skills for the research topic BEFORE investigating — an existing skill may already answer the question or narrow it. See [skill phase](skill.md).

**Cache check (gate).** Read `.dev_flow/cache/_index.yaml` (if present) — the needed resource (design export, downloaded document, data sample) may already be fetched; reuse it instead of spending limited access. See [Resource Cache](../references/cache.md).

**Glossary check.** Load `docs/_glossary.md` (if present) so questions and findings use canonical domain terms. See [Glossary](../references/glossary.md).

## Cost Gate

Before starting, frame it explicitly (same discipline as the [fix phase's diagnosis gate](fix.md)):

1. **Questions** — 1–3 specific questions the spike must answer. Not "learn about X" but "can X do Y under constraint Z?".
2. **Scope** — which sources are in bounds: `codebase` (read existing code/docs), `external` (web, package registries, official docs), `prototype` (throwaway code in a scratch area; one that needs the project's code — [Prototype in the Project](#prototype-in-the-project)). Combine as needed. A question about something the project did not write has `external` in its scope, or the reason it is left out.
3. **Time-box** — the budget ("2 hours", "1 session", "10 sources max"). When the box is spent, the spike concludes with whatever it has — `concluded` or `inconclusive`, honestly.
4. **Mode** — `single` (one investigation) or `panel` (a fan-out of parallel perspective researchers — see [Step 2b](#step-2b-perspective-panel-optional)). A narrow, factual question is `single`; a broad or contested topic where the *right answer depends on which lens you look through* (theoretical vs practical, conservative vs progressive, user vs operational) is where a `panel` earns its multiplied cost. Default to `single` and escalate to `panel` only when the topic is genuinely many-sided.

Read the affordable cost off `.dev_flow/profile/user.md` (`budget`, `ai_access`) rather than guessing — it bounds the `panel` fan-out and says whether another provider is reachable; unknown and needed → consent dialog, which only the main agent runs — a delegated researcher reports the gap to its initiator instead; recorded `declined` → assume conservatively without asking ([Adaptation Profile](../references/adaptation-profile.md)).

When the expected cost is non-trivial, present the fork instead of silently sinking effort:

```
A) Run the spike — {questions}, scope: {scope}, time-box: {box}, mode: {single|panel}   (Recommended: {why})
   (for panel: name the {N} perspectives and the per-perspective time-box — cost is ≈ N× single)
B) Proceed without research — record the assumption as an open Design Decision
   with a resolution trigger
C) You provide the missing information directly (doc, measurement, prior art)
```

## Procedure

### Step 1: Frame the spike

Apply the cost gate above. Create `docs/{name}.spike.md` from the [spike template](../templates/spike.md): questions, context, scope, time-box, mode (`single`/`panel`), target concept (or "to be created"), or the open `DEC_NN` it serves. Add its row to `docs/_index.md` in the same step ([Docs Scaling → Index router](../references/docs-scaling.md#index-router)).

### Step 2: Investigate (delegated)

**Order of sources.** Each question goes through its sources in this order, and ends at the one that answers it:

1. **What the project holds** — the skills and cached resources of [Context Loading](#context-loading), the code, the docs, earlier spikes; reading only.
2. **The official documentation** of the thing the question is about, for the version in use.
3. **Reports of similar cases** — issue trackers, release notes, forums: the same symptom, error text or goal, met by others.
4. **Own investigation** — whatever runs, measures or takes apart the subject: a live probe, a trial run, an experiment, the reading of a binary, a prototype (only if scoped). It checks a claim sources 1–3 make or closes a gap they leave, and its log entry names which.

The order binds the main agent too, before the delegation and beside it. Sources 2 and 3 serve a question about something the project did not write — a library, a tool, a platform, a service, a format; a question only the project's own code answers goes from 1 to 4. When the scope leaves out `external` or the sources cannot be reached, the log says so before the first probe. Ideas written down before any source is read (the [exploratory](../references/role-styles.md#exploratory) style) are no investigation; testing them is.

For a `single`-mode spike, spawn one [Researcher](../roles/researcher.ai.md) subagent with the spike file as its brief, opened by `Skill root: <absolute path of the skill>` and `Read first: roles/researcher.ai.md` ([Delegation for Focus → How](../references/delegation.md#how)). The researcher:
- takes each question through the order of sources above,
- logs each exploration entry in the spike file (what was tried, findings, open questions),
- stages fetched artifacts (downloads, design exports) under `downloads/` of the workspace root — as a delegate, under the directory its brief's `Workspace:` line names — and lists their paths in the report (see [Resource Cache](../references/cache.md) — helper subagents never write `.dev_flow/` outside a [prototype place](#prototype-in-the-project); the agent running this phase persists),
- fills the Alternatives Considered table,
- concludes with a verdict and returns **the conclusion, not the dump**.

For trivially small lookups, the main agent may run Step 2 inline — but any investigation that would flood the context (multiple sources, prototype runs) goes through the subagent. When the cost gate chose `panel` mode, run **Step 2b** instead of this single spawn, then **Step 2c**.

### Step 2b: Perspective panel (optional)  {#step-2b-perspective-panel-optional}

When the cost gate chose `panel` mode, the same investigation is fanned out across **parallel perspective researchers** — one Researcher subagent per lens, each examining the *same* framed questions through a *different* viewpoint. This is the [Delegation for Focus](../references/delegation.md) fan-out.

1. **Choose the perspectives — topic-dependent, never a fixed list.** Pick the 2–5 lenses through which this topic's answer genuinely differs. Common lenses: **theoretical** (what the literature/spec says is correct), **practical** (what works in production, with the rough edges), **conservative** (lowest-risk, proven, reversible), **progressive** (newer/bolder approaches and where they pay off), **analogues** (prior art — how adjacent problems are solved elsewhere), **user** (the consumer's experience and expectations), **designer** (interaction/ergonomics/aesthetics), plus topic-specific ones — **security**, **operational/SRE**, **cost**, **performance**, **maintenance**, **regulatory**. Choose lenses that will *actually disagree* on this topic; drop any that would just restate another.
2. **Brief each researcher with its lens** — the opening lines of Step 2, the shared framed questions + scope + a per-perspective time-box, plus the instruction to investigate and report *from that perspective only* (its strongest case, its preferred option, what it considers a dealbreaker). Each is the standard read-only [Researcher](../roles/researcher.ai.md); only the lens in the brief differs. **Time-box:** each lens carries its *own* box and they run concurrently, so the panel's wall-clock is one box but its total cost is their sum (≈ N× a single spike). A lens that spends its box concludes on its own, independent of the others.
3. **Spawn the panel in parallel** and pick each subagent's model by the nature of its lens (a measurement-heavy lens may want a stronger model than a survey lens) — never a hardcoded name; see [Delegation for Focus](../references/delegation.md#fit-the-model-to-the-task--by-its-nature-not-its-name).
4. **Each researcher returns its lens conclusion** — **the conclusion, not the dump** (lens-specific findings, candidate option, dealbreakers), staging any raw material in the workspace by path. The **main agent** writes each into a labelled `### Perspective: <lens>` sub-section of the spike's Exploration Log: the parallel researchers do **not** write the shared spike file themselves, which would mean N subagents clobbering one `docs/*.spike.md` concurrently (the spike file has no multi-contributor write tolerance).

A panel of one is just a `single` spike — do not dress a narrow factual lookup as a panel (see Anti-Patterns).

### Step 2c: Synthesize the panel  {#step-2c-synthesize-the-panel}

The panel produces N partial views; the **main agent owns the synthesis** — it is *not* delegated. From the returned conclusions:

- **Merge and dedupe** findings into the spike's single Alternatives Considered table — one row per distinct approach, annotated with which perspective(s) favour or reject it.
- **Surface contradictions, do not flatten them.** Where lenses genuinely disagree (conservative vs progressive, user vs operational), record the conflict explicitly as a **decision input** — the trade-off is itself the finding, and it feeds the [interview](../references/interview-mode.md)/concept rather than being silently resolved inside the spike.
- **Convergence is also a finding.** When lenses chosen to disagree instead *agree*, say so — a cross-perspective signal for the concept.
- **Spot-check load-bearing conclusions.** A panel conclusion is two hops from the evidence; before a cross-lens verdict drives the concept, spot-check the *specific* claim it turns on against primary evidence (per [Delegation for Focus](../references/delegation.md#the-habit-that-makes-it-pay-off)).
- Write **one unified Conclusion** (Step 3) covering all perspectives — the spike has a single verdict, with the per-lens recommendations and unresolved tensions visible beneath it.

### Step 3: Conclude the spike

Set the spike status: `concluded` (questions answered), `inconclusive` (time-box spent, reasons recorded), or `abandoned`. The Conclusion section must state: verdict, key constraints discovered, recommendations for the concept, and artifacts to discard.

### Step 4: Persist durable knowledge & artifacts

This step is the **end-of-investigation reflection** touchpoint of [Experience Capture](../references/experience-capture.md).

Findings that pass the [skill phase's non-triviality filter](skill.md) are saved to `.dev_flow/skills/` **by the agent running this phase** — main agent or task-delegated executor; its helper subagents do not write `.dev_flow/` (a prototype place excepted). This is the owner of the rule "web research → consolidated skill": research is the **sanctioned consolidation point** (the producing side of skills), so it *writes* the skill directly rather than only proposing it — the non-triviality filter is the gate. If the spike also surfaced a hard project **constraint** (a library limit, a version floor), harvest that as a [rule](rule.md) too — written automatically through the structural gate (default `should`, never auto-`must`; a would-be `must`/contradiction goes to independent review) — rather than burying it in the skill body.

The same split applies to **artifacts**: staged files the spike's conclusions rest on — or that were expensive to fetch (rate-limited Figma access, large downloads) — are promoted from the workspace to `.dev_flow/cache/` with index entries (see [Resource Cache](../references/cache.md)); the rest of the staging area is removed at the stage boundary ([Resource Cache → Boundary pass](../references/cache.md#boundary-pass)). Record promoted files under the spike's "Artifacts to keep".

### Step 5: Close what the spike unblocks

- **Open Design Decision** — if the spike was the resolution trigger of a `DEC_NN`, update the record: research informs, the developer still decides. Present the findings as a short interview (options + recommendation) and flip the record to `resolved` with the rationale; or extend the trigger if genuinely still open.
- **Pre-Concept Checklist** — restate the previously-unverified answer with the spike's evidence; the concept references the spike in its `Spike:` metadata field.

### Step 6: Hand off

Report: verdict per question, recommended next phase (`concept` ready / more research needed / not viable — drop), and what was persisted where. A project prototype is shown here for its verdict ([Prototype in the Project](#prototype-in-the-project)). Update the task file per the standard [rules for all phases](../SKILL.md#rules-for-all-phases).

## End Checklist

Before the phase ends — E1 of the [phase end walk](../references/work-list.md#walk), answered at its step 2:

- [ ] **Durable knowledge** — the findings that pass the non-triviality filter saved to `.dev_flow/skills/`, a hard constraint harvested as a rule, the artifacts to keep promoted to `.dev_flow/cache/` → the skills, rules and cache entries, `—` when none ([Step 4](#step-4-persist-durable-knowledge--artifacts))
- [ ] **What the spike unblocks** — the `DEC_NN` it was the trigger of resolved or its trigger extended; the Pre-Concept answer restated, the concept's `Spike:` field → the records, `—` when the spike unblocks none ([Step 5](#step-5-close-what-the-spike-unblocks))

## Prototype in the Project

A prototype that needs the project's code is built in a separate place, never in the task's working tree, and enters that tree only on the developer's word.

**Place.** The agent that runs the phase creates it and names it in the spike, which is the researcher's brief: a git worktree of the project (`git worktree add --detach`) in `scratch/proto-<slug>/` under the workspace root ([Resource Cache → Layout by owner](../references/cache.md#layout-by-owner)); a copy of the needed files there when the project has no git. Nothing in the place is committed, pushed, or merged, and the task's working tree does not change. An edit in the task's working tree during the build → stop, move that edit to the place, then undo only that edit.

**Build.** After the [Cost Gate](#cost-gate), inside the place only. Not required: design documents, a plan, review, permanent tests, traceable IDs. In force: the project rules, the mechanisms for a secret, a privileged or remote command, and an access channel ([Proportionate Caution](../references/proportionate-caution.md)), the [secure-coding baseline](../references/security-scope.md#secure-coding-baseline), and the time-box — a spent time-box ends the spike `inconclusive`, and the prototype is shown as it is. No other security work ([Security Scope](../references/security-scope.md#security-work-by-phase-and-stage)).

**Keep.** A prototype that works moves into the project before the verdict is asked: the agent that runs the phase moves the place to `.dev_flow/proto/<slug>/` and updates the path in the spike. Command: `git worktree move`; when it fails (another filesystem, submodules) — move the directory, then `git worktree repair <new path>`; a plain move for a copy. First test by effect that the new place is ignored in each repository that could track it (`git check-ignore`, and `git -C .dev_flow check-ignore proto/<slug>/` when `.dev_flow/` is a repository of its own); not ignored → add its path to that repository's exclude file (`git rev-parse --git-path info/exclude` run in it), never to a tracked file. A moved place never returns to the workspace root; a later build runs in it. A prototype that does not work stays in the scratch area.

**Show.** The place, the run command, what to look at, what the prototype showed, what it did not show. Then ask the developer for the verdict:

- `discard` — remove the place (`git worktree remove --force`; plain removal for a copy); list it under "Artifacts to discard".
- `extend` — a new Cost Gate; the same place.
- `promote` — the steps below, after the spike is concluded; never without the developer's word. A place still in the scratch area moves into the project first.

No answer → the place stays, listed under "Artifacts to discard"; a place in the scratch area lasts no longer than the session's workspace root.

**Promote.**

1. Open a task through [do](do.md). The change sets the class; it is never Trivial.
2. Author the design documents with the regular phases. The spike is evidence, linked through `Spike:`, and names the place; each decision the prototype made implicitly becomes a Design Decisions record.
3. The plan marks each prototype file `keep`, `rewrite`, or `drop`.
4. Design sign-off — it presents the marks.
5. Implement: copy a `keep` file from the place into the task's working tree; write a `rewrite` file anew from the signed-off design; leave a `drop` file behind. A copied or rewritten file is new code at every gate.
6. The prototype contradicts the signed-off design → the design wins, and the file is `rewrite`.
7. After the task's last commit, ask the developer; remove the place only on their word.

## Spike Rules

- A spike is **throwaway research**, not a deliverable. It does not pass through validation gates, and no gate may require its *content* — only its *conclusion*.
- Spike conclusions **feed** the concept/spec/plan — they never replace them, and a spike never makes the design decision itself.
- The time-box is binding. A spike that overruns its box concludes `inconclusive` with reasons — it does not silently extend.
- Prototype code lives in a scratch area or a [prototype place](#prototype-in-the-project), is listed under "Artifacts to discard", and becomes production code only through **Promote**, on the developer's word.
- A spike answers its framed questions. New questions discovered mid-flight are recorded as open questions — re-frame (a new cost gate) before chasing them.

## Relation to Other Phases

| Phase | Relation |
|-------|----------|
| [concept](concept.md) | Research runs *before* authoring when the checklist rests on guesses; the concept links the spike via its `Spike:` field |
| [Interview Mode](../references/interview-mode.md) | Spike *discovers* options; interview *chooses*. Research is the sanctioned closure path for open decisions waiting on facts |
| [ask](ask.md) | Ask answers from what exists (read-only); research goes beyond it (external sources, experiments) and persists what it learns |
| [skill](skill.md) | Research is the producing side of "external research → consolidated skill" |
| [cache](../references/cache.md) | Checked before external fetches; Step 4 promotes durable artifacts (downloads, design exports) there from the workspace |
| [subtask](subtask.md) | A research run is a natural subtask — delegated, scoped, reported back |
| [audit](audit.md) | Audit flags expired open-decision triggers and stale `in-progress` spikes, and proposes research to close them |
| [do](do.md) · [plan](plan.md) | A promoted prototype enters as a new task; its plan marks each prototype file |

## Anti-Patterns

- Researching what an existing skill or the codebase already answers
- "Learn about X" spikes with no specific questions and no time-box
- Letting a spike grow into the implementation (prototype quietly becoming production code)
- Making the design decision inside the spike instead of bringing options back to the interview
- Burying findings in the spike file without persisting the durable part to `.dev_flow/skills/`
- An `inconclusive` verdict with no record of *what* is still missing and what would close it
- Running a **perspective panel** on a narrow factual question — N researchers paying N× to return the same answer; a panel is for genuinely many-sided topics (Step 2b)
- **Lens theater** — picking perspectives that don't disagree on *this* topic, so the synthesis is just concatenation; or, conversely, **flattening** real cross-lens contradictions into one tidy verdict instead of surfacing the trade-off as a decision input

## Output Style

Spike file → `documentation` register; findings reported to the user → `chat` register. See [Output Styles](../references/output-styles.md). Spike file section headers stay as the template defines them.

**Formatting.** The spike file follows [Documentation Formatting](../references/formatting.md) — no hard line wraps inside sentences or paragraphs.
