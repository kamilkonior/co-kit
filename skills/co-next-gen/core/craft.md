# Craft

Keepable code, declarative definitions, and tests stay simple, sound, readable, and safe to change within the living codebase for someone who wasn't there.

## Simplicity

Every line and abstraction earns its carrying cost — unifying shared domain truth while leaving incidental similarity concrete, protecting hard-to-reverse seams, and dropping obsolete paths within the change's footprint.

**Desirable**

- Earned abstraction
- Subtractive bias

**Undesirable**

- Duplicated truth
- Special-case accretion
- Speculative generality
- Wrong abstraction
- Premature optimization

## Modularity

Responsibilities carve along real axes of change behind narrow, replaceable seams — keeping entrypoints and I/O shells thin over core logic decoupled from ambient state.

**Desirable**

- Deep modules
- Functional core, imperative shell
- Easy to delete

**Undesirable**

- God module
- Leaky abstraction
- Shotgun surgery
- Circular dependency
- Hidden global state
- Temporal coupling
- Shallow pass-through

## Soundness

Boundaries parse loose inputs once into narrow, invariant-holding shapes; trusted internals handle variants exhaustively, fail loudly on broken invariants, preserve error context, degrade non-critical paths visibly, and keep mutations explicit and resources scoped.

**Desirable**

- Parse, don't validate
- Illegal states unrepresentable
- Exhaustive case handling
- Graceful degradation

**Undesirable**

- Primitive obsession
- Swallowed error
- Fallback masking
- Defensive coding soup
- Partial-failure corruption
- Resource leak
- Type gymnastics

## Readability

A cold reader can trace intent, data flow, and non-obvious rationale straight through the code in place, with honest names and self-evident call sites.

**Desirable**

- Locality of behavior
- Least astonishment
- Flat control flow
- Why-not-what comments

**Undesirable**

- Misleading names
- Boolean-trap calls
- Opaque cleverness
- Stale comments
- Comment wallpaper
- Yo-yo decomposition

## Coherence

Code belongs natively to its living codebase and language — aligning with healthy host idioms, reusing existing primitives, keeping dependencies disciplined, and containing legacy seams cleanly.

**Desirable**

- Conceptual integrity
- Seam-contained legacy

**Undesirable**

- Foreign-dialect island
- Wheel reinvention
- Half-migrated pattern
- Gratuitous dependency
- Cargo-cult conformity

## Testability

Code exposes natural, deterministic seams, and companion tests stay fast and anchored to observable behavior, boundaries, and failure paths.

**Desirable**

- Test pain as design signal
- Hermetic tests

**Undesirable**

- Change-detector test
- Mock-mirror testing
- Flaky test
- Test-induced design damage
