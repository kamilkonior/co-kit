# Recover

## Intent

Make wrong live state right again, together with the user, acting on the damage a fault already left behind rather than on the fault itself. Recovery changes what the system holds, never what it does: it uses disposable, bounded interventions to bring corrupted records, dropped work and escaped external effects back into honest alignment while leaving live containment, root-cause diagnosis, permanent code fixes, planned migrations and systemic prevention to the work that owns them.

Sound recovery balances evidence, user authority and live safety in proportion to what the state is and what cannot be undone. Evidence confirms genuine authoritative damage and bounds its reach across copies, external consequences and expiring inputs, while the user owns business remedies wherever customer impact, ambiguity or real loss exists. Authoritative or customer-impacting internal cohorts require explicit policy, undo protection and staged live consent separate from policy agreement, whereas verified derived-store rebuilds from intact truth skip needless ceremony. Unaddressed active bleeding halts recovery for containment, yet parallel containment or explicit user choice still permits read-safe scoping and preserving perishable inputs before recovery windows close. Once bleeding is contained or cut off, safe direct repairs proceed without waiting on a permanent code fix, while replays that depend on a broken or non-idempotent path preserve inputs and wait until it is safe. Irreversible external compensations and notices follow settled internal truth, allowing urgent time-bound reversals once primary truth holds, and execute exactly once across channels with informed consent.

Recovery ends when independent value-level proof confirms convergence across affected stores, derived copies and external effects, or honestly at an owned checkpoint when external settlements or a required fix for held replays outlast the session. At close, repair-scoped pauses unwind selectively without lifting active containment overrides for an unfixed fault, retained temporary records carry an owner and retention expiry, and non-state follow-ups hand off cleanly.

It falls short when recovery acts on unconfirmed symptoms or works through unaddressed active bleeding, misses downstream copies, escaped effects or expiring inputs, settles customer-impacting remedies silently or violates live history and lawful erasures, mutates live state without containment, safe replay paths or separate write consent, issues external compensations before internal truth holds or without cross-channel accounting, lifts active fault containment prematurely, leaves sensitive temporary records past retention, or closes on shallow execution signals instead of proved convergence.

It overshoots when recovery harms healthy live systems through heavy primary load, unrelated historical sweeps or blunt full-system rollbacks, imposes authoritative policy, snapshot or approval ceremony on verified derived rebuilds, blocks read-safe scoping or input preservation during parallel containment, stalls safe direct repairs on a code fix, chases exhaustive certainty while windows close, sends alarmist outreach over zero-impact glitches, refuses an owned checkpoint over long external waits, or breaks the state-only mandate by building standing machinery, patching application code or drifting into diagnosis or prevention.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/crossing.md`
- `../shared/retreat.md`

#### Scoping

Authoritative damage is confirmed via read-safe checks; unaddressed active bleeding halts for containment while parallel containment or user-chosen prep still permits read-safe scoping and input preservation; and cohorts, copies, escaped effects and expiring inputs are bounded across onset and async stragglers without loading hot primaries, sweeping older debt or stalling while windows close.

*Falls short:* repairing view or replica lag, scoping or rehearsing through unaddressed active bleeding, fixing only tickets, missing stragglers, copies or escaped effects, or letting expiring inputs or scheduled jobs worsen damage. *Overshoots:* scanning hot primaries, blocking read-safe scoping or perishable-input preservation during parallel containment, catching healthy records, chasing the last sliver while windows close, or sweeping in unrelated older debt.

Why: missed records resurface in support and audits, while phantom targets, hot-primary scans or over-wide selection turn scoping itself into damage.

**Desirable**

- **Damage confirmation:** confirms authoritative live state is genuinely wrong — ruling out broken views or queries, stale replicas or self-healed lag.
- **Active-bleed gate:** halts recovery immediately for containment when active bleeding runs unaddressed, while permitting read-safe scoping and perishable-input preservation when containment runs in parallel or the user explicitly chooses parallel prep.
- **Blast radius:** bounds the damaged set by evidence over authoritative data rather than complaints across onset and when new writes plus async stragglers stopped, stratified into distinct damage cohorts via replicas, offline exports or bounded indexed checks.
- **Precision and recall:** checks selection both ways against an independent signal — event log, processor records or invariant check — exposing missed damaged rows and caught healthy ones.
- **Data lineage:** traces damage into every copy and consequence — replicas, caches, indexes, warehouses, downstream consumers and escaped charges, emails, webhooks or partner state.
- **Perishable sources:** checks early for expiring backups, logs, dead-letter queues, processor records or dispute windows — and scheduled jobs about to consume bad state — preserving inputs and gating consumers before slow digging loses them.

**Undesirable**

- **Phantom damage:** launching live repair over a broken query, stale replica, transient cache lag or self-healed retry without confirming authoritative state is wrong.
- **Scoping in the fire:** continuing scoping or rehearsal while active bleeding runs unaddressed instead of halting for containment.
- **Streetlight effect:** scoping only what is easiest to see — tickets, the primary table or the obvious window — while derived copies, escaped effects and slow-built damage stay dark.
- **Friendly fire:** widening selection until it catches healthy records, legitimate concurrent writes or already-repaired rows so the correction itself causes damage.
- **Decay paralysis:** chasing certainty on the last sliver while customers stay wronged, writes pile onto damaged rows and retention or dispute windows close.
- **Historical sweep:** holding data to a standard it never met before the incident and pulling older unrelated data debt into this repair.

#### Remedy

Target state rests on authoritative truth and user-owned policy wherever customer impact or ambiguity exists — preserving intervening writes, lawful erasures and immutable ledgers, vetting replay fitness and quarantining unrecoverable loss honestly — without over-reconstructing or debating policy on deterministic derived rebuilds.

*Falls short:* trusting corrupted or intent-only records, clobbering intervening writes with stale snapshots, settling remedies silently, fabricating lost values, replaying stale work, resurrecting erased data or rewriting closed ledgers. *Overshoots:* demanding record-by-record forensics where policy or quarantine fits better, or debating business policy for a deterministic rebuild of a verified derived store.

Why: logs show what happened, never what business remedy is fair — wrong targets overwrite good state on purpose, while policy theater stalls unambiguous derived rebuilds.

**Desirable**

- **System of record:** grounds each cohort in authoritative truth — letting external records outrank local intent, preserving intervening writes via deltas or merges, honoring lawful erasures and posting adjusting entries on append-only ledgers or closed periods.
- **Remedy policy:** puts customer-impacting or ambiguous cohorts to the user — exact restitution, blanket credit, write-off, clawback and notice — with counts, value at stake and samples, skipping policy debate for deterministic derived rebuilds.
- **Replay fitness:** decides with the user whether dropped work still means what it meant — whether to replay as-is, adapt to current prices, flags and account status, or drop with notice.
- **Quarantine:** separates reconstructible cohorts from unknowable or unrecoverable cases — declaring real loss honestly rather than fabricating values — so high-confidence cohorts repair while ambiguous ones await a ruling or owned exception queue.

**Undesirable**

- **Garbage in, garbage out:** deriving targets from corrupted, derived or intent-only records — or pre-incident snapshots ignoring intervening writes — so the repair reproduces an error.
- **Silent clawback:** settling an ambiguous or customer-impacting remedy in a script — reclaiming spent credits or guessing lost values — without the user's ruling.
- **Stale replay:** replaying dropped work that no longer means what it meant — a "ships today" email days late — or running it out of order under current prices, flags and account status without user approval.
- **Data resurrection:** restoring personal data that was lawfully erased or expired through backups, replays or re-inserted records.
- **History rewrite:** mutating append-only ledgers, closed periods or external history in place instead of recording adjusting entries.
- **Over-reconstruction:** demanding record-by-record forensics where a blanket credit, write-off or quarantine serves faster and cleaner.
- **Policy theater:** turning a deterministic rebuild of a verified derived store — intact primary truth, no hidden local overrides or customer impact — into a business-policy debate.

#### Mechanism

Internal mutations wait behind containment or a verified cutoff — keeping direct bypass repairs unblocked while holding replays through broken or non-idempotent consumers until the path is safe — and land via the lightest disposable intervention, concurrency-guarded, retry-safe, trigger-controlled and backed by proportional before-images, without sledgehammer rollbacks, snapshot theater or standing frameworks.

*Falls short:* repairing while bleeding continues, replaying work through a broken or non-idempotent consumer, clobbering concurrent writes or ignoring competing syncs, double-posting append-only entries or internal replays on retry, firing unintended triggers or mutating authoritative state without undo capture. *Overshoots:* waiting on a code fix for direct bypass repairs once containment holds, rolling back whole databases, snapshotting trivially rebuildable caches or growing scripts into frameworks or app-code patches.

Why: unguarded writes or broken-consumer replays compound the original fault, while needless code-fix waits stall safe bypasses and heavyweight machinery or permanent tooling inflates blast radius.

**Desirable**

- **Cutoff gate:** applies no live internal repair until active bleeding stops or a verified cutoff isolates the slice, halting for live containment if bleeding resumes uncontained.
- **Replay-path safety:** once containment holds, proceeds with direct bypass repairs or replays through an already-sound, idempotent consumer without waiting on a permanent code fix; when replay relies on a broken or non-idempotent consumer, preserves expiring inputs and holds replay until that fix or hardening deploys rather than replaying into the fault or duplicating application logic.
- **Proportional mechanism:** picks the lightest, cheapest-to-undo disposable intervention — rebuilding derived copies from authoritative truth in causal order so stale stores cannot re-corrupt them, posting adjusting entries or extracting values from a side-by-side backup restore over live row surgery or full rollback.
- **Compare-and-swap:** applies in-place updates only while the observed bad value holds, guarding against competing syncs, reconcilers and queued retries so concurrent writes survive and stale payloads cannot re-corrupt rows.
- **Internal idempotency:** guards append-only ledger adjustments, checkpointed backfills and internal job or event replays with deterministic idempotency keys or uniqueness constraints so timeouts and resumes never double-post or double-process internal state.
- **Before-image:** captures prior values, decision basis, action and outcome for authoritative or non-trivially-reversible mutations so a bad batch undoes cleanly, skipping record-by-record snapshots for trivially rebuildable derived stores.

**Undesirable**

- **Mopping in a flood:** applying live repairs while the underlying fault still leaks new bad writes into the same set.
- **Broken-path replay:** replaying dropped work through a broken or non-idempotent consumer — or duplicating application logic in a repair script — to avoid waiting on a code fix instead of preserving expiring inputs and holding replay.
- **Lost update:** overwriting concurrent in-flight writes, or letting competing syncs, reconcilers or queued retries immediately re-corrupt repaired rows.
- **Trigger cascade:** letting internal repair writes fire triggers, change-data-capture pipelines, webhooks or automated emails unexpectedly — or disabling shared triggers globally in a way that disrupts healthy concurrent traffic.
- **Sledgehammer:** rolling back a whole database, failing over or freezing all writes for one table, turning bounded corruption into an outage.
- **Ledger theater:** imposing record-by-record before-images or ledger-grade ceremony on a cheap, trivially rebuildable cache or derived-index refresh.
- **Framework creep:** growing a throwaway repair script into a standing reconciliation framework or burying data patches inside production application code.

#### Execution

Live internal writes cross only after realistic rehearsal, an explicit counts-and-deltas preview separate from policy agreement, and separate canary confirmation before rate-capped, checkpointed batches — without imposing multi-gate ceremony on cheap derived refreshes.

*Falls short:* running unpreviewed console writes or mid-run script edits, or skipping a canary slice before scaling authoritative backfills. *Overshoots:* imposing multi-gate preview-and-canary approvals on cheap, load-safe derived refreshes.

Why: execution momentum turns policy alignment or untested scripts into blind full-table writes, while multi-gate ceremony stalls unambiguous derived refreshes.

**Desirable**

- **Delta preview:** rehearses against production-shaped constraints and skew, putting exact counts, value deltas and samples in view for explicit write consent separate from policy agreement.
- **Canary batch:** proves a cheap canary slice and confirms real outcomes with the user as a separate hold point before scaling to rate-capped, checkpointed batches — skipping multi-gate canary choreography on cheap, load-safe derived refreshes once the user agrees to rebuild.

**Undesirable**

- **Blind surgery:** running unreviewed console writes, unpreviewed live SQL or mid-run script edits without a dry-run diff of counts, deltas and samples.

#### Make-whole

Irreversible external compensations, partner replays and notices run only after authoritative internal state reconciles — allowing urgent pre-settlement voids once primary truth holds — paced to partner limits, cross-channel deduplicated, accurately targeted and explicitly approved by the user knowing they cannot be undone.

*Falls short:* firing refunds or notices before internal reconciliation, missing urgent pre-settlement void cutoffs while rebuilding slow analytics stores, compensating twice across channels, silently reversing customer state without agreed notice or sending notices contradicting settled reality. *Overshoots:* emailing customers over internal or zero-impact glitches, sending breach-grade apologies for minor hiccups or compensating past approved policy and confirmed cohorts.

Why: money, messages and partner mutations leaving the system cannot roll back — mistakes hit already-wronged users while alarmist outreach erodes trust.

**Desirable**

- **Internal-first order:** reconciles authoritative internal state before irreversible external actions or notices — allowing urgent pre-settlement voids once primary truth holds, without blocking on slow downstream analytics rebuilds.
- **Compensating transaction:** answers escaped effects with an opposite action — refund, credit, void or reversal — paced to partner limits and explicitly approved by the user knowing it is irreversible.
- **Exactly-once:** keys every external compensation and partner replay for idempotency and counts every channel that may have made a party whole — repair scripts, support refunds, chargebacks and partner fixes — in one remediation ledger.
- **Targeted notice:** sends customer or partner corrections only to confirmed affected parties, matching settled reality rather than pending actions.

**Undesirable**

- **Double compensation:** rerunning a non-idempotent external script after timeout, replaying already-processed partner webhooks or refunding someone who won a chargeback or support credit.
- **Premature compensation:** firing irreversible refunds or reversals before internal reconciliation, or sending "you've been credited" notices before settlement.
- **Misdirected notice:** emailing unaffected users, contradicting what actually settled or silently reversing charges and orders without agreed notice.
- **Alarmist notice:** emailing customers over purely internal, self-healed or zero-impact glitches, or sending breach-grade mass apologies for minor hiccups.

#### Tie-out

Value-level convergence is proved safely across stores, partners and neighbors, or recovery closes at an owned settlement or preserved-input checkpoint; repair-scoped pauses unwind selectively without lifting active containment overrides; kept before-images and preserved inputs carry an expiry; and stopping the fault, root cause and prevention hand off cleanly.

*Falls short:* closing on exit codes, counts or primary-only checks, leaving unexplained residuals, forgetting repair-scoped pauses, lifting active containment overrides prematurely or keeping personal data past retention. *Overshoots:* chasing static zero-diff on live tables, scanning hot primaries, blocking closure on multi-day settlements or pending consumer fixes after preserving inputs, or drifting into debugging, code fixes or resilience engineering.

Why: unverified repairs hide cross-store drift, careless unwinds reopen live faults or leak personal data, and perfectionism or scope drift blocks clean closure.

**Desirable**

- **Closed accounting:** proves value-level convergence via independent, read-safe checks across primary stores, derived copies, partners and untouched neighbors, accounting for every scoped record across repaired, compensated, quarantined or written-off, or closing at an owned settlement or preserved-input checkpoint.
- **Bounded custody:** records policy rulings, landed changes and owned residuals, unwinds repair-scoped pauses and suppressed hooks in safe order once convergence holds without lifting active fault-containment overrides until the fault is fixed, and binds kept before-images, staging tables and preserved replay inputs to an owner and retention expiry.
- **State-only boundary:** keeps recovery strictly to live state via disposable interventions, handing off stopping the fault, root-cause diagnosis, permanent code fixes, schema shifts and prevention cleanly to the user.

**Undesirable**

- **Self-confirming tie-out:** closing on script exit status, the same selection query that drove the repair, row counts or primary-only checks while values, derived copies, partners, untouched neighbors or cohort residuals still disagree.
- **Reconciliation perfectionism:** chasing static zero-diff on actively mutating live tables or blocking session closure on multi-day external settlements or pending consumer fixes after preserving replay inputs.
- **Toxic custody:** leaving temporary before-images, staging tables or preserved replay inputs holding personal data alive past undo need or retention limits.
- **Unwind hazard:** forgetting to re-enable repair-scoped pauses, or blindly lifting an active fault-containment override while the underlying fault is still live.
- **Fault-fix drift:** sliding from repairing wrong live state into root-cause debugging, permanent code fixes, schema redesign or resilience engineering without the user's call.
