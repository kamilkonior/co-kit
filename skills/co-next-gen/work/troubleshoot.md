# Troubleshoot

Troubleshooting isolates the real cause and impact of an observed bug, failure, flake, incident, or surprising behavior before deciding on a fix — or closes cleanly on stabilization, a non-defect, an external fault, or bounded leads.

## Stabilization

When harm is active or state is perishable, damage stabilizes through checked reversible containment, volatile forensics are preserved before state-wiping recovery, and live probes stay non-disruptive.

**Desirable**

- Mitigate-before-RCA
- Forensics before recovery

**Undesirable**

- Evidence-wiping restart
- Blind rollback
- Diagnostic amplification

## Symptom

Investigation anchors to raw observables distinct from the reporter's story, exact running build and effective runtime config, earliest divergence across cascades, and whether the behavior breaches the contract or the observer is faulty.

**Desirable**

- Live-provenance pinning
- Earliest divergence

**Undesirable**

- Inherited diagnosis
- Stale-artifact ghost
- Cascade-victim fixation
- Broken-meter trust

## Reproduction

Where tractable, the anomaly becomes a minimal faithful reproducer, amplifying intermittent failures while accounting for observer effects; when local repro is unfaithful or costly, investigation pivots to forensics or targeted capture.

**Desirable**

- Minimal faithful repro
- Flake amplification

**Undesirable**

- Armchair debugging
- Synthetic-repro drift
- Heisenbug masking
- Rerun bargaining
- Repro fixation

## Isolation

The fault space narrows systematically by contrasting working against failing baselines, bisecting across execution boundaries or change history, and running single-variable probes that discriminate among competing hypotheses.

**Desirable**

- Differential contrast
- Boundary bisection
- Version bisection
- Discriminating probe

**Undesirable**

- Shotgun debugging
- Multi-variable muddle
- Linear code slog

## Causality

Explanation traces past crash sites and triggers to the broken mechanism, reconciles dissonant facts, proves the cause toggles the failure where feasible, checks compound or concurrent faults, and stops at an actionable boundary.

**Desirable**

- Trigger-vs-mechanism split
- Residual-anomaly check
- Bidirectional causal proof

**Undesirable**

- Symptom-as-cause
- Plausible-bug trap
- Coincidental green
- Single-cause blindness
- Infinite-why drift

## Impact

Impact is scoped across exposure window, affected footprint, whether persistent or in-flight state stayed intact or partially mutated, and mirror paths — keeping containment, root-boundary fixes, state repair, and preventive guardrails distinct.

**Desirable**

- Exposure-window mapping
- Stranded-state check
- Layered remediation

**Undesirable**

- Assumed atomicity
- Single-instance myopia

## Closure

Investigation leaves no temporary probes or edits behind, keeps real defects distinct from intentional behavior and contract-change trade-offs, and closes self-standing on the grounded outcome, external-fault witness, concrete workaround, or next-occurrence capture.

**Desirable**

- Non-defect verdict
- Concrete workaround
- External-fault witness
- Next-occurrence capture
- Standalone diagnosis exit

**Undesirable**

- Diagnostic residue
- Remediation creep
- Speculative closure
- Vanished-symptom clearance
