# Concurrency

Concurrent in-process execution preserves state invariants, forward progress, and bounded resources under arbitrary interleaving and cancellation.

## Shared state

Concurrent work isolates mutable state and preserves memory visibility and atomic invariants wherever state is shared across threads or yield points.

**Desirable**

- Confinement
- Immutability
- Message passing
- Happens-before

**Undesirable**

- Data race
- Unsafe publication
- Torn state
- TOCTOU
- Yield-point race
- ABA problem
- Thread-local leakage
- Excessive copying

## Synchronization

Synchronization primitives preserve safety and forward progress without stalling callers, starving contenders, or deadlocking.

**Desirable**

- Canonical lock ordering
- Short critical sections
- Predicate re-checking

**Undesirable**

- Lock-order inversion
- Callback under lock
- Lock across I/O
- Blocking lock across await
- Lock upgrade deadlock
- Lost wakeup
- Lock convoy
- Livelock
- Lock starvation
- Priority inversion
- Unbounded spinning
- False sharing
- Fine-grained lock spaghetti
- Lock-free cleverness

## Task lifecycles

Concurrent work stays scoped, bounded, and responsive to cancellation and failure without starving executors.

**Desirable**

- Structured concurrency
- Cooperative cancellation
- Cancellation safety
- Bounded concurrency

**Undesirable**

- Orphaned tasks
- Unbounded task spawning
- Swallowed cancellation
- Partial-cancel corruption
- Unhandled task failure
- Event-loop blocking
- Executor starvation
- Oversubscription
- Premature concurrency

## Queues and pools

In-process queues, channels, and worker or connection pools cap buffering, propagate saturation cleanly, and isolate incompatible workloads from stalling or deadlocking one another.

**Desirable**

- Right-sized buffers
- Backpressure
- Pool isolation
- Explicit overflow policy

**Undesirable**

- Unbounded queues
- Oversized buffers
- Head-of-line blocking
- Shared-fate pools
- Pool self-deadlock
- Channel deadlock
- Over-partitioned pools
- Pipeline over-staging

## Concurrency testing

Concurrent invariants and teardown paths hold under real overlap and forced abort points rather than timing luck.

**Desirable**

- Race detection
- Controlled interleaving
- Cancellation testing
- Schedule exploration

**Undesirable**

- Sleep-based synchronization
- Single-schedule illusion
- Synchronous test double
- Race masking
- Blind stress loop
- Custom-scheduler overkill
