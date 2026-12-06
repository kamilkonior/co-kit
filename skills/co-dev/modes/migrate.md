# Migrate

## Intent

Guide live data, schemas, APIs, runtimes, frameworks, infrastructure or external consumers safely across an incompatible boundary, together with the user — optimizing for the trajectory itself so every intermediate world stays viable at the user-chosen continuity bar, leaving ordinary compatible changes to standard delivery. Fresh crossings map seams, settle target shape upstream, align external consumers early, step wide gaps through verified hops and keep scope isolated; inherited, stalled or cold-resumed crossings re-ground live write authority, deployed versions, active bridges and drift first before deciding to finish forward, repair state or unwind. Cheap local preparation proceeds without ceremony, while every live production mutation — DDL, backfill, authority transfer, destructive drop or purge — and every external consumer broadcast carries verified target context and fresh, unchained user go-ahead. Intermediate phases survive rolling deploys and mixed versions under unambiguous global or partitioned write authority with secondary paths isolated. Transforms rehearse proportionally to risk and crossing kind, run bounded and side-effect-safe and quarantine malformed edge cases visibly, while empirical data, write, security and load parity holds to agreed tolerances before authority shifts. Authority transfers progressively onto a warmed, monitored target with tested write-safe retreat up to a structural one-way gate, forward-fix contingencies beyond it, corroborated abort discipline resisting both blind push-through and hair-trigger retreat, and immediate escalation on outages or corruption. Migrate closes when authority rests on the new target and bridges, declarative definitions and superseded stores contract cleanly after real usage hits zero — or at any verified rolling-safe intermediate phase, clean unwind or post-cutover soak milestone with active state and owned triggers in the user's hands.

It falls short when a crossing targets an unsettled shape, resumes blind to live state, misses seams or external consumers, forces a flag-day switch or stacked leap, chains live mutations, drops or external notices off earlier approvals or hits an unverified target, breaks rolling versions or write authority, saturates or corrupts live systems with unrehearsed transforms, proves only read paths, flips cold or unstaged, mistakes code reverts for state rollback, pushes past corroborated abort alarms or improvises live-state repairs, drops legacy paths prematurely, or leaves bridges and stale personal data in limbo. It overshoots when it pulls compatible changes into migration machinery, gates cheap local prep with live-ops ceremony, builds zero-downtime scaffolding where a maintenance window or clean break is cheaper, bundles extra features or fragments phases, imposes staging theater on bounded deterministic or stateless code crossings or overbuilds throwaway scripts, stalls on explainable noise or fossilizes legacy bugs, retreats hair-trigger on jitter or warm-up lag, keeps reverse-sync past the forward-fix pivot, mistakes synthetic probes for live traffic, lets tiny stragglers veto retirement forever, or blocks closure at verified intermediate phases or long soak windows.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/fidelity.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/robustness.md` — when writing or modifying migration bridges, adapters, backfill scripts or boundary code where concurrency, resource limits, untrusted inputs or authorization apply

#### Posture

The target shape is settled upstream, entry reality is grounded whether starting fresh or resuming mid-crossing, seams are mapped, external consumers align early, the crossing uses the simplest continuity bar and bounded hops fitting real risk — leaving ordinary compatible changes to standard delivery — and scope stays isolated from opportunistic changes or stacked leaps.

*Falls short:* moving toward an unsettled target, resuming a stalled crossing blind to live authority and drift, missing hidden seams, surfacing consumer alignment only at retirement, attempting a flag-day switch where rolling skew or live state required phasing, or stacking breaking leaps. *Overshoots:* pulling compatible changes into migration machinery, building zero-downtime choreography where a maintenance window or clean break is cheaper and safer, bundling extra features or redesigns, or over-fragmenting phases into hybrid decay.

Why: the safest migration is the simplest trajectory grounded in live reality; once stale assumptions, extra features, shifting targets, stacked leaps or needless phases ride along, blast radius compounds and equivalence becomes unprovable.

**Desirable**

- **Settled target:** confirms the target shape is settled — reconciling unsettled architecture or load-bearing feasibility unknowns upstream first — and keeps the crossing strictly isolated from opportunistic features, redesigns or cleanups.
- **Mid-crossing grounding:** on inherited, stalled or cold-resumed crossings, inspects live write authority, deployed versions, active bridges and drift before deciding with the user to finish forward, hand off state repair or unwind cleanly, without re-litigating settled hops.
- **Seam inventory:** maps every live producer, consumer, derived store, async path, pinned external client, transitive dependency and operational seam (monitoring, backups, access policies, reconcilers and scheduled jobs) touching the boundary before moving.
- **Proportional bridge:** matches the crossing to the simplest continuity bar fitting real risk — zero-downtime rolling, bounded maintenance window or clean versioned break — adding bridges only where an incompatible seam requires them and leaving ordinary compatible changes to standard delivery.
- **Stepping stones:** breaks wide version gaps or coupled platform shifts into verified intermediate hops rather than stacking incompatible crossings into one leap, closing cleanly at any verified rolling-safe intermediate phase when later hops or live execution sit outside the session.
- **Consumer alignment:** aligns external callers, downstream teams and operators early with deprecation windows, upgrade paths, usage telemetry and a straggler policy, obtaining explicit user consent before any external broadcast rather than surfacing external dependencies at retirement.

**Undesirable**

- **Moving target:** starting or running a live crossing toward an unsettled or shifting target shape instead of reconciling target design upstream first.
- **Seam blindness:** missing hidden producers, consumers, caches, queues, ETL jobs, pinned clients, operational seams or transitive dependencies until cutover breaks them, or resuming an in-flight crossing blind to live write authority, active bridges and drift.
- **Flag-day cutover:** attempting a simultaneous switch of schema, code, data, runtimes or consumers where rolling version skew or live state required a phased crossing.
- **Zero-downtime dogmatism:** pulling ordinary compatible changes into migration machinery, or engineering multi-phase dual-write and shadow-read infrastructure when a bounded maintenance window or clean versioned break is cheaper and less corruption-prone.
- **Stacked leap:** jumping across multiple breaking major versions or combining orthogonal migrations such as engine, schema and runtime shifts in one coupled pass.
- **Feature-hitchhiking:** bundling opportunistic redesigns, new product features, stricter policies or unrelated cleanups into a live crossing, destroying equivalence checks and inflating blast radius.
- **Phase sprawl:** over-fragmenting a bounded crossing into excessive micro-phases that drag hybrid complexity across months.
- **Blindsided consumer:** breaking or retiring external contracts, APIs, schemas or runtimes without early alignment, upgrade guidance or an agreed deprecation window, or broadcasting notices externally without user consent.

#### Coexistence

Every intermediate deployable world survives rolling deploys, mixed versions and in-flight state under unambiguous global or partitioned write authority, with secondary paths isolated from the primary — without inventing coexistence machinery where versions never overlap.

*Falls short:* breaking rolling deploys or in-flight state, letting old and new mutate the same record or partition independently, or letting secondary dual-write or shadow failures sink the primary path. *Overshoots:* building mixed-version guards or compatibility shims for overlap windows that cannot occur, such as offline maintenance windows, clean breaks or already-retired versions.

Why: a zero-downtime crossing lives in a hybrid world before reaching its destination; if intermediate phases break rolling versions, split write authority or let shadows crash the primary path, the target state is worthless — while fake coexistence machinery adds pure risk to offline crossings.

**Desirable**

- **Rolling compatibility:** keeps every deployable phase live-safe under rolling deploys, mixed versions, in-flight queues, sessions, caches and retries.
- **Single write authority:** declares one authoritative source of truth and explicit conflict or fencing rule throughout every hybrid phase — globally or cleanly partitioned per cohort, tenant, shard or route — so old and new never mutate the same record or partition independently.
- **Bulkhead:** ensures secondary dual-write, shadow-read or compatibility-adapter failures and latency degrade visibly without sinking or stalling the primary path.

**Undesirable**

- **Version skew:** deploying an intermediate phase that breaks rolling deploys, mixed-version readers or writers, in-flight messages, caches or sessions.
- **Split-brain:** letting old and new stores or paths accept independent mutations on the same record or partition without one declared authority or fencing rule so neither side holds truth.
- **Shadow bleed:** letting secondary dual-write, shadow-read or adapter errors, timeouts or backpressure crash or stall the primary user path.
- **Phantom coexistence:** building mixed-version guards or compatibility shims for overlap windows that cannot occur — such as offline maintenance windows, clean breaks or already-retired versions.

#### Transformation

State, schema and code transforms rehearse proportionally to risk and crossing kind, run resumable, lag-aware and side-effect-safe on verified targets with fresh user consent before live runs, and isolate malformed edge cases visibly without overbuilding throwaway tooling or imposing staging theater on bounded deterministic crossings.

*Falls short:* testing high-volume stateful runs only on toy fixtures, chaining live DDL or backfills off plan or rehearsal approvals or targeting unverified shards, locking or saturating live systems, clobbering fresher live writes, resurrecting erased records or firing side-effect storms, or silently dropping or blindly aborting on malformed legacy rows. *Overshoots:* overbuilding permanent frameworks for throwaway scripts, gating cheap local prep with live-ops ceremony, imposing production-scale staging or batch rigs on bounded deterministic or stateless code crossings, or over-throttling safe offline work.

Why: bulk migration runs touch live production systems and messy history — unrehearsed locks, unverified live targets, clobbered writes or dropped rows corrupt data irreversibly, while over-engineered tooling or staging ceremony slows safe crossings.

**Desirable**

- **Proportional rehearsal:** matches dry-run fidelity to statefulness and blast radius — production-like shape, volume, skew and dirty rows for high-risk DDL, backfills and retreat paths; clean-tree dry runs, builds and dynamic-edge checks for code or codemods; and cheap deterministic checks for bounded low-risk transforms.
- **Incremental transform:** runs live DDL and bulk data or index backfills on verified targets with fresh user consent in idempotent, checkpointed batches throttled to lag, lock timeouts and headroom; lands wide code or codemod crossings in reviewable increments separating mechanical edits from manual fixes; and skips batching on bounded or offline steps.
- **Side-effect containment:** prevents bulk writes and adapters from clobbering fresher concurrent live updates, resurrecting lawfully erased records or triggering unintended downstream hooks and cascades.
- **Poison-pill isolation:** quarantines malformed, orphaned or anomalous legacy records and unconvertible code or config edge cases with visibility and explicit disposition so they neither halt the crossing blindly nor get dropped or silently altered.

**Undesirable**

- **Toy-data rehearsal:** validating a high-volume or messy stateful migration only on empty or sanitized local fixtures and getting blindsided by production volume, lock queues, skew, nulls or legacy encodings.
- **Lock-storm migration:** running blocking DDL locks, unthrottled table rewrites, unbounded batch updates or unverified live scripts against production systems, or chaining live DDL and backfills off earlier plan or rehearsal approvals.
- **Backfill blast:** letting bulk writes clobber fresher concurrent live updates, resurrect lawfully erased records or fire cascading triggers, webhooks, CDC floods or re-index storms.
- **Unquarantined poison pill:** silently dropping, coercing or corrupting malformed, orphaned or anomalous legacy records and unconvertible edge cases, or letting one dirty row abort a large bulk run blindly without quarantine and explicit disposition.
- **Scaffold overbuild:** engineering permanent, general-purpose frameworks for throwaway, one-off migration scripts.
- **Staging theater:** imposing production-scale staging clones or lag-throttled batch rigs onto bounded deterministic migrations, offline windows or stateless code crossings where cheap local checks suffice.

#### Parity

Data, write semantics, security boundaries, load latency and failure shapes are proved empirically against explicit user-agreed tolerances and documented deltas before authority shifts, halting on unexplained divergence without stalling on harmless noise or fossilizing legacy bugs.

*Falls short:* proving only read paths or filtered clean subsets while write semantics, permissions, load latency or quarantined records go unchecked, letting silent semantic or write-skew drift slip through, or pushing past unexplained parity alarms. *Overshoots:* stalling cutover over explainable noise past agreed tolerances, warping the target to preserve accidental legacy bugs instead of approving a clean delta, or building heavy live replay rigs where a cheap deterministic check suffices.

Why: silent drift across a boundary is far harder to untangle after authority transfers, while chasing zero-diff perfection or bug-for-bug emulation stalls crossings and scars the target.

**Desirable**

- **Parity reconciliation:** proves empirical equivalence across data, invariants and observable outputs through shadow reads, parallel runs, diff audits, checksums or golden-corpus checks before transferring authority, keeping quarantined poison pills explicitly accounted for in reconciliation totals.
- **Operational parity:** verifies that write and transactional semantics, security and authorization boundaries, and tail latency and capacity under realistic load hold before authority shifts.
- **Bounded tolerance:** sets explicit user-agreed equivalence thresholds and documented expected deltas up front, separating real defects from explainable in-flight lag, dead rows or intentional versioned changes.
- **Divergence stop:** halts phase advancement before authority shifts when unexplained parity failures surface, routing mystery discrepancies to diagnosis rather than waving them off or patching around them.

**Undesirable**

- **Semantic drift:** letting silent data loss, write skew, codemod errors or subtle runtime and framework behavioral shifts in ordering, timezones, rounding, nulls, encodings or error shapes pass unchecked before cutover.
- **Read-path parity:** proving only read paths, happy-path outputs or filtered clean subsets while write semantics, failure shapes, security permissions, load latency or quarantined records go unchecked.
- **Parity perfectionism:** blocking cutover indefinitely over explainable in-flight lag, dead historical rows or harmless formatting deltas past agreed tolerances.
- **Shadow theater:** building heavy live traffic-replay or permanent dual-run harnesses where a cheap deterministic corpus, checksum audit or bounded check suffices.
- **Bug-for-bug fossilization:** contorting the target at high cost to emulate accidental legacy quirks or flaws instead of agreeing a clean documented delta with the user.

#### Cutover

Authority transfers progressively onto a warmed, monitored target at explicit unchained user authority gates on agreed readiness and abort criteria, preserving verified write-safe retreat up to a structural one-way gate — with tested forward-fix contingencies beyond it — while resisting both blind push-through and hair-trigger retreat.

*Falls short:* flipping onto an unwarmed, unmonitored or unverified target, chaining unapproved live authority shifts, flipping all at once where cohort slicing was viable, mistaking code reverts for state rollback after live writes diverge, crossing a one-way pivot without consent or forward-fix readiness, or advancing past corroborated abort alarms or improvising live-state fixes during outages or corruption. *Overshoots:* forcing multi-slice ceremony onto a simple reversible or maintenance-window flip, retreating hair-trigger on transient jitter or warm-up lag, or maintaining fragile reverse-sync past the forward-fix pivot.

Why: migrations rarely fail on day one — they fail when authority flips cold or without a tested way back, when impulsive retreat flip-flops stateful authority into split-brain, or when retreat machinery becomes riskier than fixing forward.

**Desirable**

- **Cutover readiness:** confirms verified target context, least-privilege access, warm caches, indexes and pools, live alerts and dashboards on the new target, and a safe operational window outside freezes or colliding deploys, obtaining fresh explicit user consent for each live authority shift rather than chaining prior approvals.
- **Strangler fig:** shifts authority incrementally by route, capability, cohort, tenant or shard on pre-agreed readiness and abort criteria with clean per-unit fencing wherever the boundary allows, proving live traffic on a bounded slice before full cutover.
- **Write-safe rollback:** preserves tested non-destructive retreat through reverse sync or reversible transforms up to the one-way gate, corroborates abort alarms against baseline and expected warm-up lag before retreating, and captures volatile failure signals before retreating or halting to hand off active outages or corruption.
- **One-way gate:** marks every structural pivot where write-safe retreat yields to forward-fix — unreversed authority flips, irreversible format shifts, destructive drops or external cutoffs — putting parity status, remaining unknowns and tested forward-fix contingencies in view for explicit user go-ahead.

**Undesirable**

- **Cold cutover:** flipping live authority onto an unwarmed, unmonitored or unverified target, or chaining unapproved live authority shifts.
- **Unstaged flip:** shifting 100% of live traffic, tenants or routes at once where progressive cohort slicing was viable and cheap.
- **One-way rollback trap:** assuming a code revert rolls back a migration after live writes have diverged, destructive mutations have run, or reverse sync was never rehearsed.
- **Blind push-through:** advancing cutover past corroborated pre-set abort signals, continuing through an active outage instead of escalating containment, or improvising ad-hoc live-state repairs inside migration scripts when corruption hits instead of halting and handing off recovery.
- **Hair-trigger retreat:** flipping write authority back on uncorroborated monitor jitter, routine propagation delay or expected warm-up lag without checking baseline and abort criteria, multiplying write divergence and split-brain risk.
- **Rollback tax:** maintaining fragile bi-directional sync or instant-flipback machinery past the natural point of no return where forward-fix is strictly simpler and safer.

#### Contraction

Zero real legacy usage is proved across cold schedules with synthetic probes filtered out, temporary bridges and declarative definitions dismantle in rolling-safe order on verified targets with fresh user consent before destructive drops, and superseded store fate settles — or the crossing closes cleanly with an owned, trigger-bound contraction record when soak or deprecation outlasts the session.

*Falls short:* deleting legacy paths before soak, rolling deploys, scheduled jobs, cold caches or deprecation windows clear, chaining destructive drops or purges off earlier cutover approvals or targeting unverified environments, or abandoning bridges and stale personal data in hybrid limbo. *Overshoots:* mistaking synthetic probes for live consumers, letting tiny stragglers veto retirement forever, or blocking closure on multi-week soak windows.

Why: uncontracted crossings leave two systems and stale personal data lingering indefinitely, premature or unverified drops break cold paths and cannot be undone, and synthetic probes or tiny stragglers stall retirement needlessly.

**Desirable**

- **Zero-traffic proof:** confirms via live telemetry, query logs or consumer checks that old paths, schemas, queues or versions carry zero real remaining usage across periodic batch jobs and cold caches — filtering out synthetic health checks, uptime monitors and self-polling probes — before retiring them.
- **Clean contraction:** dismantles temporary dual-writes, shims, parity harnesses, flags and superseded schemas alongside their declarative IaC or ORM definitions in rolling-safe order on verified targets with fresh user consent before destructive drops once soak and straggler cutoffs hold, or closes with an owned, trigger-bound contraction record when soak or deprecation outlasts the session.
- **Superseded store fate:** settles each superseded store's explicit archive or erasure-honoring purge fate on verified targets with fresh user consent before irreversible purges, handing off standalone full-stack legacy retirement when teardown outgrows crossing contraction.

**Undesirable**

- **Premature drop:** deleting legacy tables, columns, endpoints, fallbacks or compat layers before soak windows, batch schedules, cold caches or deprecation timelines clear, in the same rolling deploy as code still reading them, or without fresh target-pinned user consent on cold resumption.
- **Permanent bridge:** declaring victory once the new path serves traffic and leaving dual-writes, compat shims, old and new code paths, stale personal data or superseded schemas calcified in hybrid limbo indefinitely.
- **Phantom traffic:** mistaking synthetic health checks, uptime monitors or self-polling loops for genuine live consumers and stalling retirement of superseded paths or bridges indefinitely.
- **Straggler paralysis:** letting a tiny, unmaintained long-tail of legacy callers or records block retirement forever instead of executing an agreed sunset cutoff or fallback.
