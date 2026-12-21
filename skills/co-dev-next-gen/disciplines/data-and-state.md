# Data and state

Stored data and domain state stay truthful, unambiguous, structurally enforced, evolvable across code lifetimes, and governed through end-of-life — proportionate to irreversibility.

## Authority and derivation

Every durable fact has clear write authority and intentional durability, while derived copies stay subordinate, honest about staleness, and rebuildable from retained sources without prematurely splitting stores or read paths.

**Desirable**

- System of record
- Deterministic rebuild
- Freshness contract
- Derivation lineage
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

Stored records separate stable internal identity from mutable domain attributes and external handles, preserve domain precision and unambiguous absence, and enforce load-bearing invariants at the persistence boundary without premature rigidity or database-hosted business logic.

**Desirable**

- Immutable identity
- Exact domain types
- Civil time vs. UTC instants
- Persistence-boundary invariants

**Undesirable**

- Mutable primary key
- Floating-point money
- Sentinel overload
- App-only invariants
- Polymorphic integrity hole
- JSON-blob dumping
- EAV antipattern
- Trigger monolith
- Hyper-normalization
- Premature strictness
- Cross-boundary FK lock-in

## State and history

Entities with real lifecycles move only through explicit, bounded states along independent axes, preserving historical facts only where past truth matters — keeping current-state data cleanly mutable without ceremonial state machinery.

**Desirable**

- Explicit state machine
- Orthogonal state axes
- Point-in-time snapshot
- Append-only ledger
- Effective vs. recorded time

**Undesirable**

- Flag soup
- Overloaded status enum
- Illegal state jump
- Stranded intermediate state
- Unfrozen historical reference
- Destructive history overwrite
- Event-sourcing dogma
- Bi-temporal overkill
- FSM over-engineering

## Evolution

Schemas and persisted formats evolve compatibly across long-lived rows and mixed code versions while retiring dead structure cleanly — preserving historical meaning and independent storage boundaries without premature ceremony.

**Desirable**

- Expand and contract
- Versioned persisted blobs
- Storage-contract decoupling

**Undesirable**

- In-place breaking DDL
- Semantic repurposing
- Fabricated backfill
- Ordinal enums
- Schema-as-API leak
- Schema sediment
- Premature versioning
- Ceremonial DTO cloning

## Retention and deletion

Every durable dataset carries an intentional retention fate and deletion model, enforced where bounded — keeping live views, cross-store assets, erasable subject links, and replay or restore boundaries coherent without indiscriminate retention, collateral deletion, or premature loss.

**Desirable**

- Bounded retention
- Erasable identity separation
- Deletion tombstone

**Undesirable**

- Unbounded growth
- Soft-delete leakage
- Soft-delete uniqueness trap
- Blind cascade
- Orphaned blobs and ghosts
- Data resurrection
- Soft-delete defaultism
- Data hoarding
- Premature purge
- Unenforced retention
