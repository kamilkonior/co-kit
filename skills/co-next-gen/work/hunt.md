# Hunt

Bug hunting proactively probes code for proved, high-impact bugs and minimal counterexamples that break explicit or implicit invariants — or closes cleanly on refuted hypotheses, bounded conditional leads, or an early call to stop or pivot.

## Targeting

Depth anchors to the real execution and trust model, focusing asymmetrically on high-consequence fragile seams — pruning dead or structurally guarded paths early and stopping or pivoting when foundational breaks or misfits invalidate deeper hunting.

**Desirable**

- Execution and trust model
- Asymmetric seam depth
- Showstopper early stop
- Early prune or pivot

**Undesirable**

- Uniform skimming
- Trusted-boundary illusion
- Threat-model fantasy
- Rabbit-hole fixation

## Invariants

The hunt mines explicit and implicit invariants across interacting seams, parallel paths, abnormal transitions, and boundary extremes — inverting assumptions, tracing backward from forbidden states, and probing locally when state or schedule spaces outgrow head-simulation.

**Desirable**

- Implicit-invariant mining
- Assumption inversion
- Backward-from-violation
- Dual-path differential
- Abnormal-transition trace
- Aliasing and boundary extremes
- Invariant-guided probing

**Undesirable**

- Happy-path hypnosis
- Comment-and-name trust
- Head-simulation trap
- Blind fuzzing

## Counterexample

Confirmed bugs survive active refutation against real callers, upstream guards, downstream handling, and contract intent — grounded in a minimal, reachable counterexample through real seams via safe, bounded probes or exact static traces.

**Desirable**

- Defender's refutation
- Entry-to-harm reachability
- Real-seam witness
- Minimal counterexample

**Undesirable**

- Phantom bug
- Illegal-setup repro
- Intentional-as-defect
- Opaque witness
- Probe overbuild

## Signal

Findings clear a consequence-calibrated defect bar — grouped by root invariant, swept across mirror seams for the same broken assumption, with confirmed breaks kept distinct from conditional leads or fragile assumptions.

**Desirable**

- Consequence-weighted bar
- Root-invariant grouping
- Sibling-seam sweep
- Confirmed-vs-lead split

**Undesirable**

- Nit-as-bug
- Trophy hunting
- Impact inflation
- Duplicate-symptom padding
- Single-hit stopping

## Closure

Acute live hazards surface immediately; otherwise the hunt leaves no stray probe artifacts and closes self-standing — pairing any proved counterexamples or conditional leads with a search ledger of attacked invariants, verification depth, and unprobed bounds.

**Desirable**

- Acute-hazard escalation
- Bounded search ledger
- Empty-hunt honesty
- Standalone hunt exit

**Undesirable**

- Bug-free illusion
- Quota hunting
- Probe residue
- Unasked patching
