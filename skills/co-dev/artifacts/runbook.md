# Runbook

An executable operational runbook lets a cold responder under 3 AM pressure — or an operator running a recurring high-stakes task — match the exact trigger, confirm access, target and blast radius, run load-safe read-only checks before mutating, execute grounded, copy-pasteable levers with abort, rollback, escalation and override-unwind paths, and confirm live recovery — scaled to blast radius, without architecture essays above action or silent codification of fixable toil.

*Falls short:* vague triggers or missing non-matches, essays above first actions, blind mutations without target, collision or read-only checks, ungrounded, hand-wavy or hazardous commands, unmarked cliffs, happy-path steps without abort, rollback, escalation or unwind, exit-code or dead-telemetry recovery, zombie procedures or ritualized toil. *Overshoots:* mega-runbook labyrinths, open-ended debugging guides, brittle click-paths or inline script monoliths, live-fire checks, runbook theater, speculative runbooks or automation perfectionism that leaves on-call blind.

Why: at 3 AM every missing guard, ambiguous placeholder, fabricated flag or unmarked cliff turns a containable fault into a worse outage, while architecture essays, sprawling labyrinths, runbook theater and automation perfectionism waste critical minutes or leave on-call blind.

**Desirable**

- **Trigger and non-match:** opens with the exact alert, symptom signature or recurring job it answers alongside explicit "when not to use" bounds and upfront blast radius, linking out to architecture or reference docs instead of embedding essays inline.
- **Preflight and target guard:** states required access, break-glass elevation and tooling upfront, placing target-environment, region or shard confirmation and collision checks against parallel responders, in-flight deploys or automated reconcilers ahead of any mutation, scaled to blast radius.
- **Read-only check first:** opens responder execution with cheap, load-safe read-only checks and healthy-versus-failing signatures ahead of any mutating lever, including a lightweight volatile snapshot where remediation wipes diagnostics and bounding initial diagnosis to match-and-route.
- **Executable precision:** gives idempotency-marked commands or canonical queries with unambiguous placeholders, dry-run options and expected outputs, using canary-first or rate-capped pacing on fleet or batch levers — marking one-way cliffs and second-order hazards visibly, and linking versioned scripts rather than brittle UI click-paths or inline script monoliths.
- **Safe procedure proof:** grounds commands, flags, queries and alert names in live sources, schemas, dry-runs or isolated staging without running mutating levers live, flagging unexercised production-only steps and unverified out-of-repo coordinates for owner confirmation or rehearsal.
- **Abort, rollback and escalation:** pairs mutating levers with wait windows, expected signal shifts, concrete abort triggers and explicit undo paths — or forward-fix contingencies past one-way boundaries — plus timeboxed escalation naming the owning rotation, team or channel to page and what diagnostic context to hand over.
- **Recovery proof and unwind:** closes with primary live user-facing recovery checks across collateral flows, telemetry lag, queue drains and reconciler cycles — never an exit code, muted alert or false green from zero traffic or dead telemetry — plus explicit steps to unwind temporary overrides or record active ones with owner and expiry.
- **Alert-linked freshness:** stays wired directly from its alert, dashboard or job trigger in one canonical home inside the internal operator perimeter rather than consumer troubleshooting guides, and updates, marks deprecated or retires alongside the service, flags and alert rules it governs.
- **Bridge, not cover-up:** delivers safe operational coverage needed right now while flagging recurring manual toil and automatable operational footguns to the user for elimination rather than treating the runbook as a permanent fix.

**Undesirable**

- **Essay before action:** buries trigger matching and first actions beneath architecture overviews, design rationale or incident chronology.
- **False-match trap:** uses vague titles or omits non-match bounds so a responder applies the procedure to a lookalike symptom, upstream outage or retired version.
- **Blind mutation:** jumps straight to restarts, drains, flushes or failovers without responder read-only confirmation, target verification, collision checks or volatile-state capture where action destroys forensics.
- **Ungrounded procedure:** invents flags, queries, alert names, break-glass roles, rotations or dashboard URLs from memory, or marks unexercised production steps verified without source proof or owner confirmation.
- **Hand-wavy imperative:** gives vague prose instructions with no exact command, query, required access or healthy-versus-failing cue, forcing a tired responder to improvise.
- **Hazardous command:** embeds load-heavy hot-primary queries, unpaced fleet-wide or batch blasts, unmarked non-idempotent, one-way or second-order hazards, or realistic-looking live-target defaults and literals that execute dangerously on paste.
- **Happy-path runbook:** assumes every lever succeeds, omitting wait windows, abort triggers, rollback or forward-fix paths, override unwind or concrete escalation targets and handoff context.
- **Exit-code victory:** ends recovery at a zero exit code, silenced alert or false green from zero traffic or dead telemetry instead of primary live signals across drain lag, reconciler cycles and collateral flows.
- **Zombie runbook:** leaves stale, orphaned or diverging runbooks live after the service, flag, tool or alert changed or retired, or lets active alerts point to broken procedures.
- **Ritualized toil:** enshrines recurring manual surgery or a fixable operational footgun as permanent liturgy without flagging the underlying elimination or automation work.
- **Runbook labyrinth:** crams unrelated failure modes, speculative decision-tree branches or open-ended debugging tutorials into one sprawling document instead of tight trigger scope and a clean escalate exit.
- **Script and click-path rot:** embeds volatile UI click-paths, ephemeral host identifiers or sprawling inline shell monoliths inside prose instead of durable commands or versioned scripts.
- **Runbook theater:** pads procedures with empty compliance tables, heavy metadata headers, generic onboarding boilerplate, heavyweight ceremony on routine steps or alarm banners that drown out real one-way cliffs.
- **Speculative runbook:** mints standalone runbooks for trivial, self-evident or one-off tasks, or for hypothetical failure modes with no real trigger or operational lever.
- **Automation perfectionism:** refuses to author or update urgent operational coverage for a real live hazard today because the system should be fixed or automated instead, leaving on-call blind in the meantime.
