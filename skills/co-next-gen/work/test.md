# Test

Automated tests and harnesses deliver fast, trustworthy behavioral signal over real risk without silently altering production behavior or hollowing out defect detection.

## Portfolio

Suites target high-consequence contracts and failure regimes at the cheapest stable layer and modality exercising the real fault seam — confirming unique guarded risk before pruning, and declining low-ROI, premature, or already-covered automation.

**Desirable**

- Risk-axis targeting
- Fault-seam layer
- Verified subtraction
- Negative-ROI decline

**Undesirable**

- Coverage vanity
- Unit-only dogma
- E2E-everywhere
- Blind pruning
- Test hoarding
- Premature freeze

## Oracles

Assertions pin each test's contract invariants and post-conditions — confirming high-risk or non-obvious checks fail for the intended defect when practically testable (or stating the unprobed bound plainly), keeping descriptive characterization distinct from endorsed specification while surfacing suspected defects, and verifying golden deltas against intended behavior.

**Desirable**

- Sensitivity check
- Characterization pin
- Contract invariants

**Undesirable**

- Never-red check
- Wrong-reason red
- Mirrored logic
- Bug ossification
- Assertion bending
- Snapshot rubber-stamping

## Harness

Harnesses keep defect-bearing seams real through hermetic local collaborators (or gated live targets when no faithful local equivalent exists), coarse outer seams on coupled legacy code, and schema-grounded fixtures — stubbing off-seam boundaries or rare faults, and backing stateful reused fakes with contract-parity checks where a real target exists.

**Desirable**

- Real local collaborators
- Outer-seam pin
- Surgical boundary stub
- Verified stateful fake
- Schema-grounded fixtures

**Undesirable**

- Mock mirror
- Fake drift
- Fixture fantasy
- Runtime test-mode branch

## Repeatability

Deterministic checks isolate uncontrolled clocks, randomness, ambient state, and order behind condition-driven waits (outside real-timer or bounded-quiescence checks), while stochastic behavior stays bounded statistically. Flakes are attributed across harness, external, stochastic, and production causes — confirming fixes via deterministic repro, race checks, or repeated, shuffled, and parallel runs without bloating default suites, and confining disables of broken checks to owned, time- or trigger-bounded quarantines.

**Desirable**

- Flake attribution
- Condition-driven waits
- Replayable seed
- Verified deflake
- Bounded quarantine

**Undesirable**

- Sleep-and-pray
- Retry papering
- Single-pass deflake
- Order-dependent suite
- Fault-masking deflake
- Silent quarantine

## Cadence

Suite speedups follow measured bottlenecks — amortizing shared immutable bootstrap with isolated per-test mutable state, organizing fast inner-loop, PR, owned heavy, and opt-in live tiers, and preserving meaningful defect detection while making any CI gate trade-off explicit.

**Desirable**

- Profile-first speedup
- Shared immutable bootstrap
- Suite tiering
- Gated live suites

**Undesirable**

- Hollow speedup
- Unsafe parallelization
- Nightly graveyard
- Inner-loop bloat
