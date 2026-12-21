# Craft

In-process software structures, code edits, and code-level checks absorb complexity cleanly behind coherent boundaries — keeping in-memory state, invariants, and local edges sound, code readable and idiomatic to its host codebase, diffs surgical and evolvable, and verification behavior-anchored and deterministic, proportionate to code lifespan, complexity, and stakes.

## Modularity and abstraction

Responsibilities partition along cohesive axes of change into deep modules with narrow internal interfaces and acyclic dependencies — hiding volatile mechanics behind stable seams, earning abstractions from concrete recurrence rather than speculation, and keeping simple logic inline or dissolving hollow layers or ill-fitting abstractions.

**Desirable**

- Deep modules
- Information hiding
- Rule of three

**Undesirable**

- God object
- Leaky abstraction
- Change amplification
- Circular dependency
- Complecting
- Shallow modules
- Wrong abstraction
- Speculative generality

## State, types, and effects

In-memory representations make illegal states unrepresentable, hold a single authoritative source for each in-process fact rather than syncing drifting copies, confine mutation cleanly without hidden side effects, and separate pure decision logic from I/O and ambient state — without type-level puzzles or ceremonial internal mapping.

**Desirable**

- Make illegal states unrepresentable
- Single in-memory truth
- Functional core, imperative shell
- Confined mutation

**Undesirable**

- Primitive obsession
- Drifting derived state
- Global mutable state
- Action at a distance
- Temporal coupling
- Type-level acrobatics
- Ceremonial internal mapping

## Edges, errors, and resources

Inputs parse and normalize once at local module boundaries into trusted internal representations with boundary values handled explicitly, broken internal invariants fail fast and loudly with actionable context, local state transitions stay failure-atomic, and local resources release deterministically on every exit path — without swallowed errors, speculative fallbacks, or redundant validation inside trusted internals.

**Desirable**

- Parse, don't validate
- Fail loudly
- Contextual error propagation
- Failure-atomic transitions
- Scoped resource cleanup

**Undesirable**

- Silent failure
- Speculative fallback
- Context-stripped error
- Partial-state corruption
- Resource leak
- Boundary-case blindness
- Shotgun parsing
- Paranoid internal checks

## Clarity and expression

Code reads directly as the domain mechanism it implements through accurate naming, flat control flow, local traceability, and concise comments reserved for non-obvious rationale and invariants — resisting cryptic tricks, unexplained literals, premature optimization on cold paths, comment noise, and fragmented single-use helpers.

**Desirable**

- Intention-revealing names
- Shallow control flow
- Locality of behavior
- Comment the why

**Undesirable**

- Arrow code
- Clever code
- Magic literal
- Conjoined methods
- Noise comments
- Premature optimization
- Verbose naming bloat

## Reuse and codebase fit

Code works with the host repository's living idioms and architecture, reaching first for the standard library and vetted internal primitives while earning every new third-party dependency against its coupling and maintenance weight and isolating volatile externals selectively — without alien transplants, copying deprecated legacy patterns, reinventing existing tools, or dependency bloat.

**Desirable**

- Conceptual integrity
- Standard library first
- Earned dependencies
- Selective library isolation

**Undesirable**

- Foreign-idiom transplant
- Cargo-culted legacy
- Reinventing the wheel
- Dependency bloat
- Gratuitous library wrapper

## Change craft and proportionality

Edits stay surgical, coherent, and review-legible — separating preparatory structural reshaping from behavioral edits when a seam resists clean change, deleting dead internal code and obsolete internal compatibility shims within the change's footprint, and scaling polish to real code lifespan without piling band-aids onto misaligned seams, churning untouched code, reaching for wholesale rewrites, or over-engineering throwaway experiments.

**Desirable**

- Surgical diff
- Prep-then-behavior split
- Subtractive cleanup
- Lifespan-calibrated polish

**Undesirable**

- Accretive band-aid
- Tangled change
- Cosmetic churn
- Dead-code hoarding
- Internal compat shim
- Prototype-to-prod drift
- Rewrite reflex
- Disposable over-engineering

## Testability and code checks

Static types and linters eliminate whole defect classes where available, while code exposes natural seams for deterministic, test-isolated checks asserting observable contracts, boundary conditions, and defect-pinning regressions — exercising real seams where behavior crosses collaborators, without untestable tangles, mock-heavy internal mirrors, nondeterministic or host-coupled passes, fixture-overfitted code, coverage gaming, or warping clean design solely for tests.

**Desirable**

- Static guarantees first
- Natural testable seams
- Behavior-anchored tests
- Red, then green
- Deterministic isolated tests

**Undesirable**

- Untestable tangle
- Happy-path-only tests
- Change-detector test
- Over-mocked fantasy
- Works on my machine
- Flaky test
- Teaching to the test
- Test-induced design damage
- Coverage gaming
