# Build

Building turns agreed intent into a clean, wired-in, verified local candidate ready for independent judgment.

## Increment

Work starts from a checked live baseline, reproduces failures with a failing check before patching on bug fixes, and advances in small, wired-in green slices with minimal, isolated prep.

**Desirable**

- Checked baseline
- Repro-first
- Preparatory refactoring
- Incremental integration
- Seam pinning
- Tiered checks

**Undesirable**

- Step batching
- Unverified stacking
- Unwired code
- Prep bloat
- Opportunistic refactor
- Cosmetic churn

## Backtracking

Failed checks trace to their real fault boundary before retrying, and dead-end attempts revert cleanly without wiping sound progress.

**Desirable**

- Fault boundary
- Clean revert

**Undesirable**

- Symptom patching
- Yak shaving
- Blanket revert

## Fidelity

What lands honors agreed contracts, scope, and boundaries — keeping local adjustments visible and surfacing broken premises or hidden coupling openly.

**Desirable**

- Contract fidelity
- Local adaptation
- Complexity tripwire

**Undesirable**

- Shadow design
- Retcon
- Silent drift

## Verification

The final post-edit state is exercised on its real wired path across every coupled surface (callers, contracts, tests, generated or mirrored files, CLI help, docs).

**Desirable**

- Real-path exercise
- Coupled-artifact check

**Undesirable**

- Myopic green
- Verification theater
- Stale check

## Handoff

The finished diff and workspace are audited clean and handed off in a concise brief stating exact executed checks, behavioral delta, and unverified bounds.

**Desirable**

- Whole-diff self-audit
- As-built disclosure
- Judgment-ready brief

**Undesirable**

- Workspace residue
- Opaque handoff
- Self-certification
