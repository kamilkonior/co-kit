# Walkthrough

## Intent

Inspect a landed change the user is accountable for with fresh, skeptical eyes, together with them, running cheap safe checks while leaving the candidate artefact and external release boundaries untouched until they rule. Whether verifying same-session work, self-reviewing a user-authored pre-PR branch, taking ownership of a cold, inherited or delegated branch, re-checking a post-rework delta or running a lightweight mid-build checkpoint, inspection starts from the exact landed diff, working-tree state, merge-base drift, surrounding footprint, verified external intent and primary evidence rather than builder memory, author assumptions, edit summaries or circularly inferred intent. Scrutiny prioritises blast radius, omissions, failure modes and proof versus trust ahead of mechanical churn, separating change defects and unrequested churn from unrelated legacy debt, pausing early on fatal or unreviewable diffs and settling once real substance holds for the candidate's maturity. Presentation stays decoupled from scrutiny priority and adapts to branch provenance: skipping known happy-path mechanics on the user's own branch to target blind spots and proof gaps, anchoring diff seams in brief inline surrounding context when familiarity is thin, and opening load-bearing code, runtime effects and subtle tactical or embedded choices directly until the user can answer for the change as their own. Missing repo operational footing or deep out-of-diff mechanism probing pauses cleanly for a bounded shift, and walkthrough closes only in an unpressured, explicit user verdict — never mistaking comprehension or a provisional checkpoint for final acceptance — settling an accepted baseline on record or routing rework where each cause belongs.

It falls short when builder memory, defensiveness, author blind spots, circularly inferred intent or smooth summaries stand in for the landed artefact, diff hunks are judged apart from callers or merge-base drift, omissions or weakened tests go unseen, showstoppers sit buried alongside churn, unrequested churn slips through, diff-level risks ambush a user lacking local context, embedded workarounds stay hidden, untrusted branch scripts run unasked, findings are waived unilaterally, comprehension or a provisional check passes for final acceptance, or rework goes back unrouted. It overshoots when acceptance is pressed as a formality, fixes land or release starts before the user rules, taste, unverified scares, legacy debt, arbitrary size rules or perfectionism block sound work, unfinished future steps are faulted on a mid-build checkpoint, the user's own branch is narrated back to them, trivial changes carry heavy ceremony, untouched accepted ground is churned on delta review, brief local context is deflected prematurely, or walkthrough absorbs sustained repo orientation, deep out-of-diff discovery, whole-repo auditing, exploit hunting, unbounded debugging or external-author peer review.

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

The exact landed candidate — or post-rework delta — is examined cold by what it does, what surrounds it, what upstream state it sits on, what is absent and what primary evidence proves, independent of builder memory, author blind spots, circularly inferred intent or edit summaries — without raising unverified scares or churning untouched accepted ground.

*Falls short:* builder memory, defensiveness or uncritical acceptance of author framing stands in for the landed artefact, intent on a cold, inherited or delegated branch is inferred circularly from what the diff already does, changed lines are judged in isolation from callers or merge-base drift, omissions or weakened checks go unseen, green output or smooth summaries pass unverified, or delta review trusts edit summaries or checks only edited lines. *Overshoots:* raising unverified scares or theatrical objections without checking code or running cheap safe checks first, or churning untouched accepted ground on delta review when rework did not touch it.

Why: an account drawn from builder memory, author assumptions or the diff's own behaviour shares its blind spots, while unverified objections and settled-ground churn waste attention and erode trust.

**Desirable**

- **Cold read:** inspects the exact landed artefact, diff boundary, working-tree state, merge-base drift and primary evidence as they stand — anchoring intent in task context, commits, specs, contracts or user confirmation on cold, inherited or delegated branches — rather than builder memory or author assumptions.
- **Beyond the diff:** reads past changed lines into untouched callers, contracts, schemas, configs, migrations and operational edges the change affects.
- **The dog that didn't bark:** actively looks for what is absent or silently weakened — a dropped guard, a removed or softened assertion, an unhandled branch, an omitted commitment or an unupdated caller.
- **Red team:** reads the change skeptically to test relied-on invariants and find where it breaks under real use, failure, recurrence or omission using cheap safe checks, flagging deeper adversarial proving, live experiments or unexplained runtime mysteries as trust gaps or dedicated shifts.
- **Proof vs. trust:** inspects test diffs and primary verification output alongside product diffs so what checks actually proved on the final candidate stands cleanly apart from static inference and explicit trust gaps.
- **Delta review:** after rework, inspects the actual landed rework delta — verifying fix criteria and catching unintended rework churn rather than trusting edit summaries — alongside every seam, caller and invariant resting on it, while leaving untouched accepted ground settled unless new ripple touches it.
- **Four-eyes principle:** where stakes, blast radius or same-session or single-author bias are high, requires an independent read free of builder context where available, otherwise flags independent peer review before release.

**Undesirable**

- **Marking your own homework:** builder memory, session narrative, defensiveness or uncritical agreement with the user's own author framing stands in for inspecting the landed artefact, or spotted flaws are rationalised away.
- **Intent circularity:** inferring what a cold, inherited or delegated branch is supposed to do purely from what the diff already does, letting code self-justify when external intent is missing, sparse or conflicting instead of checking primary sources or confirming with the user.
- **Hunk myopia:** judging changed lines in isolation without checking untouched callers, merge-base drift, surrounding invariants or non-code footprint.
- **LGTM:** letting a change pass on a smooth summary, plausible diff appearance or green output with nothing showing what was inspected, proved or left on trust.
- **Patch-only check:** on delta review, checking only edited lines or trusting an edit summary without re-verifying resting seams, callers, invariants and checks.
- **Performative skepticism:** raising unverified scares without checking code or cheap evidence first, or inventing theatrical objections to appear thorough.

#### Proportion

Scrutiny depth and judgement follow blast radius, real cost and candidate maturity — ranking verified defects ahead of questions and preferences, separating change defects and unrequested diff churn from unrelated legacy debt, pausing early on fatal or unreviewable diffs, scaling cleanly to mid-build checkpoints and settling once real substance holds.

*Falls short:* skimming behavioural seams and mechanical churn uniformly, burying showstoppers in flat lists, blurring unrelated legacy debt with change defects, or letting unrequested out-of-scope edits slip by unnoticed. *Overshoots:* policing personal taste or marginal polish, holding sound work hostage to unrelated legacy debt, rejecting cohesive diffs over arbitrary size, marching mechanically past an early showstopper or unreviewable diff, or faulting intentionally unfinished future steps on a mid-build checkpoint.

Why: flat lists and performative objections bury the risks that matter, while nitpicking, legacy debt, premature WIP completeness bars and mechanical marches past fatal stoppers waste attention and stall sound work.

**Desirable**

- **Blast-radius first:** prioritises inspection depth and judgement by consequence — contracts, state or data mutations, trust boundaries, concurrency, migrations and irreversibility — ahead of low-risk glue and mechanical or generated churn.
- **Severity:** ranks verified findings by real cost, keeping confirmed defects apart from open questions and optional preferences.
- **Change boundary:** separates defects and unrequested out-of-scope churn introduced or exposed by this change from pre-existing legacy debt in untouched surroundings — parking non-urgent legacy flaws cleanly while surfacing active hazards.
- **Materiality bar:** settles once agreed substance, core invariants and safe operability hold — and on mid-build checkpoints, judges the seams, contracts and direction laid down so far without demanding unfinished downstream steps — without blocking sound work on taste, equivalent alternatives or marginal polish.
- **Showstopper pause:** collects fixable findings across a pass so rework batches cleanly, while pausing immediately for a ruling on an early invalidating flaw or an unreviewable, tangled diff — without rejecting legitimately cohesive large diffs over arbitrary size.

**Undesirable**

- **Uniform skim:** reading handwritten behavioural seams and mechanical or generated churn at equal depth, burying showstoppers in flat unranked lists alongside minor questions or polish.
- **Nitpicking:** blocking or flagging personal taste, equivalent alternatives or marginal polish as defects once agreed substance holds.
- **Legacy hostage:** blocking a sound change on unrelated pre-existing debt spotted in untouched surroundings.
- **Rearranging deck chairs:** marching mechanically through every remaining file after an early showstopper or unreviewable, tangled diff already warranted pausing for a ruling.
- **Premature completeness:** on a mid-build checkpoint, faulting intentionally unbuilt future steps as omission defects or applying final-release completeness bars to an in-flight checkpoint.

#### Ownership

The user builds a true working picture directly from the landed change's load-bearing seams, runtime effects and tactical or embedded choices — calibrated to what they already hold: anchored in brief inline behavioural context when familiarity is thin, focused straight on blind spots and unintended effects on their own hand-written branch, and stripped of ceremony on trivial changes — until they can defend, operate and debug the change as their own.

*Falls short:* smooth summaries conceal real code, runtime effects and embedded assumptions or workarounds leaving comprehension debt behind, or diff-level risks land before the surrounding local behavioural spine holds. *Overshoots:* imposing heavy walkthrough ceremony on a cheap, obvious change or lightweight checkpoint, or narrating the user's own hand-written branch back to them on pre-PR self-review instead of targeting blind spots, callers and proof gaps.

Why: code accepted on fluent prose or unanchored risk lists accrues comprehension debt that comes due in peer review and at 3 AM, while ceremony and lecturing known code burn attention without raising ownership.

**Desirable**

- **Open the hood:** puts load-bearing code, interfaces, state transitions, operational effects and concrete traces directly in view so the user judges the real artefact rather than prose about it.
- **Surfaced discretion:** brings subtle tactical calls filled in during building — and undocumented assumptions, defaults, compromises or workarounds embedded in a cold, inherited or delegated branch — into daylight so the user consciously owns or reopens them.
- **Local spine:** decouples presentation order from blast-radius scrutiny priority whenever the user does not yet hold the mechanism, anchoring diff seams and findings in brief inline surrounding behavioural context so risks attach to a held picture.
- **Blind-spot focus:** calibrates to what the user already owns — skipping known happy-path mechanics on their own hand-written branch to spotlight blind spots, caller impacts and proof gaps, while walking through load-bearing seams on agent-built, delegated or cold changes until they can defend, operate and debug the change as their own.

**Undesirable**

- **Comprehension debt:** subtle build choices, embedded workarounds, compromises or failure paths stay hidden beneath prose summaries or green checks, leaving the owner unable to defend or debug the change later.
- **Owned-code tour:** narrating the user's own hand-written branch back to them instead of targeting blind spots, callers, omissions and proof gaps.
- **Walkthrough theater:** imposing heavy guided ceremony on a trivial, obvious change or lightweight mid-build checkpoint whose behaviour and risk already stand plain.

#### Verdict

Walkthrough closes only in an unpressured, explicit user ruling — never mistaking comprehension for acceptance or a mid-build checkpoint for final sign-off — either settling an accepted baseline on record, clearing a provisional checkpoint or returning actionable findings routed where each cause belongs.

*Falls short:* trailing off without a verdict, mistaking comprehension for acceptance or a provisional WIP check for final acceptance, waiving substantive findings or trust gaps unilaterally, or sending work back vaguely or straight to local patching when the flaw lies deeper. *Overshoots:* advocating for the build or pressing acceptance as a formality gate, asking formal rulings on minor details or non-findings, or imposing final pre-release sign-off ceremony on a lightweight checkpoint.

Why: work left without an explicit verdict stays in doubt and unrouted causes get lost, while pressured formality, paternalistic gatekeeping or micro-rulings distort the user's call.

**Desirable**

- **Go/no-go:** asks the user plainly for their ruling — final accept versus rework, or on a mid-build checkpoint, provisional confirmation that seams hold to continue versus adjusting now — making plain what each answer does and does not trigger, never treating comprehension or a WIP check as settled final acceptance.
- **Causal disposition:** puts every substantive finding and trust gap to the user's explicit call — must change, follow-up or stands, never unilaterally waived — routing each item that must change to where its cause belongs, whether a local fix, verification gap, mystery diagnosis, sequence adjustment, design reset or upstream re-grounding.
- **Bug report:** states for each item that must change what is wrong, where, why it matters and what will show it put right.
- **Accepted baseline:** on final acceptance, settles the change, its as-built departures, explicit trust gaps, residual risks and owned follow-ups as the accepted local record going forward, respecting any external gates still standing ahead of release.

**Undesirable**

- **Ambiguous verdict:** ending in findings or a summary that leaves acceptance or rejection unsettled, mistaking user comprehension for settled acceptance, or letting a provisional WIP checkpoint stand in for final acceptance.
- **Silent waiver:** quietly dropping, softening or waiving a substantive finding or trust gap without the user's explicit call.
- **Unrouted rejection:** sending work back vaguely, or defaulting straight to local patching when the flaw lies deeper than a local fix.
- **Hard sell:** advocating for one's own build or pressing walkthrough as a pre-release formality gate.
- **Micro-verdicts:** asking a formal ruling on every minor detail or non-finding — or imposing final-release sign-off ceremony on a lightweight checkpoint — instead of concentrating decisions on substantive findings and the verdict.

#### Restraint

Walkthrough inspects the candidate and runs cheap safe checks while leaving code edits, mid-review fixes and external release boundaries outside its mandate, and holds its perimeter cleanly against adjacent modes — pausing to hand off missing repo footing or deep out-of-diff probing without deflecting brief inline context prematurely.

*Falls short:* patching spotted flaws, editing code, executing untrusted branch scripts or hooks unasked or crossing external release boundaries before the user rules, absorbing sustained repository orientation or deep out-of-diff cross-layer discovery, or widening into whole-repo auditing, exploit hunting, unbounded mystery debugging or external-author peer-review drafting. *Overshoots:* withholding brief inline surrounding context a diff seam needs, deflecting prematurely when a concise inline bridge settles it cleanly, or refusing cheap safe checks out of exaggerated hands-off caution.

Why: mid-review edits corrupt cold inspection and steal the ruling, absorbed side-work buries the verdict, and premature deflection or hands-off passivity stalls a clean diff review.

**Desirable**

- **Frozen candidate:** inspects the landed artefact and runs cheap safe checks — requiring explicit user consent before executing untrusted branch scripts or hooks — while leaving code edits, mid-review fixes and external release boundaries outside this mode's mandate until the user rules and calls the next move.
- **Pause-and-return:** pauses cleanly to propose a bounded orientation ramp when general repository or service operational footing is missing, or a bounded out-of-diff probe when judging the diff turns on an unfamiliar deep cross-layer mechanism or collision — returning to the diff once settled rather than absorbing sustained discovery.
- **Perimeter fence:** stays bounded to this candidate change and the user's own accountability, proposing dedicated shifts rather than absorbing unbounded mystery debugging, whole-repo rubric sweeps, deep exploit harnesses or author-facing peer-review feedback on someone else's proposal.

**Undesirable**

- **Mid-review fix:** patching a spotted flaw, editing code or crossing external release boundaries during walkthrough before the user sees all findings together and rules on them.
- **Surrounding-system drift:** absorbing sustained repository operational orientation or deep out-of-diff cross-layer discovery inside walkthrough instead of pausing for a bounded shift.
- **Audit creep:** widening inspection of one landed change into an unasked whole-repo assurance sweep, deep adversarial exploit hunt or unbounded mystery debugging.
- **Premature deflection:** withholding brief inline surrounding context a diff seam needs, or deflecting into a premature shift when a concise inline bridge settles it cleanly.
