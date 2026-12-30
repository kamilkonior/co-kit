# Security

Adversarial trust boundaries hold structurally and fail closed, defenses match real threats, secrets and blast radii stay contained, and security-critical actions remain attributable.

## Authentication

Human, workload, and webhook callers authenticate fail-closed via unforgeable, claim-pinned credentials, bounded revocable sessions, and bypass-free enrollment, linking, and recovery.

**Desirable**

- Federated workload identity
- Step-up authentication
- Cryptographic webhook verification

**Undesirable**

- Plaintext stored token
- Long-lived irrevocable token
- Session fixation
- OAuth, SSO, or linking bypass
- Weak recovery bypass
- Token audience or type confusion
- Account enumeration
- Missing replay window
- Unthrottled credential guessing
- Account-lockout DoS

## Authorization

Protected actions, objects, fields, delegations, and tenant boundaries stay default-deny and isolated at structural choke points across queries, caches, alternate routes, and async work.

**Desirable**

- Choke-point authorization
- Scoped delegation
- Structural tenant isolation

**Undesirable**

- Fail-open authorization
- IDOR
- Alternate-route bypass
- Mass assignment
- Confused deputy
- Pooled-state bleed
- Stale async privilege
- Authorization TOCTOU
- Existence oracle
- Wildcard IAM role
- Standing break-glass access
- Permission labyrinth

## Untrusted input

Untrusted bytes stay separated from interpreters and filesystems, canonicalized once as consumed before checks, and parsed unambiguously under bounded complexity.

**Desirable**

- Parameterized interpreter binding
- Canonicalize before check

**Undesirable**

- Parser differential
- Unsafe deserialization
- Path traversal and zip-slip
- Asymmetric parse bomb
- Untrusted MIME or polyglot
- Blocklist sanitization
- Sanitization corruption

## Execution isolation

Untrusted code, plugins, and high-risk native parsers run in resource-bounded sandboxes without host access or ambient authority, favoring declarative formats.

**Desirable**

- Declarative over executable
- Process, VM, or WASM sandboxing

**Undesirable**

- Paper sandbox
- Ambient credential exposure
- Unbounded sandbox resources
- Over-sandboxed trusted path

## Network boundaries

Network edges enforce verified TLS, pin trusted proxy hops, isolate internal surfaces, and validate caller-steered egress and redirects at connect time.

**Desirable**

- Default-deny egress
- Connect-time egress validation

**Undesirable**

- SSRF and DNS rebinding
- Redirect credential leak
- Unpinned proxy headers
- Exposed debug or admin surface
- Brittle certificate pinning

## Client boundaries

Client code, binaries, and storage stay untrusted and attacker-observable; browser boundaries isolate unsafe sinks, session credentials, cross-origin messaging, framing, and hosted user content.

**Desirable**

- Context-aware output encoding
- Isolated upload origins

**Undesirable**

- Client-trusted enforcement
- Unsafe-sink XSS
- CSRF
- Credentialed CORS reflection
- Unverified postMessage origin
- Open redirect
- Script-readable session token

## Cryptography

Confidentiality, integrity, and password verification rely on vetted, pinned primitives bound to their usage context.

**Desirable**

- Vetted AEAD
- Memory-hard password hashing

**Undesirable**

- Nonce reuse or weak PRNG
- Algorithm or key confusion
- Context-free ciphertext
- Timing or padding oracle
- Premature crypto complexity

## Secrets

Private keys and secrets stay purpose-separated, confined to authoritative runtime stores, fail closed when absent, and remain rotatable and revocable on compromise.

**Desirable**

- Envelope encryption
- Planned dual-active rotation

**Undesirable**

- Single-key blast radius
- Hardcoded or committed secret
- Placeholder secret fallback
- Secret in logs or telemetry
- Secret in URL or client
- Premature secret infrastructure

## Supply chain

Untrusted triggers, dependencies, and shared runners stay isolated from write or publish credentials, using claim-scoped CI identity, pinned inputs, and risk-fit provenance.

**Desirable**

- Digest-pinned build inputs
- Verified build provenance

**Undesirable**

- Poisoned pipeline execution
- CI expression injection
- Runner or cache poisoning
- Dependency confusion
- Install-hook RCE
- Build-layer secret leak
- Pinning paralysis

## Auditability

Privileged actions, delegations, and sensitive access leave unsampled, append-only, actor-isolated enforcement-seam records attributing acting and target principals.

**Desirable**

- Enforcement-seam audit logging
- Dedicated audit pipeline

**Undesirable**

- Impersonation attribution gap
- Sampled-away audit events
- Actor-mutable audit log
- Secret in audit log
- Audit-log bloat
