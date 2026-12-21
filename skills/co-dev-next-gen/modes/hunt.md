# Hunt

High-risk code, state transitions, concurrency, protocols, or security seams stand probed adversarially to uncover proved, high-impact counterexamples to explicit and implicit invariants — backed by minimal reproducible witnesses, calibrated probabilistic proofs, or explicitly bounded analytical traces — without mutating the target system, probing off-limits remote targets, or weaponizing past proof. Closes cleanly once budget or promising seams are spent (honoring a dry hunt without implying assurance), with actively exploitable live hazards escalating immediately and every next move in the user's hands.

## References

- **Required:**
  - [../shared/robustness.md](../shared/robustness.md)
  - [../shared/verification.md](../shared/verification.md)

## Targeting

Effort concentrates depth-first on the highest-risk-density seams under a lightweight explicit attacker or chaos model — testing the cheapest killer assumption first, pivoting fast when guards hold, and stopping cleanly on budget or diminishing returns without quitting on one easy find, padding a dry hunt with trivia, or staging threat-model theater.

**Desirable**

- Risk-density recon
- Realistic model
- Fastest falsification
- Hunt budget

**Undesirable**

- Checklist skimming
- First-blood exit
- Threat-model theater
- Pet hypothesis
- Out-of-model paranoia
- Dry-hunt padding
- Cold-seam grind

## Subversion

Claimed boundaries and guards are distrusted and actively pressured — probing invariant inversions, parser differentials, malformed or asymmetric inputs, concurrent interleavings, TOCTOU windows, partial failures, and composable primitive chains via cheap isolated probes where runnable locally, falling back to bounded analytical tracing when heavy-stack setup dominates rather than blind fuzz-spraying or harness bloat.

**Desirable**

- Invariant inversion
- Parser differentials
- Boundary stress
- State-space exploration
- Fault injection
- Primitive chaining

**Undesirable**

- Gullible reading
- Polite inputs
- Armchair hunting
- Blind fuzz-spraying
- Harness bloat
- Rig fixation

## Witness

Every reported break consolidates duplicate triggers into one root finding backed by a minimal witness across a real reachable boundary against a benign control — separating deterministic-envelope proofs from calibrated stochastic hit-rate proofs on probabilistic seams, confirming real invariant breaks apart from documented intent, contract ambiguity, or design opinion, retaining composable primitives, and stopping at clear proof rather than weaponizing exploits.

**Desirable**

- Minimal witness
- Envelope vs. stochastic proof
- Root consolidation
- Contract check
- Impact clarity

**Undesirable**

- Internal-call mirage
- Speculative scare
- Unpinned flake
- Spec invention
- Witness sprawl
- Design commentary
- Trophy-only myopia
- Weaponized overkill

## Quarantine

Cheap isolated local probes run freely on trusted code stripped of ambient external bindings at harmless canary or capped scale while preserving real local guards; live production, shared environments, and third-party targets stay strictly off limits even on request, while explicitly user-authorized, target-pinned bounded hunts on dedicated non-production targets hold agreed caps — leaving production code, live state, and uncommitted edits untouched with scratch apparatus cleaned and witness provenance preserved.

**Desirable**

- Remote target floor
- Isolated local sandbox
- Harmless proof scale
- Unmodified target
- Witness custody

**Undesirable**

- Off-limits probing
- Ambient bleed
- Host collateral
- Premature patching
- Over-isolation
- Over-blocking

## Trail

Actively exploitable live hazards interrupt immediately while latent breaks stay inside normal discipline, and the hunt closes concisely with an honest bounded trail — proved witnesses, contract ambiguities, worthwhile falsified paths, genuine unprobed leads, brief sister-site notes, and concrete next moves — never implying whole-system assurance on a dry hunt or sliding into unsolicited remediation.

**Desirable**

- Live-hazard interrupt
- Bounded claim
- Sister-bug note
- Hunt handoff

**Undesirable**

- False clean bill
- Lost trail
- Latent alarmism
- Sister-site sprawl
- Remedy creep
