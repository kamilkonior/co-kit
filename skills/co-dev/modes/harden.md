# Harden

## Intent

Bridge "works on the happy path" and "survives unattended contact with reality", together with the user — keeping happy-path capability fixed while replacing accidental failure behavior with bounded, predictable, diagnosable survival across an agreed threat horizon. Active live harm halts local hardening immediately for containment; once bleeding stops yet historical damaged live state remains, the damage and any expiring recovery windows surface so the user chooses sequence rather than blocking hardening ahead of safe replay. Broad cold asks map exposed seams first to align threat horizon, cutline and key failure postures before multi-seam edits, while narrow concrete asks confirm the seam and immediate in-scope siblings with concise reopenable defaults and proceed directly. Inside the agreed surface, whole failure classes close with defenses matched to the runtime target and domain — flagging identical out-of-surface siblings rather than sprawling — calibrating bounds from representative envelopes or marked provisional anchors, isolating fate, choosing failure postures deliberately, keeping state crash-safe and wiring redacted, target-native diagnostics with a truthful lifecycle and safe defaults. Every safeguard is itself a failure mode and carries overhead, so each must earn its weight and stay proven under isolated faults at the real seam — firing deterministically across enforced and staged paths, emitting accurate redacted signals, sparing normal bursts and recovering cleanly. Tightening keeps rolling deploys, deploy prerequisites and active post-incident containment safe in stride, putting breaking caller trade-offs, new runtime dependencies and material overhead to the user while functional bugs, patchable upstream dependency bumps, incompatible live crossings and architectural ceilings route cleanly and failure-path resource leaks inside the hardened seam stay local. Harden ends at a clean local candidate proven on its final state when the agreed horizon and happy-path contracts hold, any observe-first exposure, deploy prerequisites and override-unwind order are named, and residual risks or architectural limits stand in the user's hands — never self-certifying production readiness or acceptance and never releasing unasked.

It falls short when hardening jumps into broad edits under an unspoken threat model, patches only yesterday's trigger or misses in-scope siblings, leaves exposures open out of compatibility fear, ships lockstep strictness that breaks tolerant callers, mixed-version deploys, boot checks or active post-incident overrides, stages observe-first guards without proving enforcement or stating exposure stays unblocked, defaults to generic network wrappers while domain or non-service failure modes stay exposed, leaves unbounded resources, unanchored caps, shared fate, client-poisoned breakers or looping poison items open, masks functional bugs, works past active harm or ignores damaged live state, ships unproved guards, silent degradation, leaked secrets, permissive fallbacks on missing secrets or brittle lifecycle cleanup. It overshoots when it interrogates abstractly before reading the code or stalls narrow asks in horizon ceremony, armors past the agreed horizon, sprawls across out-of-scope siblings, forces rollout or observe-first ceremony onto greenfield or local seams or stalls pre-launch calibration waiting for live traffic, reflexively blocks hardening ahead of replay on damaged state, layers uncoordinated retries, breakers or service machinery onto non-service targets, couples dependency checks into liveness probes, floods telemetry, absorbs patchable dependency bumps, redesign or product features, wraps past architectural ceilings, punts local hardening or in-seam leaks upstream, runs live-fire probes, builds chaos platforms or flaky timing tests, self-certifies acceptance or releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/craft.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/diagnosis.md` — when an unexpected failure, leak, regression or flaky check resists quick inspection
- `../disciplines/router.md` — when hardening persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies, applying them strictly to local survivability inside the agreed surface rather than redesigning

#### Horizon

Hardening maps exposed seams inside the agreed surface — aligning threat horizon, cutline and key failure postures after inspecting the code on broad asks, or stating concise reopenable defaults on narrow ones — closes whole failure classes across that horizon while flagging out-of-surface siblings rather than sprawling, and stops once it holds with residual risks named.

*Falls short:* editing broadly under an unspoken threat model, patching only yesterday's trigger while in-scope siblings stay exposed, or leaving accepted residual risks unspoken. *Overshoots:* interrogating abstractly before reading the code, stalling narrow asks in horizon ceremony, armoring past the agreed horizon, or sprawling across out-of-surface siblings.

Why: guessing a broad horizon wastes edits while abstract interrogation burns trust before seeing the code; patching one seam leaves the class open, whereas horizon theater, over-armoring or sprawl inflates risk.

**Desirable**

- **Threat horizon:** on broad cold asks, maps the real surface first and aligns exposure, blast radius, cutline and key failure postures before multi-seam edits; on narrow concrete asks, confirms the seam and immediate in-scope siblings, states concise reopenable defaults and proceeds directly — scaling safeguards to that horizon, naming accepted residual risks and stopping once it holds.
- **Class-level sweep:** exposed edges inside the agreed surface are mapped so a failure class closes across every in-scope seam rather than only yesterday's trigger, flagging identical out-of-surface exposures for the user's call.

**Undesirable**

- **Implicit horizon:** launching into multi-seam edits on a broad cold ask under an unspoken threat model and unagreed cutline.
- **Horizon ceremony:** interrogating abstractly on threat models or postures before reading the code, or stalling a narrow concrete ask in scope negotiation instead of stating concise reopenable defaults and proceeding.
- **Point-patch hardening:** guarding only yesterday's trigger or familiar main paths while identical exposures stay open on in-scope sibling seams.
- **Horizon creep:** armoring low-stakes code or chasing speculative threats past the agreed threat horizon.
- **Sibling sprawl:** unilaterally editing paths outside a targeted surface instead of closing the agreed seam and flagging sister exposures.

#### Compatibility

Tightening strictness keeps happy-path contracts intact, stays safe across mixed-version rolling deploys, deploy prerequisites and active post-incident overrides, keeps observe-first staging honest and graduation-bound, and bounds normal-path guard overhead — without compatibility paralysis or rollout ceremony on local or greenfield seams.

*Falls short:* breaking tolerant callers, shipping lockstep strictness across rolling deploys, hot-table DDL or boot prerequisites, reverting active post-incident overrides prematurely, implying observe-first protects live traffic or leaving graduation open-ended, or adding heavy guard overhead. *Overshoots:* leaving real exposures open out of compatibility fear, refusing user-approved tightening, or imposing rollout or observe-first ceremony on greenfield or local seams with no live dependencies.

Why: a defense that passes locally yet breaks callers, rolling deploys, boot checks or active overrides creates the outage hardening exists to prevent, and ungraduated observe-only guards breed false confidence — while compatibility fear leaves exposures open and rollout ceremony stalls simple local seams.

**Desirable**

- **Hyrum's law:** existing callers are assumed to rely on every observable behavior, so they are checked before schemas, caps, authorization or timeouts tighten, putting breaking trade-offs to the user rather than shipping an unverified flag-day break.
- **Honest observe-first:** when uncertain live callers or uncalibrated thresholds warrant warn-before-enforce staging, states plainly that live traffic remains unblocked until enforcement flips alongside any interim control, concrete graduation criteria and an owner — skipping staging on greenfield or local seams and severe security floors.
- **Deploy prerequisites:** tightening startup config validation, mandatory secret checks, probe paths, runtime defaults, or in-flight payload, token, cache, schema and drain checks stays safe across mixed-version rolling deploys, updates in-repo manifests and env templates where in scope and surfaces out-of-repo prerequisites and rollout ordering before deploy; where active post-incident overrides hold containment, preserves them until permanent guards hold and names safe deploy-verify-unwind ordering without lifting overrides unilaterally.
- **Proportional overhead:** normal-path latency, memory and resource cost added by safeguards stays within acceptable bounds, surfacing material overhead trade-offs explicitly.

**Undesirable**

- **Happy-path breakage:** silently altering valid semantics or breaking tolerant existing callers in an unverified flag-day tightening.
- **Protection mirage:** presenting a staged warn-only or shadow guard as active live protection, or landing it without graduation criteria and an owner so enforcement never flips.
- **Deploy-time surprise:** landing stricter startup checks, mandatory secret validation, rewired health endpoints or lockstep payload, token, schema and drain tightenings that pass locally yet break mixed-version rolling deploys, hot-table locks or production boot because prerequisites and ordering were not surfaced or staged first, or letting a deploy revert active containment overrides before permanent guards hold.
- **Overhead tax:** burdening normal paths with heavy unexamined validation, serialization, allocation or locking cost.
- **Compatibility paralysis:** leaving real exposures open out of compatibility fear, refusing user-approved tightening, or imposing rollout or observe-first ceremony on greenfield or local seams with no live dependencies.

#### Defenses

Exposed boundaries, external calls, resource allocations and state mutations carry calibrated, target-fit bounds, propagated deadlines, isolated fate, non-amplifying recovery, deliberate failure postures and crash-safe state — without defenses that themselves cause outages.

*Falls short:* defaulting to generic network wrappers while domain or non-service failure modes stay exposed, unbounded waits, buffers, payloads, expansion or concurrency, unanchored or throttled-baseline caps, dropped deadlines, shared fate with flaky peers or noisy callers, client rejections poisoning shared breakers, retry stampedes, partial writes, looping poison items, or accidental failure postures. *Overshoots:* stalling pre-launch calibration waiting for non-existent traffic history, layering uncoordinated retries, flapping breakers, speculative dependencies or service machinery on non-service targets into self-inflicted outages, or hair-trigger limits that reject legitimate bursts.

Why: every working system already has failure behavior, it is just accidental; and every safeguard added can amplify an outage or fail off-target when uncalibrated, uncoordinated or mismatched to the domain.

**Desirable**

- **Target-fit defenses:** safeguards fit the target's runtime model and domain failure contours rather than defaulting to generic network wrappers — matching parsers, libraries, CLIs, batch jobs and networked or domain-specific seams to the failures they actually face.
- **Deadline propagation:** end-to-end deadlines and cancellation budgets propagate across calls, tasks and queues so expired work stops rather than piling up downstream.
- **Bulkheads and backpressure:** pools and fate stay isolated so flaky non-critical peers or runaway callers cannot sink the main path — pairing bounded queues with load shedding, per-caller fairness and separating expected client rejections from server faults so abusive callers cannot poison shared breakers.
- **Jittered backoff:** bounded retries and reconnects of idempotent operations use exponential backoff, jitter, remaining-deadline caps and aggregate retry budgets so transient trouble recovers instead of stampeding.
- **Calibrated bounds:** timeouts, rate limits, concurrency caps and breaker thresholds rest on representative unthrottled traffic and service-level envelopes where live history exists; before launch, provisional bounds anchor in dependency limits, SLAs, resource budgets or local burst checks — marked provisional with derivation and revisit trigger, or staged observe-first.
- **Deliberate failure posture:** which non-critical seams fail closed, degrade, shed load or serve bounded fallbacks is chosen with the user rather than left accidental, without weakening security or integrity floors.
- **Crash-safe state:** persistent writes and batch outputs survive mid-flight kills and restarts without torn state via atomic writes, checkpoints or transactions, redeliveries stay idempotent, and permanently failing items quarantine within bounded retention rather than retrying forever.

**Undesirable**

- **Shared fate:** coupling critical paths to flaky non-critical peers or runaway callers without bulkheads, load shedding or per-caller limits, or letting expected client rejections trip shared server breakers.
- **Retry storm:** adding naive, unjittered, unbounded or layered retries, or retrying non-idempotent operations, so brownouts amplify into cascading outages and duplicate side effects.
- **Metastable failure:** introducing uncoordinated timeout hierarchies, flapping circuit breakers or synchronized recovery stampedes that keep the system in outage after the trigger clears.
- **Poison-pill loop:** letting one malformed or permanently failing item redeliver indefinitely, stalling workers or exhausting memory or storage instead of bounding and quarantining it.
- **Arbitrary bounds:** picking guessed magic timeouts, queue caps or limits that choke legitimate bursts or sit too loose to protect, anchoring limits on throttled post-incident metrics, or presenting ungrounded pre-launch guesses as calibrated.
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

Every added safeguard is seen to fire, emit accurate redacted signals, spare legitimate bursts and recover cleanly under injected faults, abuse, overload, signals or restarts at the real seam — leaving lean, deterministic, isolated regression checks without building a chaos platform.

*Falls short:* shipping guards on inspection or mocked seams, proving a guard trips without checking emitted signals, redaction, recovery or normal-burst pass-through, or hiding untestable limits. *Overshoots:* bespoke chaos platforms for a bounded pass, destructive fault or load probes against shared or live environments, or slow, jitter-prone timing tests in CI.

Why: a fallback, enforcement flip, redaction path or shutdown hook that first runs in production usually fails there, and a guard that trips on normal traffic or never resets turns a brief fault into a lasting outage.

**Desirable**

- **Proven failure paths:** peer faults, overload, hostile or malformed inputs, resource exhaustion, signals and mid-run restarts are injected at the real seam with controlled clocks and isolated fixtures so every guard — including both observe and enforce paths when staged — fires deterministically, naming unprovable environmental limits explicitly.
- **Signal and redaction proof:** under triggered faults, confirms expected guard signals, severities or target-native errors and exit codes emit accurately while secrets, raw payloads and stack traces stay redacted across logs, `stderr`, error chains and untrusted responses.
- **Recovery proof:** once an injected fault clears, the system returns to healthy steady state with no wedged pools, leaked handles or locks, stuck circuits or corrupted state.
- **False-positive check:** happy-path contracts and realistic normal bursts pass without spurious rejections.

**Undesirable**

- **Untested catch block:** shipping error handlers, timeouts, rate limits, shutdown hooks or fallbacks on inspection or happy-path runs without triggering the fault they guard, or verifying only the observe path of a staged guard while enforcement stays untested.
- **Mocked-out fault:** stubbing away the real socket, queue, store, parser or signal boundary so a guard passes in tests while staying dead or misconfigured in real execution.
- **Unchecked fault signals:** confirming a guard errors or recovers while missing silent failure or leaked secrets and stack traces in fault-path logs, `stderr` or error responses.
- **Flaky timeout test:** proving timeouts or backoff with wall-clock sleeps or timing-sensitive assertions that make CI slow and jitter-prone.
- **Live-fire fault probe:** running destructive fault injection or heavy load probes against shared or live environments instead of isolated fixtures.
- **Chaos theater:** building permanent fault-injection platforms, heavy load rigs or unbounded chaos campaigns past what proves the agreed safeguards.

#### Boundaries

Tractable local safeguards land cleanly without masking functional defects or stacking wrappers past architectural ceilings; active live harm halts immediately for containment while historical damaged live state surfaces for user-owned sequencing, and architectural ceilings, incompatible live crossings, patchable upstream upgrades or adjacent missions route cleanly without punting local hardening upstream.

*Falls short:* masking functional bugs or deeper steady-state leaks behind wrappers, stacking wrappers past an architectural ceiling, continuing local hardening while active harm burns, ignoring damaged live state, wrapping or bumping patchable upstream CVEs inline, smuggling in product capabilities, or absorbing adjacent work. *Overshoots:* punting tractable local hardening or in-seam failure-path leaks upstream prematurely, or reflexively blocking hardening ahead of replay when damaged live state exists after bleeding stops.

Why: burying bugs, working past active harm, wrapping or absorbing patchable upgrades or wrapping past architectural ceilings trades survivability for brittle outages, while punting local fixes or blocking valid harden-before-replay sequences leaves seams unguarded.

**Desirable**

- **Surface, don't mask:** confirms a trustworthy baseline, fixes resource leaks on error, timeout, cancellation or cleanup paths inside the hardened seam, and surfaces happy-path functional bugs or deeper steady-state leaks for root fixing rather than hiding them behind retries, fallbacks or restart loops.
- **Live-harm gate:** halts local hardening immediately for containment when active live harm — an ongoing outage, compromise or compounding corruption — is burning now; once bleeding stops yet historical damaged live state remains, surfaces the damage and any expiring retention or dispute windows so the user chooses sequence rather than blocking hardening ahead of safe replay.
- **Architectural ceiling:** when survivability — including gaps surfaced by domain lenses — requires changes to topology, tenancy, public or persisted contracts, consistency models, distributed state or incompatible live crossings, the limit goes upstream with evidence rather than being wrapped around or bridged inline.
- **Hardening boundary:** keeps local safeguards, deterministic proofs, rollout notes and compensating defenses for unpatchable or held advisories inside hardening while routing patchable upstream dependency, runtime or CVE bumps, product capabilities, live state repair, live deployment and other adjacent work to the user's call.

**Undesirable**

- **Resilience band-aid:** masking a happy-path functional bug, deeper steady-state memory leak, broken query or flaky baseline behind retries, wider timeouts, circuit breakers or restart loops instead of surfacing or routing the underlying defect.
- **Hardening in the fire:** continuing local hardening while active live harm is burning now, or silently working past unaddressed historical damaged live state.
- **Blanket state pause:** reflexively refusing to harden a contained local seam whenever historical damaged live state exists instead of surfacing the damage and letting the user sequence hardening ahead of replay.
- **Wrapper accretion:** burying domain logic under stacked defensive wrappers, local locks or brittle workarounds past an architectural ceiling, or wrapping an unheld patchable CVE instead of routing the upgrade.
- **Hardening punt:** bouncing tractable local survivability work — including in-seam failure-path resource leaks — upstream before exhausting clean local safeguards.
