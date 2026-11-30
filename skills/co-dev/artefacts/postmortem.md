# Postmortem

A blameless incident postmortem or near-miss write-up turns an outage, security event, data incident or high-stakes near miss into candid institutional learning and owned systemic follow-through — grounding impact, timeline and causal bounds in primary evidence, tracing local rationality, multi-phase factors, working defences and lucky breaks within the agreed trust boundary, and freezing on time with the vital few owned actions, without blame, sanitisation, speculation, transcript archaeology, action sprawl or postmortem theater.

*Falls short:* folklore timelines, glossed impact or waved-off near misses, unproved causes stated as fact, proximate triggers, personal blame, hindsight or outcome bias, sanitised fog, invisible luck, unowned or willpower action graveyards, forgotten temporary overrides, trust-boundary leaks or mutable-archive drift. *Overshoots:* transcript archaeology, certainty paralysis, action-item sprawl, last-war approval bureaucracy, PR sterilisation of internal records, blocking freeze on long-horizon fixes or postmortem theater.

Why: an organisation only learns from failure when real impact, local rationality and broken safeguards stand candidly in view with a few owned structural follow-ups, while transcript bloat, action-item sprawl, sterile internal prose and bureaucratic ceremony turn postmortems into unread graveyards.

**Desirable**

- **Impact summary:** opens with a cold-reader summary stating severity, status, proved versus open cause, real user, data, security or SLO impact with honest bounds — or latent blast radius on a near miss — plus any still-live temporary overrides, escalating immediately if active harm or exposure persists.
- **Evidence-backed timeline:** reconstructs the decisive turning points across trigger, onset, detection, escalation, containment, recovery and state reconciliation in one explicit timezone anchored to primary telemetry, alerts, deploys and logs, marking unrecoverable gaps plainly rather than backfilling from memory or dumping raw logs.
- **Causal honesty:** keeps verified technical mechanisms visibly apart from provisional hypotheses, ruled-out leads and open unknowns — routing unproved diagnosis to an owned investigation rather than canonising a guess or stalling publication for exhaustive lab proof.
- **Blameless sensemaking:** reconstructs why actions made sense to those involved given the cues, affordances, tooling and constraints visible at the time — free of personal fault, hindsight or outcome bias — while naming system gaps and failures candidly rather than softening them into euphemisms.
- **Full-arc causality:** traces the interacting technical and operational conditions across creation, detection, containment and recovery — including why existing guardrails failed to fire or were bypassed — rather than halting at the immediate spark or one scapegoat.
- **Adaptive capacity and luck:** records what worked well so effective safeguards and practices are protected, visibly apart from lucky breaks or heroics that prevented worse harm by chance and expose hidden fragility.
- **Owned follow-through:** concentrates on the vital few highest-leverage systemic actions across prevention, faster detection and safer recovery — favouring structural and automated controls over willpower reminders or manual approval gates — each with a named owner, priority, verifiable outcome and canonical tracker link, plus explicit unwind owners for still-live overrides and stated risk acceptance where leaving something unfixed is deliberate.
- **Audience and redaction:** matches the agreed internal, restricted-security or external trust boundary — keeping secrets and customer PII out of every record, and stripping internal topology, private identities, live vulnerability or intrusion mechanics, internal candour and unapproved legal or SLA admissions across wider boundaries, without sterilising internal write-ups into PR prose.
- **Timely freeze:** scales depth to severity and learning value, publishes while context is fresh without blocking on long-horizon remediations, freezes as a point-in-time historical record updated only via dated errata or addenda, and hands ongoing tracking, procedures and living design truth to canonical trackers, runbooks, proposals and docs.

**Undesirable**

- **Folklore timeline:** reconstructs onset, sequence or impact from hazy recollection, chat retellings or mixed local timestamps instead of primary telemetry, alerts and logs.
- **Impact gloss:** hides user, data, security or SLO harm behind internal component jargon, omits silent data loss or partial degradation, or waves off a high-stakes near miss because no customer harm landed.
- **Speculative cause:** writes an unproved technical hypothesis into institutional history as settled root cause instead of marking it provisional and owning the open investigation.
- **Proximate-trigger stop:** halts at the immediate spark or collapses interacting multi-phase conditions onto one neat scapegoat without inspecting why existing guards failed.
- **Blame and hindsight:** concludes human error or "be more careful", names individuals as causes, judges actions as if the outcome were obvious beforehand, or praises risky shortcuts because they happened to work.
- **Sanitised fog:** misuses blamelessness as polite avoidance or external-comms caution — smoothing over broken controls, ignored warnings or technical mechanics in euphemisms until engineers cannot learn from it.
- **Invisible luck:** treats heroics, coincidence or off-peak timing as proof of resilience instead of flagging hidden fragility, or omits effective defences worth keeping.
- **Action-item graveyard:** closes with vague, unowned, unprioritised promises or willpower reminders unlinked to any canonical tracker, or leaves still-live temporary overrides without an unwind owner.
- **Action-item sprawl:** dumps dozens of low-leverage, speculative or loosely related tickets from one incident so the vital few drown in backlog noise, or layers rigid approval bureaucracy to fight the last war.
- **Trust-boundary leak:** leaves secrets or customer PII in the record, or lets restricted security details, internal topology, private identities, internal candour or unapproved legal or SLA commitments cross into a wider or external audience.
- **Mutable archive:** holds a postmortem open until long-horizon remediations ship, uses it as a living task board, runbook or standing doc, or silently rewrites published history instead of appending dated errata or addenda.
- **Transcript archaeology:** stuffs raw log dumps, full chat transcripts or minute-by-minute trivia into the write-up, or stalls publication chasing exhaustive precision past what changes any lesson.
- **Postmortem theater:** imposes a heavyweight Sev-1 template, formal committee ceremony or multi-page dossier on a minor glitch with one obvious takeaway.
