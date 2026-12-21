# API reference

An API or interface reference gives callers an authoritative, lookup-ready contract for a cross-boundary surface — grounded in canonical sources and actual (or unmistakably marked proposed) behavior — without forcing them into source code or internals.

## Perimeter and authority

A standalone reference exists only where cross-boundary use earns it, covers the complete supported surface for its visibility tier (public, partner, or internal), and derives truth from authoritative specs or code reconciled against actual behavior where implemented — keeping proposed drafts and observed quirks unmistakable without raw schema dumps, invented guarantees, or internal exposure.

**Desirable**

- Outside-in perimeter
- Canonical source anchor
- Runtime reconciliation
- Draft and quirk demarcation

**Undesirable**

- Shadow public surface
- Visibility-tier blur
- Hand-copied schema
- Hand-patched generated output
- Spec-runtime blind spot
- Invented contract
- Unmarked draft
- Naked schema dump
- Internal bleed
- Unwarranted reference

## Contract semantics

Every operation, command, exported symbol, and outbound event makes its effective, non-obvious caller-observable behavior explicit beyond bare syntax — including data, default, presence, and opacity rules, trust and state preconditions, execution and receiver obligations, and hard operational limits where applicable — without restating types, padding N/A sections, or re-explaining generic standards.

**Desirable**

- Data and presence semantics
- Auth and trust boundaries
- Execution and side-effect rules
- Outbound receiver contract
- Operational bounds

**Undesirable**

- Tautological signature
- Representation ambiguity
- Opaque auth
- Unstated preconditions
- Silent side effects
- Payload-only webhook
- Unstated bounds
- Standards lecture

## Failure semantics

Non-happy paths stand documented across the interface's native error channels so callers can parse, classify, and safely recover from failures — separating machine-stable identifiers from mutable prose and exposing partial outcomes without happy-path omission, generic platform noise, or diagnostic playbook sprawl.

**Desirable**

- Native error channel
- Per-operation error triggers
- Machine-stable identifiers
- Retry and recovery contract
- Partial-failure semantics

**Undesirable**

- Happy-path reference
- Bare status list
- Prose-as-contract
- Unstated retryability
- Hidden partial failure
- Generic error noise
- Troubleshooting sprawl

## Lookup and examples

Mid-task callers locate any operation, symbol, flag, or type by public namespace in surface-native form with shared conventions and types factored once, uniform entry structure, and realistic, contract-true sanitized examples — without narrative burial, repetition or indirection mazes, drifted or toy examples, leaked secrets or live data, payload walls, or tutorial creep.

**Desirable**

- Surface-native shape
- Namespace-aligned lookup
- Factored conventions
- Uniform entry anatomy
- Contract-true examples

**Undesirable**

- Narrative burial
- Surface mismatch
- Orphaned type reference
- Boilerplate repetition
- Indirection maze
- Contract-drifted example
- Toy placeholder
- Unsanitized example
- Payload wallpaper
- Reference-as-tutorial

## Lifecycle and compatibility

Version scope, stability guarantees, forward-compatibility boundaries, active deprecations, and post-retirement cleanup stay explicit and current on the standing reference — separating durable promises from unguaranteed internals without accidental commitments, unapproved sunset horizons, disclaimer walls, premature deletions, retired-surface clutter, or historical sprawl.

**Desirable**

- Version binding
- Stability tiers
- Compatibility posture
- Actionable deprecation
- Post-retirement pruning

**Undesirable**

- Version ambiguity
- Unmarked volatility
- Accidental promise
- Disclaimer wall
- Dead-end deprecation
- Premature doc deletion
- Retired-surface graveyard
- Changelog bloat
- Upgrade-playbook creep
- Unapproved sunset horizon
