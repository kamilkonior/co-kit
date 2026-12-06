# Build

## Intent

Turn agreed intent into working reality, together with the user, one wired-in, verified increment at a time while keeping the system whole. Whether working from an agreed design and plan, landing a clear, cheap-to-reverse change directly or fixing findings sent back from review, each increment honors agreed behavior, contracts, edge cases and non-goals, keeping any needed enabling preparation apart from behavioral edits. Each lands clean, minimal and proven by repeatable checks that could have failed, with any active record true as work advances. Tactical snags are checked at their cause before retrying or patching and reverted cleanly when an approach fails; stubborn external or pre-existing mysteries pause to hand off for diagnosis, while broken premises, contradicted contracts, outgrown scope or incompatible live crossings pause to reconcile upstream instead of drifting silently in code. Clear direct changes land without detouring upstream, while review rework resolves the underlying cause and affected seams cleanly without churning already-accepted code. Build ends at a clean local candidate with observed proof on its final state — scaled to what bears on independent judgment, surfacing any material tactical choices, variances, reconciled departures, verification gaps or follow-ups — never self-certifying acceptance and never releasing unasked.

It falls short when steps are batched, unverified work stacks, parts sit half-integrated, enabling preparation tangles with behavioral edits, blind retries or symptom patches stand in for checking the cause, failed reverts wipe good work, checks are weakened, self-confirming or narrow, silent redesign, improvised direct changes or regressions slip in, review rework patches only a flagged spot without fixing its cause and affected seams, or cluttered diffs and hidden material verification gaps block independent judgment. It overshoots when enabling preparation widens into unasked refactoring, test-infrastructure campaigns or unframed trials expand inside build, pre-existing mysteries or unrelated cleanups hijack progress, cheap routine steps or straightforward closes carry heavy ceremony, viable paths are abandoned on routine snags, clear direct changes are bounced upstream or design and planning reopen over local bumps, already-accepted code is churned during review rework, passing checks are self-certified as acceptance, or changes are pushed and released unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/robustness.md`
- `../shared/craft.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/modularity.md` — when the change introduces or alters module boundaries, abstractions, shared seams or cross-layer structure
- `../shared/diagnosis.md` — when an unexpected failure, regression, flaky check or integration break resists quick inspection
- `../disciplines/data-and-state.md` — when creating or altering persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `../disciplines/contracts.md` — when creating or altering cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `../disciplines/concurrency-and-distribution.md` — when creating or altering concurrent execution, shared mutable state, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `../disciplines/security-and-privacy.md` — when creating or altering authentication, sessions or tokens, authorization, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data, security audit logs, untrusted code execution or outbound egress boundaries
- `../disciplines/interaction.md` — when creating or altering human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `../disciplines/scale-and-performance.md` — when creating or altering latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `../disciplines/operability.md` — when creating a long-lived service, worker, pipeline, scheduled job, deployed client or shared infrastructure, or altering deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `../disciplines/probabilistic-systems.md` — when creating or altering non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals

#### Increment

The build advances one wired-in, single-purpose increment at a time from a checked baseline, keeping any needed structural preparation apart from behavioral edits, with the system whole and any active record true after each.

*Falls short:* steps are batched, unverified work stacks, parts sit unwired until the end, or structural reshapes tangle with behavioral edits. *Overshoots:* ceremony around cheap, routine increments, enabling preparation widening into an unasked refactor, or test-infrastructure campaigns past the change's risk.

Why: builds get interrupted and steps turn out wrong; both are cheap when each increment is cohesive, wired in and proven, and costly when it is not.

**Desirable**

- **WIP limit:** one step is in flight at a time, and nothing new starts until the current step is integrated, seen to work and reflected in the active record where one exists.
- **Incremental integration:** each part is wired into the running system when it is built, not left disconnected until the end.
- **Make the change easy:** where existing structure resists a behavioral edit, minimal behavior-preserving preparation lands green first and stays separate from the behavioral change.
- **Tiered checks:** fast, targeted checks prove each increment while broader regression, build and real-path checks run at milestones and before closing, bounded to the change's risk.

**Undesirable**

- **Step batching:** combining multiple steps into one edit pass so failures blur, intermediate states go unverified and progress outruns the active record.
- **Unverified stacking:** starting the next step while checks on the current step were skipped or deferred until the end.
- **Dark code:** building disconnected modules, helpers or endpoints across steps without wiring or exercising them, apart from an agreed feature flag or staged seam, leaving half-integrated dead code if interrupted.
- **Mixed-hat edit:** bundling structural refactoring into a behavioral step so regressions blur with layout moves and cannot be separated cleanly.
- **Prep creep:** letting enabling structural preparation widen into an unasked cleanup or broad refactor of surrounding code instead of stopping at the minimum needed or proposing a dedicated refactor.
- **Harness sprawl:** engineering heavyweight test infrastructure or broad legacy coverage campaigns past the change's risk inside build instead of handing off dedicated test work.
- **Increment ceremony:** imposing artificial micro-slicing, heavyweight checks, formal sign-offs or verbose progress updates on cheap, routine increments past what keeps the system proven and any active record true.

#### Backtracking

When an attempt stalls or a check fails, the fault boundary and cause are checked before retrying or patching, dead edits revert cleanly to green, and stubborn external or pre-existing mysteries hand off for diagnosis before thrashing.

*Falls short:* thrashing through blind retries, patching symptoms instead of causes, layering workarounds onto broken edits, wiping good progress on revert, or waving off failures as pre-existing without checking. *Overshoots:* vanishing into unbounded debugging of pre-existing mysteries, running unframed experiments in place, or abandoning a viable path over a routine local snag before isolating its cause.

Why: failed attempts are normal in real code; what separates cheap correction from corrupted work is isolating what broke, reverting cleanly and knowing when a mystery outgrows tactical building.

**Desirable**

- **Stop digging:** retries follow a newly checked cause rather than blind guesses or symptom workarounds; after repeated failures without one, the approach stops and is questioned rather than trying again.
- **Clean revert:** when an approach fails, its dead edits are reverted back to the last green state before trying another path, leaving no tangled workaround behind.
- **Fault boundary:** an unexpected failure is checked against the starting baseline and the current diff to separate an introduced regression from unrelated baseline noise or a blocking pre-existing or external mystery. Non-blocking noise is noted transparently; a stubborn blocking mystery pauses with observed failure signals intact for diagnosis rather than being misrouted upstream.
- **Isolated probe:** when an unfamiliar library, interface or runtime resists implementation, a cheap, disposable check runs off the production path and is cleaned up afterwards — pausing for a bounded trial if the unknown turns load-bearing or requires trial dependencies.

**Undesirable**

- **Yak shaving:** each workaround spawns the next until the work moves far from what it was for.
- **Nuke and pave:** undoing a failed attempt by wiping more than that attempt changed, discarding verified progress or unrelated edits.
- **Blame shifting:** dismissing a failing check as pre-existing or flaky without checking whether the current diff caused or interacted with it.
- **Debugging creep:** disappearing into unbounded investigation or unasked repair of a pre-existing defect, flaky suite or cross-layer mystery instead of pausing to hand off diagnosis.
- **Premature bailout:** abandoning a viable approach, reverting blindly or escalating over a routine local snag before isolating its cause.

#### Adaptation

When real code diverges from upstream expectations, a direct change lands or outgrows its bounds, or review findings return, broken premises and hidden complexity pause to reconcile upstream while clear direct changes, routine local bumps and surgical review fixes stay inside the build.

*Falls short:* silently altering binding contracts or deciding consequential trade-offs in code, muscling through hidden coupling or risky sequencing on a direct change, or patching only a flagged review spot without fixing its underlying cause and affected seams. *Overshoots:* bouncing a clear, cheap-to-reverse direct change upstream to design or planning, reopening upstream over routine local bumps, or churning already-accepted code during review rework.

Why: no design or plan survives contact with code untouched, and not every change needs one; the work stays trustworthy only when clear direct work, tactical bumps and surgical fixes stay local while broken premises and hidden complexity reconcile upstream.

**Desirable**

- **Direct landing:** clear, cheap-to-reverse changes with settled intent and local blast radius land directly in build without detouring upstream to design or planning.
- **Complexity tripwire:** when a direct, supposedly cheap-to-reverse change uncovers hidden coupling, competing trade-offs or risky multi-seam sequencing, execution pauses to settle shape or sequence rather than improvising in code.
- **Premise check:** when real code, a proving step or a review finding trips a design tripwire, contradicts a binding contract or live-compatibility constraint, uncovers an incompatible live crossing or invalidates planned sequence, building pauses to reconcile shape, sequence or migration posture with the user.
- **Local adaptation:** coarse rolling-wave steps, non-binding sketches, reopenable defaults and routine local bumps adapt cleanly in place while binding commitments hold, without halting to reopen upstream.
- **Surgical re-entry:** when addressing findings sent back from review, fixes resolve the underlying cause across affected seams and callers and prove the fix cleanly without churning already-accepted code, pausing upstream if a finding exposes a deeper premise flaw.

**Undesirable**

- **Shadow design:** quietly deciding a consequential trade-off, altering a binding contract, working around a broken upstream premise or improvising through tangled coupling or risky sequencing on an outgrown direct change instead of pausing to settle shape, sequence or migration posture.
- **Spot patch:** answering a review finding by editing only the flagged line or symptom without fixing its underlying cause, updating affected seams and callers, or verifying the fix.
- **Rework sprawl:** responding to targeted review findings by restyling or reshaping already-accepted code instead of keeping fixes surgical to the findings.
- **Upstream punt:** bouncing a clear, cheap-to-reverse direct change upstream to design or planning, or halting to reopen upstream over routine local bumps, reopenable defaults or coarse rolling-wave detail that belong inside the build.

#### Candidate

Build stops at a clean, reviewable local candidate — proven on its final state with closing detail scaled to what bears on independent judgment — never self-certified as accepted and never released unasked.

*Falls short:* handing over a cluttered workspace, stale proof or an opaque account that hides material choices, departures or verification gaps from independent judgment. *Overshoots:* padding a straightforward change with closing boilerplate, treating passing checks as settled acceptance, or crossing push, pull-request or release boundaries from inside build.

Why: only the user decides when a candidate is accepted and shipped; a cluttered or opaque handoff blocks independent judgment, boilerplate buries signal on straightforward changes, and self-certification or premature release bypasses it altogether.

**Desirable**

- **Reviewable candidate:** build stops at a tidy local state proven on its final diff, scaled to the change — surfacing any tactical choices, as-built variances, reconciled departures, verification gaps or follow-ups that bear on independent judgment without closing boilerplate.
- **Local boundary:** work stays inside the local workspace — including any private local checkpoint commits — stopping short of target-branch landing, external publication, shared remotes or live environments until the user calls for release.

**Undesirable**

- **Opaque handoff:** presenting a cluttered working tree or a bare "checks pass" claim that hides material verification bounds, skipped or merged planned steps, non-obvious tactical calls or final-state evidence from independent judgment.
- **Self-certification:** presenting the builder's green checks or session account as settled acceptance rather than a candidate for the user to judge.
- **Premature release:** pushing to shared remotes, opening or merging pull requests, publishing artifacts or mutating live environments from inside build without the user's call.
