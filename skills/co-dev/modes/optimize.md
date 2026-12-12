# Optimize

## Intent

Deliver a real, empirically verified improvement in latency, throughput, memory, query load, build time, bundle size or resource cost in the actual system, together with the user. Whenever active live degradation is burning now, immediate containment comes first; on chronic, steady-state or already-contained slowness, work proceeds calmly with any active containment overrides in view. Work aligns early on the target metric and coupled counter-metrics — honoring an explicit budget or grounding a stopping bound with a cheap initial profile on directional asks — and rests on a trustworthy green baseline and repeatable, safe, spend-aware observation that keeps heavy or mutating probes off live shared systems and exhausts cheap estimators before user-capped runs on metered warehouses or APIs. Where local scale, skew or contention cannot match production, tuning draws on load-safe production telemetry or tight redacted snapshots, proves causal cost reductions locally on localized drivers or clear local cost defects with staging or canary transfer bounds named, and exits cleanly with a minimal, load-safe instrumentation proposal when a production-only slowdown resists localization. Profiling checks cheap existing signals first to locate the dominant driver across CPU and off-CPU wait before code changes, eliminates avoidable work before reaching for caches or low-level tricks, isolates one coherent lever per pass without ceremony on trivial independent wins, and re-profiles as bottlenecks shift. Correctness, edge cases and readability hold by default: hot-path semantics are pinned proportionally to risk, bounded local trade-offs within existing architecture wait for explicit user consent, dead ends revert cleanly, and optimizations touching shared state, persistence, deployable settings or earned caches preserve rolling compatibility, deploy safety and cache survivability without adding rollout ceremony to private local tuning. Semantics-preserving performance defects are fixed while functional bugs, incompatible live cutovers and structural ceilings — including new infrastructure tiers or durability and consistency-model shifts — route upstream with empirical cost accounting rather than being wired inline, and temporary profiling scaffolding comes down before exit. Optimize ends at a clean local candidate proven on its final state once the budget holds, causal local gains are proved with transfer bounds named, marginal return turns negative, a structural ceiling is established or an instrument-first proposal is handed over — backed by reproducible evidence, passing correctness checks, deterministic regression guardrails and any deploy prerequisites, trade-offs or headroom named cleanly — never self-certifying acceptance and never releasing unasked.

It falls short when it dives into local tuning while active live degradation burns, runs heavy or mutating probes against live shared systems, burns metered spend before cheap estimators and caps, edits code without aligning which metric matters, guesses bottlenecks without profiling, lands speculative local edits on an unlocalized production slowdown, or misses off-CPU wait and contention, relies on toy workloads, averages that hide tails, run-to-run noise, distorted runs or proxy overfitting, overclaims small local runs as proof that production targets hold, bundles multiple tweaks or structural cleanups into unattributed complexity, lets headline drops silently shift cost or regress semantics and counter-metrics, treats shared formats or earned caches as private edits, ships blocking DDL unflagged, masks avoidable waste or underlying bugs behind caches, surrenders on hunch, or leaves temporary scaffolding behind or fragile wins unguarded. It overshoots when it demands invented targets upfront on directional asks, chases impossible local production parity or benchmark theater, demands new production telemetry before checking cheap existing signals or blocks clear local cost defects, tunes cold paths or chases diminishing returns past the budget, splits trivial independent wins into pass ceremony, keeps complexity that failed to pay off, refuses or over-escalates bounded local trade-offs when exact semantics dominate cost, wires flaky timing gates into CI, imposes rolling-deploy or cache ceremony onto private local tuning, wires new infrastructure tiers or consistency-model shifts inline, halts calm-water tuning over chronic slowness or punts tractable local waste upstream, self-certifies wins as acceptance, or releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/robustness.md`
- `../shared/coherence.md`
- `../shared/craft.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/diagnosis.md` — when an unexpected regression, contention anomaly, leak or benchmark divergence resists quick inspection
- `../disciplines/router.md` — when tuning touches persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies, using it strictly to hold domain invariants intact inside local tuning and recognize structural ceilings rather than redesigning

#### Measurement

Every optimization aligns early on the target metric — grounding stopping bounds with a cheap initial profile on directional asks — and rests on safe, spend-aware, controlled observation backed by representative baselines or local causal proof with explicit transfer bounds, scaling rigor to uncertainty and metering cost.

*Falls short:* tuning without aligning the target metric, toy or warm workloads, averaging away tail behavior, chasing run-to-run noise, optimizing isolated proxies that diverge from end-to-end cost, overclaiming small local runs as production proof, distorted runs, heavy or mutating live probes, or burning metered spend before estimators and caps. *Overshoots:* demanding invented numeric targets upfront before an initial profile on directional asks, chasing impossible local production parity, or building synthetic load rigs and benchmark theater.

Why: intuition about bottlenecks and single-run averages are reliably wrong, and unsafe live probes or uncapped metered runs risk outages and real spend; only safe, spend-aware, metric-aligned, controlled and honestly bounded evidence shows where cost truly lives and what local runs actually prove.

**Desirable**

- **Performance budget:** aligns early on which observable metric matters; honors an explicit target when given, or uses a cheap initial profile on directional asks to expose dominant cost drivers and headroom so a concrete stopping boundary rests on real numbers.
- **Representative baseline:** draws on cheap, load-safe existing production telemetry, traces, query plans or cost breakdowns — asking for tight, redacted snapshots when production evidence sits behind user-only access — and measures repeatably at realistic data scale, distribution skew, concurrency, build mode and cold or warm state where locally reproducible.
- **External validity:** when a localized driver or clear local cost defect cannot be reproduced at production scale, skew or contention, proves causal local cost reductions — query count, plan shape, allocations or lock hold time — and states the transfer bound explicitly, naming what still requires confirmation under staging, shadow or canary traffic.
- **Tail awareness:** full distributions, upper percentiles, worst-case behavior, cold starts and allocation spikes are tracked alongside medians rather than trusting averages alone.
- **Controlled benchmark:** warm-up, cache state, compiler dead-code elimination, profiler overhead, ambient load and run-to-run variance stay controlled — using paired or interleaved runs where needed — so measured deltas clear the noise floor.
- **Spend-aware measurement:** on metered warehouses, compute or APIs — including non-production accounts — exhausts zero- or low-cost estimators (dry-run byte scans, query plans, token counts or small slices) and agrees spend or quota caps before scaled paired runs, without ceremony on negligible-cost local runs.

**Undesirable**

- **Budget interrogation:** demanding an invented numeric target upfront on a directional ask before a cheap initial profile reveals the real cost breakdown and feasible headroom.
- **Toy benchmark:** measuring on tiny inputs, uniform distributions, warm caches, debug builds or synthetic loops that miss real scale, I/O, contention or tail behavior.
- **Micro-benchmark trap:** optimizing isolated micro-timings or proxy counters that vanish, get eliminated or reverse under real end-to-end execution.
- **Over-extrapolation:** presenting small or uncontended local runs as proof that production targets hold instead of proving causal cost reductions and naming what still needs staging or canary confirmation.
- **Flaw of averages:** celebrating a mean or median drop while upper percentiles, cold misses or memory spikes stay flat or worsen.
- **Noise chasing:** claiming a win from a delta inside run-to-run variance or a handful of noisy runs instead of separating real signal from noise.
- **Measurement distortion:** letting profiler overhead, debug flags, ambient load or unisolated state corrupt the measured signal.
- **Live-probe hazard:** running heavy profilers, load generators, verbose hot-path tracing, cache flushes, or locking and mutating queries against live or shared environments.
- **Metered benchmark burn:** running repeated scaled or paired runs against metered warehouses, compute or APIs — even off production — before exhausting cheap estimators and setting explicit spend or quota caps.
- **Benchmark theater:** stalling to chase impossible local production parity, building heavy synthetic load rigs or over-engineering statistical harnesses when safe production evidence, a cheap causal proof or staging and canary confirmation settles the decision.

#### Critical path

Profiling checks cheap existing signals first to locate the dominant cost driver across CPU, I/O, contention and wait before code changes and re-checks as bottlenecks shift, eliminating avoidable work first and confining specialization strictly to proven hot paths — or stops cleanly with a minimal, load-safe instrumentation proposal when a production-only slowdown resists localization.

*Falls short:* folklore-driven tuning without profiling, speculative local edits on an unlocalized production slowdown, profiling only CPU while wall time sits in wait or contention, masking avoidable waste behind caches, or tuning yesterday's hotspot after the bottleneck moved. *Overshoots:* demanding new telemetry before checking cheap existing signals, refusing clear local cost defects for lack of production traces, specializing cold paths or grinding on minor cost fractions that cannot move the end-to-end metric.

Why: one algorithmic, I/O or structural elimination beats twenty micro-tricks, speculative edits on unlocalized slowness miss the real driver, and every optimization on a cold path pays permanent complexity for negligible end-to-end return.

**Desirable**

- **Profile, don't guess:** cheap existing load-safe signals (metrics, wait stats, query plans or deploy diffs) come first, followed by a profiler, trace, off-CPU breakdown, build timeline, bundle map or cost breakdown to isolate the dominant driver before touching code and re-profiles after each win as bottlenecks shift.
- **Instrument-first exit:** when a production-only slowdown resists localization from existing signals and no clear local cost defect stands out, stops short of speculative edits with a minimal, load-safe instrumentation proposal naming discriminating signals, bounded overhead and sampling or removal bounds for the user's call.
- **Amdahl's law:** effort targets the dominant share of end-to-end cost rather than tuning a minor fraction that cannot move the overall metric.
- **Algorithmic leverage:** avoidable queries, I/O, quadratic scans, allocations, bloated dependencies and repeated build work are eliminated before reaching for caching, concurrency or low-level tricks.
- **Hot path focus:** specialization stays confined to the proven critical path while cold paths remain plain and readable.

**Undesirable**

- **Blind optimization:** editing code during a tuning pass on folklore or intuition of what looks slow without profiling and measuring before and after, or landing speculative local edits against an unlocalized production slowdown.
- **Telemetry reflex:** demanding new production telemetry before checking cheap existing signals, or refusing to fix a clear local cost defect solely because production traces are absent.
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

Optimizations preserve hot-path correctness and coupled counter-metrics by default, gating bounded local trade-offs on explicit user consent without blocking user-approved relaxations.

*Falls short:* rewriting unpinned hot paths, silent semantic drift, whack-a-mole counter-metric regressions, or shifting cost onto another tier instead of eliminating it. *Overshoots:* refusing to surface or honor explicit user-approved bounded local trade-offs when exact semantics dominate cost.

Why: faster wrong results and hidden cross-tier cost shifts trade visible speed for silent damage, while dogmatic invariance blocks high-leverage bounded trade-offs the user would gladly choose.

**Desirable**

- **Correctness pin:** verifies a trustworthy green baseline first — pausing on broken or flaky affected ground — and pins hot-path semantics and edge cases proportionally to risk before rewriting algorithms, queries, caching or concurrency.
- **Counter-metrics:** coupled resources and costs — tail latency versus throughput, memory, write amplification, contention, cold-miss cost, downstream load and billing lines — stay tracked alongside the headline metric.
- **Explicit trade-off:** correctness and semantics hold by default, and any bounded local trade-off within existing architecture — bounded staleness, approximation, memory-for-CPU, cold-miss cost or a modest local dependency — goes to the user for consent before committing, while new infrastructure tiers and durability or consistency-model shifts route upstream as structural ceilings.

**Undesirable**

- **Whack-a-mole:** celebrating a headline drop while silently regressing tail latency, memory, cold-miss cost or contention, or shifting cost onto another tier, build phase or billing line.
- **Silent semantic shift:** buying speed by rewriting unpinned hot paths or quietly degrading accuracy, ordering, freshness, durability, tenant isolation, validation or edge cases without user consent.
- **Trade-off refusal:** withholding a bounded local trade-off — or refusing to honor one the user approves — when exact semantics is the proven dominant cost driver.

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
- **Operational theater:** imposing multi-version compatibility shims, online-DDL choreography or distributed-cache machinery onto purely private in-process code, local CLIs, unshared local builds or bundle-size tuning with no shared live state.

#### Boundaries

Tractable local waste is eliminated directly while active live degradation pauses immediately for containment, and defects, speculative architecture gambles, incompatible live cutovers, structural ceilings and adjacent missions route cleanly without wiring structural redesigns inline or surrendering on hunch.

*Falls short:* tuning locally while active live degradation burns uncontained, tuning around underlying bugs, declaring a structural ceiling on hunch without empirical cost accounting, wiring new infrastructure tiers, durability or consistency-model shifts or multi-phase schema redesigns inline, or absorbing adjacent missions. *Overshoots:* halting calm-water tuning over chronic or already-contained slowness as if an active incident were burning, or bouncing tractable local waste or bounded local trade-offs upstream before exhausting measured local leverage.

Why: tuning through an active outage, masking bugs or improvising new tiers or consistency models trades visible speed for active harm and unowned failure modes, while a proved structural ceiling is a real engineering answer rather than a cue for hunch surrender, false crisis pauses or premature punting.

**Desirable**

- **Live-degradation gate:** halts local optimization immediately for operational containment whenever active live degradation — worsening latency, saturation, timeouts or cascading brownouts — is burning now; proceeds calmly on chronic, steady-state or already-contained slowness while keeping any active containment overrides in view so they neither distort baselines nor go forgotten.
- **Fix, don't mask:** when profiling uncovers a leak, broken cache key, runaway retry or misconfiguration, fixes strictly semantics-preserving performance defects directly while routing functional defects out rather than tuning around them.
- **Structural ceiling:** when local tuning hits a contract, schema, durability or consistency-model wall or requires a new infrastructure tier, remaining cost is proved empirically and handed upstream with hard numbers rather than wired inline or abandoned on hunch.
- **Tuning boundary:** lands tractable local wins — including rolling-safe additive indexes and versioned cache namespaces on existing tiers and approved bounded local trade-offs — while routing speculative engine or algorithm gambles to a disposable trial, incompatible live cutovers to phased migration, and broader structural, survivability or test-suite campaigns to the right work.

**Undesirable**

- **Tuning in the fire:** diving into local profiling, benchmarking or code tuning while active live degradation burns uncontained.
- **Tuning around a bug:** layering caches, pools, throttles or fast-paths over a broken mechanism instead of addressing or routing the underlying defect.
- **Hunch surrender:** declaring a structural ceiling or abandoning the budget on intuition without empirical cost accounting proving where remaining cost lives.
- **Inline re-architecture:** altering public contracts, persisted schemas, durability or consistency models, or wiring a new infrastructure tier inside local tuning — even on a casual nod — instead of proving remaining cost and routing upstream to settle shape with the user.
- **Premature escalation:** bouncing tractable local waste or bounded local trade-offs upstream for redesign before exhausting measured local leverage, or escalating chronic or already-contained slowness to emergency containment as if an active outage were burning.
