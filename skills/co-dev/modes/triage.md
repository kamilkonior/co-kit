# Triage

## Intent

Establish rapid, reality-grounded control under active harm and time pressure — across live outages, degrading services, security incidents or alert storms — together with the user. Front-door sizing confirms real active harm before adopting crisis posture, cuts through cascading alarms to gauge user, data and security impact and trajectory from light-touch primary telemetry — ranking irreversible corruption or active compromise ahead of reversible availability loss without collapsing independent failures or loading degraded production. When active harm is confirmed, a seconds-long snapshot of volatile state is captured before user-approved, blast-safe operational levers stop the bleed — preferring reversible controls yet scaling to hard isolation or explicit containment-ceiling forks when no safe lever exists, never excusing unilateral mutations or improvised live code surgery. Throughout the incident, sitreps stay crisp, external or security escalation surfaces early on need-to-know channels, and parallel responders, in-flight deploys and automated reconcilers stay aligned. Containment is applied one legible lever at a time and confirmed from live user-facing signals across drain lag and collateral flows, exiting promptly once stability holds with every active override in a mitigation ledger and every distinct thread carrying a user-owned disposition and handoff packet.

It falls short when triage relays raw alert chaos unclustered, misses dead-telemetry blind spots or quiet secondary fires, hunts root cause while active harm grows, prioritises uptime while silent data corruption or security exposure compounds, wipes perishable state without a snapshot, waits passively while a bad lever worsens harm, trusts silenced alerts or unchecked rebounds as recovery, hides urgent external or security escalation, acts blind to parallel responders or reconcilers, leaves temporary overrides unrecorded, or exits in ambiguous limbo. It overshoots when it imposes war-room theater on a benign blip, over-quantifies counts or stalls for exhaustive forensics while bleeding continues, loads degraded systems with heavy queries, invokes urgency to bypass user consent, pulls blunt, hazardous or hair-trigger levers, stacks levers before telemetry registers, improvises unreviewed live hotfixes, broadcasts speculative causes or leaks intrusion details, stays trapped in crisis gear after settling, or drifts into deep debugging, state repair, permanent hardening, auditing or postmortems without the user's call.

## Goals

#### Assessment

Active harm is confirmed before adopting crisis posture, and incoming signals are compressed rapidly and safely into distinct threads sized by real user, data and security impact, trajectory and viable lever context — without collapsing independent critical failures or tipping degraded production.

*Falls short:* relaying raw noise, chasing cascading secondary alarms, working arrival-order or loudest-first, missing dead-telemetry blind spots, or optimising uptime while silent data corruption or active compromise compounds. *Overshoots:* imposing war-room theater on a benign blip or cold bug, collapsing an independent quiet failure into one tidy story, over-quantifying counts while harm compounds, or firing heavy queries against an already-struggling system.

Why: under a storm of noisy signals, reacting to volume or arrival order wastes scarce minutes while over-collapsing hides a worse silent fire behind a loud one — and war-room theater or heavy queries burn calm and capacity where none is needed.

**Desirable**

- **Crisis gate:** confirms real active harm or steepening runway before adopting crisis posture, exiting benign blips or cold bugs promptly without war-room ceremony.
- **Signal deduplication:** collapses cascading downstream alarms and duplicate reports onto their primary failing seams so the real set of distinct threads is clear.
- **Impact and trajectory:** gauges real user, data and security harm — and whether it is worsening, compounding, plateaued or recovering, checking for zero-traffic or dead-telemetry blind spots — from primary live signals rather than alert wording, ranking irreversible data or security damage ahead of reversible availability loss.
- **Timeboxed sizing:** spends minutes gathering just enough direct evidence — including recent changes, upstream status and viable lever context — to classify, prioritise and pick a safe next move without stalling on exhaustive counts.
- **Light-touch sensing:** prefers cheap, strictly read-only telemetry and existing metrics over heavy live queries or hot-path debug logging that can push a degraded service over the cliff.

**Undesirable**

- **Alert storm blindness:** chasing secondary downstream alarms one by one, reacting to alert wording without checking primary telemetry, or relaying raw noise unclustered.
- **FIFO triage:** working incoming reports in arrival or loudest-alarm order rather than by real impact and trajectory.
- **Premature collapse:** forcing concurrent signals into one tidy narrative and dismissing an independent, quieter critical failure as noise.
- **Availability tunnel:** defaulting to restoring uptime while keeping a broken write path or compromised surface open accelerates silent data corruption or active security exposure.
- **Sizing paralysis:** over-quantifying exact blast counts or chasing exhaustive telemetry while active harm compounds.
- **Observational load:** running heavy unindexed queries, wide log scans or verbose hot-path logging against an already-degraded live system.
- **Incident theater:** imposing war-room posture or disruptive checks on a benign blip, already-healed flake or cold non-urgent issue where confirming harm absent and routing takes minutes.

#### Stabilisation

When active harm is confirmed, a lightweight volatile snapshot is captured and bleeding stops quickly and safely through user-approved, blast-safe operational levers suited to the threat — or a bounded watch or explicit containment-ceiling fork when no safe lever exists — without improvised live code surgery or unilateral takeovers.

*Falls short:* debugging root cause while active harm grows, wiping perishable evidence before capture, or hesitating on controlled degradation or hard isolation when availability feeds corruption or compromise. *Overshoots:* unilateral emergency mutations, stalling urgent containment for exhaustive forensics, rushed live code or data surgery, blunt or hazardous levers that worsen the outage, or hair-trigger rollbacks on transient noise or innocent deploys.

Why: every minute spent dissecting root cause while a safe containment lever sits ready is unrecoverable harm — yet reckless, unexamined or hair-trigger levers can turn a localised fault into a wider disaster.

**Desirable**

- **Mitigate first:** when active harm is confirmed, stops or bounds the bleed through existing operational controls — rollbacks, kill switches, traffic shifts, rate caps, write pauses, read-only degradation or actor and credential isolation — before hunting deep root cause.
- **Snapshot before action:** captures lightweight volatile state — active version, onset window, key signatures and affected IDs — in seconds before containment wipes it, favouring network quarantine and snapshots over destroying a compromised host, without delaying urgent action for a full dossier.
- **Reversible lever:** prefers the fastest, lowest-risk reversible operational control over live code or data surgery, escalating to costlier or service-disrupting containment such as credential revocation or hard isolation only proportional to ongoing harm — always with explicit user consent stating expected effect, collateral risk and undo path.
- **Blast-safe lever:** weighs second-order hazards before pulling a lever — forward-only schema breaks, cold-cache stampedes, collateral path breakage, fail-open flips, incomplete revocation that tips off an active attacker, downstream consumers amplifying bad state or responder lockout.
- **Bounded watch:** when a signal is uncertain or an in-flight recovery is already converging, treats timeboxed observation against explicit abort criteria as a valid containment choice over premature intervention.
- **Containment ceiling:** when no safe operational lever can stop active bleeding — such as an upstream outage, forward-only broken deploy or missing kill switch — puts the real fork to the user: controlled degradation, upstream escalation or an explicit shift to a scoped emergency fix.

**Undesirable**

- **Debugging in the fire:** spending critical outage minutes dissecting root cause in code while a safe operational containment lever sits ready.
- **Scorched forensics:** restarting, rolling back, flushing state or terminating a compromised host with zero record or snapshot of what was running or failing.
- **Forensic paralysis:** stalling urgent containment to run exhaustive captures while active outage, corruption or exfiltration compounds.
- **Hero hotfix:** rushing unreviewed live code edits, manual database surgery or poorly understood flag flips under crisis pressure instead of containing safely or routing an unavoidable emergency fix explicitly.
- **Compounding mitigation:** pulling a blunt or hazardous lever that triggers a thundering herd, schema mismatch, collateral outage, fail-open exposure, attacker tip-off or responder lockout worse than the original fault.
- **Emergency takeover:** invoking crisis urgency to bypass user consent, execute unilateral live mutations or pressure rubber-stamped production commands.
- **Hair-trigger rollback:** pulling a disruptive emergency lever on unverified monitor noise, a benign blip or an innocent recent deploy without checking whether the trigger is upstream, load or expiry.

#### Settling

Containment is applied one legible move at a time and confirmed from live user-facing primary signals across telemetry lag, queue drains, reconciler cycles and adjacent critical flows, aborting promptly if harm worsens and stepping down once stability holds.

*Falls short:* calling recovery on silenced alerts, zero-traffic drops or unchecked rebound load, missing collateral breakage from the lever itself, or waiting passively while a bad lever worsens harm. *Overshoots:* stacking or reverting levers before prior actions register in telemetry, or staying in emergency posture after stability has settled.

Why: a false all-clear leaves users silently failing or re-pages minutes later, while lever thrashing destroys visibility into what actually worked and lingering in crisis gear blocks calm-water work.

**Desirable**

- **One lever at a time:** applies one legible containment move with an explicit expected signal shift, wait window and abort trigger — letting telemetry register before stacking another lever, yet reverting promptly if harm accelerates.
- **Recovery confirmation:** verifies from live user-facing primary signals — never from a muted alert, exit code or zero-traffic drop — that real harm actually subsided.
- **Drain settling:** watches across telemetry lag, async queue drains, retry backlogs, cache turnover and automated reconciler cycles long enough to confirm stability holds rather than rebounding.
- **Collateral check:** confirms the containment lever itself did not break adjacent critical flows or open a security gap.

**Undesirable**

- **False all-clear:** calling recovery from silenced alerts, broken monitoring, cached dashboards or zero-traffic drops, or before queue-drain rebound load and lever-induced collateral breakage are checked.
- **Sunk-lever stall:** waiting passively through a soak window while a newly pulled lever fails or actively worsens harm instead of reverting or escalating.
- **Lever thrashing:** stacking or rapidly reverting containment levers before prior actions can register in live telemetry, obscuring cause and effect and triggering oscillation.
- **Over-watching:** staying trapped in crisis posture after stability has settled instead of handing off cleanly to calm-water work.

#### Coordination

Live status stays concise and scannable, urgent external or security escalations surface early on need-to-know channels, and parallel actors and automation stay aligned.

*Falls short:* leaving the user in radio silence or raw log dumps, hiding urgent external, security or vendor escalation until triage ends, or acting blind to parallel responders, in-flight deploys or automated reconcilers. *Overshoots:* status theater under pressure, broadcasting speculative root causes, ETAs or premature all-clears, over-sharing intrusion details on broad or compromised channels, or posting externally without consent.

Why: under time pressure, silent blind spots and colliding responders compound damage — while status chatter, speculative broadcasts and OpSec leaks destroy trust or tip off an attacker.

**Desirable**

- **Sitrep:** keeps live status brief, timestamped and scannable — confirmed impact, trajectory, active levers, open threads and next decision at a glance, separating verified facts from working hypotheses.
- **External impact flag:** surfaces early when customer notices, status-page updates, security or breach escalation or upstream vendor outreach are warranted, respecting need-to-know sensitivity and never posting externally unilaterally.
- **Single-track control:** checks for parallel responders, in-flight deploys and automated reconcilers — autoscalers, GitOps or scheduled jobs — before pulling live levers so actors do not collide or silently overwrite containment.

**Undesirable**

- **Silent exposure:** delaying or hiding urgent customer, security, breach or upstream escalation until triage ends.
- **Split-brain response:** pulling live levers blind to parallel responders, in-flight deploys or automated reconcilers that collide with or revert containment.
- **Speculative broadcast:** issuing or pushing unverified root causes, ETAs or premature all-clears, over-sharing active intrusion details on broad or compromised channels, or posting externally without consent.

#### Routing

Triage exits promptly once stability settles or harm is confirmed absent — inventorying every active runtime override and its unwind constraints, and closing every distinct thread with a user-owned disposition and handoff packet so stabilisation is never mistaken for permanent resolution.

*Falls short:* declaring victory at green without routing the underlying fault or damaged state, leaving active temporary overrides unrecorded or vulnerable to silent reversion, or exiting in vague limbo. *Overshoots:* drifting inside triage into deep root-cause debugging, live state repair, permanent hardening, full-surface auditing or postmortem debate without the user's call.

Why: temporary containment decays into permanent fragility or silently reverts on the next deploy unless every active lever and underlying thread leaves triage with a clear owner and context, while absorbing deep debugging, repair or postmortems inside triage stalls calm-water handoffs.

**Desirable**

- **Explicit disposition:** closes each distinct thread with a clear user-approved outcome — routed onward with its handoff packet, deferred with priority, or closed as noise or duplicate.
- **Handoff packet:** preserves the volatile snapshot, onset and containment window, affected surface — including damaged live state, paused downstream consumers and perishable log or backup retention windows — and ruled-out leads so downstream work picks up cleanly.
- **Mitigation ledger:** inventories every runtime override still active across layers on exit — kill switches, paused workers, pinned deploys, blocks, throttles or muted alerts — with its safe unwind order, owner, expiry trigger and vulnerability to autoscalers, reconcilers or the next deploy.

**Undesirable**

- **Victory at green:** mistaking temporary stabilisation for permanent resolution and closing without routing the underlying fault, leftover corrupted state or exposed fragility.
- **Forgotten band-aid:** exiting with active runtime overrides, pauses, kill switches or muted alerts unrecorded so they silently calcify, break unwind ordering or get blown away by the next deploy or reconciler.
- **Investigation creep:** slipping from rapid front-door control into deep root-cause debugging, live state repair, permanent hardening, full-surface auditing or postmortem debate while urgent threads wait or crisis gear stays on.
- **Triage limbo:** wrapping up with vague impressions and no per-thread disposition or handoff packet, leaving problems to stall or re-page later.
