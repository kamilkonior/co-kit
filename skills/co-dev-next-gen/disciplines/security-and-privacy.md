# Security and privacy

Adversarial trust boundaries hold structurally and fail closed while secrets and personal data stay contained through end-of-life and security-relevant actions remain attributable — proportionate to real threat models, blast radius, and legal obligations.

## Authentication and sessions

Human, workload, and webhook identities prove themselves through unforgeable credentials with bounded, revocable authority where sessions or tokens persist — keeping enrollment, account recovery, and identity linking free of weaker bypass or takeover paths without hostile friction or custom auth schemes.

**Desirable**

- Federated workload identity
- Memory-hard password hashing
- Revocable session lifecycle
- Cryptographic webhook verification

**Undesirable**

- Static shared credentials
- Irrevocable stateless token
- Session fixation
- Weak recovery bypass
- Unverified IdP linking
- Token audience or type confusion
- Account enumeration
- Missing replay window
- Unthrottled auth guessing
- DIY auth protocol
- Hostile auth friction
- Lockout-as-DoS

## Authorization and isolation

Every protected action, object, field, delegated hop, and tenant boundary enforces default-deny structural authorization and confidentiality isolation across databases, caches, search or vector indexes, queues, pooled connections, and background workers — without ambient authority or unmanageable policy labyrinths.

**Desirable**

- Default-deny structural authz
- Object- and field-level authz
- Scoped delegation
- Structural tenant isolation

**Undesirable**

- Opt-in authz
- IDOR / BOLA
- Mass assignment
- Ambient-authority escalation
- Cross-tenant bleed
- Pooled-state bleed
- Stale async privilege
- Authz TOCTOU
- Existence oracle
- Permission labyrinth
- Physical-tenancy sprawl

## Parsing, execution, and egress

Untrusted bytes, uploads, prompts, browser origins, executed code, and caller-steered outbound requests stay structurally separated from instructions, ambient host credentials, and internal networks — parsed unambiguously across boundaries under bounded complexity without blocklist theater or data-corrupting sanitization.

**Desirable**

- Data-instruction separation
- Isolated upload origins
- OS / VM / WASM sandboxing
- Connect-time egress validation
- Egress allowlisting

**Undesirable**

- Interpreter injection
- Parser differential
- Unsafe deserialization
- Path traversal and zip-slip
- Asymmetric parse bomb
- Cross-origin abuse
- Paper sandbox
- Ambient credential exposure
- SSRF and DNS rebinding
- Blocklist sanitization
- Sanitization corruption
- Sandbox sprawl

## Cryptography and secrets

Confidentiality, integrity, and secret custody rely on vetted standard primitives, verifier-pinned algorithms, purpose-separated versioned keys, and short-lived or rotatable credentials kept out of source, logs, images, URLs, and client bundles — without bespoke crypto or checkbox encryption.

**Desirable**

- Vetted AEAD
- Constant-time comparison
- Purpose-separated keys
- Envelope encryption
- Dual-active key rotation

**Undesirable**

- Roll-your-own crypto
- Nonce reuse
- Predictable randomness
- Algorithm or key confusion
- Timing or padding oracle
- Disabled TLS verification
- Single-key blast radius
- Leaked or hardcoded secret
- Unrotatable static secret
- Checkbox encryption
- Crypto astronautics
- Brittle certificate pinning

## Supply chain and build trust

Untrusted pull requests, dependencies, and unprivileged build steps stay isolated from publish secrets, write tokens, and trusted artifacts, with build and deploy inputs immutably pinned and build-to-deploy handoffs verified — without scanner paralysis or pinning gridlock.

**Desirable**

- Digest-pinned build inputs
- Scoped CI OIDC identity
- Verified build provenance
- Private namespace scoping

**Undesirable**

- Poisoned pipeline execution
- CI expression injection
- Mutable build reference
- Dependency confusion
- Install-hook RCE
- Supply-chain theater
- Pinning paralysis

## Privacy and auditability

Sensitive and personal data is minimized to its stated purpose, excluded from unintended secondary sinks and non-production environments, and genuinely erased across derived copies, subprocessors, and restore boundaries when expired or requested — while tamper-evident, unsampled security audit trails attribute real actors and delegations without trapping raw secrets or unnecessary personal data.

**Desirable**

- Data minimization
- Tokenized subject references
- Cryptographic erasure
- Enforcement-seam audit logs
- Tamper-evident audit store

**Undesirable**

- Purpose creep
- Secondary-sink PII leak
- Prod PII in non-prod
- Erasure mirage
- Anonymization illusion
- Unattributed action
- Actor-mutable audit log
- Audit blind spot
- Log injection
- Secret or raw PII in audit log
- Over-redaction fog
- Audit-log bloat
