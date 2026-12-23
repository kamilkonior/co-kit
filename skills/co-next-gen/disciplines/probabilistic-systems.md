# Probabilistic systems

Statistical, ranked, and generative components stay grounded in faithful data, bounded by deterministic controls, calibrated to error cost, proven empirically, and recoverable through drift.

## Warrant and formulation

Probabilistic machinery serves problems where simpler baselines fall short, keeping exact invariants in code and the modeled objective aligned with the real decision.

**Desirable**

- Simple-baseline first
- Deterministic shell
- Decision-aligned objective

**Undesirable**

- Probabilistic hammer
- Model-tier mismatch
- Policy in prompt
- Proxy-objective mismatch
- Wrong task framing
- Premature fine-tuning
- Determinism dogma

## Data, features, and feedback

Training, feature, and label pipelines stay causally faithful to serving reality, uphold provenance and PII boundaries, and resist self-reinforcing bias.

**Desirable**

- Point-in-time correctness
- Dataset and label provenance

**Undesirable**

- Training-serving skew
- Temporal or target leakage
- Entity split leakage
- Selection and position bias
- Silent label noise
- Feedback-loop poisoning
- Training-data PII leak
- Premature feature store
- Data-perfection stall

## Retrieval, context, and grounding

Retrieval and context assembly surface relevant, fresh, caller-authorized evidence within bounded context, keeping synthesis faithful and unintended PII out.

**Desirable**

- Structure-preserving chunking
- Caller-scoped retrieval
- Bounded context assembly
- Evidence-bound synthesis

**Undesirable**

- Dense-only blindness
- Embedding-space mismatch
- Semantic-cache false hit
- Cross-tenant retrieval leak
- Post-filter starvation
- Prompt or RAG PII leak
- Stale retrieval index
- Context rot
- Ungrounded assertion
- Decorative citations
- Cold-start starvation
- Premature RAG
- Overbuilt retrieval stack

## Uncertainty and fallback

Confidence reflects real error rates and decisions weigh asymmetric error costs, routing uncertainty or failure to abstention, tested fallbacks, or sustainable review.

**Desirable**

- Empirical calibration
- Cost-asymmetric thresholds
- Explicit abstention

**Undesirable**

- Default-threshold reflex
- Coupled or untested fallback
- Escalation overload
- Over-abstention
- Threshold overfitting

## Output envelopes and agency

Untrusted data stays apart from instructions and control flow, outputs clear deterministic checks before acting, and iterative loops stay bounded in budget, authority, and traceability.

**Desirable**

- Instruction-data separation
- Validated output envelope
- Tiered tool authority
- Replayable decision trace

**Undesirable**

- Prompt injection
- Unvalidated model effect
- Soft guardrail as hard wall
- Unbounded agent loop
- Compounding error chain
- Ambiguous tool interface
- Repair-loop churn
- Premature autonomy
- Agentic sprawl
- Guardrail stacking
- Format-cage distortion

## Evaluation

Evaluations prove real lift over simple baselines on realistic, uncontaminated workloads across failure slices and seams.

**Desirable**

- Paired baseline eval
- Slice and tail metrics
- Grounded eval oracle

**Undesirable**

- Spot-check shipping
- Eval contamination
- Aggregate masking
- Single-run illusion
- Circular judge bias
- End-to-end-only eval
- Unrepresentative eval set
- Benchmark fixation
- Eval-platform overbuild

## Lineage, rollout, and drift

Coupled behavioral artifacts ship and roll back atomically as pinned bundles through pre-release gates and live exposure, with signals catching silent quality decay across delayed ground truth.

**Desirable**

- Co-versioned behavioral bundle
- Gated behavioral promotion
- Shadow or online validation
- Live outcome signals
- Sentinel drift probes

**Undesirable**

- Floating model alias
- Unversioned behavioral edit
- Uncoupled rollback
- Silent provider drift
- Silent distribution or concept drift
- HTTP-200 blindness
- Delayed-label blind spot
- Confounded online test
- Blind auto-retraining
- Premature MLOps
- Drift-alert fatigue
- Shadow-eval paralysis
