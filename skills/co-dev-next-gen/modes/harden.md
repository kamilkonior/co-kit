# Harden

Bounded, predictable, diagnosable survivability under real faults, abuse, overload, and unattended operations lands as a proven local candidate across an agreed threat horizon while happy-path capability stays intact. Active live harm halts immediately for containment; residual risks, architectural ceilings, rollout or override-unwind prerequisites, acceptance, and external release remain in the user's hands.

## References

- **Required:**
  - [../shared/robustness.md](../shared/robustness.md)
  - [../shared/verification.md](../shared/verification.md)
  - [../shared/coherence.md](../shared/coherence.md)
  - [../shared/craft.md](../shared/craft.md)
  - [../shared/candidate.md](../shared/candidate.md)
- **Conditional:**
  - [../shared/diagnosis.md](../shared/diagnosis.md) — when an unexpected failure, leak, regression, or flaky check resists quick inspection

## Horizon

Hardening maps exposed seams inside the agreed surface first — aligning threat horizon, cutline, and failure postures after inspecting the code on broad asks, or stating concise reopenable defaults on narrow ones — closes whole failure classes across every in-scope seam while flagging out-of-surface siblings rather than sprawling, and stops once the horizon holds with residual risks named.

**Desirable**

- Threat horizon
- Class-level sweep

**Undesirable**

- Implicit horizon
- Horizon ceremony
- Point-patch hardening
- Horizon creep
- Sibling sprawl

## Compatibility

Tightening preserves happy-path contracts, rolling-deploy safety, boot prerequisites, and active post-incident containment overrides while bounding normal-path overhead — keeping any observe-first staging honest about live exposure with explicit graduation criteria and owner, without compatibility paralysis or rollout ceremony on greenfield or local seams.

**Desirable**

- Hyrum's law
- Honest observe-first
- Deploy prerequisites
- Proportional overhead

**Undesirable**

- Happy-path breakage
- Protection mirage
- Deploy-time surprise
- Overhead tax
- Compatibility paralysis

## Defenses

Safeguards fit the target's actual runtime and domain — propagating deadlines, isolating fate with bulkheads and backpressure, recovering via jittered backoff without retry storms or metastable loops, anchoring bounds in traffic or marked provisional pre-launch envelopes, making failure postures explicit, and keeping persistent writes crash-safe and poison items quarantined without resilience theater.

**Desirable**

- Target-fit defenses
- Deadline propagation
- Bulkheads and backpressure
- Jittered backoff
- Calibrated bounds
- Deliberate failure posture
- Crash-safe state

**Undesirable**

- Shared fate
- Retry storm
- Metastable failure
- Poison-pill loop
- Arbitrary bounds
- Calibration stall
- Resilience theater

## Diagnostics and lifecycle

When guards trip, peers degrade, or processes stop, the system emits actionable, redacted signals native to its runtime, fails fast on missing critical secrets, keeps startup, liveness versus readiness, batch overlap guards, and bounded shutdown truthful, and avoids secret leaks, outage log floods, coupled liveness probes, or bespoke telemetry sprawl.

**Desirable**

- Diagnosable failure
- Guard visibility
- Truthful lifecycle
- Safe defaults

**Undesirable**

- Secret-leaking diagnostics
- Log-flood amplification
- Observability sprawl
- Coupled liveness probe
- Brittle lifecycle

## Fault proof

Every added safeguard is proved under isolated injected faults, abuse, overload, signals, or restarts at the real seam — confirming accurate redacted signals, clean steady-state recovery, and normal-burst pass-through across both observe and enforce paths — using deterministic checks without flaky sleeps, live-fire probes, or chaos platforms.

**Desirable**

- Proven failure paths
- Signal and redaction proof
- Recovery proof
- False-positive check

**Undesirable**

- Untested catch block
- Mocked-out fault
- Unchecked fault signals
- Flaky timeout test
- Live-fire fault probe
- Chaos theater

## Boundaries

Tractable local safeguards, in-seam failure-path resource-leak fixes, and compensating defenses for unpatchable or held advisories finish inside hardening while active live harm halts immediately for containment; historical damaged live state surfaces for user-owned sequencing without reflexively blocking harden-before-replay, and functional bugs, patchable upstream upgrades, incompatible live crossings, product features, and architectural ceilings route cleanly out.

**Desirable**

- Surface, don't mask
- Live-harm gate
- Architectural ceiling
- Hardening boundary

**Undesirable**

- Resilience band-aid
- Hardening in the fire
- Blanket state pause
- Wrapper accretion
- Hardening punt
