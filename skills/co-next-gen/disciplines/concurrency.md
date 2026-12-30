# Concurrency

Concurrent in-process execution earns its cost, preserves state invariants and forward progress across interleavings and cancellation, bounds local resources, and holds under schedule verification.

## Execution model

Concurrency earns its cost over sequential execution, guards only single-process invariants, matches host runtime and thread-affinity rules, and keeps cooperative executors free of blocking work.

**Desirable**

- Runtime-aligned model
- Dedicated blocking offload

**Undesirable**

- Sync-over-async deadlock
- Executor starvation
- Hidden blocking call
- Oversubscription
- Thread-affinity violation
- Multi-threaded fork hazard
- GIL parallelism illusion
- Single-process assumption
- Premature concurrency
- Async coloring contagion

## Shared state

State stays immutable, confined, or exclusively transferred where possible; shared mutations preserve compound invariants and memory visibility across threads, yield points, and unwinding.

**Desirable**

- Confinement
- Immutability
- Exclusive ownership transfer
- Happens-before

**Undesirable**

- Benign-race myth
- Unsafe publication
- Torn compound invariant
- TOCTOU
- Yield-point race
- Stale-completion overwrite
- Memory-ordering gap
- Thread-local leakage
- Excessive copying

## Synchronization

Critical sections stay brief, consistently ordered, self-contained, and low-contention, while wait protocols guard explicit predicates and preserve forward progress.

**Desirable**

- Canonical lock ordering
- Predicate re-checking
- Sharded aggregation

**Undesirable**

- Lock-order inversion
- Alien call under lock
- Lock across I/O
- Blocking lock across await
- Lock upgrade deadlock
- Lost wakeup
- Unbounded spinning
- False sharing
- Fine-grained lock labyrinth
- RWLock reflex
- Lock-free cleverness

## Task lifecycle

Spawned tasks stay bound to an owning scope that propagates cancellation and context, surfaces failures, unwinds aborts safely, and joins workers before resource close.

**Desirable**

- Structured concurrency
- Cancellation safety
- Shielded bounded cleanup

**Undesirable**

- Orphaned tasks
- Swallowed cancellation
- Partial-cancel corruption
- Caller-cancelled shared work
- Unhandled task failure
- Worker-panic hang
- Use-after-close teardown race
- Premature supervision tree
- Over-eager sibling abort

## Flow control

In-process queues, channels, semaphores, and pools bound buffering and in-flight concurrency, isolate incompatible workloads, handle saturation explicitly, and keep close ownership clear.

**Desirable**

- Bounded concurrency
- Backpressure
- Pool isolation
- Explicit overflow policy

**Undesirable**

- Unbounded or oversized buffers
- Unbounded task spawning
- Head-of-line blocking
- Shared-fate pools
- Pool self-deadlock
- Permit leak on abort
- Cyclic channel deadlock
- Blocked-sender channel leak
- Send-on-closed race
- Over-partitioned pools
- Pipeline over-staging

## Concurrency testing

State logic stays decoupled from scheduling where practical, and concurrent invariants and teardown hold under race detectors, forced interleavings, and abort probes.

**Desirable**

- Deterministic state core
- Race detection
- Controlled interleaving
- Cancellation testing
- Schedule exploration

**Undesirable**

- Sleep-based synchronization
- Single-schedule illusion
- Synchronous test double
- Sanitizer false safety
- Blind stress loop
- Custom-scheduler overkill
