# Plan

Implementation plans rehearse execution against the live codebase before paying its cost, turning agreed intent into a safe, verifiable trajectory the user can own or hand off cold.

## Framing

Put scope, explicit non-goals, open consequential decisions with recommended defaults, riskiest seams, pre-flight prerequisites, and baseline caveats scannably up front before step detail begins — never buried inside later step prose or silently decided.

**Desirable**

- Commitment surface
- Scope cutlines
- Riskiest seams
- Pre-flight check
- Baseline caveat

**Undesirable**

- Buried decisions
- Unstated non-goals
- Silent defaults
- Sign-off theater

## Decomposition

Cut work along natural seams into keepable slices — favoring thin vertical slices over horizontal layer-cakes whenever behavior spans layers, with explicit cross-step contracts between slices.

**Desirable**

- Vertical slices
- Walking skeleton
- Keepable slices
- Cross-step contracts

**Undesirable**

- Horizontal slicing
- Flat file checklist
- Coupled steps

## Sequencing

Order slices to prove the hardest risks and foundational seams early. Every step leaves the build and tests green with a per-step exit check — including existing test fan-out and derived artifacts — rather than dumping all tests into a final section after code edits.

**Desirable**

- Risk-first ordering
- Green intermediate states
- Per-step exit checks

**Undesirable**

- Tests-at-the-end
- Big-bang integration
- Deferred risk

## Altitude

Each step fixes binding intent, affected seams, contracts, stable symbol landmarks, and falsifiable verification while leaving local code open. Close self-standing so building, revising, handing off cold, or stopping all remain open.

**Desirable**

- Builder altitude
- Cold handoff
- Self-standing close

**Undesirable**

- Code-in-plan
- Hand-wavy steps
- Pipeline inertia
