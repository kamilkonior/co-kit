# Upgrade

External dependencies, frameworks, SDKs, runtimes, container base images, toolchains, CI actions, or declarative infrastructure pins move to a supported, vetted target at minimal blast radius as a verified local candidate — preserving valid external product behavior by default with honest verification bounds and rollout caveats named — or close cleanly on an explicit expiry-bound hold when no safe fix exists, exposure is unreachable, or breaking cost exceeds risk. Active live exploitation halts immediately for containment; acceptance and release remain outside this mode.

## References

- **Required:**
  - [../shared/verification.md](../shared/verification.md)
  - [../shared/coherence.md](../shared/coherence.md)
  - [../shared/candidate.md](../shared/candidate.md)
- **Conditional:**
  - [../shared/craft.md](../shared/craft.md) — when adaptation requires non-trivial application, adapter, config-code, or test edits beyond manifest, lockfile, image, action, or toolchain pins
  - [../shared/diagnosis.md](../shared/diagnosis.md) — when an unexpected dependency-resolution conflict, build failure, runtime regression, or flaky check resists quick inspection

## Targeting

What moves and how far — or whether an explicit expiry-bound hold carrying reachability basis, compensating control, owner, and revisit trigger is sounder — rests on verified runtime exposure, support runway, and upfront primary-source compatibility and remediation checks without scanner knee-jerks, bleeding-edge leaps, forever waivers, or ceremony on obvious safe patches.

**Desirable**

- Exposure grounding
- Minimum viable target
- Compatibility envelope
- Expiry-bound hold

**Undesirable**

- Alert knee-jerk
- Latest-chasing
- EOL landing
- Forever waiver
- Hold refusal
- Advisory theater

## Supply chain

Upstream artifacts are vetted proportionally for provenance, license shifts, and install hooks; external refs carry proportional immutable pinning without over-pinning published library ranges; manifests and lockfiles resolve cleanly with minimal subtree drift and unwind-triggered overrides; and coupled toolchain, container, and CI surfaces stay in sync.

**Desirable**

- Provenance and license
- Proportional pinning
- Minimal graph delta
- Environment sync

**Undesirable**

- Floating pin
- Unvetted adoption
- Lockfile blast
- Sticky override
- Environment split
- Range lock-in
- Vetting theater

## Sequencing

Orthogonal upgrades land as separate bisectable green increments while lockstep package families move together, taking mandatory deprecation-bridge or codemod hops across wide major spans, isolating bulk mechanical codemod and lockfile churn from manual semantic edits, and retreating cleanly to the last green checkpoint when a target stalls.

**Desirable**

- Bump isolation
- Bridge hops
- Codemod separation
- Checkpoint retreat

**Undesirable**

- Stacked bump
- Skipped bridge
- Tangled adaptation
- Sunk-cost patching
- Artificial slicing
- Premature bailout

## Adaptation

Call sites, configs, and tests adapt cleanly while valid external product behavior holds by default — auditing silent upstream runtime shifts and opt-in security defaults, surfacing caller-impacting security tightenings and library floor shifts openly, retiring superseded glue without bypass flags or shims, and attributing test breaks without idiom churn, invariance dogma, or stealth bug fixes.

**Desirable**

- Silent-shift audit
- Opt-in security closure
- Clean API adaptation
- Test-break attribution
- Behavioral invariance

**Undesirable**

- Compile-only adaptation
- Dormant patch
- Bypass-flag evasion
- Codemod blind spot
- Shim accretion
- Idiom churn
- Invariance dogma
- Defect smuggling

## Upgrade proof

Final-state verification proves resolved-graph advisory and warning closure, cold lockfile resolution and build parity, unmocked upgraded-seam and opt-in security behavior, non-mutating stateful-plan safety on declarative infrastructure pins, and proportional footprint sanity — naming unreachable CI, platform, or live-plan transfer bounds honestly without stalling locally.

**Desirable**

- Resolved-graph closure
- Cold-resolution parity
- Real-seam proof
- Stateful-plan check
- Footprint sanity

**Undesirable**

- Phantom closure
- Warm-cache pass
- Mocked-out upgrade
- Lint-only infra pass
- Footprint blind spot
- Remote-matrix stall

## Boundaries

Active live harm halts immediately for containment while prior-build compromises surface exposed credentials, untrusted artifacts, and perishable logs for user-owned sequencing; incompatible live crossings, destructive stateful infra replacements, non-drop-in swaps, trial unknowns, exposed product bugs, and custom runtime defenses route cleanly out while tractable drop-in upgrades, routine adaptations, non-destructive infra pin bumps, and directly superseded cleanup finish inside upgrade.

**Desirable**

- Live-harm gate
- Live-crossing tripwire
- Drop-in ceiling
- Upgrade boundary

**Undesirable**

- Bumping in the fire
- Compromise theater
- Lockstep live break
- Stealth swap
- Cleanup sprawl
- Currency punt
