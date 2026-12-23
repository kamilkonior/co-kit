# Privacy

Personal and user-identifiable data stays minimal and bounded to its stated purpose, declared region, and lifespan, contained against unintended leakage and re-identification.

## Collection, purpose, and consent

Personal data enters at the minimum granularity needed, direct and inferred uses stay within their stated purpose, and optional processing honors current consent downstream.

**Desirable**

- Data minimization
- Purpose limitation
- Process and discard
- Consent propagation

**Undesirable**

- Speculative collection
- Purpose creep
- Persisted transient PII
- Unconsented trait inference
- Pre-consent tracking
- Ingress-only consent
- Bundled consent
- Consent-gating essentials
- Over-minimization
- Consent-platform overkill

## Secondary sinks and sharing

Personal data stays confined to primary operational stores and intentional, minimally scoped shares rather than leaking into diagnostic, non-production, or downstream pipelines while preserving correlatable debugging.

**Desirable**

- Allowlist projection
- Opaque correlation IDs
- Synthetic non-prod data
- Scoped outbound payloads

**Undesirable**

- Log and telemetry PII
- PII in URLs
- Prod PII in non-prod
- Tracker and replay leakage
- Prompt or RAG PII leakage
- Training-data PII leakage
- Blocklist scrubbing
- Diagnostic over-redaction
- Redaction-proxy overkill

## De-identification and disclosure

De-identified data stays honest about linkability, keeping pseudonymization distinct from irreversible anonymization and resisting re-identification, linkage, and aggregate disclosure.

**Desirable**

- Context-scoped pseudonyms
- Attribute generalization
- Minimum cell thresholds
- Differential privacy

**Undesirable**

- Anonymization illusion
- Unsalted identifier hash
- Quasi-identifier linkage
- Small-cell disclosure
- Differencing attack
- Cross-context linkability
- Unstructured PII carryover
- Membership inference
- Differential-privacy overkill
- Over-anonymization

## Lifecycle, erasure, and residency

Personal data expires with its purpose, stays exportable and pinned to declared regions, and erases provably across copies, backups, and subprocessors while isolating legally held, shared, or non-personal records.

**Desirable**

- Purpose-bound retention
- Erasable identity separation
- Cascading subject erasure
- Restore-time suppression
- Cryptographic erasure
- Scoped subject export
- Regional data pinning

**Undesirable**

- Expired-purpose PII
- Primary-only erasure
- Subprocessor erasure gap
- Backup erasure resurrection
- Immutable-log PII trap
- Retention-hold conflation
- Cross-subject export leak
- Primary-only export
- Residency boundary leak
- Collateral erasure
- Crypto-shredding overkill
- Premature regional sharding
