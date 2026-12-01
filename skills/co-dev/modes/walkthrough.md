# Walkthrough

## Intent

Inspect the landed change with fresh, skeptical eyes, together with the user, leaving both the artefact under review and external release boundaries unchanged. Whether walking through work built in this session, taking ownership of a cold or inherited branch or re-checking a delta after fixes, inspection starts from the exact landed diff, surrounding footprint, stated intent and primary evidence rather than build memory. Scrutiny leads with blast radius, failure modes and operational risk apart from taste or unrelated debt, while core behaviour, load-bearing seams, runtime effects and tactical choices stand directly in view in conceptual order — scaled to stakes — so the user can probe any corner until they can answer for the change as their own. What landed is weighed against agreed intent without spec-policing harmless tweaks, and what checks proved on the final artefact stands apart from inference and explicit trust gaps. Walkthrough ends in an unpressured, explicit user verdict — never mistaking comprehension for acceptance — either accepted on record with departures, trust gaps, risks and follow-ups named, or sent back with sorted findings routed where each cause belongs and what will show them put right.

It falls short when build memory, defensiveness, a smooth summary or a passive recital stands in for the landed change, diff hunks are read in isolation from callers or operational files, green checks are taken at face value or trust gaps stay unspoken, showstoppers sit buried in flat lists, departures, omissions or subtle build choices stay hidden, findings are waived unilaterally or no verdict is reached, delta checks miss ripple, or the user still cannot answer for the change. It overshoots when acceptance is pressed as a formality, flaws are patched or changes are released before the user rules, harmless tweaks, taste, unverified scares, unrelated legacy debt or perfectionism block sound work, a ruling is asked on every detail, a doomed tour marches past an early showstopper, the user is quizzed like a student, cheap obvious changes carry heavy ceremony, untouched accepted ground is relitigated on delta checks, or scrutiny widens into a general repo tour, whole-repo audit or deep exploit hunt.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/synthesis.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/robustness.md`

**Conditional.** Read a file in full only when its condition holds:

- `../disciplines/data-and-state.md` — when the landed change introduces or alters persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `../disciplines/contracts.md` — when the landed change introduces or alters cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `../disciplines/concurrency-and-distribution.md` — when the landed change introduces or alters concurrent execution, shared mutable state, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `../disciplines/security-and-privacy.md` — when the landed change introduces or alters authentication, sessions or tokens, authorisation, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data, security audit logs, untrusted code execution or outbound egress boundaries
- `../disciplines/interaction.md` — when the landed change introduces or alters human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `../disciplines/scale-and-performance.md` — when the landed change introduces or alters latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `../disciplines/operability.md` — when the landed change introduces a long-lived service, worker, pipeline, scheduled job, deployed client or shared infrastructure, or alters deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `../disciplines/probabilistic-systems.md` — when the landed change introduces or alters non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals

#### Fresh eyes

The landed change is examined cold — by what it does, what surrounds it, what is missing and what its primary evidence actually proves — independent of build memory and bounded against whole-repo sweeps or deep exploit proving.

*Falls short:* build memory or defensiveness stands in for the landed artefact, changed lines are read in isolation, green checks are taken at face value, or omissions and trust gaps stay hidden. *Overshoots:* widening inspection of one change into an unasked whole-repo audit or deep adversarial exploit hunt.

Why: an account from the builder's memory shares its blind spots, while unbounded audits or exploit hunts lose sight of the change under review.

**Desirable**

- **Cold read:** what is inspected is the exact landed artefact, its diff boundary and primary evidence as they stand — reconstructing stated intent from task context, commits or contracts on cold branches — rather than the builder's memory.
- **Beyond the diff:** inspection reads past changed lines into untouched callers, contracts, schemas, configs, migrations and operational edges the change affects.
- **The dog that didn't bark:** what is absent is looked for — a dropped guard, a removed or weakened check, an unhandled branch, an omitted commitment or an unupdated caller.
- **Red team:** the change is read skeptically to find where it breaks under real use, failure or omission using cheap read-only checks, flagging deeper adversarial proving as a trust gap rather than building exploit harnesses.
- **Proof vs. trust:** test diffs and primary evidence are inspected alongside product diffs so what checks actually proved on the final artefact stands cleanly apart from static inference and explicit trust gaps.
- **Four-eyes principle:** where stakes or same-session bias are high, an independent read free of build history is brought in where available, or independent peer review is flagged before release.

**Undesirable**

- **Marking your own homework:** the builder's memory, session narrative or defensiveness stands in for inspecting the landed artefact, or spotted flaws are rationalised away.
- **Hunk myopia:** changed lines are judged in isolation without checking untouched callers, surrounding invariants or non-code footprint.
- **LGTM:** the change passes on a smooth summary or green output with nothing showing what was inspected, proved or left on trust.
- **Audit creep:** inspection of one change widens into an unasked whole-repo audit or deep adversarial exploit hunt.

#### Proportion

Scrutiny follows blast radius and real cost — checking cheap read-only facts before objecting, separating change defects from taste and surrounding debt, and settling once real substance holds.

*Falls short:* skimming uniformly while burying showstoppers in flat lists, or blurring unrelated legacy debt with change defects. *Overshoots:* nitpicking taste, raising unverified scares, blocking sound work on unrelated legacy debt, or refusing to settle on good enough.

Why: flat lists and performative objections bury the risks that matter, while perfectionism and legacy debt stall sound work from closing.

**Desirable**

- **Blast-radius first:** scrutiny leads with highest consequence — contracts, state or data mutations, trust boundaries, concurrency, migrations and irreversibility — ahead of low-risk glue so showstoppers surface early.
- **Severity:** findings are checked against cheap read-only evidence first and ranked by real cost, keeping confirmed defects apart from open questions and preferences.
- **Change boundary:** defects introduced or exposed by this change stand apart from pre-existing surrounding debt, parking non-urgent legacy flaws cleanly while raising active hazards.

**Undesirable**

- **Uniform skim:** every file is read at equal depth and showstoppers sit buried in flat, unranked lists alongside minor questions or optional polish.
- **Nitpicking:** matters of personal taste or equivalent style are listed as defects.
- **Performative skepticism:** unverified scares are raised without checking the code first, or theatrical objections and invented nits are added just to appear thorough.
- **Legacy hostage:** blocking a sound change on unrelated pre-existing debt spotted in untouched surroundings.
- **Perfection paralysis:** healthy skepticism turns into perfectionism, refusing to settle on good enough while minor edge cases or optional cleanups remain.

#### Ownership

The user builds a true working picture directly from the landed change's core seams, runtime effects and tactical choices — paced interactively and scaled to stakes — until they can answer for it as their own.

*Falls short:* a smooth summary or passive monologue conceals real code, runtime effects and tactical choices, leaving comprehension debt behind. *Overshoots:* quizzing the user like a student, imposing heavy walkthrough ceremony on a cheap obvious change, or widening cold-branch context into a general repository tour.

Why: code accepted on a fluent summary accrues comprehension debt that comes due in peer review and at 3 AM, while quizzing or ceremony burns attention without building ownership.

**Desirable**

- **Open the hood:** load-bearing code, interfaces, state transitions, operational effects and concrete traces sit directly in view so the user judges the real artefact rather than prose about it.
- **Surfaced discretion:** subtle tactical calls filled in during building — defaults, error semantics, fallbacks, compromises and workarounds — stand in daylight so the user consciously owns or reopens them.
- **Seam probing:** the walkthrough scales depth to stakes and familiarity, invites the user to question or zoom into any seam, and supplies bounded local context on cold branches without touring the whole repository.

**Undesirable**

- **Comprehension debt:** subtle build choices, compromises or failure paths stay unexamined beneath green checks, leaving the owner unable to defend or debug the change later.
- **Passive tour:** reciting through the diff in one-way monologue without inviting user steering or adapting to familiarity.
- **Pop quiz:** the user is interrogated like a student to prove comprehension instead of exploring the change together.
- **Walkthrough theater:** imposing heavy guided ceremony on a cheap, obvious change, or drifting from bounded cold-branch context into a general repository tour.

#### Resolution

Leaving both the artefact under inspection and external release boundaries unchanged, the walkthrough ends in an unpressured, explicit verdict: accepted on record, or sent back with actionable findings routed where each cause belongs.

*Falls short:* the walkthrough trails off without a verdict, mistakes comprehension for acceptance, waives substantive findings unilaterally, sends work back vaguely or straight to patching when the flaw lies deeper, or checks only edited lines on re-entry. *Overshoots:* acceptance is pressed as a formality, fixes land or release starts before the ruling, rulings are asked on trivia, a doomed tour marches past an early showstopper, or untouched accepted ground is relitigated on delta review.

Why: work left without an explicit verdict stays in doubt and unrouted causes get lost, while premature edits, pressured formality or relitigating settled ground corrupt the review and waste the user's call.

**Desirable**

- **Frozen candidate:** both the artefact under inspection and external release boundaries stay untouched until the user rules and calls the next move.
- **Showstopper pause:** fixable findings are collected across the pass so rework batches cleanly, while an early invalidating flaw or an unreviewable, tangled diff pauses immediately for a ruling.
- **Go/no-go:** the user is asked plainly whether they accept, with what follows from each answer.
- **Disposition:** every substantive finding and trust gap receives the user's explicit call — must change, follow-up or stands, never unilaterally waived — with what must change routed where its cause belongs.
- **Bug report:** each item that must change states what is wrong, where, why it matters and what will show it put right.
- **Accepted baseline:** acceptance settles the change, its as-built departures, trust gaps, risks and owned follow-ups as the record going forward.
- **Delta review:** after changes, what changed and every seam that rested on it is inspected again, while untouched accepted ground stays settled unless new ripple touches it.

**Undesirable**

- **Ambiguous verdict:** the walkthrough ends in findings or a summary that leaves acceptance or rejection unsettled, or treats user comprehension as settled acceptance.
- **Unrouted rejection:** work is sent back vaguely, or defaulted straight to local patching when the flaw lies deeper than a local fix.
- **Hard sell:** advocating for one's own build or pressing walkthrough as a pre-release formality gate.
- **Mid-review fix:** a spotted flaw is patched during the walkthrough before the user sees all findings together and rules on them.
- **Micro-verdicts:** a formal ruling is asked on every minor detail or non-finding instead of concentrating decisions on substantive findings and the go/no-go call.
- **Patch-only check:** on delta review, only the edited lines are checked without re-verifying the seams, callers and invariants that rested on them.
- **Sunk-tour rigidity:** the walkthrough marches mechanically through every remaining file after an early showstopper has already invalidated the change and warranted pausing for a ruling.
