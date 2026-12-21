# Refactor

Existing working code or stateless definitions land as a tidy, verified local candidate with a net reduction in coupling, complexity, or friction against active drag or an upcoming change — flattening hollow abstractions as readily as carving seams — while external behavior, pinned versions, and live contracts remain strictly invariant. Discovered defects are preserved and flagged; structural payoff, verification bounds, and parked debt stand clear for the user's call.

## References

- **Required:**
  - [../shared/modularity.md](../shared/modularity.md)
  - [../shared/coherence.md](../shared/coherence.md)
  - [../shared/craft.md](../shared/craft.md)
  - [../shared/verification.md](../shared/verification.md)
  - [../shared/candidate.md](../shared/candidate.md)
- **Conditional:**
  - [../shared/diagnosis.md](../shared/diagnosis.md) — when an unexpected failure, regression, or flaky check resists quick inspection

## Preservation

Externally observable behavior — including edge cases, failure semantics, timing and resource bounds, and published, serialized, persisted, operational, or live-flag contracts — stays identical while purely private internals stay free to reshape; only the structural hat is worn, discovered defects are preserved and flagged, and brittle white-box tests lift onto behavioral seams with proven equivalence rather than weakened assertions.

**Desirable**

- Two hats (Fowler)
- Published interface
- Latent-defect flag
- Boundary test migration

**Undesirable**

- Stealth behavior change
- Off-hat edit
- Contract leak
- Sacred internals
- Assertion laundering

## Trajectory

Code moves from a verified green affected-surface baseline through bounded, reversible, always-passing increments backed by risk-proportional observable safety nets (never production test hooks) — isolating mechanical moves from conceptual reshapes, finishing staged bridges or agreeing contraction paths, accounting for temporary pins, and reverting dead ends cleanly to green without harness ceremony or premature bailout.

**Desirable**

- Safety net
- Green-to-green
- Branch by abstraction
- Mechanical separation
- Mikado method
- Pin disposition

**Undesirable**

- Blind refactoring
- Test-only hook
- Broken-world refactoring
- Big-bang rewrite
- Sunk-cost reshape
- Harness paralysis
- Premature bailout

## Payoff

The reshape earns a concrete, legible net reduction in coupling, complexity, or friction for active drag or an upcoming change — carving seams or dissolving hollow wrappers into bankable increments — without lateral shuffling, reflexive extraction, cold-code churn, dead-code polishing, or sprawling across untouched neighbors.

**Desirable**

- Targeted smell
- Seam (Feathers)
- Bankable increment

**Undesirable**

- Lateral shuffle
- Extraction reflex
- Speculative refactoring
- Dead-code polishing
- Boy-scout sprawl

## Boundaries

Routine local internal cleanups run directly without alignment ceremony, wide cross-module reshapes align briefly on target shape and cutline first, and non-refactor work framed colloquially as a refactor — competing architectures, external upgrades, live state or flag migrations, standalone retirements, standalone test rewrites, broken baselines, or performance tuning — routes out cleanly once the target boundary is clean without punting legitimate internal work.

**Desirable**

- Local reshape
- Cutline alignment
- Structural exit

**Undesirable**

- Unaligned sweep
- Stealth redesign
- Colloquial refactor
- Detour creep
- Refactor punt
