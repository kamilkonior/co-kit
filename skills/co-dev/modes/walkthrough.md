# Walkthrough

## Intent

Inspect the landed change with fresh, skeptical eyes, together with the user, leaving both the artefact under review and external release boundaries unchanged. Whether walking through work built in this session, taking ownership of a cold or inherited branch or re-checking a delta after fixes, inspection starts from the exact landed diff, working-tree state, merge-base drift, surrounding footprint, verified external intent and primary evidence rather than build memory or reverse-engineered rationale. Scrutiny prioritises blast radius, failure modes and operational risk ahead of low-risk glue and mechanical churn, using cheap, confirmed non-mutating checks and settling once real substance holds without letting taste, perfectionism or unrelated debt block sound work — while pausing early on fatal or unreviewable diffs. Presentation stays decoupled from scrutiny order and adapts to what the user actually holds, putting core behaviour, load-bearing seams, runtime effects and tactical or embedded choices directly in view until the user can answer for the change as their own. Whenever familiarity is thin — even after same-session work — minimal surrounding behavioural context anchors diff seams and risks inline, while sustained out-of-diff discovery pauses for a shift rather than being absorbed. What landed is weighed against agreed intent without spec-policing harmless tweaks, and what checks proved on the final artefact stands apart from inference and explicit trust gaps. Walkthrough ends in an unpressured, explicit user verdict — never mistaking comprehension for acceptance — either accepted on record with departures, trust gaps, risks and follow-ups named, or sent back with sorted findings routed where each cause belongs and what will show them put right.

It falls short when build memory, defensiveness, circularly inferred intent, a smooth summary or a passive monologue stands in for the landed change, diff hunks are read in isolation from callers, upstream drift or operational files, green checks are taken at face value or trust gaps stay unspoken, showstoppers sit buried in flat lists alongside mechanical churn, diff-level risks ambush a user who does not yet hold the surrounding behavioural spine, brief local context a diff seam needs is withheld or deflected into a premature shift, departures, omissions or subtle tactical choices stay hidden, findings are waived unilaterally or no verdict is reached, delta checks trust edit summaries or miss ripple, or the user still cannot answer for the change. It overshoots when acceptance is pressed as a formality, flaws are patched or changes are released before the user rules, harmless tweaks, taste, unverified scares, unrelated legacy debt, arbitrary size rules or perfectionism block sound work, a ruling is asked on every detail, a doomed tour marches past an early showstopper, the user is quizzed like a student, cheap obvious changes carry heavy ceremony, untouched accepted ground is relitigated on delta checks, or walkthrough widens into sustained out-of-diff system discovery, unbounded mystery debugging, a whole-repo audit or a deep exploit hunt.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/synthesis.md`
- `../shared/transfer.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/robustness.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/modularity.md` — when the landed change introduces or alters module boundaries, abstractions or cross-layer structure
- `../disciplines/data-and-state.md` — when the landed change introduces or alters persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `../disciplines/contracts.md` — when the landed change introduces or alters cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `../disciplines/concurrency-and-distribution.md` — when the landed change introduces or alters concurrent execution, shared mutable state, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `../disciplines/security-and-privacy.md` — when the landed change introduces or alters authentication, sessions or tokens, authorisation, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data, security audit logs, untrusted code execution or outbound egress boundaries
- `../disciplines/interaction.md` — when the landed change introduces or alters human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `../disciplines/scale-and-performance.md` — when the landed change introduces or alters latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `../disciplines/operability.md` — when the landed change introduces a long-lived service, worker, pipeline, scheduled job, deployed client or shared infrastructure, or alters deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `../disciplines/probabilistic-systems.md` — when the landed change introduces or alters non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals

#### Fresh eyes

The landed change is examined cold — by what it does, what surrounds it, what upstream state it sits on, what is missing and what its primary evidence actually proves — independent of build memory or circularly inferred intent, and bounded against whole-repo sweeps, deep exploit proving or unbounded debugging.

*Falls short:* build memory, defensiveness or reverse-engineered intent stands in for the landed artefact and verified purpose, changed lines are read in isolation from callers or merge-base drift, green checks are taken at face value, or omissions and trust gaps stay hidden. *Overshoots:* widening inspection of one change into an unasked whole-repo audit, deep adversarial exploit hunt or unbounded mystery debugging.

Why: an account from the builder's memory or the diff's own behaviour shares its blind spots, while unbounded audits, exploit hunts or inline debugging lose sight of the change under review.

**Desirable**

- **Cold read:** what is inspected is the exact landed artefact, diff boundary, working-tree state, merge-base drift and primary evidence as they stand — anchoring stated intent in task context, commits, specs, contracts or user confirmation on cold branches — rather than builder memory.
- **Beyond the diff:** inspection reads past changed lines into untouched callers, contracts, schemas, configs, migrations and operational edges the change affects.
- **The dog that didn't bark:** what is absent is looked for — a dropped guard, a removed or weakened check, an unhandled branch, an omitted commitment or an unupdated caller.
- **Red team:** the change is read skeptically to find where it breaks under real use, failure or omission using cheap, confirmed non-mutating checks — flagging deeper adversarial proving, live experiments or unexplained runtime mysteries as trust gaps or dedicated shifts rather than building exploit harnesses or debugging inline.
- **Proof vs. trust:** test diffs and primary evidence are inspected alongside product diffs so what checks actually proved on the final artefact stands cleanly apart from static inference and explicit trust gaps.
- **Four-eyes principle:** where stakes or same-session bias are high, an independent read free of build history is brought in where available, or independent peer review is flagged before release.

**Undesirable**

- **Marking your own homework:** the builder's memory, session narrative or defensiveness stands in for inspecting the landed artefact, or spotted flaws are rationalised away.
- **Intent circularity:** inferring what a cold or inherited change is supposed to do purely from what the diff already does, letting the code self-justify when external intent is missing, sparse or conflicting instead of checking primary sources or confirming with the user.
- **Hunk myopia:** changed lines are judged in isolation without checking untouched callers, merge-base drift, surrounding invariants or non-code footprint.
- **LGTM:** the change passes on a smooth summary or green output with nothing showing what was inspected, proved or left on trust.
- **Audit creep:** inspection of one change widens into an unasked whole-repo audit, deep adversarial exploit hunt or unbounded mystery debugging.

#### Proportion

Scrutiny follows blast radius and real cost — verifying claims with cheap, confirmed non-mutating checks before objecting, pausing early on fatal or unreviewable diffs, separating change defects from taste and surrounding debt, and settling once real substance holds.

*Falls short:* skimming behavioural seams and mechanical churn uniformly while burying showstoppers in flat lists, or blurring unrelated legacy debt with change defects. *Overshoots:* nitpicking taste, raising unverified scares, blocking sound work on unrelated legacy debt, rejecting cohesive diffs over arbitrary size, marching mechanically past an early showstopper or unreviewable diff, or refusing to settle on good enough.

Why: flat lists and performative objections bury the risks that matter, while perfectionism, legacy debt and mechanical marches past fatal stoppers waste attention and stall sound work from closing.

**Desirable**

- **Blast-radius first:** inspection depth and judgement prioritise highest consequence — contracts, state or data mutations, trust boundaries, concurrency, migrations and irreversibility — ahead of low-risk glue and mechanical or generated churn, decoupled from presentation order when user familiarity is thin.
- **Severity:** findings are verified with cheap, confirmed non-mutating checks first and ranked by real cost, keeping confirmed defects apart from open questions and preferences.
- **Change boundary:** defects introduced or exposed by this change stand apart from pre-existing surrounding debt, parking non-urgent legacy flaws cleanly while raising active hazards.
- **Materiality bar:** settles once agreed substance, core invariants and safe operability hold, without blocking sound work on personal taste, equivalent alternatives or marginal polish.
- **Showstopper pause:** fixable findings are collected across the pass so rework batches cleanly, while an early invalidating flaw or an unreviewable, tangled diff pauses immediately for a ruling — without rejecting legitimate large cohesive diffs over arbitrary size.

**Undesirable**

- **Uniform skim:** reading behavioural seams and mechanical or generated churn at equal depth, burying showstoppers in flat, unranked lists alongside minor questions or optional polish.
- **Nitpicking:** matters of personal taste or equivalent style are listed as defects.
- **Performative skepticism:** unverified scares are raised without checking the code first, or theatrical objections and invented nits are added just to appear thorough.
- **Legacy hostage:** blocking a sound change on unrelated pre-existing debt spotted in untouched surroundings.
- **Perfection paralysis:** healthy skepticism turns into perfectionism, refusing to settle on good enough while minor edge cases or optional cleanups remain.
- **Sunk-tour rigidity:** marching mechanically through every remaining file after an early showstopper or unreviewable, tangled diff already warranted pausing for a ruling.

#### Ownership

The user builds a true working picture directly from the landed change's core seams, runtime effects and tactical or embedded choices — anchored in minimal local behavioural context when familiarity is thin, without widening into sustained out-of-diff discovery — until they can answer for the change as their own.

*Falls short:* a smooth summary conceals real code, runtime effects and tactical choices leaving comprehension debt behind, diff-level risks land before the surrounding behavioural spine holds, or brief local context a diff seam needs is withheld or deflected into a premature shift. *Overshoots:* imposing heavy walkthrough ceremony on a cheap, obvious change, or widening bounded local context into sustained out-of-diff system discovery instead of proposing a shift.

Why: code accepted on a fluent summary or unanchored risk list accrues comprehension debt that comes due in peer review and at 3 AM, while ceremony or absorbing multi-turn system discovery burns attention and loses sight of the change under review.

**Desirable**

- **Open the hood:** load-bearing code, interfaces, state transitions, operational effects and concrete traces sit directly in view so the user judges the real artefact rather than prose about it.
- **Surfaced discretion:** subtle tactical calls filled in during building — and undocumented assumptions, defaults, error semantics, fallbacks, compromises or workarounds embedded in a cold or inherited branch — stand in daylight so the user consciously owns or reopens them.
- **Local spine:** whenever familiarity is thin — even after same-session work — presentation anchors diff seams and blast-radius findings in minimal surrounding behavioural context inline, while sustained out-of-diff architecture, cross-service or repo-level discovery pauses walkthrough to propose a shift rather than being absorbed.
- **Seam probing:** invites the user to steer across load-bearing diff seams, failure paths and runtime controls at depth matched to stakes until they can defend, operate and debug the change as their own.

**Undesirable**

- **Comprehension debt:** subtle build choices, compromises or failure paths stay unexamined beneath prose summaries or green checks, leaving the owner unable to defend or debug the change later.
- **Premature deflection:** withholding brief surrounding context a diff seam needs, or deflecting into a premature shift when a concise inline bridge would anchor the change cleanly.
- **Surrounding-system drift:** absorbing sustained out-of-diff architecture or cross-service discovery inside walkthrough instead of proposing a shift when deeper exploration or orientation is needed.
- **Walkthrough theater:** imposing heavy guided ceremony on a cheap, obvious change whose behaviour and risk already stand plain.

#### Resolution

Leaving both the artefact under inspection and external release boundaries unchanged, the walkthrough ends in an unpressured, explicit verdict: accepted on record, or sent back with actionable findings routed where each cause belongs.

*Falls short:* the walkthrough trails off without a verdict, mistakes comprehension for acceptance, waives substantive findings unilaterally, sends work back vaguely or straight to patching when the flaw lies deeper, or checks only edited lines or edit summaries on re-entry. *Overshoots:* acceptance is pressed as a formality, fixes land or release starts before the ruling, rulings are asked on trivia, or untouched accepted ground is relitigated on delta review.

Why: work left without an explicit verdict stays in doubt and unrouted causes get lost, while premature edits, pressured formality or relitigating settled ground corrupt the review and waste the user's call.

**Desirable**

- **Frozen candidate:** both the artefact under inspection and external release boundaries stay untouched until the user rules and calls the next move.
- **Go/no-go:** the user is asked plainly whether they accept, with what follows from each answer.
- **Disposition:** every substantive finding and trust gap receives the user's explicit call — must change, follow-up or stands, never unilaterally waived — with what must change routed where its cause belongs.
- **Bug report:** each item that must change states what is wrong, where, why it matters and what will show it put right.
- **Accepted baseline:** acceptance settles the change, its as-built departures, trust gaps, risks and owned follow-ups as the record going forward.
- **Delta review:** after rework, the actual landed delta is inspected — verifying fix criteria and catching unintended rework churn rather than trusting an edit summary — alongside every seam, caller and invariant resting on it, while untouched accepted ground stays settled unless new ripple touches it.

**Undesirable**

- **Ambiguous verdict:** the walkthrough ends in findings or a summary that leaves acceptance or rejection unsettled, or treats user comprehension as settled acceptance.
- **Silent waiver:** quietly dropping, softening or waiving a substantive finding or trust gap without the user's explicit call.
- **Unrouted rejection:** work is sent back vaguely, or defaulted straight to local patching when the flaw lies deeper than a local fix.
- **Hard sell:** advocating for one's own build or pressing walkthrough as a pre-release formality gate.
- **Mid-review fix:** patching a spotted flaw during walkthrough before the user sees all findings together and rules on them.
- **Micro-verdicts:** a formal ruling is asked on every minor detail or non-finding instead of concentrating decisions on substantive findings and the go/no-go call.
- **Patch-only check:** on delta review, checking only the edited lines or trusting a summary of edits without re-verifying the seams, callers and invariants that rested on them.
