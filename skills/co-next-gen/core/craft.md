# Craft

Code, structure, and tests stay sound, readable, and safe to change for someone who wasn't there.

## Modularity

Responsibilities separate along real axes of change behind narrow, cohesive boundaries, keeping executable entrypoints and I/O shells thin over importable domain modules.

**Desirable**

- Deep modules (Ousterhout)
- Information hiding
- Thin entrypoint

**Undesirable**

- Shallow modules
- Shotgun surgery
- God object
- Leaky abstraction
- Circular dependency

## Simplicity

Code carries only the complexity, abstractions, and dependencies the problem and its real one-way doors warrant, dropping obsolete paths within the change's footprint.

**Desirable**

- YAGNI
- Occam's razor

**Undesirable**

- Wrong abstraction
- Accidental complexity
- Speculative generality
- Dead code
- Copy-paste drift
- Dependency bloat
- Premature optimization

## Soundness

Untrusted inputs are checked at entry, core invariants hold or fail loudly with actionable internal context, and every exit leaves state consistent and no resource orphaned, with non-critical paths free to degrade visibly.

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

## Readability

Code reads plainly in place, with names that reveal intent, behavior that matches them, and little need to look elsewhere to follow it.

**Desirable**

- Locality of behavior
- Least astonishment
- Intention-revealing names
- Comment the why

**Undesirable**

- Action at a distance
- Conjoined methods
- Clever code
- Noise comments
- Stale comments

## Testability

Code exposes clean seams, and automated tests stay fast, deterministic, and pinned to observable behavior at real boundaries.

**Desirable**

- Test behavior, not implementation
- Hermetic tests
- Characterization tests

**Undesirable**

- Change-detector test
- Mocking internals
- Flaky test
- Test-induced design damage

## Coherence

Code fits the living codebase's conceptual model and idioms, reusing existing primitives and keeping any temporary transition bridges bounded.

**Desirable**

- Conceptual integrity
- Idiomatic fit

**Undesirable**

- Foolish consistency
- Reinventing the wheel
- Kludge
- Bolt-on
- Lava layer
