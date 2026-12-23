# Scale and performance

Workloads hold their latency, throughput, resource, and unit-cost envelopes across real growth, bursts, tails, and skew without sacrificing invariants.

## Measurement and profiling

Optimization targets dominant end-to-end bottlenecks grounded in realistic, tail-aware evidence across coupled resources without endangering live systems.

**Desirable**

- Profile, don't guess
- Off-CPU profiling
- Amdahl's law
- Counter-metrics

**Undesirable**

- Flaw of averages
- Coordinated omission
- Toy benchmark
- Micro-benchmark trap
- Noise chasing
- Whack-a-mole optimization
- Invariant shortcutting
- Live-probe hazard
- Tuning past payback

## Compute, memory, and I/O

In-process compute, memory footprint, allocation pressure, and local I/O scale predictably with realistic inputs while startup stays lean and bulk processing stays memory-bounded.

**Desirable**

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

## Storage and access paths

Storage reads and writes stay proportional to needed data at production cardinality, aligned with physical access paths, active working sets, and write overhead.

**Desirable**

- Predicate pushdown
- Covering index
- Keyset pagination
- Hot-cold separation

**Undesirable**

- N+1 queries
- Full table scan
- Non-sargable predicate
- Deep-offset pagination
- Inline blob bloat
- Exact-count tax
- Small-data plan cliff
- Write amplification
- Unbounded bulk writes
- Over-indexing
- Speculative denormalization
- Query-hint lock-in

## Caching and precomputation

Caches and precomputed views sit atop lean origin paths with bounded capacity, explicit freshness rules, and cold-start survivability.

**Desirable**

- Working-set sizing
- Request coalescing
- Jittered TTL
- Stale-while-revalidate

**Undesirable**

- Unbounded cache
- Cache stampede
- Cache penetration
- Cache thrashing
- Cache-key fragmentation
- Incoherent invalidation
- Cold-cache cliff
- Cache-as-band-aid
- Multi-tier cache sprawl
- Premature precomputation

## Network and fan-out

Backend critical paths stay lean in round trips, payload weight, and connection overhead while budgeting parallel fan-out against tail latency without stalling on heavy side-work or multiplying downstream load.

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
- Premature binary protocol

## Partitioning and skew

Data placement aligns with dominant access patterns to absorb power-law skew and growth cleanly across vertical and horizontal scaling.

**Desirable**

- Vertical headroom first
- Access-aligned partition key
- Bounded key salting

**Undesirable**

- Hot partition
- Scatter-gather query
- Cross-shard join
- Single-writer bottleneck
- Resharding cliff
- Straggler skew
- Premature sharding
- Over-salting

## Capacity and unit economics

Latency-sensitive capacity holds peaks, bursts, and failover below saturation knees, while infrastructure, telemetry, and metered-API spend scales with delivered value.

**Desirable**

- Peak and failover headroom
- Storage and compute tiering
- Unit-cost accounting

**Undesirable**

- Queueing-knee saturation
- Average-load provisioning
- Scale-out lag
- Cross-AZ and egress tax
- Metered-usage amplification
- Idle over-provisioning
- False economy
