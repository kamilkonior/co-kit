# Distributed systems

Any process or network crossing — from monolith API calls, webhooks, and queues to multi-node systems — stays sound under partial failure, reordering, clock skew, and overload.

## Remote boundaries

Process and network boundaries keep strong invariants together and treat timed-out remote calls as ambiguous rather than failed.

**Desirable**

- Co-located invariants
- Outcome reconciliation

**Undesirable**

- Local-call illusion
- Timeout-as-failure
- Deep synchronous chain
- Premature distribution
- Distributed monolith

## Messaging and streams

Asynchronous handoffs and event streams keep state and delivery consistent where loss matters and tolerate redelivery, reordering, late arrivals, and toxic items.

**Desirable**

- Transactional outbox
- Idempotent consumers
- Keyed ordering
- Dead-letter quarantine

**Undesirable**

- Dual-write split
- Exactly-once myth
- Premature acknowledgment
- Non-atomic deduplication
- Short idempotency window
- Stale-event overwrite
- Poison-pill loop
- Processing-time conflation
- Global FIFO bottleneck
- Broker overkill

## Durable workflows

Multi-step operations across stores or external peers advance cleanly from durable progress, settling uncertain outcomes around irreversible steps.

**Desirable**

- Durable checkpointing
- Pivot transaction
- Forward recovery
- Idempotent compensation

**Undesirable**

- Cross-service 2PC
- Stranded workflow
- Compensating on ambiguity
- Non-deterministic replay
- Choreography sprawl
- Orchestrator overkill

## Coordination and replication

Cross-node ownership, replicated state, and lease authority hold across partitions, pauses, and clock drift under explicit freshness and ordering guarantees.

**Desirable**

- Single-writer ownership
- Fencing tokens
- Monotonic clocks
- Causal consistency
- Bounded staleness

**Undesirable**

- Unfenced lease
- Split-brain
- Wall-clock coordination
- Process-local cluster state
- Replication-lag blindness
- DIY consensus
- Distributed-lock reflex
- Linearizability dogma

## Flow and overload

Cross-hop traffic absorbs bursts and degraded peers without amplifying load into sustained collapse, dropping expired or excess work early and isolating dependency fate.

**Desirable**

- Deadline propagation
- Jittered backoff
- Retry budgets
- Load shedding
- Peer bulkheads
- Circuit breaking

**Undesirable**

- Missing remote timeout
- Timeout inversion
- Retry amplification
- Non-idempotent retry
- Thundering herd
- FIFO death spiral
- Shared-fate dependencies
- Metastable failure
- Hair-trigger breaker
- Over-fragmented bulkheads
- Resilience theater
