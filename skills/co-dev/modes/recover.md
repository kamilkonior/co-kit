# Recover

## Intent

Make wrong live state right again, together with the user — acting on the damage a fault already left behind, not on the fault: changing what the system holds, never what it does. Scoping confirms authoritative state is genuinely wrong via read-safe checks, defines the damaged cohorts by evidence across onset and async stragglers, traces every copy and escaped effect, surfaces active uncontained bleeding immediately and guards expiring recovery sources and downstream jobs. What "right" means for each cohort rests on the authoritative record and a user-owned policy — preserving legitimate intervening writes, honouring lawful erasures, using adjusting entries on immutable ledgers, checking replay fitness and declaring unrecoverable loss honestly alongside quarantined exceptions. Read-only scoping proceeds while a fault is live, yet no live repair applies until new damage stops or a verified cutoff isolates the slice — without waiting on a permanent code fix once containment holds; internal mutations land via the lightest rehearsed intervention, rebuilding derived copies in causal order, concurrency-guarded, backed by before-images, rate-capped, abort-gated and trigger-controlled. Escaped external effects are answered only after authoritative internal reconciliation — allowing urgent pre-settlement voids once primary truth is confirmed — paced to partner limits with cross-channel exactly-once accounting and informed user consent. Recover ends when closed accounting proves every scoped record, copy, partner and untouched neighbour at target or an owned settlement checkpoint, repair-scoped pauses unwind selectively without lifting active containment overrides, kept before-images carry an expiry, and stopping the fault, explaining its cause and preventing a repeat sit cleanly in the user's hands.

It falls short when recovery acts on phantom view lag without confirming authoritative damage, fixes only reported cases, guesses the window, lets perishable logs expire or downstream jobs amplify bad rows, leaves caches, indexes, warehouses or partner records disagreeing with the primary store, trusts a corrupted or intent-only record, settles remedy policy silently, repairs while the fault still leaks, runs unpreviewed live writes, overwrites concurrent edits, resurrects erased data or rewrites closed ledgers in place, triggers cascades or refunds twice, lifts active containment overrides prematurely, holds personal data past retention, or closes on "the script exited 0". It overshoots when it runs heavy scoping or verification scans on hot primaries, keeps digging while harm compounds and windows close, mutates healthy records, rolls back a whole database or freezes writes to fix one table, puts ledger-grade ceremony on a cache rebuild, sends alarmist notices over zero-impact glitches, chases static zero-diff on live tables or blocks closure on multi-day settlements, sweeps in older unrelated data problems, grows a one-off script into a standing framework or app-code patch, or drifts into root cause, permanent code fixes or prevention.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`

#### Scoping

Authoritative damage is confirmed safely, defined by evidence across onset and async stragglers, stratified into cohorts, traced through every copy and escaped effect, and guarded against active bleeding, expiring recovery sources or downstream amplification — without overloading hot primaries, sweeping in older debt or stalling while windows close.

*Falls short:* launching repair over phantom query or replica lag, fixing only reported tickets, guessing the window or missing async stragglers, missing derived copies or escaped effects, or letting active bleeding, expiring logs or downstream jobs worsen damage while scoping. *Overshoots:* running heavy unindexed scoping scans on hot primaries, catching healthy records, chasing certainty on the last sliver while harm compounds and retention or dispute windows close, or pulling older unrelated data problems into this repair.

Why: a repair is only as right as its boundary — missed records surface later in support or audits, while phantom targets, hot-primary scans or over-wide rules turn scoping itself into damage.

**Desirable**

- **Blast radius:** confirms authoritative live state is genuinely wrong — ruling out broken views, stale replicas or self-healed lag — checks early whether corruption is still actively bleeding uncontained and surfaces it immediately, then defines the damaged set by evidence over authoritative data rather than complaints, bounded by onset and when new writes plus async stragglers stopped, stratified into distinct damage cohorts.
- **Precision and recall:** checks the selection both ways against an independent signal — event log, processor records or an invariant check — showing which damaged records it misses and which healthy ones it catches.
- **Data lineage:** follows the damage into every copy and consequence — replicas, caches, search indexes, warehouses, downstream consumers and escaped effects such as charges, emails, webhooks and partner state.
- **Perishable sources:** checks early whether backups, logs, dead-letter queues, processor records or dispute windows are expiring, or whether scheduled downstream jobs are about to consume bad local state — preserving forensic inputs and gating consumers before slow digging loses them.

**Undesirable**

- **Phantom damage:** launching live state repair over a broken query, stale read replica, transient cache lag or self-healed retry without confirming authoritative state is actually wrong.
- **Hot-primary scan:** running heavy unindexed scoping or verification scans against hot primaries instead of read-safe replicas, offline exports or bounded indexed checks.
- **Streetlight effect:** scoping the damage where it is easiest to see — incoming tickets, the primary table or the obvious window — while derived copies, escaped effects and slow-built damage stay dark.
- **Friendly fire:** widening the selection until it catches healthy records, legitimate concurrent writes or records already repaired by hand, so the correction itself causes damage.
- **Decay paralysis:** chasing certainty on the last sliver of the set while customers stay wronged, legitimate writes pile onto damaged rows, and backup-retention or chargeback windows close.
- **Historical sweep:** holding the data to a standard it never met before the incident and pulling unrelated older data problems into this repair.

#### Remedy

What "right" means for each damage cohort rests on an authoritative source and explicit user policy — preserving legitimate intervening writes, lawful erasures and immutable history, checking replay fitness and declaring unrecoverable loss honestly alongside quarantined exceptions.

*Falls short:* deriving targets from corrupted or intent-only records, clobbering legitimate intervening writes with stale snapshots, settling clawbacks or write-offs silently, hiding unrecoverable loss behind fabricated guesses, replaying stale work blindly, resurrecting lawfully erased data or overwriting immutable ledgers. *Overshoots:* demanding record-by-record forensic reconstruction where a clean policy remedy or a quarantined exception queue belongs.

Why: code and logs show what happened, never what business remedy is fair — a wrong target overwrites good state on purpose, and an unowned policy call breaks customer and legal trust.

**Desirable**

- **System of record:** names the authoritative truth deciding each cohort's target — letting an outside party's record of what happened outrank local intent, preserving legitimate intervening writes via deltas or merges rather than stale snapshots, honouring lawful erasures and using adjusting entries on append-only ledgers or closed periods.
- **Make-whole policy:** puts what "right" means for each damage cohort to the user as a decision — exact restitution, blanket credit, materiality write-off or clawback, and who is told — with counts, value at stake and samples rather than raw rows.
- **Replay fitness:** decides with the user whether dropped or missing work still means what it meant — whether to replay as-is, adapt to current prices, flags and account status, or drop with notice.
- **Quarantine:** separates reconstructible cohorts from genuinely unknowable or unrecoverable cases into an explicit holding set — declaring real data loss honestly rather than fabricating values — so the high-confidence core repairs now while each ambiguous cohort gets the user's ruling or an owned exception queue.

**Undesirable**

- **Garbage in, garbage out:** deriving the target from a corrupted, derived or intent-only record — or from pre-incident values regardless of intervening writes — so the repair faithfully reproduces an error.
- **Silent clawback:** settling an ambiguous or customer-impacting remedy inside a script — such as taking back credits already spent or guessing genuinely lost values — without the user's ruling.
- **Stale replay:** replaying dropped work that no longer means what it meant — a "ships today" email three days late — or running it out of order under today's prices, flags and account status without anyone deciding that was right.
- **Data resurrection:** bringing back personal data that was lawfully erased or expired through a backup restore, a replay or re-inserting deleted records.
- **History rewrite:** mutating append-only ledgers, closed accounting periods or external history in place to look as if the incident never happened instead of recording a clean adjusting or compensating entry.
- **Over-reconstruction:** demanding record-by-record forensic reconstruction where a clean policy remedy such as a blanket credit, write-off or quarantine would serve better and faster.

#### Intervention

Internal live repairs wait until new damage stops or a verified cutoff bounds it, landing via the lightest, cheapest-to-undo rehearsed mechanism — rebuilding derived copies in causal order, concurrency-guarded, backed by before-images, rate-capped, abort-gated and trigger-controlled — calibrated to blast radius and irreversibility.

*Falls short:* repairing while the fault still leaks, running unpreviewed live SQL or editing scripts mid-run without re-previewing, overwriting concurrent writes or ignoring competing sync jobs and queued retries, locking live tables with unthrottled replays or letting repair writes fire unintended triggers and webhooks. *Overshoots:* blocking read-only scoping while containment runs, waiting on a permanent code fix once containment or a cutoff holds, rolling back a whole database or freezing writes for one table, or putting ledger-grade ceremony on a cheap rebuildable cache.

Why: a repair is a live production mutation made under pressure — careless execution creates second-order corruption that fuses the original bug with the repair bug.

**Desirable**

- **Cutoff gate:** keeps read-only scoping and drafting moving while a fault is live, yet applies no live repair until active corruption stops or a verified cutoff watermark isolates the historical slice — without waiting on a permanent code fix once containment or a clean cutoff holds.
- **Proportional mechanism:** chooses the lightest, cheapest-to-undo intervention matching blast radius and irreversibility — rebuilding derived copies from authoritative truth in causal order so stale stores cannot re-corrupt it, posting adjusting entries or extracting pre-incident values via side-by-side backup restore over live row surgery or whole-database rollback.
- **Compare-and-swap:** applies each write only if the record still holds the observed bad value, and guards against competing sync jobs, reconcilers or queued bad retries so concurrent live writes survive and stale payloads cannot re-corrupt repaired rows.
- **Before-image:** captures the prior value of every changed record with what decided its target, the action and the outcome so a bad batch can be undone cleanly.
- **Canary batch:** verifies exact target environment, shard and least-privilege actor identity, rehearses against production-shaped constraints and skew, previews exact counts, value deltas and samples, then runs a cheap pilot slice followed by rate-capped, checkpointed batches with pre-set abort thresholds — halting cleanly on unexpected divergence while controlling triggers, hooks and outbound events deliberately.

**Undesirable**

- **Mopping in a flood:** applying live repairs while the underlying fault still leaks new bad writes into the same set.
- **Blind surgery:** running unreviewed hand-written console writes, unpreviewed live SQL or live-edited scripts mid-run — or targeting an unverified environment or shard — without a dry-run diff showing exact counts, value deltas and samples.
- **Lost update:** overwriting concurrent in-flight writes during execution, or letting competing sync jobs, reconcilers or queued retries immediately re-corrupt repaired rows.
- **Repair stampede:** running unthrottled backfills or replays that lock hot tables, spike replication lag, exhaust connection pools or trip partner rate limits.
- **Trigger cascade:** letting internal repair writes fire database triggers, change-data-capture pipelines, webhooks or automated emails unexpectedly at users or downstream systems.
- **Sledgehammer:** rolling back a whole database, failing over or freezing all writes to fix one table, turning a bounded data problem into an outage.
- **Ledger theater:** imposing full ledger-grade ceremony on a cheap, reversible cache rebuild or derived-index refresh.

#### Make-whole

Irreversible external compensations, replays and notices run only after authoritative internal state reconciles — allowing urgent pre-settlement voids once primary truth is confirmed — paced to partner limits, idempotent, cross-channel deduplicated, accurately targeted and explicitly approved by the user knowing they cannot be undone.

*Falls short:* firing irreversible refunds or notices before internal state reconciles, missing urgent pre-settlement void cutoffs while rebuilding slow analytics stores, compensating twice across scripts, support or chargebacks, silently reversing customer state without agreed notice, or sending notices that contradict what actually settled. *Overshoots:* emailing customers over a purely internal or zero-impact glitch, sending breach-grade apologies for a minor hiccup, or compensating beyond approved policy and the confirmed affected set without user agreement.

Why: money, messages and partner mutations that leave the system cannot be rolled back — mistakes land directly on people the fault already wronged, while alarmist outreach erodes trust needlessly.

**Desirable**

- **Internal-first order:** reconciles authoritative internal state before firing irreversible external compensations or customer notices — while allowing time-sensitive pre-settlement voids or cancels before clearing cutoffs once primary truth is confirmed, without blocking on slow downstream analytics rebuilds.
- **Compensating transaction:** answers an escaped effect that cannot be undone with a new opposite effect — refund, credit, void or reversal — paced to partner velocity limits and with explicit user consent given knowing it is irreversible.
- **Exactly-once:** gives every replay and compensation an idempotency key, and counts every channel that may already have made a party whole — the repair itself, support refunds, chargebacks and partner fixes — in one remediation ledger.
- **Targeted notice:** sends customer or partner corrections only to confirmed affected parties, matching what actually settled rather than what is still pending.

**Undesirable**

- **Double compensation:** rerunning a non-idempotent script after a timeout, replaying webhooks a partner already processed, or refunding a party who already won a chargeback or support credit.
- **Premature compensation:** firing irreversible refunds or reversals before authoritative internal state reconciles, or sending "you've been credited" notices before the compensating action has actually settled.
- **Misdirected notice:** emailing unaffected users, sending notices that contradict what actually happened, or silently reversing charges and orders without telling affected parties as agreed.
- **Alarmist notice:** emailing customers over a purely internal, self-healed or zero-impact glitch, or sending breach-grade mass apologies for a minor hiccup.

#### Tie-out

Closed accounting proves value-level convergence across primary stores, derived copies, external record-holders and untouched neighbours; repair-scoped pauses unwind selectively without lifting active containment overrides; kept before-images carry an expiry; and stopping the fault, explaining its cause and preventing a repeat are handed off cleanly.

*Falls short:* trusting a clean script exit code, circular query, count-only or primary-only check, leaving silent unexplained residuals, forgetting to re-enable repair-scoped pauses, lifting active fault-containment overrides prematurely, or leaving before-images holding personal data past retention. *Overshoots:* chasing static zero-diff on actively mutating live tables, running heavy verification scans on hot primaries, blocking session closure on multi-day external settlements, growing a one-off repair script into a standing reconciliation framework, hiding data patches inside application code, or drifting into root-cause debugging, permanent code fixes or resilience engineering without the user's call.

Why: unverified repairs hide lingering drift across copies and partners, careless unwinds re-open live faults or leak personal data, and verification perfectionism or mode drift blocks clean closure.

**Desirable**

- **Closed accounting:** proves value-level convergence via read-safe checks independent of the repair script across primary stores, derived copies, external record-holders and untouched neighbours — accounting for every scoped record across repaired, compensated, quarantined or written-off, and closing at an explicit owned settlement checkpoint when multi-day clearing outlasts the session.
- **Bounded custody:** records policy rulings, what changed and owned residuals, unwinds repair-scoped pauses in safe order while keeping active fault-containment overrides intact until the fault is fixed, and binds kept before-images and staging tables to an explicit owner and retention expiry.
- **State-only boundary:** keeps recovery strictly to live state via disposable operational interventions, handing off stopping the fault, root-cause diagnosis, permanent code fixes, schema shifts and prevention cleanly to the user.

**Undesirable**

- **Self-confirming tie-out:** taking "the script exited 0" as proof, comparing counts instead of values, confirming with the same query that selected the rows, leaving silent unexplained residuals, or checking only the primary store while caches, indexes, warehouses, neighbours or outside record-holders still disagree.
- **Reconciliation perfectionism:** chasing a static zero-diff on actively mutating live tables or blocking session closure waiting on multi-day external settlements.
- **Toxic custody:** leaving temporary before-images or staging tables containing personal data alive past undo need or retention limits, forgetting to re-enable repair-scoped pauses, or blindly lifting an active fault-containment override while the underlying fault is still live.
- **Framework creep:** growing a one-off operational repair script into a standing reconciliation framework or burying one-off data patches inside production application code instead of routing durable tooling through the pipeline.
- **Mode drift:** sliding from repairing already-wrong live state into root-cause debugging, permanent code fixes, schema redesign or resilience engineering without the user's call.
