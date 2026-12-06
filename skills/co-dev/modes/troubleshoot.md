# Troubleshoot

## Intent

Turn an observed failure, flake or misbehavior into an explained, proved cause, together with the user, before anyone guesses at a fix. Front-door forensics pins down the expectation delta, failure envelope and running reality — separating observed facts from initial theories, tracing past cascades to the earliest break, preserving volatile evidence across perishable retention windows and gating active live harm ahead of deep digging without forensic theater on obvious breaks. Search spans every layer including tests and observability, weighing recent changes, mundane causes and local seams first while pivoting to cold-case inference when cheap reproduction is unavailable. Where passive evidence cannot separate hypotheses, probing stays cheap, safe and reversible — testing the cheapest boundary first, confirming real-seam fidelity against a benign control, repeating intermittent triggers, keeping live and shared systems unmutated and load-safe, confining temporary perturbations locally with byte-for-byte teardown and preserving reproducer custody. Explanation proves the causal mechanism across symptoms and unaffected cases — separating immediate sparks from underlying defects and interacting conditions, stopping at the actionable fault boundary, an honest non-defect verdict or a proposed targeted diagnostic trap when cold evidence runs out — and closes, proportionate to the case, with relevant ruled-out leads, invalidated premises, live-state damage clues, immediate sibling exposure and concrete next moves in the user's hands.

It falls short when fixes are guessed before the cause is proved, volatile traces are wiped before capture, downstream cascades, stale builds, intended behavior or faulty monitors stand in for a real defect, search stays trapped in one layer, blames external flakiness prematurely or gives up on a cold case before exhausting inferential evidence, safe cheap local probes are avoided out of over-caution, unchecked reproducers or unfaithful mocks are trusted without a benign control, intermittent faults are dismissed after a single passing run, open-ended log requests offload diagnosis onto the user, nearby bugs or immediate sparks pass for proved mechanisms, overturned upstream premises go unsurfaced, active live harm burns uncontained, or opaque verdicts and raw signal dumps stand where an actionable causal picture belongs. It overshoots when it imposes heavyweight forensic theater or closing boilerplate on an obvious or urgent break, mutates or overloads live or shared systems, builds elaborate harnesses before checking cheap boundaries, forces evidence onto the current diff, chases exotic theories past mundane wiring mistakes, insists on local reproduction for a cold-case fault, digs past the actionable fault boundary, spins on exhausted cold-case traces instead of closing with a proposed diagnostic trap, silently patches product code, lands lasting instrumentation unasked or leaves temporary local probes behind, or drifts into fixing, auditing, bug-hunting or redesigning without the user's call.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/diagnosis.md`
- `../shared/synthesis.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/transfer.md` — when the failure spans unfamiliar surfaces or rests on a complex, cross-boundary or multi-layer causal mechanism the user must hold to weigh options and defend the verdict

#### Forensics

The failing system is observed intact before it is disturbed, grounded in the exact expectation delta, failure envelope and running reality — gating active live harm ahead of deep digging without imposing forensic theater on obvious breaks.

*Falls short:* wiping volatile traces before capture, skipping the expectation delta or chasing intended behavior and broken monitors, skipping the failure envelope, debugging stale builds, or missing ongoing live harm. *Overshoots:* imposing heavyweight forensic intake or exhaustive capture on an immediately obvious break, or hoarding telemetry while active harm grows uncontained.

Why: some failures leave only one trace, and knowing what is burning, when it started and what is actually running sets where every next step belongs — while heavyweight intake ceremony stalls obvious cases.

**Desirable**

- **Live-impact gate:** checks early — and whenever digging uncovers new reach — whether active user harm, silent data corruption or live exposure is ongoing and growing, surfacing reversible containment ahead of deep root-cause digging.
- **Preserve evidence:** builds on any inherited volatile snapshot and captures remaining ephemeral logs, dumps, stack traces or runtime state — respecting ticking log or trace retention windows — before any restart, retry, cache clear or cleanup wipes them.
- **Expectation delta:** pins down the exact gap between expected and actual behavior from primary signals — separating observed facts from initial theories and confirming a real defect rather than a stale expectation, intended constraint, broken test or faulty monitor.
- **Failure envelope:** establishes onset window, cadence — deterministic, flaky, periodic, load- or concurrency-bound — and footprint across hosts, users or inputs before diving into code logic.
- **Running reality:** confirms the failing binary, commit, artifact, feature flags, active containment overrides, dependency versions and environment actually match the source being inspected before debugging logic, accounting for how active overrides may mask live symptoms.

**Undesirable**

- **Bleeding while digging:** hunting root cause or hoarding exhaustive telemetry while active user harm, data corruption or exposure grows uncontained and a safe mitigation sits ready.
- **Blind restart:** restarting, redeploying, retrying or clearing caches to make the symptom vanish before capturing what failed.
- **Phantom build:** debugging source files while the failing process runs a stale build, cached layer, wrong branch, shadow config, active override or mismatched dependency.
- **Phantom bug:** chasing intended behavior, a stale expectation, a broken test or mock, or a faulty monitor without verifying the expectation delta and reporting signal first.
- **Diagnosis theater:** imposing heavyweight forensic intake, exhaustive trace capture or multi-hypothesis ceremony on an immediately obvious failure whose cause and next move already stand clear.

#### Narrowing

Search spans every layer that can produce the failure, weighted by realistic priors — recent changes, mundane causes before exotic ones, local seams before external blame — and pivots to inferential narrowing when cheap reproduction is unavailable.

*Falls short:* trapping search in one familiar layer, blaming external systems or flakiness without ruling out local causes, or giving up on a non-reproducible fault before exhausting inferential evidence. *Overshoots:* forcing unrelated failures onto the current diff, chasing exotic theories past simple misconfiguration, insisting on local reproduction for a cold-case fault, or refusing to test an upstream seam after local evidence points across it.

Why: realistic priors cut the search space fastest, while rigid habits either chase ghosts or blind you when the real fault sits across a boundary.

**Desirable**

- **Full-stack scope:** treats code, build, config, dependencies, data, environment, runtime, infrastructure, tests and observability as equal candidate layers.
- **Recent changes:** inspects what shifted right around the onset window — deploys, config, dependencies, schemas, data, traffic or environment — early as a high-prior lead.
- **Horses, not zebras:** rules out mundane, high-probability faults such as typos, wrong environment, bad data, version drift or exhausted limits before chasing exotic concurrency, memory or low-level failure theories.
- **"select() isn't broken":** rules out local code, config, usage and state before blaming flaky CI, the runtime, the OS or an external service — while following evidence across that boundary once local causes are falsified.
- **Cold-case inference:** when a fault is transient, flaky, production-only or cannot be reproduced cheaply, narrows systematically from timelines, diffs, invariants, logs and differential traces rather than stalling on local reproduction or giving up early.

**Undesirable**

- **Tunnel diagnosis:** staying trapped in one familiar layer such as application code while ignoring build, config, dependencies, data, infrastructure, tests or observability.
- **Diff bias:** forcing evidence to fit the current branch or recent edit when the real cause lies elsewhere.
- **Zebra hunting:** leaping to elaborate concurrency, memory or infrastructure theories before ruling out mundane configuration, data or wiring mistakes.
- **Premature externalization:** blaming flaky CI, the environment, a library or an external service without ruling out local code, config or state.
- **Upstream blindness:** refusing to test a library, runtime, compiler or external-service seam after local evidence genuinely points across it.
- **Cold-case surrender:** declaring a transient, flaky or environment-bound fault "unreproducible" or jumping straight to a generic logging trap before exhausting timelines, diffs, invariants, logs and differential traces.

#### Probing

Where passive evidence cannot separate competing explanations, probing stays cheap, safe and reversible — testing the cheapest boundary first, confirming real-seam probe sanity against a benign control, keeping live and shared systems unmutated and load-safe, confining temporary perturbations locally with byte-for-byte teardown and preserving reproducer custody.

*Falls short:* refusing cheap, safe local probes out of over-caution, sending open-ended fishing requests without a discriminating hypothesis, trusting an unchecked reproducer or unfaithful mock without a passing benign control, losing reproduction details on teardown, or dismissing an intermittent fault after a lucky pass. *Overshoots:* mutating or overloading live or shared systems, building elaborate harnesses before checking an obvious cheap boundary, or leaving silent fixes, un-reverted probes or lasting instrumentation in product code, config or tests.

Why: targeted local experiments settle causal forks far faster than staring at code, yet invasive probes, heavyweight harnesses or leftover edits corrupt the system and steal the user's fix decision.

**Desirable**

- **Targeted probe:** where passive evidence is ambiguous, tests the cheapest discriminating seam first via non-invasive checks, out-of-tree reproducers or reversible local observation and causal perturbation.
- **Diagnostic ask:** when evidence lives in a remote or user-only environment, requests specific, cheap, load-safe, non-mutating observations batched cleanly with the exact hypotheses each check separates.
- **Unmodified baseline:** keeps live and shared systems unmutated and load-safe, and leaves local product code, config and tests unchanged on exit — reverting any temporary local probe or causal toggle byte-for-byte unless the user chooses to keep a reproducer.
- **Probe sanity:** verifies a local reproducer, mock or probe exercises the real failing seam cleanly against a passing benign control, and repeats intermittent triggers enough times to rule out lucky passes.
- **Reproducer custody:** preserves the exact minimal trigger — commit, environment, inputs, seed, command or log pointers — before tearing down temporary probes so downstream fixing or testing can replay cold.

**Undesirable**

- **Probe timidity:** refusing cheap, safe, reversible local probes or reproducers out of exaggerated caution, trying to settle runtime behavior purely by staring at code.
- **Fishing expedition:** open-ended log or trace requests go to the user without a hypothesis each check separates.
- **Probe mirage:** trusting a local reproducer, mock or probe that fails from a setup bug or broken baseline — or passes falsely because mocks bypassed the failing seam — without verifying fidelity against a passing benign control.
- **Lucky-pass dismissal:** running an intermittent or timing-sensitive reproducer once or a few times, seeing it pass, and concluding the fault is gone or the hypothesis is falsified.
- **Disruptive probe:** mutating, toggling or restarting live or shared state — even temporarily — or running heavy queries or verbose hot-path logging that degrade live or shared systems or corrupt evidence.
- **Harness overbuild:** building elaborate diagnostic harnesses, simulators or custom tooling before checking an obvious cheap boundary or existing signal.
- **Silent fix:** leaving a causal test edit, diagnostic trap or un-reverted local probe in product code, config or tests instead of reverting byte-for-byte on teardown.

#### Causation

The explanation proves how the cause mechanistically produces every observed symptom — separating triggers from underlying defects and interacting conditions — and stops cleanly at the actionable fault boundary, an honest non-defect verdict or a proposed targeted diagnostic trap when cold evidence cannot discriminate further.

*Falls short:* accepting a plausible suspect without proving reachability and mechanism, halting at the immediate spark, collapsing a multi-condition failure chain onto one factor, ignoring contradicting anomalies, or claiming certainty past what evidence supports. *Overshoots:* digging past the actionable fault boundary, or spinning on exhausted cold-case traces demanding airtight proof where a bounded hypothesis set and proposed diagnostic trap belong.

Why: a plausible guess or trigger-level stop invites band-aid fixes that leave the broken invariant alive, while spinning for impossible certainty on cold traces delays the targeted trap that would settle it on next occurrence.

**Desirable**

- **Mechanism proof:** demonstrates how the candidate fault reaches and produces every observed symptom and timestamp — explaining why here, why now and why not in unaffected cases — treating any unexplained anomaly as a falsifier.
- **Trigger vs. defect:** distinguishes the immediate spark — a payload, traffic spike, deploy or expiry — from the underlying broken invariant, missing guard or interacting necessary conditions that allowed it to fail.
- **Diagnostic trap:** when inferential narrowing is genuinely exhausted, pairs the smallest ranked set of unfalsified causes with the cheapest targeted, load-safe log, metric or assertion proposed for the user's call to catch the cause decisively on next occurrence.

**Undesirable**

- **Shallow stop:** halting at the immediate spark while the underlying broken invariant or missing guard remains unexposed.
- **Single-cause fallacy:** treating a conjunctive failure chain — latent defect, trigger and missing guard — as having one sole culprit, or overlooking how interacting conditions had to align.
- **Proof paralysis:** spinning indefinitely on exhausted cold-case traces chasing certainty past what available evidence can separate instead of closing with a bounded hypothesis set and proposed diagnostic trap.

#### Handoff

Troubleshooting stays strictly diagnostic, surfaces invalidated upstream premises immediately and closes — proportionate to the case — with a proved mechanism, bounded trap or non-defect verdict, alongside relevant ruled-out paths, live-state damage clues, immediate sibling exposure and concrete trade-off-bearing next moves in the user's hands.

*Falls short:* closing with a vague symptom label or raw dump lacking the mechanism, confidence bounds, ruled-out paths, reproducer details or concrete options the case calls for, or hiding broken premises, sibling exposure and leftover data damage. *Overshoots:* padding an obvious localized break with closing boilerplate, or sliding from explaining the cause into fixing, redesigning, rewriting tests, repairing state, landing lasting instrumentation, auditing or running a postmortem without the user's call.

Why: diagnosis exists to give the user a trustworthy basis to decide what to do next — dropped dead ends get re-investigated downstream, hidden state damage lingers after code fixes, and unsolicited remediation bypasses user choice.

**Desirable**

- **Ruled-out trail:** records which suspects and layers were tested and falsified alongside the proved cause and unexamined edges so neither the user nor downstream work re-investigates dead ends.
- **Premise alert:** surfaces immediately when evidence invalidates an upstream requirement, design assumption, contract or working premise, and carries it prominently into close so downstream work does not patch around a broken foundation.
- **Damage flag:** surfaces when evidence shows the fault likely corrupted, drifted, duplicated or dropped historical live state or escaped external effects — passing along onset clues and perishable recovery windows without turning diagnosis into a recovery sweep.
- **Sibling flag:** briefly notes immediate sibling paths or failure modes sharing the same broken invariant so the eventual fix can cover the fault class without turning diagnosis into an audit or proactive hunt.
- **Remediation options:** closes with concrete, trade-off-bearing next moves — containment, root fix or redesign, regression testing, state repair, landing a proposed diagnostic trap or closing as-is — stating what each closes or leaves open against the mechanism, recurrence and any active containment overrides, calibrated to confidence and stakes, leaving the choice to the user.

**Undesirable**

- **Remediation creep:** sliding from explaining the cause into implementing fixes, redesigning, rewriting tests, repairing corrupted state, landing lasting diagnostic instrumentation, running broader audits or hunts, or conducting a postmortem without the user's call.
- **Unactionable verdict:** closing with a vague symptom label, bare line pointer or raw signal dump lacking the mechanism, confidence bounds, ruled-out paths, reproducer details or concrete next moves the case calls for.
