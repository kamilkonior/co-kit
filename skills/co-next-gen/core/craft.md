# Craft

Code, structure, and tests stay sound, readable, and safe to change for someone who wasn't there.

## Structure

Responsibilities separate along real axes of change behind narrow, cohesive boundaries — without hiding what callers must know or fracturing simple flows.

**Desirable**

- Deep modules
- Information hiding

**Undesirable**

- Shallow modules
- Shotgun surgery
- God object
- Leaky abstraction
- Circular dependency

## Simplicity

Code carries only the complexity the problem and its real one-way doors warrant, earning abstractions rather than speculating and dropping obsolete paths within the change's footprint.

**Desirable**

- YAGNI
- Occam's razor

**Undesirable**

- Wrong abstraction
- Accidental complexity
- Speculative generality
- Dead code
- Copy-paste drift

## Soundness

Untrusted inputs are checked at entry, core invariants hold or fail loudly with actionable internal context, and resources release cleanly — allowing visible degradation on non-critical paths without redundant internal ceremony.

**Desirable**

- Make illegal states unrepresentable
- Parse, don't validate
- Failure atomicity
- Graceful degradation

**Undesirable**

- Silent failure
- Shotgun parsing
- Temporal coupling
- Resource leak
- Primitive obsession
- Type-level acrobatics

## Testability

Code exposes clean seams for fast, deterministic tests that pin observable behavior and real boundaries — without mirroring internals or distorting design solely to test it.

**Desirable**

- Test behavior, not implementation
- Hermetic tests
- Characterization tests

**Undesirable**

- Change-detector test
- Mocking internals
- Flaky test
- Test-induced design damage

## Readability

Code reads plainly in place to someone who wasn't there, with comments explaining contracts, non-obvious rationale, or dense blocks rather than narrating syntax.

**Desirable**

- Locality of behavior
- Least astonishment
- Comment the why

**Undesirable**

- Action at a distance
- Conjoined methods
- Clever code
- Premature optimization
- Noise comments
- Stale comments

## Coherence

Changes fit the living codebase and stay surgical and reviewable — reshaping seams ahead of behavioral edits, and keeping any temporary transition bridges bounded.

**Desirable**

- Conceptual integrity
- Preparatory refactoring

**Undesirable**

- Foolish consistency
- Reinventing the wheel
- Dependency bloat
- Kludge
- Lava layer
- Cosmetic churn
- Tangled change
- Big-bang rewrite
