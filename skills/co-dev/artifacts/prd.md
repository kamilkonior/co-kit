# PRD

A Product Requirements Document — from a lean one-pager to a cross-functional spec — aligns product, engineering, design and stakeholders before committing design and build investment, grounding target users, verified baseline, evidence, measurable outcomes and guardrails, observable behavior, constraints, non-goals, rollout posture and owned open forks, scaled to bet appetite and reversibility without fabricating strategy, dictating internals, drowning modest bets in ceremony or calcifying into a zombie spec.

*Falls short:* feature-first pitches, laundered assumptions, unchecked product bets, vanity or unguarded metrics, happy-path-only requirements, smuggled product calls, kitchen-sink scope, greenfield blind spots, alignment fog or zombie specs. *Overshoots:* backseat architecture, execution sprawl, metric theater, validation or consensus paralysis, waterfall lock-in or PRD theater on cheap reversible bets.

Why: engineering and design can only build the right thing and make sound local trade-offs when real user pain, evidence bounds, outcomes, edge behavior and non-goals stand plainly in view, while fabricated certainty, backseat architecture, ceremony and zombie specs waste investment and erode trust.

**Desirable**

- **Bet framing:** opens with lifecycle status, bet appetite, target users, problem, expected outcomes, key trade-offs and the exact alignment ask — scaling depth to blast radius, ambiguity and reversibility, and preferring a lean one-pager or brief problem block inside an RFC or work item on modest, cheap-to-reverse bets.
- **User pain and baseline:** grounds concrete users or internal consumers — distinguishing roles or tiers — verified current product reality, cost of doing nothing and why now, visibly apart from any proposed solution.
- **Evidence bounds:** keeps primary evidence — live behavior, telemetry, user data or contractual and regulatory mandates — apart from hypotheses and anecdotes, flagging missing data and confirming unstated strategy or external commitments with the user rather than fabricating them, and gating risky demand or usability assumptions on cheap validation.
- **Outcomes and guardrails:** defines observable user, business or compliance outcomes — anchored to a verified baseline or flagged instrumentation gap where quantitative — paired with counter-metrics that must not regress and the concrete signal to iterate, pivot or sunset.
- **Behavioral contract:** once product direction is shaped, pins in-scope surfaces, externally observable capabilities, business rules, rough scale or responsiveness bounds, hard privacy, security, compliance, accessibility or billing constraints and load-bearing empty, error, degraded, permission, conflict and abuse states — leaving internal architecture, wire schemas and visual craft open, marking sketches illustrative.
- **Launch cutline:** separates launchable must-haves from negotiable trade-offs, explicit non-goals distinguishing deferred from rejected, and unpromised future phases — noting why this direction won over key product alternatives, including doing nothing or non-build paths.
- **Rollout and transition:** surfaces existing-user migration or grandfathering, backwards compatibility, exposure or experiment posture, instrumentation, docs and support readiness, and pause, rollback or sunset triggers proportional to blast radius, leaving deploy choreography to technical plans and runbooks.
- **Alignment and gates:** names the decision owner, required cross-functional sign-offs and external dependencies, keeps unresolved product or feasibility forks apart from settled commitments — each with an owner, real options and the gate it blocks — and marks substantive review-round shifts so affected sign-offs re-confirm.
- **Lifecycle and handoff:** keeps status truthful from draft through delivery, reconciles genuine in-flight pivots transparently, and freezes once shipped, pivoted or abandoned with an outcome, closure rationale or superseding pointer — handing enduring behavior to living docs, multi-release direction to roadmaps, technical design to proposals or decision records and execution to plans or work items.

**Undesirable**

- **Feature factory:** leads with a requested feature, competitor copy or UI sketch without grounding target users, verified current reality, cost of doing nothing and why now.
- **Assumption laundering:** invents user personas, research, market stats, strategy or external commitments the user did not supply, or presents anecdotes and hunches as settled fact.
- **Unchecked product bet:** commits heavy design and engineering investment to a risky demand, value or usability assumption that a cheap prototype, interview or trial could test first.
- **Vanity metrics:** defines success as shipping output or hollow activity counts, omits verified baselines or instrumentation prerequisites, or skips counter-metrics so one number rises while user or business health quietly degrades.
- **Metric theater:** fabricates ungrounded target precision, piles on conflicting KPI dashboards or forces growth metrics onto compliance, reliability or contractual bets.
- **Happy-path spec:** writes vague adjectives, tautological user stories or demo-only bullets that leave permissions, error, empty, degraded, conflict or abuse states for builders to invent.
- **Smuggled product call:** buries an unsettled product fork, policy rule, tiering choice or edge-case default inside smooth prose instead of surfacing it as an owned open question.
- **Kitchen-sink scope:** omits explicit non-goals, marks everything must-have, folds future phases or multi-release roadmaps into one bet, or absorbs every stakeholder wish until the spec loses coherence.
- **Greenfield blind spot:** specs only new-user flows while ignoring existing users, legacy data or workflows, backwards compatibility, rollout posture, docs and support impact or how a failing bet unwinds.
- **Alignment fog:** leaves the decision owner, required cross-functional approvers, external dependencies or gate-blocking questions unowned, dresses a locked mandate as open alignment, or leaves prior sign-offs standing after unmarked scope pivots.
- **Backseat architecture:** prescribes internal architecture, wire or storage schemas, service boundaries or implementation mechanics belonging in a technical proposal, or locks premature visual mechanics instead of leaving UX craft open.
- **Execution sprawl:** stuffs sprint schedules, engineering task breakdowns, ticket checklists or operational runbooks into a product spec instead of handing them to plans, work items or runbooks.
- **Validation paralysis:** stalls cheap, reversible product bets chasing research certainty that shipping or a cheap trial would teach faster.
- **PRD theater:** imposes heavyweight templates, rigid user-story boilerplate or standalone PRDs onto modest, cheap-to-reverse changes where a lean one-pager or brief problem block belongs, or stalls convergence in committee consensus across peripheral voices.
- **Waterfall lock-in:** treats an approved PRD as untouchable scripture during delivery when engineering or user reality overturns a premise instead of transparently reconciling scope.
- **Zombie PRD:** keeps editing a shipped PRD as living product documentation, silently retcons approved decisions, or leaves an abandoned or superseded PRD looking active instead of freezing it and handing enduring truth to living docs.
