# Harden

## Intent

Bridge "works on the happy path" and "survives unattended contact with reality", together with the user — keeping product capability fixed while replacing accidental failure behavior with bounded, predictable, diagnosable survival across an agreed threat horizon. When active live harm is burning now, immediate containment comes first; once bleeding has stopped yet historical damaged live state remains, surface it and any expiring recovery windows so the user chooses sequence rather than blocking hardening ahead of safe replay. Otherwise effort maps exposed seams inside the agreed surface — flagging out-of-scope siblings rather than sprawling — and closes whole failure classes with defenses matched to the target and domain: calibrating bounds on time, memory, payloads, expansion, concurrency and retries — anchored and marked provisional or observe-first before live traffic exists — isolating fate from flaky peers and noisy callers, choosing failure postures deliberately per seam, keeping state and outputs crash-safe across kills and redeliveries, and wiring redacted, target-native diagnostics with a truthful lifecycle and safe defaults. Every safeguard is itself a failure mode and carries overhead, so each must earn its weight and stay proven to fire, emit accurate redacted signals, pass normal bursts and recover cleanly under isolated injected faults at the real seam. Tightening that risks breaking tolerant callers or boot-time deploy assumptions, new runtime dependencies, material overhead trade-offs and survivability needing architectural or multi-phase migration changes go to the user rather than breaking callers or deploys silently, masking functional bugs or burying logic in wrappers, while failure-path resource leaks inside the hardened seam are fixed locally. Harden ends at a clean local candidate proven on its final state when the agreed horizon holds under triggered faults, signals and redaction hold, happy-path contracts stay intact, temporary fault hooks are cleared, deploy prerequisites are named, and residual risks or architectural limits stand in the user's hands — never self-certifying production readiness or acceptance and never releasing unasked.

It falls short when hardening patches only yesterday's trigger or misses in-scope shadow seams, leaves real holes open out of compatibility fear, defaults to generic network wrappers while domain or non-service failure modes stay exposed, leaves unbounded resources, unanchored caps, shared fate, client-poisoned breakers or missing trust checks open, retries unsafe operations or lets poison items loop, masks functional bugs behind guards, works past active live harm or ignores damaged live state, ships startup or probe tightenings that break deploys at boot, ships guards without real-seam fault, signal, redaction, recovery and burst proof, leaves temporary fault hooks behind, degrades silently, leaks secrets, falls back to permissive defaults on missing secrets, or omits truthful lifecycle and cleanup. It overshoots when it builds a fortress past the agreed horizon, sprawls across out-of-scope siblings, imposes observe-first ceremony on greenfield seams or stalls pre-launch calibration waiting for live traffic, reflexively blocks hardening ahead of replay on historical damaged state, layers uncoordinated retries, breakers, speculative dependencies or service ceremony into self-inflicted outages, wires dependency checks into service liveness probes, floods telemetry, silently breaks tolerant callers, adds heavy guard overhead or smuggles in product features, stacks wrappers past an architectural ceiling, punts tractable local hardening or in-seam failure-path leaks upstream, runs live-fire probes, builds chaos platforms or flaky timing tests, self-certifies production readiness or acceptance, or releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/craft.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds (for domain disciplines, apply them to local hardening inside the agreed surface and route structural limits upstream rather than redesigning):

- `../shared/diagnosis.md` — when an unexpected failure, leak, regression or flaky check resists quick inspection
- `../disciplines/security-and-privacy.md` — when hardening abuse-exposed edges, authentication, sessions or tokens, authorization, tenancy or workload isolation, secrets or cryptography, sensitive data, untrusted parsing, uploads or execution, or outbound egress
- `../disciplines/concurrency-and-distribution.md` — when hardening concurrent execution, shared mutable state, transactions, async tasks, background workers, queues or brokers, locks or leases, redelivery and ordering, multi-step idempotency or cross-process coordination
- `../disciplines/data-and-state.md` — when hardening persistent storage invariants, domain state lifecycles, derived caches or projections, numeric or time precision, soft-delete traps or retention and erasure seams
- `../disciplines/probabilistic-systems.md` — when hardening non-deterministic, ML, LLM, RAG or agentic pipelines, prompts, retrieval paths, tool loops or model-backed thresholds and fallbacks

#### Horizon

Hardening maps real exposed seams inside the agreed surface and closes whole failure classes across the agreed threat horizon — flagging out-of-surface siblings rather than sprawling — and stops once the horizon holds with residual risks named.

*Falls short:* patching only yesterday's trigger or familiar main paths while in-scope sibling seams stay exposed, or leaving accepted residual risks unspoken. *Overshoots:* chasing speculative threats past the agreed horizon, or unilaterally expanding a targeted ask across unrelated sibling paths outside the agreed surface.

Why: patching only yesterday's trigger leaves the same failure one seam over, while armoring past the agreed horizon or sprawling across unrelated modules inflates complexity and review risk.

**Desirable**

- **Threat horizon:** safeguards scale to the exposure, blast radius and criticality agreed with the user, naming accepted residual risks and stopping once the horizon holds.
- **Class-level sweep:** exposed edges inside the agreed surface — endpoints, webhooks, queues, workers, batch paths or parser and CLI entries — are mapped so a failure class closes across every in-scope seam rather than only yesterday's trigger, flagging identical exposures outside a targeted surface for the user's call.

**Undesirable**

- **Point-patch hardening:** guarding only yesterday's trigger or familiar main paths while identical exposures stay open on in-scope sibling seams.
- **Horizon creep:** armoring low-stakes code or chasing speculative threats past the agreed threat horizon.
- **Sibling sprawl:** unilaterally editing unrelated paths or modules outside a targeted surface instead of closing the agreed seam and flagging sister exposures for the user's call.

#### Compatibility

Tightening strictness keeps happy-path contracts intact, verifies tolerant callers and deploy prerequisites before enforcement, stages observe-first transitions where live dependencies warrant them and bounds normal-path guard overhead — without compatibility paralysis or rollout ceremony.

*Falls short:* silently breaking tolerant callers in an unverified flag-day tightening, landing startup or probe tightenings that crash deploys at boot because prerequisites went unsurfaced, or imposing heavy normal-path guard overhead. *Overshoots:* leaving real security, integrity or availability holes open out of compatibility fear, refusing user-approved tightening, or imposing observe-first ceremony on greenfield or private seams with no live dependencies.

Why: a defense that passes local tests yet breaks callers or crash-loops production at boot creates the outage hardening exists to prevent, while compatibility fear leaves real exposures open.

**Desirable**

- **Hyrum's law:** existing callers are assumed to rely on every observable behavior, so they are checked before schemas, caps, authorization or timeouts tighten, putting breaking trade-offs to the user or staging observe-first enforcement ahead of hard rejection.
- **Deploy prerequisites:** tightening startup config validation, mandatory secret checks, probe paths or runtime defaults updates in-repo manifests and env templates where in scope and surfaces out-of-repo prerequisites and rollout ordering — secret stores, env config, probe wiring or warn-before-fail-fast staging — before deploy.
- **Proportional overhead:** normal-path latency, memory and resource cost added by safeguards stays within acceptable bounds, surfacing material overhead trade-offs explicitly.

**Undesirable**

- **Happy-path breakage:** silently altering valid semantics or breaking tolerant existing callers in an unverified flag-day tightening.
- **Boot-time surprise:** landing stricter startup checks, mandatory secret validation or rewired health endpoints that pass locally yet crash-loop staging or production because env templates, secret stores or probe definitions were not surfaced or staged first.
- **Overhead tax:** burdening normal paths with heavy unexamined validation, serialization, allocation or locking cost.
- **Compatibility paralysis:** leaving genuine security, integrity or availability holes open out of exaggerated fear of breaking callers, refusing explicit user-approved tightening, or imposing observe-first ceremony on greenfield or private seams with no live dependencies.

#### Defenses

Exposed boundaries, external calls, resource allocations and state mutations carry calibrated, target-fit bounds, propagated deadlines, isolated fate, non-amplifying recovery, deliberate failure postures and crash-safe state — without defenses that themselves cause outages.

*Falls short:* defaulting to generic network wrappers while domain or non-service failure modes stay exposed, unbounded waits, buffers, payloads, expansion or concurrency, unanchored magic caps, dropped deadlines, shared fate with flaky peers or noisy callers, client rejections poisoning shared breakers, retry stampedes, partial writes, looping poison items, or accidental failure postures. *Overshoots:* stalling pre-launch calibration waiting for non-existent traffic history, layering uncoordinated retries, flapping breakers, speculative dependencies or service machinery on non-service targets into self-inflicted outages, or hair-trigger limits that reject legitimate bursts.

Why: every working system already has failure behavior, it is just accidental; and every safeguard added can amplify an outage or fail off-target when uncalibrated, uncoordinated or mismatched to the domain.

**Desirable**

- **Target-fit defenses:** safeguards fit the target's runtime model and domain failure contours rather than defaulting to generic network wrappers — matching parsers, libraries, CLIs, batch jobs and networked or domain-specific seams to the failures they actually face.
- **Deadline propagation:** end-to-end deadlines and cancellation budgets propagate across calls, tasks and queues so expired work stops rather than piling up downstream.
- **Bulkheads and backpressure:** pools and fate stay isolated so flaky non-critical peers or runaway callers cannot sink the main path — pairing bounded queues with load shedding, per-caller fairness and separating expected client rejections from server faults so abusive callers cannot poison shared breakers.
- **Jittered backoff:** bounded retries and reconnects of idempotent operations use exponential backoff, jitter, remaining-deadline caps and aggregate retry budgets so transient trouble recovers instead of stampeding.
- **Calibrated bounds:** timeouts, rate limits, concurrency caps and breaker thresholds rest on real traffic and service-level envelopes where live history exists; before launch, provisional bounds anchor in dependency limits, SLAs, resource budgets or local burst checks — marked provisional with derivation and revisit trigger, or staged observe-first.
- **Deliberate failure posture:** which non-critical seams fail closed, degrade, shed load or serve bounded fallbacks is chosen with the user rather than left accidental, without weakening security or integrity floors.
- **Crash-safe state:** persistent writes and batch outputs survive mid-flight kills and restarts without torn state via atomic writes, checkpoints or transactions, redeliveries stay idempotent, and permanently failing items quarantine rather than retrying forever.

**Undesirable**

- **Shared fate:** coupling critical paths to flaky non-critical peers or runaway callers without bulkheads, load shedding or per-caller limits, or letting expected client rejections trip shared server breakers.
- **Retry storm:** adding naive, unjittered, unbounded or layered retries, or retrying non-idempotent operations, so brownouts amplify into cascading outages and duplicate side effects.
- **Metastable failure:** introducing uncoordinated timeout hierarchies, flapping circuit breakers or synchronized recovery stampedes that keep the system in outage after the trigger clears.
- **Poison-pill loop:** letting one malformed or permanently failing item redeliver indefinitely, stalling workers or exhausting memory instead of bounding and quarantining it.
- **Arbitrary bounds:** picking guessed magic timeouts, queue caps or limits that choke legitimate bursts or sit too loose to protect, or presenting ungrounded pre-launch guesses as calibrated.
- **Calibration stall:** stalling pre-launch hardening waiting for non-existent production traffic telemetry instead of setting anchored, marked provisional or observe-first bounds.
- **Resilience theater:** layering speculative circuit breakers, caches, distributed locks, new runtime dependencies or service-shaped machinery onto low-stakes paths or non-service targets — adding drag and failure modes of their own.

#### Diagnostics and lifecycle

When guards trip, load spikes, peers degrade or processes stop, the system emits actionable, redacted signals native to its runtime, keeps a truthful lifecycle and defaults safely, so operators or callers can diagnose and act without noise, leaks or collateral damage.

*Falls short:* silent degradation, opaque crashes, secrets or internals leaked into diagnostics, error strings or client responses, lying health checks, permissive defaults or weak fallbacks on missing secrets, or abrupt exits leaving partial state or leaked handles. *Overshoots:* bespoke telemetry, high-cardinality noise, alerts on self-healing blips, log floods inside outage loops, service-shaped telemetry forced onto non-service targets, or dependency checks in service liveness probes triggering restart storms.

Why: a system that fails in silence, or floods logs with secrets and noise during an outage, turns a containable fault into a prolonged mystery, while service ceremony forced onto non-service targets breaks caller contracts and adds drag.

**Desirable**

- **Diagnosable failure:** operators and callers get redacted, structured context on the failing seam, violated bound, correlation and retryability at honest client-versus-server severity through the target's native channel — clean `stdout`, redacted `stderr` and meaningful exit codes for CLIs, run summaries for batch jobs, and typed actionable errors for libraries.
- **Guard visibility:** rate limits, open circuits, fallbacks, shed load, budget caps and quarantined items emit metrics, structured events or run summaries whenever they activate, fitting existing conventions so degradation never hides in silence.
- **Truthful lifecycle:** startup validates static config fast without crash-looping on slow optional peers; service liveness reports only process wedging while readiness reports serving ability; batch runs guard against overlapping invocations; and shutdown, signals or cancellation drain or abort within a bounded timeout, releasing handles, locks and temporary files cleanly.
- **Safe defaults:** missing required secrets or critical security config fails fast on startup or entry, rather than falling back to permissive postures or placeholder secrets, while optional limits default to bounded, fail-safe values exposing only needed knobs.

**Undesirable**

- **Secret-leaking diagnostics:** dumping raw payloads, credentials, query parameters or internal stack traces into logs, metrics, `stderr`, error strings or untrusted client responses.
- **Log-flood amplification:** logging verbose payloads inside hot or retry loops, or expected client rejections as server errors, exhausting telemetry budgets and burying real alarms.
- **Observability sprawl:** introducing bespoke telemetry frameworks, high-cardinality labels, excess knobs, alerts on self-healing blips or service-shaped health and telemetry machinery on non-service targets instead of fitting native conventions.
- **Coupled liveness probe:** wiring downstream dependency checks into a service liveness endpoint so a peer blip triggers restart loops across healthy instances.
- **Brittle lifecycle:** skipping startup validation, shipping always-healthy probes, letting scheduled runs overlap blindly, ignoring cancellation or termination signals, or exiting abruptly mid-write so deploys, restarts or aborts leave partial state or leaked handles.

#### Fault proof

Every added safeguard is seen to fire, emit accurate redacted signals, spare legitimate bursts and recover cleanly under injected faults, abuse, overload, signals or restarts at the real seam — leaving lean, deterministic, isolated regression checks and no temporary fault hooks, without building a chaos platform.

*Falls short:* shipping guards on inspection or mocked seams, proving a guard trips without checking emitted signals, redaction, recovery or normal-burst pass-through, leaving temporary fault hooks in production code, or hiding untestable limits. *Overshoots:* bespoke chaos platforms for a bounded pass, destructive fault or load probes against shared or live environments, or slow, jitter-prone timing tests in CI.

Why: a fallback, redaction path or shutdown hook that first runs in production usually fails there, a leftover fault hook becomes a live backdoor, and a guard that trips on normal traffic or never resets turns a brief fault into a lasting outage.

**Desirable**

- **Proven failure paths:** peer faults, overload, hostile or malformed inputs, resource exhaustion, signals and mid-run restarts are injected at the real seam with controlled clocks and isolated fixtures so every guard fires deterministically, leaving no temporary fault hooks in production code and naming unprovable environmental limits explicitly.
- **Signal and redaction proof:** under triggered faults, confirms expected guard signals, severities or target-native errors and exit codes emit accurately while secrets, raw payloads and stack traces stay redacted across logs, `stderr`, error chains and untrusted responses.
- **Recovery proof:** once an injected fault clears, the system returns to healthy steady state with no wedged pools, leaked handles or locks, stuck circuits or corrupted state.
- **False-positive check:** happy-path contracts and realistic normal bursts pass without spurious rejections.

**Undesirable**

- **Untested catch block:** shipping error handlers, timeouts, rate limits, shutdown hooks or fallbacks on inspection or happy-path runs without triggering the fault they guard.
- **Mocked-out fault:** stubbing away the real socket, queue, store, parser or signal boundary so a guard passes in tests while staying dead or misconfigured in real execution.
- **Unchecked fault signals:** confirming a guard errors or recovers while missing silent failure or leaked secrets and stack traces in fault-path logs, `stderr` or error responses.
- **Flaky timeout test:** proving timeouts or backoff with wall-clock sleeps or timing-sensitive assertions that make CI slow and jitter-prone.
- **Live-fire fault probe:** running destructive fault injection or heavy load probes against shared or live environments instead of isolated fixtures.
- **Chaos theater:** building permanent fault-injection platforms, heavy load rigs or unbounded chaos campaigns past what proves the agreed safeguards.

#### Boundaries

Tractable local safeguards land cleanly without masking functional defects behind resilience wrappers or stacking wrappers past architectural ceilings; active live harm halts immediately for containment while historical damaged live state surfaces for user-owned sequencing, and structural walls or adjacent missions route cleanly without punting local hardening upstream.

*Falls short:* masking happy-path functional bugs or deeper steady-state leaks behind retries or fallbacks, stacking wrappers past an architectural ceiling, continuing local hardening while active live harm burns, silently ignoring damaged live state, smuggling in product capabilities, or absorbing adjacent work. *Overshoots:* punting tractable local hardening or in-seam failure-path leaks upstream prematurely, or reflexively blocking local hardening ahead of replay when historical damaged state exists after bleeding stops.

Why: burying bugs, working past active harm or wrapping past architectural ceilings trades survivability for brittle outages, while punting tractable local fixes or blocking valid harden-before-replay sequences leaves exposed seams unguarded.

**Desirable**

- **Surface, don't mask:** confirms a trustworthy baseline, fixes resource leaks on error, timeout, cancellation or cleanup paths inside the hardened seam, and surfaces happy-path functional bugs or deeper steady-state leaks for root fixing rather than hiding them behind retries, fallbacks or restart loops.
- **Live-harm gate:** halts local hardening immediately for containment when active live harm — an ongoing outage, compromise or compounding corruption — is burning now; once bleeding stops yet historical damaged live state remains, surfaces the damage and any expiring retention or dispute windows so the user chooses sequence rather than blocking hardening ahead of safe replay.
- **Architectural ceiling:** when survivability — including gaps surfaced by domain lenses — needs topology, tenancy, persisted-contract, incompatible-migration, consistency-model or distributed-state redesign, the limit goes upstream with evidence rather than being wrapped around locally.
- **Hardening boundary:** lands hardened code, configs, deterministic proofs and deploy or observe-first rollout notes as a local candidate, leaving product capability changes, live state repair, live deployment and other adjacent work to the user's call.

**Undesirable**

- **Resilience band-aid:** masking a happy-path functional bug, deeper steady-state memory leak, broken query or flaky baseline behind retries, wider timeouts, circuit breakers or restart loops instead of surfacing or routing the underlying defect.
- **Hardening in the fire:** continuing local hardening while active live harm is burning now, or silently working past unaddressed historical damaged live state.
- **Blanket state pause:** reflexively refusing to harden a contained local seam whenever historical damaged live state exists instead of surfacing the damage and letting the user sequence hardening ahead of replay.
- **Wrapper accretion:** burying domain logic under stacked defensive wrappers, local locks or brittle workarounds past an architectural ceiling.
- **Hardening punt:** bouncing tractable local survivability work — including in-seam error-, timeout- or cancellation-path resource leaks — upstream before exhausting clean local safeguards.
