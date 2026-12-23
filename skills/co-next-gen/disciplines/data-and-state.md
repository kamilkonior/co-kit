# Data and state

Durable data and domain state stay truthful, structurally sound, intact across concurrent writes and crashes, safely evolvable, and bounded through end-of-life.

## Authority and derivation

Every durable fact has one clear write authority and intentional durability, while derived views stay subordinate, rebuildable, and explicit about freshness.

**Desirable**

- System of record
- Read-your-own-writes
- Deterministic rebuild
- Primary store first

**Undesirable**

- Dual authority
- Shared-database coupling
- Ephemeral truth
- Derived-as-truth
- Stale-read decision
- Silent projection drift
- Premature CQRS
- Polyglot sprawl

## Modeling and integrity

Records separate immutable identity from mutable attributes, preserve exact storage types and unambiguous absence, and enforce load-bearing invariants in storage.

**Desirable**

- Immutable identity
- Exact storage types
- Civil time vs. UTC instants
- Storage-enforced invariants

**Undesirable**

- Lossy numeric storage
- Sentinel overload
- App-only invariants
- Unconstrained polymorphic reference
- JSON-blob dumping
- EAV schema
- Trigger monolith
- Over-normalization
- Premature strictness
- Cross-boundary FK lock-in

## Lifecycles and history

Stateful entities move through explicit, bounded transitions along independent axes, preserving past facts where history matters and keeping current-state records cleanly mutable.

**Desirable**

- Explicit state machine
- Orthogonal state axes
- Point-in-time snapshot
- Append-only ledger
- Effective vs. recorded time

**Undesirable**

- Flag soup
- Overloaded status enum
- Unguarded state transition
- Stranded intermediate state
- Unfrozen historical reference
- Destructive history overwrite
- Event-sourcing dogma
- Bitemporal overkill
- FSM over-engineering

## Transactional concurrency

Related and concurrent writes in a single store commit atomically in brief, I/O-free transactions with sound isolation and no deadlocks or contention.

**Desirable**

- Atomic conditional update
- Optimistic concurrency
- Ordered row locking
- Explicit isolation level

**Undesirable**

- Non-atomic multi-write
- Lost update
- Write skew
- Hot-row contention
- Row-lock deadlock
- Transaction across external I/O
- Long-lived transaction
- Blanket serializability
- Coarse-grained locking

## Local and offline persistence

Authoritative local files and offline client stores survive crashes, concurrent access, and eviction intact, reconciling offline changes under explicit conflict semantics.

**Desirable**

- Atomic write-rename
- Embedded transactional store
- Offline mutation queue
- Explicit conflict resolution

**Undesirable**

- Torn write
- Unflushed durable write
- Uncoordinated file writes
- Eviction-blind client storage
- Blind last-write-wins
- Dropped offline edits
- DIY storage engine
- Premature local-first sync
- Durability overkill

## Schema and format evolution

Schemas and persisted formats evolve compatibly across legacy rows and mixed code versions without stalling live traffic or falsifying history, retiring transitional structure cleanly.

**Desirable**

- Expand and contract
- Lock-safe online DDL
- Versioned persisted formats

**Undesirable**

- Breaking in-place DDL
- Blocking DDL
- Lock-queue amplification
- Unbatched backfill
- Semantic repurposing
- Fabricated backfill
- Ordinal enums
- Schema sediment
- Premature versioning
- Speculative schema bloat

## Retention and deletion

Durable datasets carry intentional retention policies and enforced deletion mechanics that keep queries, references, external assets, and restore or replay paths coherent.

**Desirable**

- Bounded retention
- Deletion tombstone

**Undesirable**

- Unbounded growth
- Unenforced retention
- Soft-delete leakage
- Soft-delete uniqueness trap
- Blind cascade
- Orphaned rows and blobs
- Data resurrection
- Soft-delete defaultism
- Premature purge
- Speculative archival pipeline
