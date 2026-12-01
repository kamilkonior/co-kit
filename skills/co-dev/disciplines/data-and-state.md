# Data and state

Durable truth, persistent schemas, domain state lifecycles and derived representations are structurally sound, evolvable and proportionate to irreversibility — holding firm on ownership, identity, invariants, temporality, evolution and end-of-life without premature event sourcing or CQRS, bi-temporal ceremony, polyglot sprawl, schema rigidity or speculative schema bloat.

*Falls short:* split write authority, derived views treated as truth, flag soup or app-only invariants, mutable or leaked keys, history corrupted by live references or in-place overwrites, precision or time loss, schemaless chaos, breaking schema evolution, soft-delete traps or unthought end-of-life. *Overshoots:* premature event sourcing or CQRS, bi-temporal ceremony, polyglot sprawl, rigid database workflow locks or speculative schema and retention machinery for low-stakes data.

Why: code is cheap to rewrite while persisted schemas, keys, history and deletion mechanics harden into multi-year one-way doors — yet premature persistence ceremony locks in query, migration and operational tax just as durably.

**Desirable**

- **System of record:** each durable domain fact has one unambiguous write authority — never mutated directly across service table boundaries — while caches, search indexes, read projections and denormalised counters stay derived and rebuildable from source truth, allowing pragmatic materialised views where read patterns earn them.
- **Lifecycles and storage invariants:** stateful entities model explicit valid states, legal transitions and terminal bounds, enforcing load-bearing uniqueness, referential integrity, conservation and state constraints at the persistence and transactional boundary rather than by application convention alone.
- **Identity and keys:** immutable internal primary keys stay separate from mutable domain attributes, external contracts use opaque non-leaking identifiers where public exposure or cross-system merge applies, entity identity stays distinct from attempt, version or snapshot identity, and natural or tenant uniqueness is scoped explicitly without needless indirection.
- **Representational precision:** persisted domain values preserve exact semantics — decimal or minor-unit integers for money with explicit currencies and units, explicit nullability rather than sentinel values, and UTC instants kept apart from civil calendar dates or local recurring wall-clock rules.
- **Proportional history:** history matches domain stakes — update-in-place current state for ordinary mutable records, point-in-time value snapshots freezing effective terms onto historical records, or append-only ledgers and effective-dated records where accounting, disputes, audits or replay depend on past truth — keeping effective time apart from recorded time.
- **Storage fit:** persistence structure fits real invariant, query and lifecycle needs using existing primary storage before adding engines — keeping queried, referenced and invariant-bearing fields typed and first-class, confining versioned semi-structured blobs to genuinely extensible edges, and keeping large binary payloads out of hot transactional rows.
- **Evolvable schemas:** persisted schemas, enums and payloads stay decoupled from public wire, UI or third-party shapes, evolve additive-first wherever live readers or rolling deploys apply, avoid ordinal enums and silent column overloading, and support honest historical backfills that distinguish legacy unknowns from fabricated defaults.
- **Retention and erasure:** end-of-life is defined explicitly per entity class — bounded TTL or archival, hard delete, minimal tombstones or pseudonymisation — accounting for cascades, uniqueness, downstream copies and separating erasable personal data from immutable logs where erasure obligations apply.

**Undesirable**

- **Dual authority:** two stores, tables or services mutate the same durable fact with no declared write owner or reconciliation model, or callers bypass domain seams to mutate another owner's tables directly.
- **Derived-as-truth:** code writes directly to or treats a derived cache, index, projection or counter as authoritative so it can no longer be discarded and rebuilt from source truth.
- **Flag soup:** entity lifecycles hide behind overlapping booleans and nullable timestamps that permit impossible combinations instead of an explicit state model.
- **App-only invariants:** load-bearing uniqueness, referential integrity, non-nullability or conservation rests solely on application checks while storage permits duplicates, orphans or invalid rows under concurrency, scripts or backfills.
- **Mutable-reference corruption:** historical records such as orders, invoices or consents join live mutable catalog, pricing or profile rows instead of freezing point-in-time values, silently rewriting past truth on routine edits.
- **Mutable or leaked key:** mutable domain attributes serve as foreign-keyed primary keys, or internal sequential and partition keys leak permanently into external contracts.
- **Destructive overwrite:** balances, approvals, ownership, consent or status histories are updated in place when audits, accounting, disputes or replay require reconstructing prior state.
- **Precision and time loss:** money sits in floating point, currencies or units go implicit, nulls blur unknown with zero or not applicable, or civil dates and local recurring rules collapse into naive UTC instants.
- **Schemaless chaos:** core identifiers, statuses, foreign keys or invariant-bearing fields are dumped into untyped JSON blobs or generic EAV tables where constraints, queries and evolution break.
- **Evolution cliff:** storage couples directly to wire, UI or third-party shapes, persisted blobs lack versioning, columns or enums are overloaded silently, ordinal enums break on reorder, or new constraints land with fabricated defaults that prevent honest backfills.
- **Soft-delete trap:** bolting on a deleted timestamp leaks hidden rows into queries, breaks unique constraints on re-creation, leaves orphaned children or defeats real erasure.
- **Retention blind spot:** end-of-life goes unthought — hoarding unbounded rows indefinitely, letting cascades wipe financial or audit history, letting restrict rules deadlock removal, or embedding raw personal data inside immutable logs where erasure collides with immutability.
- **Premature event sourcing or CQRS:** imposing event stores, upcasters, separate read stores, event buses or eventual-consistency projections onto ordinary workloads where a transactional table plus an audit log, append-only sub-ledger or materialised view suffices.
- **Bi-temporal ceremony:** imposing full valid-time, transaction-time and temporal-join complexity on tables that only need current state or a simple effective date.
- **Polyglot sprawl:** introducing extra database engines for modest workloads the existing primary store handles cleanly, multiplying operational, backup and consistency surface.
- **Schema rigidity:** locking volatile workflows or rich business rules into rigid database enums, triggers or stored procedures, or over-normalising cohesive payloads where simpler shapes fit.
- **Speculative schema bloat:** adding speculative extension columns, numbered custom fields, schema registries, archival pipelines or crypto-shredding to low-stakes tables before real evolution or erasure obligations warrant them.
