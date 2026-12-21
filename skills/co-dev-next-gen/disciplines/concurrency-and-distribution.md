# Concurrency and distribution

Concurrent and distributed execution stays sound under overlap, reordering, crashes, clock skew, and partial failure — earning every async, concurrent, or network boundary over simpler local execution.

## Execution

Concurrent in-process work keeps shared state confined or cleanly synchronized inside bounded, cancellation-safe scopes — keeping critical sections brief and executors unblocked without exotic synchronization or unnecessary concurrency.

**Desirable**

- Confinement
- Structured concurrency
- Canonical lock ordering
- Cooperative cancellation

**Undesirable**

- Yield-point race
- Lock-order inversion
- Lock across I/O
- Event-loop blocking
- Pool self-deadlock
- Orphaned tasks
- Unbounded concurrency
- Lock-free cleverness
- Fine-grained lock spaghetti
- Concurrency theater

## Consistency and coordination

Concurrent mutations and replicated reads keep transactions brief and free of external I/O or avoidable write contention under explicit isolation, consistency, and writer-ownership guarantees — independent of wall-clock drift, resource-validated where leased, and no stronger than the invariant demands.

**Desirable**

- Single-writer ownership
- Optimistic concurrency
- Read-your-own-writes
- Monotonic and logical clocks
- Fencing tokens

**Undesirable**

- Transaction across external I/O
- Lost update
- Write skew
- Hot-row bottleneck
- Wall-clock ordering
- Unfenced lease
- Split-brain
- DIY consensus
- Blanket serializability
- Distributed-lock reflex
- Linearizability dogma

## Messaging and boundaries

Async and remote boundaries avoid splitting strong invariants or posing as local calls — keeping durable commits, acknowledgments, and outbound effects crash-consistent, handling timeout ambiguity, duplicates, and reordering safely, and isolating toxic items without needless global ordering or impossible transport guarantees.

**Desirable**

- Co-located invariants
- Transactional outbox
- At-least-once idempotency
- Keyed ordering
- Dead-letter quarantine

**Undesirable**

- Local-call illusion
- Dual-write split
- Timeout-as-failure
- Premature ack
- Concurrent-duplicate race
- Expired-dedup replay
- Stale-event overwrite
- Poison-pill loop
- Global FIFO bottleneck
- Exactly-once myth
- Premature distribution
- Distributed monolith

## Durable workflows

Multi-step cross-boundary processes resume cleanly from durable progress across crashes and retries — structuring irreversible pivots so partial failure still reaches a defined end state without cross-service distributed commits, tangled event chains, or unnecessary workflow machinery.

**Desirable**

- Durable checkpointing
- Pivot-aware saga
- Idempotent compensation

**Undesirable**

- Cross-service 2PC
- Stranded workflow
- Compensate-on-ambiguity
- Non-deterministic replay
- Pinball choreography
- Orchestrator overkill

## Flow and overload

Concurrent and remote paths absorb bursts, slow peers, and noisy tenants without amplifying load into metastable collapse — keeping queues bounded and work within live deadlines, peer and tenant fate isolated, and degradation deliberate rather than fragile or performative.

**Desirable**

- Deadline propagation
- Backpressure
- Priority load shedding
- Single-layer jittered retries
- Request coalescing
- Bulkhead isolation

**Undesirable**

- Unbounded queues
- FIFO death spiral
- Timeout inversion
- Retry amplification
- Thundering herd
- Metastable failure
- Head-of-line blocking
- Shared-fate pools
- Hair-trigger breaker
- Over-fragmented bulkheads
- Resilience theater
