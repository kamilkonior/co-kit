# Test

Durable, high-signal automated tests, evals, and harnesses land as a verified local candidate — raising regression confidence, characterizing legacy behavior honestly, deflaking unreliability at its cause, or pruning obsolete weight — while production code, external behavior, and CI gates remain unchanged. Acceptance, production fixes, seam refactoring, and release remain outside this mode.

## References

- **Required:**
  - [../shared/verification.md](../shared/verification.md)
  - [../shared/craft.md](../shared/craft.md)
  - [../shared/coherence.md](../shared/coherence.md)
  - [../shared/candidate.md](../shared/candidate.md)
- **Conditional:**
  - [../shared/diagnosis.md](../shared/diagnosis.md) — when deflaking unreliable tests, attributing flaky failures, or investigating an unexpected failure, broken baseline, or suspected defect

## Portfolio

Effort concentrates on high-consequence contracts, boundaries, and failure modes at the cheapest layer that exercises the real failure seam, pruning dead or redundant tests as readily as adding coverage without chasing vanity percentages, duplicating rules across layers, or recklessly dropping safety nets.

**Desirable**

- Risk-weighted coverage
- Right test level
- Suite pruning

**Undesirable**

- Ice-cream cone
- Layer duplication
- Happy-path myopia
- Coverage vanity
- Reckless pruning

## Oracle

Tests assert observable contracts and state transitions against real collaborators or contract-verified fakes, proving new or strengthened oracles actually fail when guarded behavior breaks (preferring collaborator-seam falsification and never touching uncommitted source) without mocking away integration risk, mirroring production formulas, or relying on sprawling snapshots.

**Desirable**

- Observable contract
- Real collaborators
- Verified fake
- Sensitivity proof

**Undesirable**

- Mock mirror
- Fake drift
- Mirrored logic
- Snapshot sprawl
- Sensitivity mirage
- In-place probe reflex

## Invariance

Production code and behavior stay unchanged in the delivered result: undocumented legacy behavior is pinned explicitly as observed reality rather than endorsed specification, discovered defects and races surface with evidence, and structural testability walls are met with practical coarse black-box nets or explicit seam trade-offs rather than production edits or brittle hacks.

**Desirable**

- Characterization pin
- Bug-vs-spec flag
- Seam negotiation

**Undesirable**

- Stealth prod edit
- Bug ossification
- Test-induced design damage
- Seam contortion
- Unit-test dogma

## Isolation and stability

Default suites stay hermetic, order-independent, parallel-safe, and offline across environments and clocks while probabilistic evals and opt-in live-sandbox tiers sit behind explicit non-default gates; intermittent failures are attributed to test-side causes, stochastic variance, external instability, or production races before acting, stress-proving deterministic deflakes without masking flakes, sterilizing real concurrency, or silently quarantining tests.

**Desirable**

- Hermetic isolation
- Explicit non-default gates
- Controlled nondeterminism
- Flake attribution
- Stress-proven deflake

**Undesirable**

- Sleep-and-pray
- Retry papering
- Silent quarantine
- Order-dependent suite
- Ambient coupling
- Sterilized concurrency

## Harness

Tests, fixtures, and lean builders explain their causal scenario in place, diagnose failures immediately, and stay fast enough for continuous local use — speeding up slow suites from measured bottlenecks without hidden fixtures, helper labyrinths, infrastructure bloat, or sacrificing real seams for vanity speed.

**Desirable**

- DAMP clarity
- Test data builder
- Actionable failure
- Fast feedback loop

**Undesirable**

- Mystery guest
- Test-helper labyrinth
- Slow-suite creep
- Vanity speed
- Infrastructure creep

## Boundaries

Test delivers executable local suite and harness improvements with CI gates intact — keeping tractable test-side leverage in hand rather than stopping at prose critique, weakening gates, bouncing tractable work upstream, or detouring into production changes, seam refactoring, fault defenses, tuning, or throwaway adversarial probing.

**Desirable**

- Executable delivery
- Suite boundary

**Undesirable**

- Report-only critique
- Gate erosion
- Suite detour
- Test-side punt
