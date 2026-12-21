# Contracts

Cross-boundary and public interfaces give callers medium-native, unambiguous semantics and safe evolution proportionate to caller independence.

## Surface and medium

Interfaces model caller jobs in idioms native to their medium — separating promised behavior from opaque internals, matching granularity to crossing cost, and keeping one authoritative definition aligned with runtime behavior without protocol purism or specification ceremony.

**Desirable**

- Consumer-shaped operations
- Scriptable CLI seam
- Idiomatic SDK facade
- Capability-scoped SPIs

**Undesirable**

- CRUD mirror
- Internal implementation leak
- Protocol transplant
- Stdout pollution
- Interactive pipe trap
- Raw codegen SDK
- Chatty N+1 interface
- Spec-runtime drift
- Protocol dogma
- Spec bureaucracy

## Representation and wire semantics

Values, absence, units, variants, and handles cross language and serialization boundaries with one unambiguous meaning — failing loudly on malformed payloads and unknown flags, rejecting unknown request fields unless forward tolerance is deliberate, while keeping internal encodings opaque and avoiding gratuitous wrapper types.

**Desirable**

- Wire numeric precision
- Tri-state absence
- Discriminated unions
- Opaque handles

**Undesirable**

- Unitless wire value
- Patch ambiguity
- Stringly-typed wire
- Parseable internal handle
- Silent input drop
- Type astronautics

## Interaction and bounds

Reads stay side-effect-free while mutations, collections, batches, long-running work, and outbound deliveries expose explicit, bounded, retry-safe interaction semantics proportionate to latency and mutability — without unbounded query surfaces or gratuitous protocol machinery.

**Desirable**

- Scoped idempotency keys
- Precondition tokens
- Cursor pagination
- Async operation handles
- Explicit event envelope

**Undesirable**

- Mutating read
- Unscoped idempotency replay
- Blind overwrite
- Unbounded collection
- Offset-pagination drift
- Sync-blocking long job
- Ambiguous batch atomicity
- Hidden SDK retry
- Gratuitous async
- Cursor dogma
- Query-DSL sprawl

## Error contracts

Failures, invalid inputs, conflicts, throttles, and partial outcomes arrive through native status, exit, or error signals as a small, machine-distinguishable, traceable taxonomy — separating caller mistakes from server faults and permanent from retryable errors without masking failures, leaking internals, or ossifying prose.

**Desirable**

- Structured error taxonomy
- Complete validation errors
- Per-item batch attribution
- Translated boundary errors

**Undesirable**

- Success-masked error
- String-parsed error contract
- Retryability blur
- Upstream status passthrough
- Internal error leak
- Silent truncation
- Error-code explosion
- Frozen error prose
- Redundant status envelope

## Evolution and lifecycle

Contracts evolve compatibly wherever callers cannot upgrade in lockstep, accounting for whether they invoke, consume, or implement the boundary — preserving wire identity, tolerating additive extensions on read, and retiring old surfaces cleanly on honest horizons without unannounced breakage, proliferating versions, frozen legacy weight, or premature compatibility ceremony.

**Desirable**

- Additive-first evolution
- Top-level object payloads
- Tolerant reader
- Reserved wire identity
- Medium-native deprecation

**Undesirable**

- Silent wire break
- Silent behavioral break
- Closed-enum lock-in
- Sudden sunset
- Version sprawl
- Eternal compatibility shim
- Compatibility paralysis
- Speculative versioning
- Compatibility inversion — assuming additive rules hold identically when compatibility direction flips across request inputs, caller-implemented SPIs, or mixed-version streams
