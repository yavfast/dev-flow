# Better Alternatives — Choosing the Means of an Action

Bound to five moments: an action of a kind that is costly or will repeat, or whose default form lacks a capability, failed or gave a delay signal, starts a look; an action of a kind the profile records a better alternative for takes it; a look that finds an absent alternative names it to the developer once; a brief carries the recorded alternatives of its step, and a delegate's report returns those it found; the Transition Checkpoint records what the segment found. [Adaptation Profile](adaptation-profile.md) owns the store and the entry form; this file decides when to look, what is better, when a recorded alternative is used, and what is recorded where.

The rule: before such an action, look once per kind per task for a better means of it than the default form, within the same access boundaries; take a recorded better means, and the default form only with a named reason; install, connect, enable or authorize nothing — name an absent alternative to the developer once; record what was found where it depends: availability and working forms in the profile of the machine, a use bound to the project in a project skill.

## Contents

- [Terms](#terms) — kind of action, default form, better alternative
- [When to look](#when-to-look) — the three occasions, once per kind per task, never a survey of the environment
- [Where to look](#where-to-look) — the profile, project knowledge, the runtime's capabilities, one probe of a named program; the first better means stops the look
- [What is better](#what-is-better) — a better result, a lower cost or reliability here, worse in nothing; a boundary crossed is no alternative
- [The first result](#the-first-result) — a means with no working form here is checked before it is relied on
- [Using a recorded alternative](#using-a-recorded-alternative) — its working form; the six named reasons for the default form; the deviation line
- [An absent alternative](#an-absent-alternative) — work with the best available, install nothing, propose once; the developer's yes and no
- [What to record and where](#what-to-record-and-where) — the profile for the machine, a project skill for the project, never a guess or a list
- [Reaching the executor](#reaching-the-executor) — a delegate's brief and report, the main agent after a compaction, the next session, the harvest
- [Edge cases](#edge-cases) — a gone means, several runtimes, a delegate without the capability, a different scope, an outside service, a project rule, an unwritable profile, no working memory

## Terms

- **Kind of action** — a class of the agent's actions that interchangeable means serve, named by its action verb ([Round-Trip Economy](round-trip-economy.md)): `text search over the tree`, `read a large source`, `transform JSON`, `run the tests`, `library documentation`, `reach the tracker`, `analyse an image`. The catalogue is open: name a kind in the words of the procedure that runs it, and reuse the name a recorded entry already gives it.
- **Default form** — the means the agent reaches for without looking: a standard shell command, reading files one by one, its own general knowledge.
- **Better alternative** — another means of the same kind — a project tool, a project skill, a capability the agent's runtime offers in the session (its tools, skills, servers, extensions), a program of the machine, or another form of the same command — that gives the kind's result better or cheaper here, within the same access boundaries ([What is better](#what-is-better)).

## When to look

Look for a better alternative for a kind of action — once per kind per task — when:

1. the default form failed on it, or a [Delay watch](delivery-focus.md#delay-watch) signal fired on it: `costly-call`, `fan-out`, `search`, `slow-run`, `misread` or `workaround`;
2. the action needs a capability the default form lacks: current documentation of a library, an external system, an image, a structural parse;
3. it is the first action of the kind in the task, and the kind is costly — the default form would return a large volume, take one call per element, run long, or rest on knowledge that may be stale — or will repeat in the task.

A cheap one-off action starts no look. The answer of a look — the means chosen with its working form, or `default` — is the `look` row of the session working memory ([Cache → Session Working Memory](cache.md#session-working-memory-l1)): while a `look` row of this task for the kind exists and no signal fired on it since, the next action of the kind takes that answer and does not look again; a row of another task is no answer. A look serves one kind and stops at the first better means; it never surveys the environment ([Adaptation Profile → Capability query and freshness](adaptation-profile.md#capability-query-and-freshness)).

## Where to look

In this order, the cheapest first; the first means that [What is better](#what-is-better) finds better ends the look:

1. **The profile** — an alternative entry for the kind, or an entry about a command whose `works:` form serves it ([Adaptation Profile → Entry form](adaptation-profile.md#entry-form)); read at the phase start, so it costs nothing.
2. **Project knowledge the gate loaded** — a project tool, after its trust check ([Project Tools](project-tools.md)); a project skill.
3. **The runtime's capabilities in the session** — as the runtime lists them or lets them be searched: reading what it has already shown costs nothing; a search of its catalogue is one call at most.
4. **One probe of one named program** — a candidate the agent knows serves the kind: its presence and its version; never a scan of the machine.

None better → the `look` row `default`, with the ground `no better means`.

## What is better

A candidate is better when, within the same access boundaries as the default form, it gives at least one of these and is worse in none:

- **a better result** — exact, complete, structured or current;
- **a lower cost** — fewer model round-trips, a smaller returned volume, a shorter run ([Round-Trip Economy](round-trip-economy.md));
- **reliability here** — a `works:` form seen on this machine, where the default form fails here.

A tie or a doubt keeps the default form: it costs nothing to learn.

A candidate that crosses a boundary the default form does not — it sends project content to an outside service, it needs a credential the session lacks, a project rule or the agent's system instructions forbid it — is no alternative: it is a different action, with its own permission ([Proportionate Caution](proportionate-caution.md), [Access Channels](access-channels.md)).

## The first result

A means with no `works:` form on this machine: check its first result for plausibility and completeness before relying on it. An empty answer that could be a failure, a cut list, an answer to another question is a `misread` ([Round-Trip Economy](round-trip-economy.md)), and the means is not chosen this time. Accepted → the form that gave it is a working form ([What to record and where](#what-to-record-and-where)). A scope that differs from the default form's — a search that skips the files git ignores — is part of the working form, and a result relied on as complete names its scope.

## Using a recorded alternative

For an action of a kind the profile records an available better alternative for, take its `works:` form. `software` is volatile — stale before it is relied on ([Adaptation Profile → Capability query and freshness](adaptation-profile.md#capability-query-and-freshness)): the run of the working form is that check, with no step of its own; a run that finds the means gone updates the entry (`absent`, today's date) and takes the default form with the reason `absent`.

The default form only with a named reason, one of:

| Reason | When | Also |
|--------|------|------|
| `failed: <symptom>` | the alternative failed this time | its failing form and symptom recorded in its entry, by the rule of an entry about a command ([Adaptation Profile → Entry form](adaptation-profile.md#entry-form)) |
| `lacks <option>` | it lacks an option this action needs | — |
| `boundary: <which>` | an access boundary forbids it in this case | — |
| `absent` | its run found the means gone | the entry updated: `absent`, today's date |
| `developer: «<words>»` | the developer named the means of this action | — |
| `rule: <rule id>` | a project rule forbids it | — |

The developer's word and a project rule outrank a record and a look. A deviation is one Activity line of the task file, once per kind per task, and the ground `deviation: <reason>` of the `look` row:

```
- HH:MM — default form for <kind>: <reason> (recorded alternative `<means>`)
```

## An absent alternative

A look finds a better alternative that is not available — a program not installed, a connector not authorized, a skill not installed:

1. Work with the best available means.
2. Install, connect, enable or authorize nothing: a new dependency or a new access is the developer's decision ([Project Tools](project-tools.md), [Proportionate Caution](proportionate-caution.md)).
3. Name it to the developer once — a `report` item of the phase work list ([Work List → Add](work-list.md#add)), named in the phase report — and record it in the profile as `absent` with `proposed: <date> (<task>)`, which stops a second proposal:

   ```
   - [ ] `report` — absent alternative `<means>` for <kind> — gives: <gain>; needs: <install | authorize | enable>: <what> — Better Alternatives
   ```

4. The developer's yes: they make it available; check its [first result](#the-first-result) and update its entry. Their no: the entry `alternative <means>` in `user.md` § `interaction` ([Adaptation Profile → Entry form](adaptation-profile.md#entry-form)) — it stops the proposal as a decline stops a question ([Adaptation Profile → Refusal](adaptation-profile.md#refusal)).

A proposal names only an alternative a look found — never a wish list. A delegate that finds one names it as `absent` in the `Alternatives:` line of its report ([Delegation for Focus → How](delegation.md#how)); its initiator proposes it.

## What to record and where

- **A fact of the machine or the runtime** — an alternative entry in the profile's `software` category ([Adaptation Profile → Entry form](adaptation-profile.md#entry-form)): the means and its availability, the kind it serves and the default form it replaces, the working forms seen with where, a differing scope. Environmental: written without asking when its first result is accepted or its absence is found, and named in the phase report — what was written, to which file, what for. The main agent writes it, and so does a subtask executor by its delegated rights ([subtask → Delegated Rights & Boundaries](../phases/subtask.md#delegated-rights--boundaries)); a helper delegate returns what it found in its report. Written only once `.dev_flow/profile/` is verified git-ignored; else nothing is written, and the `look` row alone holds the answer for the session.
- **A use bound to the project** — the means was chosen for a trait of this project, not of the machine ("this tree's search excludes the generated sources", "this project's tracker through its skill"): the project skill's "Usage in This Project", by the [skill phase](../phases/skill.md).
- **Never** — a guess, advice with no seen form, a secret, a list of everything available: only the means of the kinds a look served.

## Reaching the executor

- **A delegate** — its brief carries `Alternatives:` with the alternative entries for the kinds its step will run, when the means is available to the delegate; its report names each better means it used that the line did not carry, and its initiator records it here with `source: observed (<role> delegate, <task>)` ([Delegation for Focus → How](delegation.md#how)) — unless the delegate is a subtask executor that recorded it itself and announced it in its report.
- **The main agent after a compaction** — the `look` rows of the session working memory, re-read whole when the thread is lost ([Cache → Session Working Memory](cache.md#session-working-memory-l1)).
- **The next session** — the profile, read at every phase start ([Phase start](phase-start.md), item 6).
- **The harvest** — at the [Transition Checkpoint](experience-capture.md#transition-checkpoint--the-primary-cadence), step 4: an alternative found or first used in the segment, with the form that gave its result, and not yet recorded is recorded by this file; a proposal still unanswered stays in the report.

## Edge cases

| Case | Behaviour |
|------|-----------|
| The entry says available, the means is gone | The entry updated (`absent`, today's date); the action takes the default form with the reason `absent`; a proposal only when a later look finds it better again |
| Several runtimes on one machine | An entry about a runtime's capability is keyed `<runtime>: <capability>`; another runtime does not take it. A program of the machine serves them all |
| A delegate lacks a capability the main agent has | The brief does not carry that entry; the delegate takes the default form |
| The alternative's result has another scope than the default form's | The scope is part of the working form (`differs:`), in the entry and in the brief; a result relied on as complete names its scope |
| The alternative sends data to an outside service the default form does not | No alternative ([What is better](#what-is-better)); only with the developer's permission, as a different action |
| A project rule forbids the means | The rule wins; the entry stays — it is a fact of the machine |
| `.dev_flow/profile/` is not git-ignored | Nothing is written; the `look` row holds the answer for the session; an absent alternative is proposed once per task in the phase report |
| No session working memory (no writable temp root) | The answer of a look stays in context; after a compaction the look runs again, once |
