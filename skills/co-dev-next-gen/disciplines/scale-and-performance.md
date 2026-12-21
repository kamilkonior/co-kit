# Scale and performance

Workloads hold their latency, throughput, resource, and unit-cost envelopes across realistic data growth, tails, bursts, and skew — earning every cache, index, or scaling layer over simpler execution without breaking invariants.

## Compute and memory

In-process computation, memory footprint, and allocation pressure scale cleanly with realistic input sizes while startup stays lean — keeping bulk work in bounded memory and reserving low-level specialization for proven hot paths.

**Desirable**

- Bounded streaming
- Data locality
- Lazy initialization

**Undesirable**

- Superlinear cliff
- Full-dataset materialization
- Allocation and GC churn
- Cold-start bloat
- Cold-path micro-tuning
- Premature zero-copy

## Storage and access paths

Persistence reads and writes stay proportional to the data actually needed at production cardinality — aligned with physical access paths, row layout, batch bounds, and write-amplification budgets without speculative storage complexity or brittle optimizer coupling.

**Desirable**

- Predicate pushdown
- Covering index
- Keyset seek
- Partition pruning
- Hot-cold separation

**Undesirable**

- N+1 queries
- Unindexed full scan
- Non-sargable predicate
- Deep-offset scan
- Wide-row over-fetching
- Hot-row blob bloat
- Exact-count tax
- Small-data plan cliff
- Write and compaction amplification
- Jumbo-batch spike
- Over-indexing
- Speculative denormalization
- Query-hint lock-in

## Caching and precomputation

Caching and precomputation enter only after avoidable underlying waste is addressed, sized to real working-set locality with bounded capacity and eviction, coherent invalidation, and cold-cache survivability — without multiplying derived layers past payback.

**Desirable**

- Working-set sizing
- Jittered TTL
- Stale-while-revalidate
- Negative caching

**Undesirable**

- Unbounded cache
- Cache stampede
- Cache penetration
- Cache thrashing
- Cache-key fragmentation
- Cold-cache cliff
- Hit-ratio illusion
- Cache-as-band-aid
- Multi-tier cache sprawl
- Precomputation sprawl

## Network and fan-out

Networked critical paths stay free of avoidable round trips, connection-lifecycle waste, heavy payloads, and off-path blocking while budgeting parallel fan-out against tail latency rather than averages — without unbounded load multiplication or premature protocol complexity.

**Desirable**

- Connection pooling
- Request batching
- Tail-budget accounting
- Bounded request hedging

**Undesirable**

- Sequential RTT waterfall
- Fan-out tail amplification
- Unbounded fan-out
- Synchronous side-work
- Connection churn
- Connection-pool explosion
- Bloated wire payloads
- Serialization tax
- Premature binary protocol

## Partitioning and skew

Growth stays on simple vertical capacity until real single-node ceilings warrant horizontal partitioning, where data placement aligns with dominant access patterns while absorbing power-law skew and future growth — without speculative scale architecture.

**Desirable**

- Vertical headroom first
- Access-aligned partition key
- Bounded key salting

**Undesirable**

- Uniform-load illusion
- Hot key or hot partition
- Scatter-gather query
- Cross-shard join
- Resharding cliff
- Straggler skew
- Serial bottleneck
- Premature sharding
- Over-salting
- Hyperscale cosplay

## Client delivery and rendering

Interactive surfaces deliver fast initial readiness and steady frame and input responsiveness on realistic devices and networks — bounding initial delivery, main-thread work, and rendered view complexity without speculative client optimization.

**Desirable**

- Resource prioritization
- Code splitting
- Frame-budget chunking
- Viewport virtualization

**Undesirable**

- Render-blocking waterfall
- Bundle and asset bloat
- Main-thread jank
- Layout thrashing
- Unbounded view tree
- Re-render cascade
- Premature memoization
- Micro-chunking
- Speculative prefetch waste

## Capacity and unit economics

Capacity envelopes hold peak, burst, and failover load comfortably below queueing saturation knees while infrastructure and metered-usage spend scales predictably with delivered value — without hidden cost multipliers, idle waste, or starved headroom.

**Desirable**

- Peak and failover headroom
- Storage and compute tiering
- Unit-cost accounting

**Undesirable**

- Queueing-knee saturation
- Average-load provisioning
- Egress and cross-AZ tax
- Metered-call amplification
- High-cardinality telemetry blowup
- Idle over-provisioning
- Penny-wise engineering
