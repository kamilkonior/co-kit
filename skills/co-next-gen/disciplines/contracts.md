# Contracts

Cross-boundary and published interfaces keep minimal, medium-native, unambiguous promises that fail predictably, evolve safely across independent callers, and stay independently verified.

## Surface

Contract surfaces model caller jobs in their medium's native idioms, staying decoupled from internal models and transitive dependencies behind explicit stability boundaries.

**Desirable**

- Consumer-shaped operations
- Owned boundary types
- Explicit stability tiers
- Scriptable CLI
- Narrow extension SPI

**Undesirable**

- Storage-mirror contract
- Raw-CDC event leakage
- Transitive dependency leak
- Accidental public surface
- Protocol transplant
- Unwrapped public codegen
- Premature contract freeze
- Protocol dogma
- Contract ceremony

## Representation

Boundary payloads preserve cross-runtime precision, framing, and unambiguous absence, and machine output streams stay clean; malformed inputs and unknown fields on closed surfaces fail explicitly.

**Desirable**

- Wire numeric precision
- Explicit patch semantics
- Discriminated unions
- Explicit event envelope

**Undesirable**

- Unitless wire value
- Ambiguous wire timestamp
- Null-vs-omitted ambiguity
- Parseable internal handle
- Unextensible root shape
- Unframed interchange format
- Silent input drop
- Stdout pollution
- Implicit serializer defaults
- Wrapper bloat

## Operation semantics

Reads stay side-effect-free, while mutations, collections, batches, and long-running work expose explicit, bounded, retry-safe semantics; invocations behave predictably across option layers and non-interactive runs.

**Desirable**

- Scoped idempotency keys
- Precondition tokens
- Stable pagination
- Async operation handles

**Undesirable**

- Mutating read
- Silent key-reuse mismatch
- Blind overwrite
- Unbounded collection
- Offset pagination drift
- Sync-blocking long job
- Ambiguous batch atomicity
- Hidden SDK retry
- Interactive pipe trap
- Option-precedence ambush
- Gratuitous async
- Query-DSL sprawl

## Errors

Failures and partial outcomes signal fault ownership and retryability through native statuses and stable codes decoupled from mutable prose, translating and containing internal, upstream, and extension faults.

**Desirable**

- Structured error taxonomy
- Field-attributed validation errors
- Per-item batch attribution
- Translated boundary errors

**Undesirable**

- Success-masked error
- String-parsed error contract
- Retryability blur
- Upstream status passthrough
- Internal error leak
- Uncaught plugin fault
- Silent truncation
- Error-code explosion

## Evolution

Contracts with independent callers favor additive wire, source, binary, and semantic evolution under input/output and caller/implementer polarity, signaling warranted breaks explicitly and retiring superseded surfaces; open-surface readers ignore and round-trips preserve unknown extensions.

**Desirable**

- Additive-first evolution
- Tolerant reader
- Reserved wire identity
- Medium-native deprecation

**Undesirable**

- Silent wire break
- Silent behavioral break
- Forward-compatibility break
- Lossy round-trip clobber
- Breaking SPI extension
- Binary or ABI break
- Closed-enum lock-in
- Sudden sunset
- Version sprawl
- Eternal compatibility shim
- Speculative versioning

## Conformance

Published definitions stay tethered to live behavior, with independent structural and behavioral checks verifying real consumer expectations and release compatibility.

**Desirable**

- Single contract source
- Baseline compatibility diff
- Golden contract fixtures
- Cross-runtime conformance

**Undesirable**

- Spec-runtime drift
- Syntax-only schema illusion
- First-party-client blindness
- Over-pinned contract snapshot
- Contract-broker overkill
