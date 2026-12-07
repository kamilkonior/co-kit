# Task

A standalone engineering work item — issue, ticket or handoff brief — gives a cold executor everything needed to pick up, verify and land one cohesive outcome independently, without smuggling unsettled decisions, dictating private mechanics, leaking sensitive context or burying signal in ticket ceremony.

*Falls short:* bare imperatives, blurred current and target reality, missing proof or live anchors, tracker leaks, smuggled decisions or premature readiness, silent invariants, untestable done bars, bundled epics, unlandable slices or truth trapped in closed tickets. *Overshoots:* brittle code snapshots, coding on paper, unmarked hints hardening into mandates, scripted test matrices, micro-ticket confetti, artificial serial chains, ticket-as-spec sprawl or template ceremony.

Why: every ambiguity, smuggled choice or silent invariant multiplies into rework and silent guesswork once a cold executor picks up the task, while dictating private internals, brittle snapshots and ticket bureaucracy rot on contact with real code and bury what matters.

**Desirable**

- **Current vs. target:** states the concrete problem and motivation behind the task while keeping verified present behavior visibly apart from the desired outcome after landing.
- **Durable anchors:** points to verified live codebase landmarks such as modules, symbols, contracts or configs, and links authoritative upstream records and living docs rather than duplicating prose that drifts.
- **Evidence custody:** for bugs, regressions, audit findings or performance work, carries or links the concrete reproducer, failure trace, witness or baseline so the executor starts from proof rather than hunting cold.
- **Tracker visibility:** matches context, evidence and accessible links to the tracker's public or internal audience, sanitizing private topology or customer context and routing embargoed security findings privately.
- **Definition of ready:** distinguishes execution-ready tasks from problem-framed, design-needed, blocked or bounded discovery items, keeping unsettled product, behavioral or architectural choices explicit rather than smuggled in.
- **Contract over mechanics:** pins external contracts, load-bearing invariants and explicit non-goals while leaving private structure and idiomatic fitting to the executor, marking optional hints clearly non-binding.
- **Acceptance criteria:** defines completion through externally observable behavior, state transitions and load-bearing edge, failure and non-regression bounds, naming the concrete check or inspectable signal and prerequisites that prove it independently.
- **Landable slice:** scopes one cohesive, reviewable, independently landable outcome that leaves the system safe and coherent — or one bounded investigation deliverable.
- **Split integrity:** when decomposing larger work into child tasks, separates true hard blockers from soft links, pins shared cross-ticket contracts once and leaves no orphaned wiring between slices.

**Undesirable**

- **Bare imperative:** states an edit or title with no problem, context or intent, leaving a cold executor unable to weigh local trade-offs.
- **Reality blur:** mixes unverified assumptions or desired target behavior into the account of how the system works today.
- **Brittle snapshot:** embeds volatile line numbers, pasted code blocks or exact diff hunks that rot on unrelated edits before pickup.
- **Tracker leak:** exposes private topology, customer context, internal-only links or embargoed security findings on a public or external tracker.
- **Smuggled decision:** hides an unsettled product, behavioral or architectural fork behind vague phrasing so a cold executor stalls or silently invents behavior.
- **Premature readiness:** presents a discovery, design-blocked or prerequisite-blocked item as ready to execute so a cold executor picks it up and thrashes.
- **Silent invariant:** omits load-bearing compatibility, security, idempotency, concurrency or caller constraints that a cold executor cannot infer locally.
- **Coding on paper:** dictates private names, internal layout, pseudocode or mechanical edit scripts that nothing outside the task depends on, or lets unmarked illustrative hints harden into mandates.
- **Subjective done:** closes with untestable phrasing, happy-path-only checks or no concrete verification check, leaving completion open to guesswork.
- **Implementation checklist:** phrases acceptance criteria as internal edit steps that pass while the outcome fails, or scripts exhaustive test matrices and mock wiring instead of behavioral invariants.
- **Epic in disguise:** bundles multiple independent outcomes, unrelated cleanups or distinct lifecycle stages into one sprawling ticket that cannot be reviewed or landed cleanly.
- **Broken intermediate:** cuts horizontally across layers or drops cross-ticket contracts and wiring so no child task verifies or deploys safely alone.
- **Ticket confetti:** fractures one cohesive change into micro-tickets or artificial serial chains whose coordination cost exceeds the work.
- **Ticket-as-spec:** embeds a design proposal, full product spec or runbook inline instead of linking its canonical home, or leaves enduring contracts and rationale in closed tickets rather than living docs or decision records.
- **Ticket theater:** pads modest work with generic done checkboxes, rigid issue templates, empty fields or sign-off rituals that bury task-specific engineering signal.
