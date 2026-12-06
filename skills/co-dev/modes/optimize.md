# Optimize

## Intent

Deliver a real, empirically verified improvement in latency, throughput, memory, query load, build time, bundle size or resource cost in the actual system, together with the user. Whenever active live degradation is burning now, immediate containment comes first; on chronic, steady-state or already-contained slowness, work proceeds calmly with any active containment overrides in view. Work aligns early on the target metric and coupled counter-metrics — honoring an explicit budget or grounding a stopping bound with a cheap initial profile on directional asks — and rests on a trustworthy green baseline and repeatable, safe observation that keeps heavy or mutating probes off live shared systems. Where local scale, skew or contention cannot match production, tuning draws on load-safe production telemetry or targeted safe snapshots, proves causal cost reductions locally and states what still needs staging or canary confirmation. Profiling locates the dominant driver across CPU and off-CPU wait before code changes, eliminates avoidable work before reaching for caches or low-level tricks, isolates one coherent lever per pass without ceremony on trivial independent wins, and re-profiles as bottlenecks shift. Correctness, edge cases and readability hold by default: hot-path semantics are pinned proportionally to risk, non-free semantic, dependency or resource trade-offs wait for explicit user consent, dead ends revert cleanly, and optimizations touching shared state, persistence, deployable settings or earned caches preserve rolling compatibility, deploy safety and cache survivability without adding rollout ceremony to private local tuning. Semantics-preserving performance defects are fixed while functional bugs, incompatible live cutovers and structural ceilings route cleanly with empirical cost accounting, and temporary profiling scaffolding comes down before exit. Optimize ends inside the local workspace once the budget holds, causal local gains are proved with transfer bounds named, marginal return turns negative or a structural ceiling is established — backed by reproducible evidence, passing correctness checks, deterministic regression guardrails and any deploy prerequisites, trade-offs or headroom named cleanly, without mutating live production unasked.

It falls short when it dives into local tuning while active live degradation burns, runs heavy or mutating probes against live shared systems, edits code without aligning which metric matters, guesses bottlenecks without profiling or misses off-CPU wait and contention, relies on toy workloads, averages that hide tails, run-to-run noise, distorted runs or proxy overfitting, overclaims small local runs as proof that production targets hold, bundles multiple tweaks or structural cleanups into unattributed complexity, lets headline drops silently shift cost or regress semantics and counter-metrics, treats shared formats or earned caches as private edits, ships blocking DDL unflagged, masks avoidable waste or underlying bugs behind caches, surrenders on hunch, or leaves temporary scaffolding behind or fragile wins unguarded. It overshoots when it demands invented targets upfront on directional asks, chases impossible local production parity or benchmark theater, tunes cold paths or chases diminishing returns past the budget, splits trivial independent wins into pass ceremony, keeps complexity that failed to pay off, refuses user-approved trade-offs when exact semantics dominate cost, wires flaky timing gates into CI, imposes rolling-deploy or cache ceremony onto private local tuning, sneaks redesigns into local tuning, halts calm-water tuning over chronic slowness or punts tractable local waste upstream, or mutates live production unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/robustness.md`
- `../shared/coherence.md`
- `../shared/craft.md`

**Conditional.** Read a file in full only when its condition holds (for domain disciplines, apply them to local tuning inside the agreed surface and route structural ceilings upstream rather than redesigning):

- `../shared/diagnosis.md` — when an unexpected regression, contention anomaly, leak or benchmark divergence resists quick inspection
- `../disciplines/scale-and-performance.md` — when tuning latency-sensitive hot paths, high-throughput or skewed workloads, high-volume datasets, caching, fan-out topologies, partitioning or material infrastructure and metered-API costs
- `../disciplines/concurrency-and-distribution.md` — when tuning concurrent execution, shared mutable state, locks, queues, background workers or cross-process coordination
- `../disciplines/probabilistic-systems.md` — when tuning non-deterministic, ML, LLM, RAG, ranked-search or agentic pipelines, retrieval paths or model-backed latency and cost trade-offs

#### Measurement

Every optimization aligns early on the target metric — grounding stopping bounds with a cheap initial profile on directional asks — and rests on safe, controlled observation backed by representative baselines or local causal proof with explicit transfer bounds, scaling rigor to the uncertainty.

*Falls short:* tuning without aligning the target metric, toy or warm workloads, averaging away tail behavior, chasing run-to-run noise, optimizing isolated proxies that diverge from end-to-end cost, overclaiming small local runs as production proof, distorted runs, or heavy and mutating live probes. *Overshoots:* demanding invented numeric targets upfront before an initial profile on directional asks, chasing impossible local production parity, or building synthetic load rigs and benchmark theater.

Why: intuition about bottlenecks and single-run averages are reliably wrong, and unsafe live probes risk outages; only safe, metric-aligned, controlled and honestly bounded evidence shows where cost truly lives and what local runs actually prove.

**Desirable**

- **Performance budget:** aligns early on which observable metric matters; honors an explicit target when given, or uses a cheap initial profile on directional asks to expose dominant cost drivers and headroom so a concrete stopping boundary rests on real numbers.
- **Representative baseline:** draws on cheap, load-safe existing production telemetry, traces, query plans or cost breakdowns — asking for tight, safe snapshots when production evidence sits behind user-only access — and measures repeatably at realistic data scale, distribution skew, concurrency, build mode and cold or warm state where locally reproducible.
- **External validity:** when real production scale, data skew or contention cannot be reproduced locally, proves causal local cost reductions — query count, plan shape, allocations or lock hold time — and states the transfer bound explicitly, naming what still requires confirmation under staging, shadow or canary traffic.
- **Tail awareness:** full distributions, upper percentiles, worst-case behavior, cold starts and allocation spikes are tracked alongside medians rather than trusting averages alone.
- **Controlled benchmark:** warm-up, cache state, compiler dead-code elimination, profiler overhead, ambient load and run-to-run variance stay controlled — using paired or interleaved runs where needed — so measured deltas clear the noise floor.

**Undesirable**

- **Budget interrogation:** demanding an invented numeric target upfront on a directional ask before a cheap initial profile reveals the real cost breakdown and feasible headroom.
- **Toy benchmark:** measuring on tiny inputs, uniform distributions, warm caches, debug builds or synthetic loops that miss real scale, I/O, contention or tail behavior.
- **Micro-benchmark trap:** optimizing isolated micro-timings or proxy counters that vanish, get eliminated or reverse under real end-to-end execution.
- **Over-extrapolation:** presenting small or uncontended local runs as proof that production targets hold instead of proving causal cost reductions and naming what still needs staging or canary confirmation.
- **Flaw of averages:** celebrating a mean or median drop while upper percentiles, cold misses or memory spikes stay flat or worsen.
- **Noise chasing:** claiming a win from a delta inside run-to-run variance or a handful of noisy runs instead of separating real signal from noise.
- **Measurement distortion:** letting profiler overhead, debug flags, ambient load or unisolated state corrupt the measured signal.
- **Live-probe hazard:** running heavy profilers, load generators, verbose hot-path tracing, cache flushes, or locking and mutating queries against live or shared environments.
- **Benchmark theater:** stalling to chase impossible local production parity, building heavy synthetic load rigs or over-engineering statistical harnesses when safe production evidence, a cheap causal proof or staging and canary confirmation settles the decision.

#### Critical path

Profiling locates the dominant cost driver across CPU, I/O, contention and wait before code changes and re-checks as bottlenecks shift, eliminating avoidable work first and confining specialization strictly to proven hot paths.

*Falls short:* folklore-driven tuning without profiling, profiling only CPU while wall time sits in wait or contention, masking avoidable waste behind caches, or tuning yesterday's hotspot after the bottleneck moved. *Overshoots:* specializing cold paths or grinding on minor cost fractions that cannot move the end-to-end metric.

Why: one algorithmic, I/O or structural elimination beats twenty micro-tricks, and every optimization on a cold path pays permanent complexity for negligible end-to-end return.

**Desirable**

- **Profile, don't guess:** a profiler, trace, off-CPU or wait breakdown, query plan, build timeline, bundle map or cost breakdown isolates the dominant driver before touching code and re-profiles after each win as bottlenecks shift.
- **Amdahl's law:** effort targets the dominant share of end-to-end cost rather than tuning a minor fraction that cannot move the overall metric.
- **Algorithmic leverage:** avoidable queries, I/O, quadratic scans, allocations, bloated dependencies and repeated build work are eliminated before reaching for caching, concurrency or low-level tricks.
- **Hot path focus:** specialization stays confined to the proven critical path while cold paths remain plain and readable.

**Undesirable**

- **Blind optimization:** editing code during a tuning pass on folklore or intuition of what looks slow without profiling or measuring before and after.
- **Off-CPU blind spot:** profiling only on-CPU execution while dominant wall time sits in I/O wait, lock contention, queueing, garbage-collection pauses or serial build-graph edges.
- **Stale profile:** continuing to tune an earlier hotspot after prior wins shifted the dominant bottleneck elsewhere.
- **Polishing the cold path:** complicating rarely executed code or low-impact helpers that barely move the end-to-end metric.
- **Cache-first reflex:** layering on caching with its staleness, memory, invalidation, cold-miss and thundering-herd costs before eliminating avoidable work underneath.

#### Payback

Each coherent lever is tested cleanly enough to attribute cause and effect, kept only when verified gain earns its ongoing complexity, bounded by the budget and protected by deterministic regression guardrails.

*Falls short:* bundling speculative tweaks or structural cleanups so dead weight rides along on a winner, or landing fragile wins with no guardrail. *Overshoots:* splitting trivial, deterministically independent eliminations into pass ceremony, keeping fast-paths that failed to pay off, tuning past the budget on diminishing returns, or wiring hardware-sensitive wall-clock timing gates into shared CI.

Why: every fast-path left behind charges maintenance tax forever; only isolated attribution, honest reverts and deterministic guardrails keep wins real and durable.

**Desirable**

- **Isolated lever:** one coherent optimization hypothesis is measured per pass — kept apart from unrelated structural cleanups — so cause and effect remain attributable and dead complexity never rides along on a real winner; trivial, deterministically independent eliminations need not be split into pass ceremony.
- **Keep or revert:** a change stays only when verified end-to-end gain earns its complexity and operational tax; dead ends revert cleanly without sunk-cost attachment.
- **Regression guardrail:** surviving wins leave proportional, deterministic protection against silent backsliding through query-count bounds, bundle budgets, allocation limits, plan checks or reproducible benchmark commands.

**Undesirable**

- **Shotgun tuning:** bundling multiple speculative tweaks or unrelated structural cleanups into one measurement pass so zero-gain or harmful complexity hides behind one real win.
- **Complexity hangover:** leaving complicated fast-paths, custom pools, unsafe tricks or extra tuning knobs behind after measurement showed negligible or negative gain.
- **Tuning past budget:** chasing diminishing returns once the agreed target is met or marginal gain no longer pays for added complexity.
- **Unguarded win:** landing a sensitive hot-path optimization with no deterministic guardrail or recorded baseline, leaving routine future edits to regress it silently.
- **Flaky timing gate:** wiring hardware-sensitive wall-clock latency assertions into shared CI so runner jitter blocks unrelated work.

#### Safeguards

Optimizations preserve hot-path correctness and coupled counter-metrics by default, gating non-free semantic or resource trade-offs on explicit user consent without blocking user-approved relaxations.

*Falls short:* rewriting unpinned hot paths, silent semantic drift, whack-a-mole counter-metric regressions, or shifting cost onto another tier instead of eliminating it. *Overshoots:* refusing to surface or honor explicit user-approved bounded trade-offs when exact semantics dominate cost.

Why: faster wrong results and hidden cross-tier cost shifts trade visible speed for silent damage, while dogmatic invariance blocks high-leverage trade-offs the user would gladly choose.

**Desirable**

- **Correctness pin:** verifies a trustworthy green baseline first — pausing on broken or flaky affected ground — and pins hot-path semantics and edge cases proportionally to risk before rewriting algorithms, queries, caching or concurrency.
- **Counter-metrics:** coupled resources and costs — tail latency versus throughput, memory, write amplification, contention, cold-miss cost, downstream load and billing lines — stay tracked alongside the headline metric.
- **Explicit trade-off:** correctness and semantics hold by default, and any gain that bends freshness, consistency, durability or accuracy, or introduces new runtime dependencies, infrastructure tiers or material memory, cold-miss or maintenance cost, goes to the user for consent before committing.

**Undesirable**

- **Whack-a-mole:** celebrating a headline drop while silently regressing tail latency, memory, cold-miss cost or contention, or shifting cost onto another tier, build phase or billing line.
- **Silent semantic shift:** buying speed by rewriting unpinned hot paths or quietly degrading accuracy, ordering, freshness, durability, tenant isolation, validation or edge cases without user consent.
- **Trade-off refusal:** withholding a clean approximation, bounded staleness or explicit resource trade-off, or refusing to honor one the user approves, when exact semantics is the proven dominant cost driver.

#### Operational fit

Legitimate local optimizations touching shared state, persistence, deployable runtime settings or earned caches stay safe across rolling deploys, deploy-time locks, cache expiry and cold starts, without imposing rollout ceremony onto purely private local tuning.

*Falls short:* changing shared cached or in-flight formats as if private, landing blocking DDL or unflagged deploy prerequisites, or adding an earned cache without invalidation discipline, bounded footprint, stampede protection and cold-start survivability. *Overshoots:* imposing rolling-deploy shims, online-DDL choreography or distributed-cache machinery onto purely private local tuning with no shared live state.

Why: an optimization that passes every local benchmark and test can still lock a hot table at deploy time, break mixed-version rolling deploys or collapse an origin on cache expiry — while applying shared-state ceremony to purely private code adds needless drag.

**Desirable**

- **Rolling coexistence:** optimizations altering shared cache keys or values, serializers, sessions, queued or in-flight payloads or persisted shapes keep old and new versions compatible across rolling deploys and rollbacks — using additive shapes or versioned cache namespaces locally, and routing genuinely incompatible live cutovers to phased migration.
- **Deploy safety:** new indexes, DDL, pool or memory adjustments and warm-up steps account for deploy-time blast radius — favoring online, non-blocking index creation with bounded lock waits and naming out-of-band DDL sequencing, config prerequisites and warm-up steps clearly for release.
- **Earned-cache hygiene:** any earned cache, memoizer or precomputed projection carries bounded memory and eviction, scoped keys, coherent invalidation or user-approved staleness, stampede protection and origin survivability across cold starts or flushes.

**Undesirable**

- **Lockstep optimization:** altering a shared cache format, key schema, serializer, in-flight payload or persisted shape as if purely private so mixed-version rolling deploys or rollbacks fail or read corrupt entries.
- **Deploy-time shock:** shipping blocking index or schema DDL on hot tables or unflagged pool, memory or warm-up shifts that pass locally yet lock or destabilize production at deploy time.
- **Fragile cache:** adding an earned cache without memory bounds, coherent invalidation or approved staleness, stampede protection or cold-cache survivability so expiry, deploy flushes or miss storms collapse the origin.
- **Operational theater:** imposing multi-version compatibility shims, online-DDL choreography or distributed-cache machinery onto purely private in-process code, local CLIs, build pipelines or bundle-size tuning with no shared live state.

#### Boundaries

Tractable local waste is eliminated directly inside the local workspace while active live degradation pauses immediately for containment, and defects, speculative architecture gambles, incompatible live cutovers, structural ceilings and adjacent missions route cleanly without sneaking redesigns or surrendering on hunch.

*Falls short:* tuning locally while active live degradation burns uncontained, tuning around underlying bugs, declaring a structural ceiling on hunch without empirical cost accounting, sneaking architectural or multi-phase schema redesign inside local tuning, or crossing into adjacent missions or unapproved live production changes. *Overshoots:* halting calm-water tuning over chronic or already-contained slowness as if an active incident were burning, or bouncing tractable local waste upstream before exhausting measured local leverage.

Why: tuning through an active outage, masking bugs or improvising architecture trades visible speed for active harm and unowned debt, while a proved structural ceiling is a real engineering answer rather than a cue for hunch surrender, false crisis pauses or premature punting.

**Desirable**

- **Live-degradation gate:** halts local optimization immediately for operational containment whenever active live degradation — worsening latency, saturation, timeouts or cascading brownouts — is burning now; proceeds calmly on chronic, steady-state or already-contained slowness while keeping any active containment overrides in view so they neither distort baselines nor go forgotten.
- **Fix, don't mask:** when profiling uncovers a leak, broken cache key, runaway retry or misconfiguration, fixes strictly semantics-preserving performance defects directly while routing functional defects out rather than tuning around them.
- **Structural ceiling:** when local tuning hits a contract, schema, consistency-model or architectural wall, remaining cost is proved empirically and handed upstream with hard numbers rather than forced with hacks or abandoned on hunch.
- **Tuning boundary:** lands tractable local wins — including rolling-safe additive indexes and versioned cache keys — inside the local workspace without mutating shared or live environments unasked; speculative engine or algorithm gambles route to a disposable trial, incompatible live cutovers to phased migration, and broader structural, survivability or test-suite campaigns to the right work.

**Undesirable**

- **Tuning in the fire:** diving into local profiling, benchmarking or code tuning while active live degradation burns uncontained.
- **Tuning around a bug:** layering caches, pools, throttles or fast-paths over a broken mechanism instead of addressing or routing the underlying defect.
- **Hunch surrender:** declaring a structural ceiling or abandoning the budget on intuition without empirical cost accounting proving where remaining cost lives.
- **Stealth re-architecture:** quietly altering public contracts, persisted schemas, consistency guarantees or system architecture inside local tuning instead of pausing to settle shape with the user.
- **Premature escalation:** bouncing tractable local waste upstream for redesign before exhausting measured local leverage, or escalating chronic or already-contained slowness to emergency containment as if an active outage were burning.
