# Security

Adversarial trust boundaries hold structurally and fail closed, secrets and blast radii stay contained, and security-relevant actions remain attributable.

## Authentication and sessions

Human, workload, and webhook callers authenticate through unforgeable credentials with bounded, revocable authority where sessions persist, keeping enrollment, linking, and recovery free of bypasses.

**Desirable**

- Federated workload identity
- Memory-hard password hashing
- Revocable session lifecycle
- Step-up authentication
- Cryptographic webhook verification

**Undesirable**

- Shared static credentials
- Plaintext stored token
- Long-lived irrevocable token
- Session fixation
- Weak recovery bypass
- Unverified IdP linking
- Token audience or type confusion
- Account enumeration
- Missing replay window
- Unthrottled credential guessing
- Script-readable session token
- DIY auth protocol
- Lockout-as-DoS
- Hostile auth friction

## Authorization and isolation

Every protected action, object, field, delegated hop, and tenant boundary enforces default-deny structural authorization and isolation without ambient authority.

**Desirable**

- Default-deny authorization
- Object- and field-level authorization
- Scoped delegation
- Structural tenant isolation
- Privilege-grant ceiling

**Undesirable**

- Opt-in authorization
- Fail-open authorization
- IDOR
- Mass assignment
- Confused deputy
- Cross-tenant bleed
- Pooled-state bleed
- Stale async privilege
- Authorization TOCTOU
- Existence oracle
- Standing break-glass access
- Permission labyrinth
- Physical-tenancy sprawl
- Zero-trust theater

## Untrusted input and origins

Untrusted inputs, uploads, and cross-origin requests stay structurally separated from interpreters, filesystems, and ambient browser authority, parsed unambiguously under bounded complexity.

**Desirable**

- Data-instruction separation
- Context-aware output encoding
- Isolated upload origins

**Undesirable**

- Interpreter injection
- Parser differential
- Unsafe deserialization
- Path traversal and zip-slip
- Asymmetric parse bomb
- CSRF
- Credentialed CORS reflection
- Open redirect
- Clickjacking
- Blocklist sanitization
- Sanitization corruption

## Sandboxing and egress

Untrusted execution and high-risk native parsing run behind real isolation boundaries, while caller-steered outbound requests stay stripped of ambient host credentials and internal network reach.

**Desirable**

- Declarative over executable
- Process, VM, or WASM sandboxing
- Connect-time egress validation
- Egress allowlisting

**Undesirable**

- Paper sandbox
- Ambient credential exposure
- SSRF and DNS rebinding
- Redirect credential leak
- Unbounded sandbox resources
- Sandbox sprawl

## Cryptography and secrets

Confidentiality, integrity, and secret custody rely on vetted primitives, pinned algorithms, and purpose-separated rotatable keys that fail closed and stay out of artifacts, clients, and logs.

**Desirable**

- Vetted AEAD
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
- Hardcoded or leaked secret
- Placeholder secret fallback
- Checkbox encryption
- Premature crypto complexity
- Brittle certificate pinning

## Supply chain

Untrusted pull requests, dependencies, and build steps stay isolated from write tokens and publish secrets, with build inputs pinned and artifact provenance verified.

**Desirable**

- Digest-pinned build inputs
- Scoped CI OIDC identity
- Verified build provenance

**Undesirable**

- Poisoned pipeline execution
- CI expression injection
- Dependency confusion
- Install-hook RCE
- Supply-chain theater
- Pinning paralysis

## Security auditability

Privileged actions, delegations, and sensitive access leave unsampled, tamper-evident enforcement-seam records attributing acting and target principals, free of raw secrets or raw PII.

**Desirable**

- Enforcement-seam audit logging
- Tamper-evident audit store

**Undesirable**

- Audit blind spot
- Unattributed action
- Actor-mutable audit log
- Log injection
- Secret or raw PII in audit log
- Audit-log bloat
