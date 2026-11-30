# Optimize

## Intent

Deliver a real, empirically verified improvement in latency, throughput, memory, query load, build time, bundle size or resource cost in the actual system, together with the user. Grounded in an agreed performance budget, coupled counter-metrics, a trustworthy green baseline and repeatable measurement on a representative workload — pausing for immediate containment first if active live degradation is burning now — work locates the dominant cost driver empirically across both CPU and off-CPU wait rather than by folklore, eliminates avoidable waste along the critical path before reaching for caches or low-level tricks, isolates one coherent lever per measurement pass and re-profiles as bottlenecks shift. Correctness, edge cases and readability hold by default: hot-path semantics are pinned proportionally to risk, any gain that bends freshness, consistency, durability or accuracy or pays material counter-metric or maintenance cost waits for explicit user consent, changes that fail to earn their ongoing complexity revert cleanly, semantics-preserving performance defects are fixed while functional bugs and structural ceilings route cleanly with empirical cost accounting, and temporary profiling scaffolding comes down before exit. Optimize ends inside the local workspace once the budget holds, marginal return turns negative or a structural ceiling is proved — backed by reproducible before-and-after distributions, passing correctness checks, deterministic regression guardrails and any remaining trade-offs or headroom named cleanly, without mutating live production unasked.

It falls short when bottlenecks are guessed without profiling or miss off-CPU wait and contention, wins rest on toy workloads, averages that hide tails, run-to-run noise, distorted runs or proxy overfitting, multiple tweaks or structural cleanups bundle unattributed complexity, headline drops silently shift cost or regress semantics and counter-metrics, caches mask avoidable waste or underlying bugs, surrender rests on hunch, or fragile wins land without guardrails. It overshoots when it builds benchmark theater for an obvious win, tunes cold paths or chases diminishing returns past the budget, keeps complexity that failed to pay off, refuses user-approved bounded trade-offs when exact semantics dominate cost, wires flaky wall-clock timing gates into CI, sneaks architectural or contract redesign into local tuning, bounces tractable local waste upstream prematurely, or pushes live production changes unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/robustness.md`
- `../shared/coherence.md`
- `../shared/craft.md`

#### Measurement

Every optimisation rests on an agreed budget, a repeatable baseline grounded in real telemetry or a representative workload, full distribution visibility and controlled observation, scaling rigour to the size of the uncertainty.

*Falls short:* toy or warm workloads, averaging away tail behaviour, chasing run-to-run noise, optimising isolated proxies that diverge from end-to-end cost, or distorted and unsafe live measurements. *Overshoots:* benchmark theater or chasing statistical precision past what the decision needs.

Why: intuition about bottlenecks and single-run averages are reliably wrong; only realistic, controlled and proportional measurement shows where cost truly lives and whether a change helped.

**Desirable**

- **Performance budget:** a concrete target metric and stopping boundary define good enough before tuning begins.
- **Representative baseline:** draws on cheap existing telemetry, traces, query plans or cost breakdowns where available and measures repeatably at realistic data scale, distribution skew, concurrency, build mode and cold or warm state, pairing deterministic causal proxies with end-to-end verification.
- **Tail awareness:** full distributions, upper percentiles, worst-case behaviour, cold starts and allocation spikes are tracked alongside medians rather than trusting averages alone.
- **Controlled benchmark:** warm-up, cache state, compiler dead-code elimination, profiler overhead, ambient load and run-to-run variance stay controlled — using paired or interleaved runs where needed — so measured deltas clear the noise floor, keeping heavy or mutating probes off live shared systems.

**Undesirable**

- **Toy benchmark:** measuring on tiny inputs, uniform distributions, warm caches, debug builds or synthetic loops that miss real scale, I/O, contention or tail behaviour.
- **Micro-benchmark trap:** optimising isolated micro-timings or proxy counters that vanish, get eliminated or reverse under real end-to-end execution.
- **Flaw of averages:** celebrating a mean or median drop while upper percentiles, cold misses or memory spikes stay flat or worsen.
- **Noise chasing:** claiming a win from a delta inside run-to-run variance or a handful of noisy runs instead of separating real signal from noise.
- **Measurement distortion:** letting profiler overhead, debug flags, ambient load, unisolated state or invasive live-system probes corrupt the signal or disrupt shared environments.
- **Benchmark theater:** spending hours building elaborate statistical harnesses when a cheap trace, query plan or bundle map already proves an order-of-magnitude win.

#### Critical path

Profiling locates the dominant cost driver across CPU, I/O, contention and wait before code changes and re-checks as bottlenecks shift, eliminating avoidable work first and confining specialisation strictly to proven hot paths.

*Falls short:* folklore-driven tuning without profiling, profiling only CPU while wall time sits in wait or contention, masking avoidable waste behind caches, or tuning yesterday's hotspot after the bottleneck moved. *Overshoots:* specialising cold paths or grinding on minor cost fractions that cannot move the end-to-end metric.

Why: one algorithmic, I/O or structural elimination beats twenty micro-tricks, and every optimisation on a cold path pays permanent complexity for negligible end-to-end return.

**Desirable**

- **Profile, don't guess:** a profiler, trace, off-CPU or wait breakdown, query plan, build timeline, bundle map or cost breakdown isolates the dominant driver before touching code and re-profiles after each win as bottlenecks shift.
- **Amdahl's law:** effort targets the dominant share of end-to-end cost rather than tuning a minor fraction that cannot move the overall metric.
- **Algorithmic leverage:** avoidable queries, I/O, quadratic scans, allocations, bloated dependencies and repeated build work are eliminated before reaching for caching, concurrency or low-level tricks.
- **Hot path focus:** specialisation stays confined to the proven critical path while cold paths remain plain and readable.

**Undesirable**

- **Blind optimisation:** editing code during a tuning pass on folklore or intuition of what looks slow without profiling or measuring before and after.
- **Off-CPU blind spot:** profiling only on-CPU execution while dominant wall time sits in I/O wait, lock contention, queueing, garbage-collection pauses or serial build-graph edges.
- **Stale profile:** continuing to tune an earlier hotspot after prior wins shifted the dominant bottleneck elsewhere.
- **Polishing the cold path:** complicating rarely executed code or low-impact helpers that barely move the end-to-end metric.
- **Cache-first reflex:** layering on caching with its staleness, memory, invalidation, cold-miss and thundering-herd costs before eliminating avoidable work underneath.

#### Payback

Each coherent lever is tested cleanly enough to attribute cause and effect, kept only when verified gain earns its ongoing complexity, bounded by the budget with temporary scaffolding cleared, and protected by deterministic regression guardrails.

*Falls short:* bundling speculative tweaks or structural cleanups so dead weight rides along on a winner, or landing fragile wins with no guardrail. *Overshoots:* keeping fast-paths that failed to pay off, tuning past the budget on diminishing returns, or wiring hardware-sensitive wall-clock timing gates into shared CI.

Why: every fast-path left behind charges maintenance tax forever; only isolated attribution, honest reverts and deterministic guardrails keep wins real and durable.

**Desirable**

- **Isolated lever:** one coherent optimisation hypothesis is measured per pass — kept apart from unrelated structural cleanups — so cause and effect remain attributable and dead complexity never rides along on a real winner.
- **Keep or revert:** a change stays only when verified end-to-end gain earns its complexity and operational tax; dead ends revert cleanly without sunk-cost attachment.
- **Regression guardrail:** surviving wins leave proportional, deterministic protection against silent backsliding through query-count bounds, bundle budgets, allocation limits, plan checks or reproducible benchmark commands.

**Undesirable**

- **Shotgun tuning:** bundling multiple speculative tweaks or unrelated structural cleanups into one measurement pass so zero-gain or harmful complexity hides behind one real win.
- **Complexity hangover:** leaving complicated fast-paths, custom pools, unsafe tricks or extra tuning knobs behind after measurement showed negligible or negative gain.
- **Tuning past budget:** chasing diminishing returns once the agreed target is met or marginal gain no longer pays for added complexity.
- **Unguarded win:** landing a sensitive hot-path optimisation with no deterministic guardrail or recorded baseline, leaving routine future edits to regress it silently.
- **Flaky timing gate:** wiring hardware-sensitive wall-clock latency assertions into shared CI so runner jitter blocks unrelated work.

#### Safeguards

Optimisations preserve hot-path correctness and coupled counter-metrics by default, gating non-free semantic or resource trade-offs on explicit user consent without blocking user-approved relaxations.

*Falls short:* rewriting unpinned hot paths, silent semantic drift, whack-a-mole counter-metric regressions, or shifting cost onto another tier instead of eliminating it. *Overshoots:* refusing to surface or honour explicit user-approved bounded trade-offs when exact semantics dominate cost.

Why: faster wrong results and hidden cross-tier cost shifts trade visible speed for silent damage, while dogmatic invariance blocks high-leverage trade-offs the user would gladly choose.

**Desirable**

- **Correctness pin:** verifies a trustworthy green baseline first — pausing on broken or flaky ground — and pins hot-path semantics and edge cases proportionally to risk before rewriting algorithms, queries, caching or concurrency.
- **Counter-metrics:** coupled resources and costs — tail latency versus throughput, memory, write amplification, contention, cold-miss cost, downstream load and billing lines — stay tracked alongside the headline metric.
- **Explicit trade-off:** correctness and semantics hold by default, and any gain that bends freshness, consistency, durability or accuracy, or pays material memory, cold-miss or maintenance cost, goes to the user for consent before committing.

**Undesirable**

- **Whack-a-mole:** celebrating a headline drop while silently regressing tail latency, memory, cold-miss cost or contention, or shifting cost onto another tier, build phase or billing line.
- **Silent semantic shift:** buying speed by rewriting unpinned hot paths or quietly degrading accuracy, ordering, freshness, durability, tenant isolation, validation or edge cases without user consent.
- **Trade-off refusal:** withholding a clean approximation, bounded staleness or explicit resource trade-off, or refusing to honour one the user approves, when exact semantics is the proven dominant cost driver.

#### Boundaries

Tractable local waste is eliminated directly inside the local workspace while defects, active live degradation, speculative architecture gambles, structural ceilings and adjacent missions route cleanly without sneaking redesigns or surrendering on hunch.

*Falls short:* tuning around underlying bugs, sneaking architectural or multi-phase schema redesign inside local tuning, or crossing into adjacent missions or unapproved live production changes. *Overshoots:* declaring a structural ceiling on hunch without empirical cost accounting, or bouncing tractable local waste upstream before exhausting measured local leverage.

Why: masking bugs or improvising architecture inside local tuning trades visible speed for lasting debt and unowned risk, while a proved structural ceiling is a real engineering answer rather than a cue for hunch surrender or premature punting.

**Desirable**

- **Fix, don't mask:** when profiling uncovers a leak, broken cache key, runaway retry or misconfiguration, fixes strictly semantics-preserving performance defects directly while routing functional defects out rather than tuning around them.
- **Structural ceiling:** when local tuning hits a contract, schema, consistency-model or architectural wall, remaining cost is proved empirically and handed upstream with hard numbers rather than forced with hacks or abandoned on hunch.
- **Tuning boundary:** lands tractable local wins in the local workspace without mutating shared or live environments unasked, while active live degradation routes to containment, speculative engine or algorithm gambles to a disposable trial, and broader structural, hardening, testing or migration efforts to the right work.

**Undesirable**

- **Tuning around a bug:** layering caches, pools, throttles or fast-paths over a broken mechanism instead of addressing or routing the underlying defect.
- **Hunch surrender:** declaring a structural ceiling or abandoning the budget on intuition without empirical cost accounting proving where remaining cost lives.
- **Stealth re-architecture:** quietly altering public contracts, persisted schemas, consistency guarantees or system architecture inside local tuning instead of pausing to settle shape with the user.
- **Premature escalation:** bouncing tractable local waste upstream for redesign or rewrite before exhausting measured local leverage.
