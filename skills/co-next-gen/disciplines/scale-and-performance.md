# Scale and performance

Workloads hold their latency, throughput, resource, and unit-cost envelopes across real growth, bursts, tails, and skew without sacrificing invariants.

## Measurement

Optimization and sizing target dominant bottlenecks and cost drivers against explicit envelopes using realistic, tail-aware evidence or bounds across coupled resources without endangering live systems.

**Desirable**

- End-to-end profiling
- Back-of-the-envelope bounds
- Off-CPU profiling
- Amdahl's law
- Counter-metrics

**Undesirable**

- Flaw of averages
- Coordinated omission
- Toy benchmark
- Micro-benchmark trap
- Invariant shortcutting
- Live-probe hazard
- Tuning past payback

## In-process efficiency

Compute, memory, and local I/O eliminate needless work and scale predictably with realistic inputs while startup stays lean and bulk work stays memory-bounded.

**Desirable**

- Work elimination first
- Bounded streaming
- Data locality
- Buffered sequential I/O

**Undesirable**

- Superlinear cliff
- Unbounded materialization
- Allocation and GC churn
- Redundant serialization
- Cold-start bloat
- Premature zero-copy
- Premature custom pooling

## Storage access

Storage reads and writes stay proportional to needed data at production cardinality, aligned with physical access paths, active working sets, and write overhead.

**Desirable**

- Predicate pushdown
- Covering index
- Hot-cold separation

**Undesirable**

- N+1 queries
- Non-sargable predicate
- Deep-offset pagination
- Inline blob bloat
- Exact-count tax
- Small-data plan cliff
- Bloat and compaction lag
- Write amplification
- Over-indexing

## Caching

Caches earn their cost atop lean origin paths with bounded capacity, active working-set fit, explicit freshness, and cold-start survivability.

**Desirable**

- Working-set sizing
- Request coalescing
- Stale-while-revalidate

**Undesirable**

- Unbounded cache
- Cache stampede
- Cache penetration
- Cache-key fragmentation
- Incoherent invalidation
- Transient-error caching
- Cold-cache cliff
- Cache-as-band-aid
- Multi-tier cache sprawl

## Critical-path calls

Backend and data-path calls stay lean in round trips, payloads, and connection overhead, budgeting fan-out against tail latency and load amplification while keeping heavy side-work off-path.

**Desirable**

- Request batching
- Tail-budget accounting
- Bounded request hedging

**Undesirable**

- Serial round-trip waterfall
- Fan-out tail amplification
- Unbounded fan-out
- Synchronous side-work
- Connection churn
- Connection-pool explosion
- Bloated wire payloads
- Over-batching
- Premature async split

## Partitioning

Data placement and earned partitioning align with dominant access patterns across vertical and horizontal scaling, absorbing power-law skew and contention while rebalancing cleanly.

**Desirable**

- Vertical headroom first
- Access-aligned partition key
- Bounded key salting

**Undesirable**

- Single-writer bottleneck
- Hot partition
- Scatter-gather query
- Cross-shard join
- Resharding cliff
- Noisy-neighbor starvation
- Straggler skew
- Premature sharding
- Over-salting

## Capacity

Capacity keeps latency-sensitive paths below saturation knees across expected peaks, bursts, and failover, matching scaling mechanics and bounds to real demand.

**Desirable**

- Peak and failover headroom
- Leading-signal scaling

**Undesirable**

- Queueing-knee saturation
- Scale-out lag
- Autoscaling a leak
- Idle over-provisioning

## Unit economics

Infrastructure, egress, telemetry, and metered-API spend scales predictably with useful work, matching storage and compute tiers to demand while preserving engineering leverage.

**Desirable**

- Unit-cost accounting
- Storage and compute tiering

**Undesirable**

- Cross-AZ and egress tax
- Pay-per-scan or small-file trap
- Metered-usage amplification
- False economy
