# Contracts

Cross-boundary and published interfaces give callers medium-native, unambiguous semantics, decoupled internals, and safe evolution.

## Surface

Interfaces model caller jobs in their medium's native idioms and keep promised behavior decoupled from internals.

**Desirable**

- Consumer-shaped operations
- Boundary translation
- Scriptable CLI
- Narrow extension SPI

**Undesirable**

- Storage-mirror contract
- Internal implementation leak
- Protocol transplant
- Stdout pollution
- Interactive pipe trap
- Unwrapped public codegen
- Chatty interface
- Operation sprawl
- Spec-runtime drift
- Protocol dogma
- Contract ceremony

## Representation

Boundary payloads give every datum, absence, and variant one unambiguous wire meaning, rejecting malformed inputs unless forward tolerance is deliberate and keeping internal encodings opaque.

**Desirable**

- Wire numeric precision
- Explicit patch semantics
- Discriminated unions
- Explicit event envelope

**Undesirable**

- Unitless wire value
- Ambiguous wire timestamp
- Patch ambiguity
- Stringly-typed wire
- Parseable internal handle
- Silent input drop
- Implicit serializer defaults
- Wrapper bloat

## Operation semantics

Reads stay side-effect-free, while mutations, collections, batches, and long-running work expose explicit, bounded, retry-safe semantics.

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
- Gratuitous async
- Cursor dogma
- Query-DSL sprawl

## Errors

Failures and partial outcomes arrive through native medium signals in a machine-actionable taxonomy — separating caller from server faults and permanent from retryable conditions while translating internal faults and keeping prose non-contractual.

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
- Silent truncation
- Error-code explosion

## Compatibility and evolution

Contracts with independent callers evolve compatibly across mixed-version producers, consumers, and caller-implemented SPIs, preserving live semantics and retiring old surfaces on honest timelines.

**Desirable**

- Additive-first evolution
- Tolerant reader
- Reserved wire identity
- Medium-native deprecation

**Undesirable**

- Silent wire break
- Silent behavioral break
- Forward-compatibility break
- Breaking SPI extension
- Closed-enum lock-in
- Sudden sunset
- Version sprawl
- Eternal compatibility shim
- Compatibility paralysis
- Speculative versioning
