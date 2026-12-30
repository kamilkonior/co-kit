# Architecture decision record

An Architecture Decision Record preserves one consequential architectural choice at decision altitude — capturing dated forces, alternatives weighed, a scoped ruling with honest trade-offs, and append-only lineage for cold future readers.

## Admission

Consequential, cross-cutting, or hard-to-reverse architectural choices earn an ADR — isolating one independently supersedable decision per record and preserving worthwhile declined proposals when relitigation risk warrants it.

**Desirable**

- Architectural-significance bar
- One-decision atomicity
- Rejected-path memory

**Undesirable**

- Tribal-only constraint
- Multi-decision ADR
- ADR ceremony
- Micro-ADR fragmentation

## Form

Each record stands on its own at decision-and-rationale altitude in the host repository's ADR dialect, keeping core reasoning inline while linking upstream proposals, volatile schemas, living guides, and rollout plans outward.

**Desirable**

- Decision-record altitude
- Host-dialect fit

**Undesirable**

- Link-only rationale
- Living-doc masquerade
- Spec-in-ADR
- Rollout-tracker bleed
- Template orthodoxy

## Forces

Context captures the dated, value-neutral technical, operational, and organizational pressures active when the choice was made — keeping observed history, original decision and record dates, and unrecovered rationale distinct in retroactive records.

**Desirable**

- Value-neutral active forces
- Dated operating envelope
- Retroactive provenance

**Undesirable**

- Solution-shaped context
- Context presentism
- Decision-vs-record date blur
- Context encyclopedia

## Alternatives

Genuine structural paths weighed — including a viable status quo — appear alongside the active forces that ruled them out, while single-path mandates or unrecovered history are stated plainly.

**Desirable**

- Genuine weighed alternatives
- Force-grounded rejection

**Undesirable**

- Strawman alternatives
- Retroactive option fiction
- Scorecard theater
- Option-catalog bloat

## Commitment

The decision states an unambiguous, applicability-bounded ruling tied to decisive forces — accounting honestly for gains, accepted downsides, and material obligations or falsifiable revisit triggers marking when premises expire.

**Desirable**

- Scoped ruling
- Symmetric consequences
- Falsifiable revisit triggers

**Undesirable**

- Decree ADR
- Non-binding vagueness
- Unbounded precedent
- Pollyanna consequences
- Hidden obligations
- Immortal assumption
- Consequence boilerplate

## Lineage

Settled records freeze substance under stable IDs — keeping unratified choices proposed, linking full or partial supersession bidirectionally with what shifted, separating deprecation from replacement, and surfacing accepted rulings reversed in live code.

**Desirable**

- Append-only immutability
- Bidirectional supersession
- Explicit partial override
- Deprecation-vs-replacement split

**Undesirable**

- In-place decision rewrite
- Premature acceptance
- Unlinked supersession
- Silently reversed ADR
- ID renumbering
- Immutability dogma
- Supersession churn
