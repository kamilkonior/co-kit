# Harden

## Intent

Bridge "works on the happy path" and "survives unattended contact with reality", together with the user — keeping product capability fixed while replacing accidental failure behaviour with bounded, predictable, diagnosable survival across an agreed threat horizon. When an active outage or live exposure is burning now, immediate containment comes first; otherwise effort maps exposed seams and concentrates on whole failure classes: calibrating caps on time, memory, payloads, concurrency and retries, isolating fate from flaky peers and noisy callers, choosing fail-closed or degrade-open postures deliberately per seam, keeping state intact across crashes, retries and redeliveries, and wiring redacted 3 AM diagnostics with a truthful startup, health and shutdown lifecycle. Every safeguard is itself a failure mode and carries overhead, so each must earn its weight, stay proven to fire, pass normal bursts and recover cleanly under isolated injected faults at the real seam; tightenings that could break tolerant callers (or need observe-first staging), new runtime dependencies, material normal-path overhead trade-offs and survivability needing architectural or multi-phase migration changes go to the user rather than breaking callers silently, masking deterministic bugs or burying domain logic in wrappers. Harden ends inside the local workspace when the agreed horizon holds under triggered faults, operational signals are clear and safe, happy-path contracts stay intact, temporary fault hooks are cleared, and accepted residual risks or architectural limits stand named in the user's hands — without mutating live production unasked.

It falls short when hardening patches only yesterday's trigger or misses shadow seams, leaves real holes open out of compatibility fear, leaves unbounded calls, uncalibrated caps, shared fate, client-poisoned breakers or missing trust checks exposed, retries unsafe operations or lets poison items loop, masks deterministic bugs behind guards, works past active live harm or damaged live state, ships guards proven only by inspection or mocked seams without recovery and normal-burst checks, degrades silently, leaks secrets, uses permissive defaults or weak fallbacks on missing secrets, or forgets truthful health and graceful shutdown. It overshoots when it builds a fortress past the agreed horizon, layers uncoordinated retries, breakers and speculative dependencies into self-inflicted outages, wires dependency checks into liveness probes, floods telemetry or sprawls observability, silently breaks tolerant callers, burdens normal paths with heavy guard overhead or smuggles in product features, stacks wrappers past an architectural ceiling, bounces tractable local hardening upstream prematurely, runs live-fire fault probes, builds chaos platforms or flaky timing tests, or mutates live production unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/craft.md`

#### Horizon

Hardening maps real exposed seams and closes whole failure classes across the user's agreed threat horizon — preserving happy-path semantics, checking tolerant callers, staging breaking strictness safely and bounding guard overhead — stopping once the horizon holds with residual risks named.

*Falls short:* patching only yesterday's trigger or familiar main paths while sibling or background seams stay exposed, leaving dangerous holes open out of exaggerated compatibility fear, or leaving accepted residual risks unspoken. *Overshoots:* chasing speculative threats past the agreed horizon, silently breaking tolerant callers in an unverified flag-day tightening, smuggling in product features, or imposing heavy normal-path overhead with guards.

Why: hardening that follows yesterday's incident leaves the same failure one seam over, while defences past the real stakes cost more in complexity, overhead and caller breakage than the failures they prevent.

**Desirable**

- **Threat horizon:** safeguards scale to the exposure, blast radius and criticality agreed with the user, with accepted residual risks named and hardening stopping once the horizon is covered.
- **Class-level sweep:** real exposed edges — including webhooks, queues, background workers and batch paths — are mapped in scope so a failure class closes across every sibling seam, not only the trigger of the last incident.
- **Hyrum's law:** existing callers are assumed to rely on every observable behaviour, so they are checked before schemas, caps, authorisation or timeouts tighten, putting breaking trade-offs to the user or staging observe-first enforcement ahead of hard rejection.
- **Proportional overhead:** normal-path latency, memory and resource cost added by safeguards stays within acceptable bounds, surfacing material overhead trade-offs explicitly.

**Undesirable**

- **Point-patch hardening:** guarding only yesterday's exact trigger or familiar main paths while identical unbounded calls, background workers or trust edges stay exposed on sibling seams.
- **Compatibility paralysis:** leaving genuine security, integrity or availability holes open out of exaggerated fear of breaking callers, or refusing an explicit user-approved tightening.
- **Horizon creep:** armouring low-stakes code or chasing speculative threats past the agreed threat horizon.
- **Happy-path breakage:** silently altering valid semantics, breaking tolerant existing callers in an unverified flag-day tightening, or smuggling new product capabilities into a hardening pass.

#### Defences

Exposed boundaries, external calls, resource allocations and state mutations carry calibrated bounds, propagated deadlines, isolated fate, non-amplifying recovery, deliberate failure postures and crash-safe state — without defences that themselves cause outages.

*Falls short:* unbounded waits, buffers, payloads or concurrency, guessed uncalibrated caps, dropped deadlines, shared fate with flaky peers or noisy callers, client rejections poisoning shared breakers, retry and reconnect stampedes, partial writes, looping poison items, or failure postures left accidental. *Overshoots:* uncoordinated retries, flapping breakers and speculative dependencies or infrastructure that trap the system in self-inflicted outages, or hair-trigger limits that reject legitimate bursts.

Why: every working system already has failure behaviour, it is just accidental; and every safeguard added is code that can amplify an outage when left uncalibrated or uncoordinated.

**Desirable**

- **Deadline propagation:** end-to-end deadlines and cancellation budgets propagate across calls and queues so expired work stops rather than piling up downstream.
- **Bulkheads and backpressure:** pools and fate stay isolated so flaky non-critical peers or runaway tenants cannot sink the main path, pairing bounded queues with explicit load shedding and per-caller fairness.
- **Jittered backoff:** bounded retries and reconnects of idempotent operations use exponential backoff, jitter and deadline-aware budgets so transient trouble recovers instead of stampeding.
- **Calibrated bounds:** timeouts, rate limits, concurrency caps and breaker thresholds rest on real traffic and service-level envelopes, keeping expected client rejections apart from server faults so abusive callers cannot poison shared breakers.
- **Deliberate failure posture:** which non-critical seams fail closed, degrade, shed load or serve bounded fallbacks is chosen with the user rather than left accidental, without weakening security or integrity floors.
- **Crash-safe state:** persistent mutations survive mid-flight process kills and restarts without torn state, redeliveries stay idempotent, and permanently failing items quarantine rather than retrying forever.

**Undesirable**

- **Shared fate:** coupling critical paths to flaky non-critical peers or runaway tenants without bulkheads, load shedding or per-caller limits.
- **Retry storm:** adding naive, unjittered, unbounded or layered retries, or retrying non-idempotent operations, so brownouts amplify into cascading outages and duplicate side effects.
- **Metastable failure:** introducing uncoordinated timeout hierarchies, flapping circuit breakers or synchronised recovery stampedes that keep the system in outage after the original trigger clears.
- **Poison-pill loop:** letting one malformed or permanently failing item redeliver indefinitely, stalling workers or exhausting memory instead of bounding and quarantining it.
- **Arbitrary bounds:** picking guessed magic timeouts, queue caps or limits that either choke legitimate bursts or sit too loose to protect, or counting expected client rejections toward shared breaker trips.
- **Resilience theater:** layering speculative circuit breakers, caches, distributed locks, new runtime dependencies or infrastructure whose own failure modes cause outages.

#### Operability

When guards trip, load spikes, peers degrade or instances restart, the system emits actionable, redacted signals, keeps a truthful startup, health and shutdown lifecycle and defaults safely, so an unfamiliar operator at 3 AM can diagnose and act without noise, leaks or collateral damage.

*Falls short:* silent degradation, opaque crashes, secrets or internals leaked into runtime diagnostics or client errors, lying health checks, permissive operational defaults or weak fallbacks on missing critical secrets, or abrupt shutdowns that leave partial state. *Overshoots:* bespoke telemetry, high-cardinality noise and alerts on self-healing blips, log floods inside outage loops, or dependency checks in liveness probes that turn a peer blip into a restart storm.

Why: a system that fails safely in silence, or floods logs with secrets and noise during an outage, turns a containable fault into a prolonged 3 AM mystery.

**Desirable**

- **Diagnosable failure:** operators get redacted, structured context on the failing seam, violated bound, request correlation and retryability at accurate client-versus-server severity for 3 AM diagnosis.
- **Guard visibility:** rate limits, open circuits, fallbacks, shed load and dead-lettered items emit metrics or structured events whenever they activate, so degradation never hides in silence.
- **Truthful lifecycle:** startup validates static configuration and fails fast without crash-looping on transiently slow optional peers, liveness reports only whether the process is wedged while readiness reports whether it can serve, and shutdown drains in-flight work within a bounded timeout and releases handles on cancellation.
- **Safe defaults:** missing required secrets or critical security configuration fails fast at startup, while optional operational limits default to bounded, fail-safe values exposing only the tuning knobs operators genuinely need.

**Undesirable**

- **Secret-leaking diagnostics:** dumping raw payloads, credentials, query parameters or internal stack traces into runtime logs, metrics or untrusted client responses.
- **Log-flood amplification:** logging verbose payloads inside hot or retry loops, or expected client rejections as server errors, exhausting telemetry budgets and burying real alarms.
- **Observability sprawl:** introducing bespoke telemetry frameworks, high-cardinality labels, excess knobs or alerts on transient self-healing blips instead of fitting existing operational conventions.
- **Coupled liveness probe:** wiring downstream dependency checks into a liveness endpoint so a peer blip triggers restart loops across healthy instances.
- **Brittle lifecycle:** skipping startup validation, shipping always-healthy probes, ignoring cancellation signals or exiting abruptly mid-transaction so routine deploys and restarts leave partial state.

#### Fault proof

Every added safeguard is seen to fire, spare legitimate bursts and recover cleanly under injected faults, abuse, overload or restarts at the real seam — leaving lean, deterministic, safely isolated regression checks without building a chaos platform.

*Falls short:* guards shipped on inspection or mocked-away seams, proving that a guard trips without checking recovery or normal-burst pass-through, or hiding untestable environmental limits. *Overshoots:* bespoke chaos platforms for a bounded pass, destructive fault or load probes against shared or live environments, or slow, jitter-prone timing tests in CI.

Why: a fallback or shutdown path that first runs in production usually fails there, and a guard that trips on normal traffic or never resets turns a brief fault into a lasting outage.

**Desirable**

- **Proven failure paths:** peer faults, overload, hostile input and shutdown signals are injected at the real seam with controlled clocks and isolated fixtures so every guard is seen to fire deterministically, naming genuinely unprovable environmental limits explicitly.
- **Recovery proof:** once an injected fault clears, the system returns to healthy steady state with no wedged pools, leaked handles or locks, stuck circuits or corrupted state.
- **False-positive check:** happy-path contracts and realistic normal bursts are seen to pass without spurious rejections.

**Undesirable**

- **Untested catch block:** shipping error handlers, timeouts, rate limits, shutdown hooks or fallbacks on inspection or happy-path runs without triggering the fault they guard.
- **Mocked-out fault:** stubbing away the real socket, queue, store or signal boundary so a guard passes in tests while staying dead or misconfigured in real execution.
- **Flaky timeout test:** proving timeouts or backoff with wall-clock sleeps or timing-sensitive assertions that make CI slow and jitter-prone.
- **Live-fire fault probe:** running destructive fault injection or heavy load probes against shared or live environments instead of isolated fixtures.
- **Chaos theater:** building permanent fault-injection platforms, heavy load rigs or unbounded chaos campaigns past what proves the agreed safeguards.

#### Boundaries

Tractable local safeguards land inside the local workspace without mutating live production, masking deterministic defects behind resilience wrappers or stacking wrappers past architectural ceilings — routing active live harm, damaged state, structural walls and adjacent missions cleanly without punting local hardening upstream.

*Falls short:* masking deterministic product bugs or leaks behind retries or fallbacks, stacking wrappers past an architectural ceiling, mutating shared or live environments unasked, working past active live harm or damaged state, or absorbing adjacent work. *Overshoots:* bouncing tractable local hardening upstream prematurely before exhausting clean local safeguards.

Why: burying bugs or wrapping past architectural ceilings trades real survivability for brittle outages, while punting tractable local bounds upstream leaves exposed seams unguarded.

**Desirable**

- **Surface, don't mask:** confirms a trustworthy baseline and surfaces deterministic bugs, leaks or broken logic for root fixing rather than hiding them behind retries, fallbacks or restart loops.
- **Architectural ceiling:** when survivability needs topology, persisted-contract, incompatible-migration or distributed-state changes, the limit goes upstream with evidence rather than being wrapped around locally.
- **Hardening boundary:** lands hardened code, configs, deterministic proofs and observe-first rollout notes inside the local workspace without mutating shared or live environments unasked — pausing for containment on active live harm or state repair on damaged live state, and leaving adjacent work to the user's call.

**Undesirable**

- **Resilience band-aid:** masking a deterministic product bug, memory leak, broken query or flaky baseline behind retries, wider timeouts, circuit breakers or restart loops instead of surfacing or routing the underlying defect.
- **Wrapper accretion:** burying domain logic under stacked defensive wrappers, local locks or brittle workarounds past an architectural ceiling.
- **Hardening punt:** bouncing tractable local survivability work upstream to architectural redesign before exhausting clean local safeguards.
