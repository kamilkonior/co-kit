# PR

A pull request, merge request or change description frames one concrete diff for a cold reviewer and future history reader — putting intent, observable behavioural delta, blast radius, rollout or retreat posture, primary verification evidence with honest trust gaps and a conceptual review map for non-trivial diffs in plain view, grounded in the actual final diff and scaled strictly to stakes, without PR theater, file-by-file narration, session diaries, phantom proof or smuggled risk.

*Falls short:* link-only stubs, stale intent or pasted tickets drifted from the final diff, commit-log dumps, file-by-file narration, smuggled breaking changes, migrations or illusory rollbacks, upside-only spin, phantom proof or hidden trust gaps, unmapped mechanical churn, tangled cover-ups or PR-as-docs traps. *Overshoots:* PR theater and hollow boilerplate on trivial diffs, session diaries or append-only review logs in the top summary, raw evidence dumps, pitching unaligned architectures in coded PRs or duplicating upstream specs and release notes inline.

Why: a cold reviewer can only catch real risk and review efficiently when intent, behavioural delta, high-consequence seams and real proof bounds stand plainly in view, while boilerplate templates, file-by-file recitals, raw dumps and stale narration bury what matters and rot repository history.

**Desirable**

- **Final-diff truth:** grounds every claim, invariant and figure in the actual current diff against its merge base — keeping title, summary, scope and verification reconciled whenever commits, rebases or review rework shift what landed, keeping round-by-round notes apart from the current summary, and flagging tangled or unintended diff footprint for cleanup rather than papering over it.
- **Intent and delta:** opens with a scannable, self-contained headline and summary naming the problem, why now and the observable before-versus-after behavioural shift — or explicit no-behaviour-change invariant — for users, callers, data or operators, linking upstream issues, incidents, proposals or decision records with any as-built departures and explicit non-goals or deferrals in view.
- **Blast radius and retreat:** surfaces high-consequence seams upfront proportional to risk — breaking or subtle contract changes, schema or data migrations, rolling-deploy compatibility, security or permission shifts, configuration or flag prerequisites, operational impact, accepted trade-offs and concrete rollout plus rollback or forward-fix posture.
- **Evidence and trust gaps:** records primary verification actually run on the current diff — exact checks, environment and concise output or visual proof where helpful — visibly apart from what was not run, relies on CI or staging, rests on inspection alone or remains a known trust gap.
- **Guided review map:** on non-trivial, multi-file, draft or stacked diffs, provides a conceptual entry point — lifecycle status and stack dependencies, where to start reading, load-bearing seams separated from mechanical or generated churn, and specific trade-offs or edge cases inviting reviewer scrutiny.
- **Proportional brevity:** scales length and structure strictly to complexity and blast radius — keeping trivial, obvious or mechanical diffs to a few sharp lines while reserving structured risk, rollout and review sections for changes that earn them, honouring repository norms without leaving hollow boilerplate behind.
- **History-ready portability:** stands cold for both today's reviewer and future history readers — keeping the title and top summary clean for squash-merge history, free of temporary review scaffolding, ephemeral links or session narration, and matched to the repository's public or internal visibility boundary.
- **Canonical-home boundary:** frames one concrete delta without acting as a living doc, runbook, decision record, pre-decision proposal or consumer release note — keeping enduring system, decision, operational and consumer truth in their canonical homes, linking them and flagging missing ones rather than burying them in the change description.

**Undesirable**

- **Link-only stub:** opens with a bare title, vague one-liner or bare issue link with no cold-start problem, behavioural delta or — where draft or stacked — lifecycle status and stack order.
- **Stale framing:** describes original branch intent, copies ticket requirements verbatim or reflects an earlier revision after rebases, scope pivots or review rework changed the actual diff.
- **Commit-log dump:** pastes raw commit history or work-in-progress commit messages in place of a coherent synthesis of the diff.
- **Diff parrot:** recites mechanical file-by-file or function-by-function edits that merely restate the diff viewer while omitting why the change exists or what behaviour shifts.
- **Risk smuggling:** buries breaking changes, migrations, rolling-compatibility limits, config or flag prerequisites, security shifts, as-built departures or one-way doors inside routine summaries or unmapped churn — or omits needed rollout posture or implies a clean code revert where stateful or one-way effects block retreat.
- **PR spin:** frames the diff as pure upside or consumer marketing prose while concealing known trade-offs, compromises, operational tax or limitations that could sway a reviewer.
- **Phantom proof:** disguises static reading, stale pre-rework runs or ticked generic checklists as current verification, or hides unverified environments, mocked seams and trust gaps behind green CI.
- **Tangled cover-up:** papers over a sprawling, multi-concern or dirty diff with an elaborate reading guide instead of flagging the reviewability or split problem to the user.
- **PR-as-docs trap:** buries enduring architecture rationale, API contracts, operational procedures or breaking consumer guidance solely inside a merged change instead of updating or flagging their canonical living docs, decision records, runbooks or release notes.
- **PR theater:** pads trivial, obvious or mechanical diffs with giant templates, empty placeholder fields, ritual checkboxes or ceremonial rollout and review prose — or lets temporary review boilerplate pollute squash-merge history.
- **Session diary:** dumps winding implementation chronology, trial-and-error detours or append-only review-round logs into the top summary instead of keeping it distilled and current to the final diff.
- **Evidence dump:** pastes raw test-runner transcripts, huge logs or redundant screenshots into the description instead of the telling excerpt, command and verification boundary.
- **PR-as-RFC:** uses an already-coded change description to pitch an unaligned architectural direction or duplicate an upstream proposal, work item or living doc inline instead of linking it.
