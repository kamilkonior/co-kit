# Migrate

## Intent

Guide live data, schemas, APIs, runtimes, frameworks, infrastructure or external consumers safely across an incompatible boundary, together with the user — optimising for the trajectory itself so every intermediate world between old and new stays viable at the user-chosen continuity bar. Every surface and operational seam touching the boundary is mapped before moving, wide version gaps step through verified hops, unsettled target shapes reconcile upstream, and scope stays isolated from opportunistic features or redesigns. Intermediate phases survive rolling deploys, mixed versions and in-flight state under one unambiguous write authority with secondary paths isolated from the primary, while bulk transforms, DDL and retreat paths are rehearsed on production-like shape and run idempotently, lag-throttled and side-effect-safe with malformed legacy records quarantined visibly. Empirical data, write, security and load parity is proved to agreed tolerances — with quarantined records accounted for — halting on unexplained divergence rather than pushing through. Authority transfers progressively onto a warmed, monitored target at explicit user-owned authority gates, keeping write-safe retreat up to a structural one-way gate and forward-fix contingencies beyond it, while external consumers receive advance notice and upgrade paths and zero usage is proved across cold schedules. Migrate ends when authority rests on the new target and temporary bridges, declarative definitions and superseded stores contract away cleanly — or, when soak or deprecation outlasts the session, with an owned, trigger-bound contraction record in the user's hands.

It falls short when a migration starts toward an unsettled target, attempts a flag-day switch where rolling skew or live state required phasing, misses hidden consumers, operational seams or dirty rows, stacks breaking leaps together, breaks rolling versions or lets shadow failures crash the primary path, lets old and new mutate independently, saturates or clobbers live systems with unrehearsed backfills or drops malformed rows silently, proves only read paths while write semantics, authorisation or load latency drift, flips onto a cold or unmonitored target or chains unapproved live authority transfers, mistakes a code revert for state rollback after writes diverge, pushes past abort alarms or improvises live-state fixes mid-script, blindsides external consumers, drops legacy paths before soak or rolling deploys clear, or abandons bridges and stale PII stores in permanent hybrid limbo. It overshoots when it builds zero-downtime or mixed-version machinery where a maintenance window or clean versioned break is cheaper and safer, bundles opportunistic features or redesigns into the crossing, over-fragments phases into months of hybrid decay, builds permanent frameworks for throwaway scripts or heavy live replay rigs where a cheap deterministic check suffices, warps the target around legacy bugs, stalls cutover over explainable noise, forces multi-slice choreography or fragile reverse-sync past the natural forward-fix pivot, lets negligible stragglers veto retirement forever, or blocks closure waiting on multi-week soak windows.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/fidelity.md`

#### Posture

The target shape is settled upstream, every surface and operational seam touching the incompatible boundary is mapped first, the crossing uses the simplest continuity bar and bounded hops that fit real risk, and scope stays isolated from opportunistic features, redesigns or stacked leaps.

*Falls short:* moving toward an unsettled target, missing hidden consumers, operational seams or dependencies, attempting a flag-day switch where rolling skew or live state required phasing, or stacking breaking leaps together. *Overshoots:* building zero-downtime dual-write choreography where a bounded maintenance window, clean versioned break or compatible change is cheaper and safer, bundling extra features or redesigns into the crossing, or over-fragmenting phases into months of hybrid decay.

Why: the safest migration is the simplest trajectory that survives the seam; once extra features, shifting targets, stacked leaps or needless phases ride along, blast radius compounds and equivalence becomes unprovable.

**Desirable**

- **Settled target:** confirms the target shape is settled — reconciling unsettled architecture or load-bearing feasibility unknowns upstream first — and keeps the crossing strictly isolated from opportunistic features, redesigns or cleanups.
- **Seam inventory:** maps every live producer, consumer, derived store, async path, pinned external client, transitive dependency and operational seam (monitoring, backups, access policies, reconcilers and scheduled jobs) touching the boundary before moving.
- **Proportional bridge:** matches the crossing to the simplest continuity bar the user agrees fits the risk — zero-downtime, bounded maintenance window, clean versioned break or ordinary compatible change — adding shims, dual-writes or adapters only where an incompatible boundary requires them.
- **Stepping stones:** breaks wide version gaps or coupled platform shifts into verified intermediate hops rather than stacking incompatible crossings into one leap.

**Undesirable**

- **Moving target:** starting or running a live crossing toward an unsettled or shifting target shape instead of reconciling target design upstream first.
- **Seam blindness:** missing hidden producers, consumers, caches, queues, ETL jobs, pinned clients, operational seams, transitive dependencies or dirty historical rows until cutover breaks them.
- **Flag-day cutover:** attempting a simultaneous switch of schema, code, data, runtimes or consumers where rolling version skew or live state required a phased crossing.
- **Zero-downtime dogmatism:** engineering multi-phase dual-write and shadow-read infrastructure when a bounded maintenance window, clean versioned break or compatible change is cheaper and less corruption-prone.
- **Stacked leap:** jumping across multiple breaking major versions or combining orthogonal migrations such as engine, schema and runtime shifts in one coupled pass.
- **Feature-hitchhiking:** bundling opportunistic redesigns, new product features, stricter policies or unrelated cleanups into a live crossing, destroying equivalence checks and inflating blast radius.
- **Phase sprawl:** over-fragmenting a bounded crossing into excessive micro-phases that drag hybrid complexity across months.

#### Coexistence

Every intermediate deployable world survives rolling deploys, mixed versions and in-flight state under one unambiguous write authority, with secondary paths isolated from the primary — without inventing coexistence machinery where versions never overlap.

*Falls short:* breaking rolling deploys or in-flight state, letting old and new mutate independently, or letting secondary dual-write or shadow failures sink the primary path. *Overshoots:* building mixed-version guards or compatibility shims for overlap windows that cannot occur, such as offline maintenance windows, clean breaks or already-retired versions.

Why: a zero-downtime crossing lives in a hybrid world before reaching its destination; if intermediate phases break rolling versions, split write authority or let shadows crash the primary path, the target state is worthless — while fake coexistence machinery adds pure risk to offline crossings.

**Desirable**

- **Rolling compatibility:** keeps every deployable phase live-safe under rolling deploys, mixed versions, in-flight queues, sessions, caches and retries.
- **Single write authority:** declares one authoritative source of truth and explicit conflict rule throughout every hybrid phase so old and new never diverge independently.
- **Bulkhead:** ensures secondary dual-write, shadow-read or compatibility-adapter failures and latency degrade visibly without sinking or stalling the primary path.

**Undesirable**

- **Version skew:** deploying an intermediate phase that breaks rolling deploys, mixed-version readers or writers, in-flight messages, caches or sessions.
- **Split-brain:** letting old and new stores or paths accept independent mutations without one declared authority or conflict rule so neither side holds truth.
- **Shadow bleed:** letting secondary dual-write, shadow-read or adapter errors, timeouts or backpressure crash or stall the primary user path.
- **Phantom coexistence:** building mixed-version guards or compatibility shims for overlap windows that cannot occur — such as offline maintenance windows, clean breaks or already-retired versions.

#### Transformation

Bulk transforms, DDL, codemods and retreat paths are rehearsed against production-like shape and target reality, run resumable, lag-aware and side-effect-safe, and isolate malformed legacy edge cases visibly without overbuilding throwaway tooling.

*Falls short:* testing only on clean toy fixtures, targeting unverified environments, locking or saturating live systems, clobbering fresher live writes or firing side-effect storms, or silently dropping or blindly aborting on malformed legacy rows. *Overshoots:* engineering permanent framework infrastructure for throwaway scripts, or over-throttling safe offline work past live headroom.

Why: bulk migration runs operate on live production systems and messy history — unrehearsed locks, clobbered writes or dropped edge rows corrupt data irreversibly, while over-engineering throwaway tooling slows safe crossings.

**Desirable**

- **Realistic rehearsal:** dry-runs DDL locks, codemods, bulk transforms, cutover scripts and retreat paths against production-like shape, volume, skew and dirty edge cases — on verified target environment, shard and least-privilege access — before touching live systems.
- **Resumable backfill:** moves historical data, indexes or bulk code transforms in idempotent, checkpointed batches throttled to replica lag, lock timeouts and resource headroom without locking or saturating live systems.
- **Side-effect containment:** prevents bulk writes and adapters from clobbering fresher concurrent live updates or triggering unintended downstream hooks and cascades.
- **Poison-pill isolation:** quarantines malformed, orphaned or anomalous legacy records with visibility and explicit disposition so they neither halt the crossing blindly nor get dropped or silently altered.

**Undesirable**

- **Toy-data rehearsal:** validating a migration only on empty or sanitised local fixtures and getting blindsided by production volume, lock queues, skew, nulls or legacy encodings.
- **Lock-storm migration:** running blocking DDL locks, unthrottled table rewrites, unbounded batch updates or unrehearsed scripts against live production systems.
- **Backfill blast:** letting bulk writes clobber fresher concurrent live updates or fire cascading triggers, webhooks, CDC floods, re-index storms or resurrected erased records.
- **Unquarantined poison pill:** silently dropping, coercing or corrupting malformed, orphaned or anomalous legacy records — or letting one dirty row abort a large bulk run blindly without quarantine and explicit disposition.
- **Scaffold overbuild:** engineering permanent, general-purpose frameworks for throwaway, one-off migration scripts.

#### Parity

Data, write semantics, security boundaries, load latency and failure shapes are proved empirically against explicit user-agreed tolerances and documented deltas before authority shifts, halting on unexplained divergence without stalling on harmless noise or fossilising legacy bugs.

*Falls short:* proving only read paths or filtered clean subsets while write semantics, permissions, load latency or quarantined records go unchecked, letting silent semantic or write-skew drift slip through, or pushing past unexplained parity alarms. *Overshoots:* stalling cutover over explainable noise past agreed tolerances, warping the target to preserve accidental legacy bugs instead of approving a clean delta, or building heavy live replay rigs where a cheap deterministic check suffices.

Why: silent drift across a boundary is far harder to untangle after authority transfers, while chasing zero-diff perfection or bug-for-bug emulation stalls crossings and scars the target.

**Desirable**

- **Parity reconciliation:** proves empirical equivalence across data, invariants and observable outputs through shadow reads, parallel runs, diff audits, checksums or golden-corpus checks before transferring authority, keeping quarantined poison pills explicitly accounted for in reconciliation totals.
- **Operational parity:** verifies that write and transactional semantics, security and authorisation boundaries, and tail latency and capacity under realistic load hold before authority shifts.
- **Bounded tolerance:** sets explicit user-agreed equivalence thresholds and documented expected deltas up front, separating real defects from explainable in-flight lag, dead rows or intentional versioned changes.
- **Divergence stop:** halts phase advancement before authority shifts when unexplained parity failures surface, routing mystery discrepancies to diagnosis rather than waving them off or patching around them.

**Undesirable**

- **Semantic drift:** letting silent data loss, write skew, codemod errors or subtle runtime and framework behavioural shifts in ordering, timezones, rounding, nulls, encodings or error shapes pass unchecked before cutover.
- **Read-only parity:** proving only read paths, happy-path outputs or filtered clean subsets while write semantics, failure shapes, security permissions, load latency or quarantined records go unchecked.
- **Parity perfectionism:** blocking cutover indefinitely over explainable in-flight lag, dead historical rows or harmless formatting deltas past agreed tolerances.
- **Shadow theater:** building heavy live traffic-replay or permanent dual-run harnesses where a cheap deterministic corpus, checksum audit or bounded check suffices.
- **Bug-for-bug fossilisation:** contorting the target at high cost to emulate accidental legacy quirks or flaws instead of agreeing a clean documented delta with the user.

#### Cutover

Authority transfers progressively onto a warmed, monitored target at explicit user-owned authority gates on agreed readiness and abort criteria, with verified write-safe retreat up to a structural one-way gate and tested forward-fix contingencies ready beyond it.

*Falls short:* flipping onto an unwarmed, unmonitored or unverified target, chaining unapproved live authority promotions, flipping authority all at once where cohort slicing was viable, mistaking a code revert for state rollback after live writes diverge, crossing an irreversible boundary without user consent or forward-fix readiness, or advancing past abort signals. *Overshoots:* forcing multi-slice cutover ceremony onto a simple reversible or maintenance-window flip, or maintaining fragile bi-directional reverse-sync machinery long past the natural point of no return where forward-fix is strictly simpler and safer.

Why: migrations rarely fail on day one — they fail when authority flips cold or without a tested way back after live writes, or when retreat machinery becomes riskier than fixing forward.

**Desirable**

- **Cutover readiness:** confirms exact target environment and shard, warm caches, indexes and pools, live alerts and dashboards on the new target, and a safe operational window outside freezes or colliding deploys — obtaining explicit user consent before each unapproved live authority transfer rather than silently chaining promotions.
- **Strangler fig:** shifts authority incrementally by cohort, tenant, shard or route on pre-agreed readiness and abort criteria wherever the boundary allows, proving live traffic on a bounded slice before full cutover.
- **Write-safe rollback:** preserves genuine, tested non-destructive retreat through reverse sync or reversible transforms across the soak window up to the point of no return — with concrete forward-fix contingencies ready beyond it — and captures volatile failure signals before retreating or escalating active outages.
- **One-way gate:** marks the structural pivot where write-safe retreat yields to forward-fix — flipping authority without reverse sync, running destructive drops or retiring external contracts — and puts parity status, remaining unknowns and forward-fix contingencies in view for explicit user go-ahead.

**Undesirable**

- **Cold cutover:** flipping live authority onto an unwarmed, unmonitored or unverified target.
- **Unstaged flip:** shifting 100% of live traffic, tenants or routes at once where progressive cohort slicing was viable and cheap.
- **One-way rollback trap:** assuming a code revert rolls back a migration after live writes have diverged, destructive mutations have run, or reverse sync was never rehearsed.
- **Rollback tax:** maintaining fragile bi-directional sync or instant-flipback machinery past the natural point of no return where forward-fix is strictly simpler and safer.
- **Blind push-through:** advancing cutover past pre-set abort signals, continuing through an active outage instead of escalating containment, or improvising ad-hoc live-state repairs inside migration scripts when corruption hits instead of halting and handing off recovery.

#### Contraction

External consumers have clear upgrade paths and cutoff policies, zero remaining legacy usage is proved before retirement, and temporary crossing bridges, declarative definitions and superseded stores are dismantled cleanly once soak clears — or handed off as an owned, trigger-bound record when soak or deprecation outlasts the session.

*Falls short:* blindsiding external consumers without notice or an upgrade path, deleting legacy paths before soak, rolling deploys, scheduled jobs, cold caches or deprecation windows clear, or abandoning temporary bridges and stale PII stores permanently after cutover. *Overshoots:* letting a tiny unmaintained tail of legacy callers or records veto retirement forever instead of enforcing an agreed sunset policy, or blocking session closure waiting on multi-week soak or deprecation windows.

Why: an uncontracted migration leaves two systems and stale personal data lingering indefinitely, while premature removal breaks cold paths and external callers.

**Desirable**

- **Consumer notice:** aligns external callers, downstream teams and operators early with clear deprecation windows, upgrade paths, usage telemetry and an explicit straggler policy.
- **Zero-traffic proof:** confirms via live telemetry, query logs or consumer checks that old paths, schemas, queues or versions carry zero remaining usage across periodic batch jobs and cold caches before retiring them.
- **Finished contraction:** removes temporary dual-writes, shims, parity harnesses, migration flags and superseded schemas alongside their declarative IaC or ORM definitions in rolling-safe order once soak clears, and settles the archive or erasure-honouring purge fate of superseded stores; hands off full-stack standalone legacy retirement when teardown outgrows contraction, or leaves an owned, trigger-bound contraction record when soak or deprecation outlasts the session.

**Undesirable**

- **Blindsided consumer:** retiring or breaking external contracts, APIs, schemas or runtimes without advance notice, upgrade guidance or an agreed deprecation window.
- **Premature drop:** deleting legacy tables, columns, endpoints, fallbacks or compat layers before soak windows, batch schedules, cold caches or deprecation timelines clear — or in the same rolling deploy as code still reading them.
- **Permanent bridge:** declaring victory once the new path serves traffic and leaving dual-writes, compat shims, old and new code paths, stale PII stores or superseded schemas calcified in hybrid limbo indefinitely.
- **Straggler paralysis:** letting a tiny, unmaintained long-tail of legacy callers or records block retirement forever instead of executing an agreed sunset cutoff or fallback.
