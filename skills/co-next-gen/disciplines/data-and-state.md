# Data and state

Durable data and domain state preserve canonical truth across lifecycles, concurrent writes, crashes, evolution, derived state, and end-of-life at the simplest model real invariants allow.

## Source of truth

Each canonical fact holds one durable write owner in fit-for-purpose storage, keeping write boundaries clear within shared databases and earning every extra store.

**Desirable**

- System of record
- Logical write boundary

**Undesirable**

- Dual authority
- Shared-database coupling
- Ephemeral truth
- Polyglot sprawl

## Data modeling

Persisted schemas pair immutable identity and faithful value or time representations with storage-enforced structural invariants matched to real domain stability.

**Desirable**

- Immutable identity
- Civil time vs. UTC instants

**Undesirable**

- Lossy numeric storage
- Sentinel overload
- App-only invariants
- Unconstrained polymorphic reference
- Unbounded embedded array
- EAV or untyped bag
- Premature strictness

## Lifecycles

Stateful entities advance along independent axes through explicit, guarded transitions, keeping in-flight states recoverable while leaving early drafts fluid.

**Desirable**

- Explicit state machine
- Orthogonal state axes

**Undesirable**

- Flag soup
- Overloaded status enum
- Unguarded state transition
- Stranded intermediate state
- Premature draft rigidity

## History

Where past facts matter, frozen snapshots, append-only ledgers, and clean effective-vs-recorded timelines preserve what held when at the simplest fidelity the domain needs.

**Desirable**

- Point-in-time snapshot
- Append-only ledger

**Undesirable**

- Unfrozen historical reference
- Destructive history overwrite
- Overlapping validity ranges
- Event-sourcing dogma

## Transactions

Related single-store mutations, read-modify-write invariants, and conflict-guarded upserts hold atomically through conditional writes or brief, lock-ordered transactions free of external I/O at fitting isolation.

**Desirable**

- Atomic conditional write
- Optimistic concurrency
- Explicit isolation level

**Undesirable**

- Non-atomic multi-write
- Lost update
- Full-row ORM clobber
- Write skew
- Hot-row contention
- Row-lock deadlock
- Transaction across external I/O
- Idle-in-transaction bloat
- Transaction-pool session leak
- Blanket serializability

## Schema evolution

Schemas and persisted formats evolve safely at real volume across overlapping versions, rollbacks, and skipped local upgrades, keeping history truthful and retiring transitional structure.

**Desirable**

- Expand and contract
- Lock-safe online DDL
- Versioned persisted formats
- Skipped-version local upgrades

**Undesirable**

- Breaking in-place DDL
- Blocking DDL
- Lock-queue amplification
- Unbatched backfill
- Unreviewed ORM auto-DDL
- Dirty-data constraint cliff
- Semantic repurposing
- Fabricated backfill
- Schema sediment
- Ceremonial expand-contract

## Derived state

Derived views, counters, indexes, and projections earn their cost over canonical reads, staying subordinate, explicit about freshness, and deterministically rebuildable.

**Desirable**

- Derive on read first
- Read-your-own-writes
- Deterministic rebuild

**Undesirable**

- Derived-as-truth
- Stale-read decision
- Silent projection drift
- Missing delete propagation
- Blocking rebuild
- Premature CQRS

## Retention and deletion

Persisted datasets keep intentional retention and coherent, bounded deletion across queries, uniqueness, references, external assets, and restore or replay paths.

**Desirable**

- Bounded retention
- Deletion tombstone

**Undesirable**

- Unbounded growth
- Soft-delete leakage
- Soft-delete uniqueness trap
- Blind cascade
- Orphaned rows and blobs
- Unbounded bulk purge
- Data resurrection
- Soft-delete defaultism
- Premature purge

## Host storage

Authoritative local files and embedded stores survive crashes, full disks, and multi-process access intact, while disposable caches reset cleanly and durability earns its cost.

**Desirable**

- Atomic write-rename
- Embedded transactional store
- Disposable-cache reset

**Undesirable**

- Torn write
- Unflushed durable write
- Uncoordinated file writes
- Unsafe embedded-DB defaults
- Network-mounted embedded DB
- Fsync-every-write thrash
- DIY storage engine

## Client storage

Browser and device stores treat client persistence as evictable, quota-bounded, and multi-instance, reconciling offline mutations durably and idempotently under explicit conflict semantics.

**Desirable**

- Offline mutation queue
- Explicit conflict resolution

**Undesirable**

- Eviction-blind client storage
- Storage-quota blindness
- Multi-tab upgrade stall
- Blind last-write-wins
- Non-idempotent offline replay
- Premature local-first sync
