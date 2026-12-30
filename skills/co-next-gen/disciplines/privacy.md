# Privacy

Personal, identifiable, and regulated individual data stays classified, purpose- and consent-bound, contained across secondary, downstream, and regional boundaries, honestly de-identified, and lifespan-bounded with fulfillable subject rights, leaving legal rulings to owners and counsel.

## Classification

Personal, quasi-identifying, unstructured, and high-sensitivity data stays accurately identified and tiered across stores and flows while non-personal data stays outside privacy scope.

**Desirable**

- Schema-anchored classification

**Undesirable**

- Flat PII treatment
- Quasi-identifier blindness
- Free-text PII blind spot
- Non-personal over-classification

## Purpose

Systems collect, read, and use personal data only for an explicit purpose and controller-authorized basis at the coarsest granularity needed, discarding transient inputs promptly.

**Desirable**

- Process and discard
- Basis-vs-consent split

**Undesirable**

- Speculative collection
- Authorized over-fetching
- Purpose creep
- Off-purpose trait inference
- Controller-processor blur
- Armchair legalism
- Over-minimization

## Consent

Applicable consent and revocation carry verifiable provenance, and user choices and global opt-outs hold across every synchronous and asynchronous execution seam while strictly necessary operations stay ungated.

**Desirable**

- Consent provenance

**Undesirable**

- Pre-consent tracking
- Ingress-only consent
- Fail-open consent default
- Bundled consent
- Ignored global opt-out
- Consent-gating essentials
- Consent-platform overkill

## Secondary surfaces

Raw personal data stays out of diagnostic, transport, client-residual, incident, and non-production surfaces — and sensitive or unneeded details out of notifications — while preserving opaque correlation.

**Desirable**

- Allowlist projection
- Opaque correlation IDs
- Synthetic non-prod data

**Undesirable**

- Log and telemetry PII
- Blocklist scrubbing
- PII in URLs
- Sensitive notification PII
- Logout-surviving client PII
- Prod PII in non-prod
- Incident-channel PII spill
- Diagnostic over-redaction

## Downstream sharing

Personal data crossing into SDKs, subprocessors, webhooks, or AI and model pipelines stays minimized, purpose-gated, inventoried, and bounded against secondary retention or training reuse.

**Desirable**

- Server-mediated vendor egress
- Zero-retention model egress

**Undesirable**

- Ambient SDK or replay capture
- Prompt or RAG PII leakage
- Training-data PII leakage
- Cross-vendor identity stitching
- Untracked vendor sync
- Blanket vendor or AI ban

## De-identification

De-identified and aggregate outputs stay honest about linkability, separating reversible pseudonymization from irreversible anonymization and resisting re-identification, linkage, and statistical disclosure while preserving utility.

**Desirable**

- Context-scoped pseudonyms
- Attribute generalization

**Undesirable**

- Anonymization illusion
- Unsalted identifier hash
- Quasi-identifier linkage
- Small-cell disclosure
- Differencing attack
- Membership inference
- Differential-privacy overkill
- Over-anonymization

## Residency

Regional data-location commitments hold transitively across primary stores, failover, caches, telemetry, backups, support, and external processors wherever real obligations apply.

**Desirable**

- PII-free global control plane

**Undesirable**

- Primary-DB-only residency
- Edge-cache regional bleed
- Silent cross-region failover
- Telemetry, backup, or vendor region drift
- Out-of-region support pull
- Premature regional sharding

## Lifespan

Personal data expires with its purpose, erasing or decoupling across primary, derived, immutable, and external copies, suppressing erased subjects on restore or replay while honoring statutory or anti-abuse holds and shared records.

**Desirable**

- Purpose-bound retention
- Erasable identity separation
- Cryptographic erasure

**Undesirable**

- Primary-only erasure
- Soft-delete-as-erasure
- Subprocessor erasure gap
- Backup or replay resurrection
- Immutable-log PII trap
- Model-weight erasure trap
- Retention-hold conflation
- Collateral erasure
- Crypto-shredding overkill

## Subject requests

Subject requests verify identity proportionally, span every governed store, propagate corrections accurately, and deliver ephemeral portable exports isolating co-participants and internal records.

**Desirable**

- Cross-store subject discovery

**Undesirable**

- Unverified DSAR abuse
- Invasive DSAR verification
- Cross-subject export leak
- Internal-notes export leak
- Lingering export artifact
- Stale-rectification drift
- Premature DSAR platform
