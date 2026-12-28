# Recover

Recovering restores corrupted, lost, drifted, stranded, or compromised live state to verified, reconciled integrity without compounding damage — or closes cleanly on stabilization, a verified no-op, bounded partial recovery, declared loss, a safe abort, or an operator-ready handoff.

## Cordon

Primary-state damage is confirmed, active corruptors, competing reconcilers, or compromised access are fenced while keeping recovery paths open, and baselines and expiring retention clocks are secured before mutating authoritative state.

**Desirable**

- Pre-repair baseline
- Retention-clock lock

**Undesirable**

- Repair-while-bleeding
- Mirage repair
- Self-lockout
- Over-broad freeze
- Preservation paralysis

## Ground truth

Authoritative state and blast radius triangulate across primary stores, coupled surfaces, external records, and any compromise footholds — separating legitimate post-incident writes from damage and partitioning deterministic repair, quarantined ambiguity, and permanent loss.

**Desirable**

- Truth triangulation
- Post-incident write separation
- Compromise-foothold sweep

**Undesirable**

- Assumed-clean backup
- Fabricated reconstruction
- Ambiguity auto-resolution
- Tail-archaeology stall

## Remedy

The repair mechanism fits state semantics, external visibility, and compromise urgency — reconciling drifted metadata without replacing intact infrastructure, gating side effects and erasure resurrection, and surfacing RPO, loss, and convergence trade-offs.

**Desirable**

- Derived-state rebuild
- Surgical clone extraction
- Forward compensation
- Compromise-calibrated revocation

**Undesirable**

- Sledgehammer restore
- Side-effect detonation
- Unilateral loss call
- Mid-incident overbuild

## Pre-flight

Target identity is locked and scope pins explicitly within blast bounds — proving faithful dry-run or clone diffs before bulk or high-impact writes and verifying any relied-upon rollback or roll-forward path.

**Desirable**

- Manifest-pinned scope
- Cardinality and cost guards

**Undesirable**

- Wrong-target execution
- Broad-predicate blast
- Dry-run mirage
- Untested fallback faith

## Mutation

Live mutations run reproducibly via state-fenced, idempotent writes — proving a canary slice before wider throttled, checkpointed batches, and halting cleanly on live contention, lag, or mismatch tripwires.

**Desirable**

- Canary-first slice
- State-fenced writes
- Checkpointed idempotency

**Undesirable**

- Big-bang live write
- Recovery-induced outage
- Ad-hoc console drift
- Mismatch push-through

## Reconciliation

Convergence is proved independently across coupled surfaces — confirming domain and dormant invariants alongside negative rejection of revoked or removed state — before dependency-ordered resumption of paused writers, queues, or reconcilers under a recurrence watch.

**Desirable**

- Cross-surface parity
- Dormant-invariant check
- Negative rejection proof

**Undesirable**

- Exit-code credulity
- Primary-only clearance
- Unchecked recurrence
- Endless parity chase

## Closure

Temporary break-glass grants, containment pauses, and sensitive clones or exports retire cleanly; recovery closes self-standing on a cold-readable ledger, operator handoff, or valid early, partial, or negative exit — keeping root-cause fixes distinct.

**Desirable**

- Recovery ledger
- Operator-ready handoff
- Standalone recovery exit

**Undesirable**

- Lingering break-glass
- Orphaned sensitive artifacts
- Forgotten pause
- Unfixed-cause illusion
- Forced completion
