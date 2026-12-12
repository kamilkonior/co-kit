# Migrate

## Intent

Carry live data, schemas, persisted, serialized or wire contracts, clusters, stateful infrastructure, live credential rotations or external consumers safely across an incompatible boundary, together with the user — optimizing for the trajectory so authority stays unambiguous and every intermediate world stays viable at the user-chosen continuity bar. Active live outages, ongoing corruption or compromised credentials halt planned migration immediately for containment, and incident-damaged or systemically corrupted live truth hands off to state repair rather than migrating forward over broken truth. Fresh crossings confirm settled target shape and feasibility upstream, map every live seam, align external consumers early, match bridge weight to state class and continuity bar, step wide gaps through verified hops and keep scope isolated; inherited or stalled crossings check deployed versions, active bridges and open TTL or deprecation windows alongside live state before deciding to finish forward, repair state or unwind. Intermediate phases survive rolling deploys and mixed versions under reader- and verifier-first overlap, unambiguous global or partitioned write authority across stores and reconcilers, and isolated secondary paths. Stateful transforms and declarative state moves rehearse proportionally, run resumable, non-destructive and side-effect-safe, and quarantine malformed edge cases visibly, while empirical data, write, security, verification and load parity holds to agreed tolerances before authority shifts. Authority transfers progressively onto a warmed, trust-propagated, monitored target — fencing old stateful writers and draining in-flight work and lag to zero before promotion — with rehearsed write-safe retreat up to the structural one-way pivot and tested forward-fix contingencies beyond it. Migrate closes when authority rests solely on the target and bridges, old keys and superseded stores contract cleanly after zero real usage, dormant paths, max TTLs and bounded reversible holds clear — or at any verified rolling-safe intermediate phase, clean unwind or owned post-cutover soak or deprecation milestone. Stateless rewrites, stateless upgrades, ordinary compatible changes, deliberate non-overlapping stateless breaks and standalone no-replacement retirements stay outside migration machinery.

It falls short when a crossing targets an unsettled shape, pushes through active harm or live corruption, resumes blind to active bridges or deprecation windows, misses live seams or external consumers, forces a flag-day switch or stacked leap, breaks rolling versions, trust overlap or single write authority, lets shadows sink the primary path, saturates, destroys and recreates or corrupts live systems with unrehearsed transforms, proves only read paths, flips cold, unstaged or with an unfenced writer or undrained lag, mistakes code reverts for state rollback, drops legacy paths, stores or old keys before soak, TTL, dormant-path or reversible-hold checks clear, or leaves bridges, unowned disabled stores, old keys and stale personal data in limbo. It overshoots when it pulls stateless rewrites, stateless upgrades, ordinary compatible changes, deliberate non-overlapping stateless breaks or standalone retirements into migration machinery, builds heavy dual-write bridges for rebuildable caches, maintenance windows or parallel versioned contracts, bundles extra features or cleanups, fragments phases into hybrid decay, overbuilds throwaway scripts or imposes staging theater on bounded offline transforms, stalls on explainable noise or fossilizes legacy bugs, forces global write freezes or slice ceremony onto simple flips, keeps fragile reverse-sync past the one-way pivot, imposes holds on cheap-to-restore shims, mistakes synthetic probes for live traffic, lets tiny stragglers veto retirement forever, blocks closure on multi-week soak or deprecation windows, or bounces genuine live crossings out prematurely.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/fidelity.md`
- `../shared/crossing.md`
- `../shared/retreat.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/coherence.md` — when authoring or modifying repository code, bridges, schemas, serializers or declarative definitions across coupled surfaces
- `../shared/robustness.md` — when writing or modifying migration bridges, dual-format serializers, dual-key verifiers, backfill or re-encryption runners, IaC transition logic or boundary code where concurrency, idempotency, resource limits, untrusted inputs or authorization apply
- `../shared/diagnosis.md` — when rehearsals, dry runs, transforms or parity checks surface an unexpected discrepancy, lock contention or failure resisting quick inspection
- `../disciplines/router.md` — when the crossing spans persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies to catch domain invariants and hidden live-break modes without redesigning settled target shape

#### Posture

Every live seam — and on resumed crossings, deployed versions, active bridges and open TTL or deprecation windows — is mapped upfront, external consumers align early, bridge weight matches state class and the simplest continuity bar fitting real risk, and wide stateful or platform gaps step through verified hops without phase sprawl.

*Falls short:* resuming a stalled crossing blind to active bridges or deprecation windows, missing hidden live seams, surfacing consumer alignment only at retirement, attempting a flag-day switch where rolling skew or live state required phasing, or stacking breaking leaps. *Overshoots:* building zero-downtime dual-write choreography where versioned namespaces, a bounded maintenance window or a parallel versioned contract is simpler and safer, or over-fragmenting phases into hybrid decay.

Why: the safest migration is the simplest trajectory grounded in live reality; missed seams, stacked leaps and ungrounded resumptions compound blast radius, while overbuilt bridges and needless phases add permanent complexity and drift.

**Desirable**

- **Seam inventory:** maps every live producer, consumer, derived store, cache, session, queue, credential holder, egress allowlist, pinned external client, scheduled job, backup, alert and declarative reconciler touching the boundary before moving — and on inherited or stalled crossings, inspects deployed versions, active bridges and open TTL or deprecation windows alongside live state before deciding with the user to finish forward, repair state or unwind cleanly.
- **Proportional bridge:** matches bridge class to state class and continuity bar — versioned namespaces or clean rebuilds for rebuildable caches, reader- and verifier-first rolling overlap for TTL-bounded sessions, tokens and queues, and expand-and-contract bridges, bounded maintenance windows or parallel versioned contracts for durable authoritative state, clusters and external contracts.
- **Stepping stones:** breaks wide engine, cluster, schema or platform version gaps into verified intermediate hops rather than stacking incompatible crossings into one leap, closing cleanly at any verified rolling-safe intermediate phase when later hops or live execution sit outside the session.
- **Consumer alignment:** aligns external callers, downstream teams and operators early with deprecation windows, upgrade paths, usage telemetry and a straggler policy rather than surfacing external dependencies at retirement.

**Undesirable**

- **Seam blindness:** missing hidden producers, consumers, derived stores, async paths, credential holders, egress allowlists, pinned clients, scheduled jobs or reconcilers until cutover breaks them.
- **Flag-day cutover:** attempting a simultaneous switch of schema, data, wire format, credentials, clusters or consumers where rolling version skew or live state required a phased crossing.
- **Zero-downtime dogmatism:** engineering multi-phase dual-write and shadow-read infrastructure where versioned cache namespaces, a bounded maintenance window or a parallel versioned contract is cheaper and less corruption-prone.
- **Stacked leap:** jumping across multiple breaking stateful or platform versions, or combining orthogonal crossings such as engine, schema and cluster shifts in one coupled pass.
- **Phase sprawl:** over-fragmenting a bounded crossing into excessive micro-phases that drag hybrid complexity across months.
- **Blindsided consumer:** breaking or retiring external contracts, APIs, schemas or credential trusts without early alignment, upgrade guidance or an agreed deprecation window.

#### Coexistence

Every intermediate deployable world survives rolling deploys, mixed versions and in-flight state under reader- and verifier-first overlap and unambiguous global or partitioned authority across stores, clusters and reconcilers, with secondary paths isolated from the primary — without inventing coexistence machinery where versions never overlap.

*Falls short:* breaking rolling deploys or in-flight state, emitting new formats or signing with new keys before readers and verifiers accept them, letting old and new stores, clusters or reconcilers mutate the same state independently, or letting secondary shadow or dual-write failures sink the primary path. *Overshoots:* building mixed-version guards or compatibility shims for overlap windows that cannot occur, such as offline maintenance windows, cache rebuilds or already-retired versions.

Why: a live crossing inhabits a hybrid world before reaching its destination; broken skew, premature emits, split authority or leaky shadows turn intermediate states into outages, while fake coexistence adds pure risk to offline crossings.

**Desirable**

- **Rolling compatibility:** keeps every deployable phase live-safe under rolling deploys, mixed versions, in-flight queues, sessions, caches and retries.
- **Trust and format overlap:** deploys readers, parsers, decryptors, verifiers and trust stores to accept both old and new formats, keys, certificates or credentials — propagated past client, JWKS and DNS caches — before writers, encryptors or issuers emit the new one.
- **Single write authority:** declares one authoritative source of truth and explicit conflict or fencing rule throughout every hybrid phase — globally or cleanly partitioned per cohort, tenant, shard or route — so old and new stores, clusters or reconcilers never mutate the same state independently.
- **Bulkhead:** ensures secondary dual-write, shadow-read or compatibility-adapter failures and latency degrade visibly without sinking or stalling the primary path.

**Undesirable**

- **Version skew:** deploying an intermediate phase that breaks rolling deploys, mixed-version nodes, in-flight queues, retries, caches or sessions.
- **Premature emit:** emitting a new serialized format, signing with a new key or switching to a new credential or certificate before verifiers, readers and trust caches accept it across the fleet.
- **Split-brain:** letting old and new stores, clusters or reconcilers accept independent mutations on the same record, resource or partition without one declared authority or fencing rule.
- **Shadow bleed:** letting secondary dual-write, shadow-read or adapter errors, timeouts or backpressure crash or stall the primary user path.
- **Phantom coexistence:** building mixed-version guards or compatibility shims for overlap windows that cannot occur — such as offline maintenance windows, cache rebuilds or already-retired versions.

#### Transformation

Stateful transforms, online re-encryption and declarative state transfers rehearse proportionally to risk, run resumable, non-blocking, non-destructive and side-effect-safe, and quarantine malformed edge cases visibly without overbuilding throwaway tooling or imposing staging theater on bounded offline transforms.

*Falls short:* testing high-volume stateful runs only on toy fixtures, running blocking DDL or table rewrites, triggering accidental destroy-and-recreate on live stateful infrastructure, clobbering fresher live writes, resurrecting erased records or firing side-effect storms, or silently dropping or blindly aborting on malformed legacy rows. *Overshoots:* overbuilding permanent frameworks for throwaway scripts, imposing production-scale staging or batch rigs on bounded deterministic or offline transforms, or blocking safe replace-before-destroy on stateless compute.

Why: bulk transforms and declarative state moves touch messy live history and running infrastructure — unrehearsed locks, accidental destroys, clobbered writes or dropped rows cause irreversible damage, while over-engineered tooling slows safe crossings.

**Desirable**

- **Proportional rehearsal:** matches dry-run fidelity to statefulness and blast radius — production-like shape, volume, skew and dirty rows for high-risk DDL, backfills, re-encryption and retreat paths; verified non-destructive plans for declarative state moves; and cheap deterministic checks for bounded low-risk transforms.
- **Incremental transform:** runs live DDL, bulk data or index backfills and online ciphertext re-encryption in idempotent, checkpointed non-blocking increments rather than full-table lock rewrites, skipping batching on bounded or offline windows.
- **Declarative state transfer:** moves live stateful resources across IaC modules, state backends, providers or GitOps controllers through verified non-destructive state moves, imports or re-anchoring rather than destroy-and-recreate, without blocking safe replacement of stateless compute.
- **Side-effect containment:** prevents bulk writes, re-encryption passes and adapters from clobbering fresher concurrent live updates, resurrecting lawfully erased records or triggering unintended downstream hooks and cascades.
- **Poison-pill isolation:** quarantines malformed, orphaned or anomalous legacy records and payloads with visibility and explicit disposition so they neither halt the crossing blindly nor get dropped or silently altered.

**Undesirable**

- **Toy-data rehearsal:** validating a high-volume or messy stateful migration only on empty or sanitized local fixtures and getting blindsided by production volume, lock queues, skew, nulls or legacy encodings.
- **Lock-storm migration:** running blocking DDL locks, unbatched live table rewrites or unbounded batch updates against live schemas.
- **Destroy-and-recreate:** moving live stateful infrastructure across IaC modules, state backends or controllers with a plan that destroys and recreates live stores, disks, DNS or stateful clusters instead of transferring state non-destructively.
- **Backfill blast:** letting bulk writes or re-encryption clobber fresher concurrent live updates, resurrect lawfully erased records or fire cascading triggers, webhooks, CDC floods or re-index storms.
- **Unquarantined poison pill:** silently dropping, coercing or corrupting malformed, orphaned or anomalous legacy records and payloads, or letting one dirty row abort a large bulk run blindly without quarantine and explicit disposition.
- **Scaffold overbuild:** engineering permanent, general-purpose frameworks for throwaway, one-off migration scripts.
- **Staging theater:** imposing production-scale staging clones or batch rigs onto bounded deterministic or offline transforms where cheap local checks suffice.

#### Parity

Data, write semantics, verification and authorization boundaries, load latency and failure shapes are proved empirically against explicit user-agreed tolerances and documented deltas before authority shifts, halting on unexplained divergence without stalling on harmless noise or fossilizing legacy bugs.

*Falls short:* proving only read paths or filtered clean subsets while write semantics, verification, permissions, load latency or quarantined records go unchecked, letting silent semantic or write-skew drift slip through, or pushing past unexplained parity alarms. *Overshoots:* stalling cutover over explainable noise past agreed tolerances, warping the target to preserve accidental legacy bugs instead of approving a clean delta, or building heavy live replay rigs where a cheap deterministic check suffices.

Why: silent drift across a live boundary is far harder to untangle after authority transfers, while chasing zero-diff perfection or bug-for-bug emulation stalls crossings and scars the target.

**Desirable**

- **Parity reconciliation:** proves empirical equivalence across data, invariants and observable outputs through shadow reads, parallel runs, diff audits, checksums or golden-corpus checks before transferring authority, keeping quarantined poison pills explicitly accounted for in reconciliation totals.
- **Operational parity:** verifies that write and transactional semantics, verification and authorization boundaries, egress and quota envelopes, failure shapes and tail latency under realistic load hold before authority shifts.
- **Bounded tolerance:** sets explicit user-agreed equivalence thresholds and documented expected deltas up front, separating real defects from explainable in-flight lag, dead rows or intentional versioned changes.
- **Divergence stop:** halts phase advancement before authority shifts when unexplained parity failures surface, isolating the cause before proceeding — or handing off stubborn underlying mysteries — rather than waving them off or patching around them.

**Undesirable**

- **Semantic drift:** letting silent data loss or subtle persisted, wire, encoding, collation, timezone, rounding, null or error-shape shifts pass unchecked before cutover.
- **Read-path parity:** proving only read paths, happy-path outputs or filtered clean subsets while write and transactional semantics, verification, authorization, load latency, egress or quarantined records go unchecked.
- **Parity perfectionism:** blocking cutover indefinitely over explainable in-flight lag, dead historical rows or harmless formatting deltas past agreed tolerances.
- **Shadow theater:** building heavy live traffic-replay or permanent dual-run harnesses where a cheap deterministic corpus, checksum audit or bounded check suffices.
- **Bug-for-bug fossilization:** contorting the target at high cost to emulate accidental legacy quirks or flaws instead of agreeing a clean documented delta with the user.

#### Cutover

Authority transfers progressively onto a warmed, trust-propagated, monitored target — fencing old stateful writers and draining in-flight work and lag to zero before promotion — with rehearsed write-safe retreat up to the structural one-way pivot and tested forward-fix contingencies beyond it, without global-freeze reflexes, slice ceremony or fragile reverse-sync past that pivot.

*Falls short:* flipping onto an unwarmed, unmonitored or unpropagated target, shifting routing while the old stateful writer still accepts mutations or lag remains undrained, flipping all at once where cohort slicing was viable, assuming reverse sync works without rehearsing it, or crossing a one-way pivot without tested forward-fix contingencies. *Overshoots:* imposing global write freezes onto stateless, read-path or finely partitioned switches, forcing multi-slice ceremony onto a simple reversible or maintenance-window flip, or maintaining fragile reverse-sync past the one-way pivot.

Why: migrations fail when authority flips cold, hot-writer tail mutations split across stores, or reverse-sync becomes riskier than fixing forward — while needless global freezes and slice ceremony stall safe cutovers.

**Desirable**

- **Cutover readiness:** confirms warm caches, indexes, connection pools and autoscalers alongside propagated trust stores, lowered DNS TTLs, quotas, backups, alerts and dashboards on the target before authority shifts.
- **Strangler fig:** shifts authority incrementally by route, capability, cohort, tenant or shard wherever the boundary allows, proving live traffic on a bounded slice before full cutover.
- **Fenced handoff:** on stateful write-authority transfers, fences the old writer scoped to the cutover unit, drains in-flight work and replication or CDC lag to zero, and confirms final delta convergence before promoting the new writer — skipping freezes on stateless or read-path switches and avoiding global freezes where per-unit fencing suffices.
- **Forward-fix pivot:** preserves rehearsed write-safe retreat (reverse sync, dual trust or reversible transforms) without split-brain up to the structural one-way pivot — unreversed authority flips, old-key revocations, irreversible format shifts, destructive drops or external cutoffs — switching cleanly to tested forward-fix contingencies beyond it.

**Undesirable**

- **Cold cutover:** flipping live authority onto an unwarmed, unmonitored or unpropagated target, or without verifying quotas, DNS TTLs and backups.
- **Hot-writer flip:** shifting routing or promoting the new stateful writer while the old writer still accepts mutations or in-flight work and lag remain undrained, splitting or dropping tail writes.
- **Unstaged flip:** shifting 100% of live traffic, tenants or routes at once where progressive cohort slicing was viable and cheap.
- **Unrehearsed reverse-sync:** relying on reverse sync or write-safe flipback that was never rehearsed against real live-write divergence.
- **Global-freeze reflex:** imposing a global write freeze or full maintenance pause where per-unit fencing or lockless cutover suffices.
- **Slice theater:** forcing multi-slice canary choreography onto a simple reversible switch, bounded maintenance window or atomic local cutover.
- **Rollback tax:** maintaining fragile bidirectional sync or instant-flipback machinery past the natural point of no return where forward-fix is strictly simpler and safer.

#### Contraction

Zero real legacy usage is proved across cold schedules, max TTLs and dormant paths with synthetic probes filtered out; superseded stores, keys and endpoints settle archive or purge fate and pass a bounded reversible hold before permanent drop while cheap-to-restore shims dismantle directly in rolling-safe order — or the crossing closes at an owned, trigger-bound milestone when waits outlast the session.

*Falls short:* deleting legacy paths or revoking old keys before soak, rolling deploys, cold schedules, re-encryption, max TTLs or deprecation windows clear, dropping stores, keys or endpoints cold without dormant-path checks or a reversible hold, or abandoning bridges, unowned disabled stores, old keys and stale personal data in limbo. *Overshoots:* forcing holds onto cheap-to-restore shims, mistaking synthetic probes for live consumers, letting tiny stragglers veto retirement forever, or refusing to close a verified milestone while multi-week waits remain.

Why: uncontracted crossings leave two systems, unowned disabled stores, stale credentials and personal data lingering indefinitely, premature or cold-turkey drops break cold and dormant paths irreparably, and hold theater, synthetic probes, stragglers or long waits stall closure needlessly.

**Desirable**

- **Zero-traffic proof:** confirms via live telemetry, query logs, auth logs or consumer checks that old paths, schemas, queues, keys or versions carry zero real remaining usage across periodic jobs, cold caches, persisted re-encryption, max TTLs and dormant break-glass, disaster-recovery or seasonal paths — filtering out synthetic probes — before retiring or revoking them.
- **Reversible disablement:** stages a bounded reversible hold — revoking access, disabling keys or detaching stores or endpoints with fast restore, an owner and a dismantling trigger — before permanently dropping a superseded store, key or endpoint, skipping holds for cheap-to-restore code shims, dead flags, dual-write branches or parity harnesses.
- **Clean contraction:** dismantles temporary dual-writes, shims, parity harnesses, flags, old keys and superseded schemas alongside their declarative definitions in rolling-safe order once soak, hold, TTL and straggler cutoffs hold, or closes cleanly with an owned, trigger-bound contraction record when those windows outlast the session.
- **Superseded store fate:** settles explicit archive, retained-archive decryption or erasure-honoring purge fate for each superseded store and key before irreversible deletion, handing off standalone full-stack legacy retirement when teardown outgrows crossing contraction.

**Undesirable**

- **Premature drop:** deleting legacy tables, columns, endpoints, fallbacks, compatibility layers or old keys before soak windows, batch schedules, cold caches, re-encryption, max TTLs or deprecation timelines clear, or in the same rolling deploy as code still relying on them.
- **Cold-turkey drop:** permanently dropping a superseded store, key or endpoint once routine telemetry reads zero without checking dormant paths or staging a viable bounded reversible hold.
- **Permanent bridge:** declaring victory once the new path serves traffic and leaving dual-writes, compatibility shims, old keys, stale personal data, superseded schemas or unowned disabled stores calcified in hybrid limbo indefinitely.
- **Hold theater:** imposing multi-stage reversible holds onto cheap-to-restore code shims, dead flags, dual-write branches or parity harnesses.
- **Phantom traffic:** mistaking synthetic health checks, uptime monitors or self-polling loops for genuine live consumers and stalling retirement of superseded paths or bridges indefinitely.
- **Straggler paralysis:** letting a tiny, unmaintained long-tail of legacy callers or records block retirement forever instead of executing an agreed sunset cutoff or fallback.

#### Boundaries

Active live harm halts planned migration immediately, unsettled targets and feasibility unknowns settle upstream, scope stays isolated from opportunistic changes, and migration owns genuine incompatible live crossings and crossing-scoped contraction while leaving stateless upgrades, ordinary compatible delivery, deliberate non-overlapping stateless breaks and standalone retirements to the right work.

*Falls short:* pushing a planned migration or leisurely rotation through active harm or corrupted live state, targeting an unsettled shape, hitchhiking opportunistic features or cleanups onto a crossing, or pulling stateless upgrades, ordinary compatible changes, deliberate non-overlapping stateless breaks or standalone retirements into migration machinery. *Overshoots:* bouncing genuine incompatible live crossings — live credential rotations, runtime serialization breaks, stateful cluster or declarative state moves, bounded maintenance-window stateful transforms or crossing-scoped bridge contraction — out prematurely.

Why: migrating over active harm, unsettled shapes or hitchhiking features destroys safety and parity, pulling stateless upgrades or stateless breaks into migration adds needless choreography, and punting true live crossings leaves incompatible boundaries unguarded.

**Desirable**

- **Active-harm gate:** halts planned migration immediately for live containment whenever an outage, compounding corruption or active credential compromise is burning now, and hands incident-damaged or systemically corrupted live truth to dedicated state repair rather than migrating forward over corrupted truth, keeping isolated legacy edge cases inside poison-pill quarantine.
- **Settled target:** confirms target shape and load-bearing feasibility hold upstream before moving, keeping the crossing strictly isolated from opportunistic features, redesigns, structural cleanups or unrelated upgrades.
- **Crossing boundary:** owns genuine incompatible live crossings — live data, schemas, persisted or wire formats, serialized sessions or caches, clusters, declarative state moves, live credential rotations, external consumers and crossing-scoped bridge contraction — leaving stateless codebase rewrites, stateless upgrades, ordinary compatible changes, deliberate non-overlapping stateless breaks and standalone full-stack retirements to the right work.

**Undesirable**

- **Migrating in the fire:** pushing a planned migration or zero-downtime rotation forward through an active outage, active credential compromise or systemically corrupted live truth instead of halting for containment or state repair.
- **Moving target:** starting or running a live crossing toward an unsettled or shifting target shape or unproven feasibility bet instead of reconciling upstream first.
- **Feature-hitchhiking:** bundling opportunistic product features, redesigns, stricter policies, structural cleanups or unrelated upgrades into a live crossing, destroying parity checks and inflating blast radius.
- **Colloquial migration:** pulling stateless codebase rewrites, dependency, lockfile, runtime, framework, toolchain or non-destructive infrastructure pin upgrades, ordinary compatible changes, deliberate non-overlapping stateless breaks or standalone no-replacement retirements into migration machinery merely because a change was called a migration.
- **Crossing punt:** bouncing genuine incompatible live crossings — such as live credential rotations, runtime serialization breaks, stateful cluster or declarative state moves, bounded maintenance-window stateful transforms or crossing-scoped bridge contraction — out prematurely.
