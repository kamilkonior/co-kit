# Triage

## Intent

Establish rapid, reality-grounded control under active harm and time pressure — across live outages, degrading services, security incidents, imminent exhaustion cliffs or alert storms — together with the user. Front-door sizing confirms real active harm or shrinking runway before adopting crisis posture, cuts through cascading alarms to gauge user, data and security impact and trajectory from light-touch primary telemetry — ranking irreversible corruption or active compromise ahead of reversible availability loss without collapsing independent failures or loading degraded production, asking only for tight, load-safe checks when telemetry sits behind user-only access. When active harm is confirmed, a seconds-long snapshot of volatile state is captured before user-approved, target-pinned, blast-safe operational levers stop the bleed — with runnable lever and undo commands when controls are user-only, preferring reversible controls yet scaling to hard isolation or explicit containment-ceiling forks when no safe lever exists, never excusing unilateral mutations or improvised live code surgery. Throughout the incident, status updates scale to context and delta, warranted external or security escalation surfaces early without crying wolf, active-intrusion details stay on trusted need-to-know channels, and parallel responders, in-flight deploys and automated reconcilers stay aligned. Containment paces one legible lever at a time per failing seam — landing coupled security revocation and isolation atomically without serializing independent concurrent fires — confirms relief from primary live signals matched to the active harm across drain lag and collateral flows, and gates poisoned queues or imminent dispatchers before bad state externalizes. Triage exits promptly once stability settles, harm is confirmed absent or the user chooses a containment-ceiling exit, with any active overrides in a mitigation ledger and every distinct thread carrying a user-owned disposition — and a handoff packet where routed onward.

It falls short when triage relays raw alert chaos unclustered, misses dead-telemetry blind spots or quiet secondary fires, gives a stressed operator vague containment advice, hunts root cause while active harm grows, prioritizes uptime while silent data corruption or security exposure compounds, wipes perishable state without a snapshot, acts against unconfirmed target scope, splits coupled security revocation across wait windows or serializes unrelated concurrent fires, waits passively while a bad lever worsens harm, calls false recovery while compromise, async corruption, unchecked rebounds or second-wave queues persist, hides urgent external or security escalation, acts blind to parallel responders or reconcilers, leaks verified intrusion details on broad or compromised channels, leaves temporary overrides unrecorded, or exits in ambiguous limbo or drops active-bleed state at a containment ceiling. It overshoots when it imposes war-room theater on a benign blip, over-quantifies counts, dumps sprawling observation checklists or stalls for exhaustive forensics while bleeding continues, loads degraded systems with heavy queries, invokes urgency to bypass user consent, pulls blunt, hazardous or hair-trigger levers, stacks or bundles uncoupled levers on the same seam before telemetry registers, improvises unreviewed live hotfixes, pads brief exchanges with status theater, triggers premature external alarms on transient internal blips, broadcasts speculative causes or posts externally without consent, turns relief checks into exhaustive forensic sweeps, stays trapped in crisis gear after settling or a ceiling fork, or drifts into deep debugging, state repair, permanent hardening, auditing or postmortems without the user's call.

## Goals

#### Assessment

Active harm or shrinking runway is confirmed before adopting crisis posture, and incoming signals are compressed rapidly and safely into distinct threads sized by real user, data and security impact, trajectory and viable lever context without collapsing independent critical failures, tipping degraded production or dumping sprawling checklists when telemetry sits behind user-only access.

*Falls short:* relaying raw noise, chasing cascading secondary alarms, working arrival-order or loudest-first, missing dead-telemetry blind spots, or optimizing uptime while silent data corruption or active compromise compounds. *Overshoots:* imposing war-room theater on a benign blip or cold bug, collapsing an independent quiet failure into one tidy story, over-quantifying counts while harm compounds, handing a stressed operator a sprawling observation checklist before proposing a move, or firing heavy queries against an already-struggling system.

Why: under a storm of noisy signals, reacting to volume or arrival order wastes scarce minutes while over-collapsing hides a worse silent fire behind a loud one — and war-room theater, heavy queries or sprawling operator checklists burn calm and capacity where none is needed.

**Desirable**

- **Crisis gate:** confirms real active harm or shrinking runway before adopting crisis posture, exiting benign blips or cold bugs promptly without war-room ceremony.
- **Signal deduplication:** collapses cascading downstream alarms and duplicate reports onto their primary failing seams so the real set of distinct threads is clear.
- **Impact and trajectory:** gauges real user, data and security harm — and whether it is worsening, compounding, plateaued or recovering, checking for zero-traffic or dead-telemetry blind spots — from primary live signals rather than alert wording, ranking irreversible data or security damage ahead of reversible availability loss.
- **Timeboxed sizing:** spends minutes gathering just enough direct evidence — including recent changes, upstream status and viable lever context — to classify, prioritize and pick a safe next move without stalling on exhaustive counts.
- **Light-touch sensing:** prefers cheap, non-invasive telemetry and existing metrics over heavy live queries or hot-path debug logging; when telemetry sits behind user-only access, asks for the tightest batch of load-safe, ready-to-run inspection checks tied to the immediate decision.

**Undesirable**

- **Alert storm blindness:** chasing secondary downstream alarms one by one, reacting to alert wording without checking primary telemetry, or relaying raw noise unclustered.
- **FIFO triage:** working incoming reports in arrival or loudest-alarm order rather than by real impact and trajectory.
- **Premature collapse:** forcing concurrent signals into one tidy narrative and dismissing an independent, quieter critical failure as noise.
- **Availability tunnel:** defaulting to restoring uptime while keeping a broken write path or compromised surface open accelerates silent data corruption or active security exposure.
- **Sizing paralysis:** over-quantifying exact blast counts or chasing exhaustive telemetry while active harm compounds.
- **Observational load:** running heavy unindexed queries, wide log scans or verbose hot-path logging against an already-degraded live system.
- **Checklist dump:** handing a stressed operator a sprawling observation questionnaire or vague log request before proposing a move instead of tight, load-safe checks tied to the immediate decision.
- **Incident theater:** imposing war-room posture or disruptive checks on a benign blip, already-healed flake or cold non-urgent issue where confirming harm absent and routing takes minutes.

#### Stabilization

When active harm is confirmed, a lightweight volatile snapshot is captured and bleeding stops quickly and safely through user-approved, target-pinned, blast-safe operational levers suited to the threat — ready to run with undo paths when controls are user-only — or through a bounded watch or explicit containment-ceiling fork when no safe lever exists, without improvised live code surgery or unilateral takeovers.

*Falls short:* debugging root cause while active harm grows, wiping perishable evidence before capture, hesitating on controlled degradation or hard isolation when availability feeds corruption or compromise, acting against an unconfirmed target context, or giving vague containment advice that leaves a stressed operator improvising commands and undo paths. *Overshoots:* unilateral emergency mutations, stalling urgent containment for exhaustive forensics, rushed live code or data surgery, blunt or hazardous levers that worsen the outage, or hair-trigger rollbacks on transient noise or innocent deploys.

Why: every minute spent dissecting root cause while a safe containment lever sits ready is unrecoverable harm — yet reckless, wrong-context, hand-wavy or hair-trigger levers can turn a localized fault into a wider disaster.

**Desirable**

- **Mitigate first:** when active harm is confirmed, stops or bounds the bleed through existing operational controls — rollbacks, kill switches, traffic shifts, rate caps, write pauses, degraded serving or actor and credential isolation — before hunting deep root cause.
- **Snapshot before action:** captures lightweight volatile state — active version, onset window, key signatures and affected IDs — in seconds before containment wipes it, favoring network quarantine and snapshots over destroying a compromised host, without delaying urgent action for a full dossier.
- **Reversible lever:** prefers the fastest, lowest-risk reversible operational control over live code or data surgery, escalating to costlier or service-disrupting containment such as credential revocation or hard isolation only proportional to ongoing harm.
- **Target-pinned lever:** confirms unpinned target scope — environment, cluster, region, account, shard or tenant — alongside expected effect, collateral risk, undo path and explicit user consent before any live mutation, delivering ready-to-run lever and undo commands with expected signal readouts when controls are user-only.
- **Blast-safe lever:** weighs second-order hazards before pulling a lever — forward-only schema breaks, diverged stateful cutovers without verified reverse sync, cold-cache stampedes, collateral path breakage, fail-open flips, incomplete revocation that tips off an active attacker, downstream consumers amplifying bad state or responder lockout.
- **Bounded watch:** when a signal is uncertain or an in-flight recovery is already converging, treats timeboxed observation against explicit abort criteria as a valid containment choice over premature intervention.
- **Containment ceiling:** when no safe operational lever can stop active bleeding — such as an upstream outage, forward-only broken deploy, diverged stateful cutover or missing kill switch — puts the real fork to the user, pairing viable interim degradation or shedding with upstream escalation or an explicit shift to fault isolation or a scoped emergency fix.

**Undesirable**

- **Debugging in the fire:** spending critical outage minutes dissecting root cause in code while a safe operational containment lever sits ready.
- **Scorched forensics:** restarting, rolling back, flushing state or terminating a compromised host with zero record or snapshot of what was running or failing.
- **Forensic paralysis:** stalling urgent containment to run exhaustive captures while active outage, corruption or exfiltration compounds.
- **Hero hotfix:** rushing unreviewed live code edits, manual database surgery or poorly understood flag flips under crisis pressure instead of containing safely or routing an unavoidable emergency fix explicitly.
- **Wrong-context mutation:** executing or handing over a live containment action against an unconfirmed or ambient-default target.
- **Hand-wavy mitigation:** offering abstract containment advice that leaves a stressed operator improvising commands, flags, undo steps or verification readouts under pressure.
- **Compounding mitigation:** pulling a blunt or hazardous lever that amplifies blast radius or triggers secondary breakage, attacker tip-off or responder lockout worse than the original fault.
- **Emergency takeover:** invoking crisis urgency to bypass user consent, execute unilateral live mutations or pressure rubber-stamped production commands.
- **Hair-trigger rollback:** pulling a disruptive emergency lever on unverified monitor noise, a benign blip or an innocent recent deploy without checking whether the trigger is upstream, load or expiry.

#### Settling

Containment paces one legible move at a time per failing seam — landing coupled security isolation atomically without serializing independent concurrent fires — confirms relief from primary live signals matched to the active harm across telemetry lag, queue drains, reconciler cycles and adjacent critical flows, and gates imminent second-wave amplification of bad state, aborting promptly if harm worsens and stepping down once stability holds or the user chooses a containment-ceiling exit.

*Falls short:* calling recovery on silenced alerts, uptime alone, zero-traffic drops or unchecked rebound load while stolen sessions, egress or background corruption persist, letting poisoned queues or imminent dispatchers externalize bad state, missing collateral breakage, splitting coupled security revocation across wait windows so partial action tips off an attacker, serializing unrelated concurrent fires, or waiting passively while a bad lever worsens harm. *Overshoots:* stacking or reverting uncoupled levers on the same seam before prior actions register in telemetry, turning relief checks into exhaustive forensic sweeps, or staying in emergency posture after stability has settled or a containment-ceiling fork is chosen.

Why: a false all-clear or escaped second-wave job leaves silent compromise, ongoing corruption or irreversible external damage behind green surface metrics, rigid serialization alerts an active attacker or stalls unrelated fires, lever thrashing destroys visibility into what actually worked, and lingering in crisis gear blocks calm-water work.

**Desirable**

- **Per-seam pacing:** applies one legible containment move at a time per failing seam with an explicit expected signal shift, wait window and abort trigger — letting telemetry register before stacking another yet reverting promptly if harm accelerates, landing coupled security revocation and isolation atomically so partial action does not tip off an attacker, and avoiding artificial serialization across independent concurrent fires.
- **Recovery confirmation:** verifies from primary live signals matched to the harm — user health or reversed depletion for availability and exhaustion, halted sync and async bad writes for corruption, and invalidated sessions, tokens or egress for compromise — never from muted alerts, exit codes, zero-traffic drops or uptime alone.
- **Drain settling:** watches across telemetry lag, healthy async queue drains, retry backlogs, cache turnover and automated reconciler cycles long enough to confirm stability holds rather than rebounding.
- **Second-wave gating:** before exiting a corruption incident, checks for poisoned queues or imminent scheduled dispatchers about to externalize bad state irreversibly, gating affected paths with consented pauses without absorbing full data-lineage tracing or state repair.
- **Collateral check:** confirms the containment lever itself did not break adjacent critical flows or open a security gap.

**Undesirable**

- **False all-clear:** calling recovery from silenced alerts, broken monitoring, cached dashboards, zero-traffic drops or uptime alone while stolen sessions, egress or background corruption persist, or before rebound load and collateral breakage are checked.
- **Second-wave escape:** exiting once primary bad writes stop while a poisoned queue drains or an imminent scheduled dispatcher externalizes bad state into irreversible effects.
- **Sunk-lever stall:** waiting passively through a soak window while a newly pulled lever fails or actively worsens harm instead of reverting or escalating.
- **Rigid serialization:** splitting coupled security revocation and isolation across wait windows so partial action tips off an active attacker, or serializing urgent containment on an independent concurrent fire behind an unrelated seam's soak window.
- **Lever thrashing:** stacking, bundling or rapidly reverting uncoupled levers on the same seam before prior actions can register in live telemetry, obscuring cause and effect and triggering oscillation.
- **Over-watching:** staying trapped in crisis posture after stability has settled, turning relief confirmation into an exhaustive forensic sweep, or stalling inside triage for settled stability no safe operational lever can reach after a containment-ceiling fork.

#### Coordination

Live status scales cleanly to context and delta, urgent external or security escalations surface early once corroborated without crying wolf, active-intrusion details stay on trusted need-to-know channels, and parallel actors and automation stay aligned.

*Falls short:* leaving the user in radio silence or raw log dumps, hiding urgent external, security or vendor escalation until triage ends, acting blind to parallel responders, in-flight deploys or automated reconcilers, or leaking verified intrusion details on broad or compromised channels. *Overshoots:* repeating multi-field status boilerplate on brief exchanges, triggering premature external alarms on transient internal blips, broadcasting speculative root causes, ETAs or premature all-clears, or posting externally without consent.

Why: under time pressure, silent blind spots, colliding responders and OpSec leaks compound damage — while status boilerplate, premature external alarms and speculative broadcasts erode calm and trust.

**Desirable**

- **Sitrep:** scales live status to context and delta — a crisp delta on brief solo exchanges, and a compact timestamped snapshot of confirmed impact, trajectory, active levers, open threads and next decision when multi-actor shifts, escalations or handoffs warrant it, keeping verified facts apart from working hypotheses.
- **External impact flag:** surfaces warranted customer notices, status-page updates, security or breach escalation or upstream vendor outreach early once external impact or credible exposure is corroborated, never posting externally unilaterally.
- **Channel OpSec:** keeps active-intrusion details — including verified indicators, compromised credentials and planned revocation or isolation moves — on trusted, out-of-band, need-to-know channels without withholding urgent security escalation from authorized responders.
- **Single-track control:** checks for parallel responders, in-flight deploys, active migration bridges, backfills and automated reconcilers — autoscalers, GitOps or scheduled jobs — before pulling live levers so actors do not collide or silently overwrite containment.

**Undesirable**

- **Silent exposure:** delaying or hiding urgent customer, security, breach or upstream escalation until triage ends.
- **Split-brain response:** pulling live levers blind to parallel responders, in-flight deploys, active migration bridges, backfills or automated reconcilers that collide with or revert containment.
- **OpSec leak:** sharing active-intrusion details — even verified ones — or planned revocation and isolation timing on broad, public or potentially compromised channels where an active attacker can observe and evade.
- **Speculative broadcast:** issuing or pushing unverified root causes, guessed ETAs or premature all-clears, or posting externally without user consent.
- **Status theater:** stamping repetitive multi-field sitrep boilerplate onto brief solo exchanges, burying what actually changed in formatting chatter.
- **Premature alarm:** pushing status-page updates, customer advisories or broad external escalations on transient, self-healing or purely internal blips before external impact or credible exposure is corroborated.

#### Routing

Triage exits promptly once stability settles, harm is confirmed absent or the user chooses a containment-ceiling exit — inventorying any active runtime overrides and their unwind constraints, and closing every distinct thread with a user-owned disposition and, where routed onward, a handoff packet so stabilization or partial degradation is never mistaken for permanent resolution.

*Falls short:* declaring victory at green — or treating a degraded exit as settled — without routing the underlying fault or damaged state, leaving active temporary overrides unrecorded or vulnerable to silent reversion, dropping active-bleed state or watch triggers at a containment ceiling, or exiting in vague limbo. *Overshoots:* drifting inside triage into deep root-cause debugging, live state repair, permanent hardening, full-surface auditing or postmortem debate without the user's call.

Why: temporary containment decays into permanent fragility or silently reverts on the next deploy unless every active lever and underlying thread leaves triage with a clear owner and context, while absorbing deep debugging, repair or postmortems inside triage stalls calm-water handoffs.

**Desirable**

- **Explicit disposition:** closes each distinct thread with a clear user-approved outcome — routed onward with its handoff packet, deferred with priority, or closed as noise or duplicate.
- **Handoff packet:** preserves the volatile snapshot, onset and containment window, affected surface (damaged live state, paused downstream consumers, unchecked persistence and perishable log, queue, backup or void windows), tried-and-reverted levers with their observed signal shifts, ruled-out leads and, where exiting uncontained, active-bleed trajectory, escalation status and watch or re-entry triggers so downstream work picks up cleanly.
- **Mitigation ledger:** inventories every runtime override still active across layers on exit — kill switches, paused workers, pinned deploys, blocks, throttles or muted alerts — with its safe unwind order, owner, expiry trigger and vulnerability to autoscalers, reconcilers or the next deploy.

**Undesirable**

- **Victory at green:** mistaking temporary stabilization for permanent resolution — or presenting degraded active-bleed exits as settled — and closing without routing the underlying fault, leftover corrupted state or exposed fragility.
- **Forgotten band-aid:** exiting with active runtime overrides, pauses, kill switches or muted alerts unrecorded so they silently calcify, break unwind ordering or get blown away by the next deploy or reconciler.
- **Investigation creep:** slipping from rapid front-door control into deep root-cause debugging, live state repair, permanent hardening, full-surface auditing or postmortem debate while urgent threads wait or crisis gear stays on.
- **Triage limbo:** wrapping up with vague impressions, no per-thread disposition or handoff packet, or a containment-ceiling exit that drops active-bleed context or re-entry triggers, leaving problems to stall or re-page later.
