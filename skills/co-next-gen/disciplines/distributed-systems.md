# Distributed systems

Process and network crossings earn their boundaries, contain partial failure and overload, converge state across unreliable delivery and clocks, and hold under real faults.

## Remote boundaries

Strong invariants stay co-located until distribution is earned; remote calls enforce and propagate bounded deadlines, treat timeouts as ambiguous, and retry only transient faults of safe or idempotent operations.

**Desirable**

- Co-located invariants
- Deadline propagation
- Outcome reconciliation

**Undesirable**

- Local-call illusion
- Deep synchronous chain
- Missing remote timeout
- Timeout inversion
- Timeout-as-failure
- Non-idempotent retry
- Fresh-key retry
- Retrying permanent faults
- Distributed monolith

## Overload control

Cross-hop traffic absorbs bursts and degraded peers without amplifying load, pacing jittered non-stacking retries, honoring peer backpressure, shedding excess or expired work early, and isolating dependency blast radius.

**Desirable**

- In-flight admission control
- Retry budgets
- Peer bulkheads

**Undesirable**

- Retry amplification
- Thundering herd
- FIFO death spiral
- Metastable failure
- Ignored peer backpressure
- Shared-fate dependencies
- Fallback-induced cascade
- Hair-trigger breaker
- Premature service mesh

## Async delivery

Queues, streams, workers, and webhooks align acknowledgments and leases with durable progress where loss matters, tolerate duplicate, reordered, late, or version-skewed deliveries, and isolate poison items and slow destinations.

**Desirable**

- Keyed ordering
- Persist-then-ack webhook

**Undesirable**

- Exactly-once myth
- Premature acknowledgment
- Out-of-order offset commit
- Processing past lease expiry
- Non-atomic deduplication
- Stale-event overwrite
- Poison-pill loop
- Webhook-only truth
- Short idempotency window
- Processing-time-as-event-time
- Global FIFO bottleneck
- Broker overkill

## Durable workflows

Cross-store handoffs commit local state and outbound intent atomically; multi-step workflows guard in-flight state and advance from durable progress around irreversible steps to recover and converge.

**Desirable**

- Transactional outbox
- Pivot transaction
- Forward recovery
- Idempotent compensation
- Level-triggered reconciliation

**Undesirable**

- Dual-write split
- Cross-service 2PC
- Stranded workflow
- Compensating on ambiguity
- Saga isolation gap
- Compensation-vs-forward race
- Non-deterministic replay
- In-flight workflow break
- Choreography sprawl
- Orchestrator overkill

## Coordination

Cross-node ownership minimizes global coordination, keeping correctness-bearing authority fenced across pauses, partitions, and rebalances, with monotonic-clock durations and logical state versions.

**Desirable**

- Single-writer ownership
- Fencing tokens

**Undesirable**

- Unfenced lease
- Unsafe lease release
- Split-brain
- Wall-clock coordination
- Process-local cluster state
- DIY consensus
- Distributed-lock reflex

## Replicated state

Replicated state matches consistency to each invariant, preserves required session visibility across lag, and makes failover write-loss and conflict semantics explicit.

**Desirable**

- Causal consistency
- Session-consistent reads
- Bounded staleness

**Undesirable**

- Replication-lag blindness
- Async-failover write loss
- Sync-replication availability stall
- Clock-skew LWW loss
- Linearizability dogma
- Premature multi-leader

## Fault testing

Cross-boundary invariants and recovery paths hold under targeted fault injection for the timeouts, partial or ambiguous commits, redeliveries, reordering, crashes, and clock drift the boundary faces.

**Desirable**

- Crash-and-resume testing
- History invariant checking

**Undesirable**

- Localhost-network illusion
- Clean-failure test doubles
- Chaos theater
