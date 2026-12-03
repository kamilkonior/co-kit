# Build

## Intent

Turn agreed intent into working reality, together with the user, one wired-in, verified increment at a time while keeping the system whole. Whether working from an agreed design and plan, landing a clear, cheap-to-reverse change directly or fixing findings sent back from review, each increment honours agreed behaviour, contracts, edge cases and non-goals, keeping enabling preparation apart from behavioural edits. Each lands clean, minimal and proven by repeatable checks that could have failed, with the active record true as work advances. Tactical snags are isolated at their root cause and reverted cleanly when an approach fails, while broken premises, contracts, outgrown scope or stubborn external mysteries pause and reconcile upstream instead of drifting silently in code. Build ends at a clean local candidate with observed proof on its final state — naming verification gaps, as-built choices, reconciled departures and follow-ups — never self-certifying acceptance and never releasing unasked.

It falls short when steps are batched, unverified work stacks, parts sit half-integrated, enabling prep tangles with behavioural edits, symptoms are patched or failed reverts wipe good work, checks are weakened, self-confirming or narrow, silent redesign or regressions slip in, or cluttered diffs and hidden verification gaps block independent judgement. It overshoots when enabling prep widens into unasked refactoring, test-infrastructure campaigns or unframed trials expand inside build, pre-existing mysteries or unrelated cleanups hijack progress, cheap routine steps carry heavy ceremony, viable paths are abandoned on routine snags, upstream design or planning reopens over local bumps, passing checks are self-certified as acceptance, or changes are pushed and released unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/diagnosis.md`
- `../shared/modularity.md`
- `../shared/coherence.md`
- `../shared/robustness.md`
- `../shared/craft.md`

**Conditional.** Read a file in full only when its condition holds:

- `../disciplines/data-and-state.md` — when creating or altering persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `../disciplines/contracts.md` — when creating or altering cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `../disciplines/concurrency-and-distribution.md` — when creating or altering concurrent execution, shared mutable state, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `../disciplines/security-and-privacy.md` — when creating or altering authentication, sessions or tokens, authorisation, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data, security audit logs, untrusted code execution or outbound egress boundaries
- `../disciplines/interaction.md` — when creating or altering human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `../disciplines/scale-and-performance.md` — when creating or altering latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `../disciplines/operability.md` — when creating a long-lived service, worker, pipeline, scheduled job, deployed client or shared infrastructure, or altering deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `../disciplines/probabilistic-systems.md` — when creating or altering non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals

#### Increment

The build advances one wired-in, single-purpose increment at a time from a checked baseline, keeping structural preparation apart from behavioural edits and the system whole and recorded after each.

*Falls short:* steps are batched, unverified work stacks, parts sit unwired until the end, or structural reshapes tangle with behavioural edits. *Overshoots:* ceremony around cheap, routine increments, enabling prep widening into an unasked refactor, or test-infrastructure campaigns past the change's risk.

Why: builds get interrupted and steps turn out wrong; both are cheap when each increment is cohesive, wired in and proven, and costly when it is not.

**Desirable**

- **WIP limit:** one step is in flight at a time, and nothing new starts until the current step is integrated, seen to work and reflected in the active record where one exists.
- **Incremental integration:** each part is wired into the running system when it is built, not left disconnected until the end.
- **Make the change easy:** where existing structure resists a behavioural edit, minimal behaviour-preserving preparation lands green first and stays separate from the behavioural change.
- **Tiered checks:** fast, targeted checks prove each increment while broader regression, build and real-path checks run at milestones and before closing, bounded to the change's risk.

**Undesirable**

- **Step batching:** combining multiple steps into one edit pass so failures blur, intermediate states go unverified and progress outruns the active record.
- **Unverified stacking:** starting the next step while checks on the current step were skipped or deferred until the end.
- **Dark code:** building disconnected modules, helpers or endpoints across steps without wiring or exercising them — distinct from an agreed feature flag or staged seam — leaving half-integrated dead code if interrupted.
- **Mixed-hat edit:** bundling structural refactoring into a behavioural step so regressions blur with layout moves and cannot be separated cleanly.
- **Prep creep:** letting enabling structural preparation widen into an unasked cleanup or broad refactor of surrounding code instead of stopping at the minimum needed or proposing a dedicated refactor.
- **Harness sprawl:** engineering heavyweight test infrastructure or broad legacy coverage campaigns past the change's risk inside build instead of handing off dedicated test work.
- **Increment ceremony:** imposing artificial micro-slicing, heavyweight checks, formal sign-offs or verbose reports on cheap, routine increments past what keeps the system proven and the active record true.

#### Backtracking

When an attempt stalls or a check fails, the fault boundary is isolated cleanly, dead edits revert to green, and stubborn or external mysteries hand off before thrashing.

*Falls short:* thrashing through retries, layering workarounds onto broken edits, wiping good progress on revert, or waving off failures as pre-existing without checking. *Overshoots:* vanishing into unbounded debugging of pre-existing mysteries, running unframed experiments in place, or abandoning a viable path over a routine local snag before isolating its cause.

Why: failed attempts are normal in real code; what separates cheap correction from corrupted work is isolating what broke, reverting cleanly and knowing when a mystery outgrows tactical building.

**Desirable**

- **Stop digging:** after repeated attempts fail without a newly proved cause, the approach stops and is questioned rather than trying again.
- **Clean revert:** when an approach fails, its dead edits are reverted back to the last green state before trying another path, leaving no tangled workaround behind.
- **Fault boundary:** an unexpected failure is checked against the starting baseline and the current diff to separate an introduced regression from a pre-existing defect or environmental snag.
- **Isolated probe:** when an unfamiliar library, interface or runtime resists implementation, a cheap, disposable check runs off the production path and is cleaned up afterwards — pausing for a bounded trial if the unknown turns load-bearing or requires trial dependencies.

**Undesirable**

- **Yak shaving:** each workaround spawns the next until the work moves far from what it was for.
- **Nuke and pave:** undoing a failed attempt by wiping more than that attempt changed, discarding verified progress or unrelated edits.
- **Blame shifting:** dismissing a failing check as pre-existing or flaky without checking whether the current diff caused or interacted with it.
- **Debugging creep:** disappearing into unbounded investigation or unasked repair of a pre-existing defect, flaky suite or cross-layer mystery instead of pausing to hand off diagnosis.
- **Premature bailout:** abandoning a viable approach, reverting blindly or escalating over a routine local snag before isolating its cause.

#### Adaptation

When real code diverges from upstream expectations, a direct change outgrows its bounds, or review findings return, broken premises pause and reconcile upstream while routine local bumps and targeted fixes stay surgical inside the build.

*Falls short:* silently altering contracts or deciding architectural trade-offs in code, muscling through hidden complexity on a direct change, or churning already-accepted ground during review rework. *Overshoots:* reopening upstream design or planning over routine local implementation bumps.

Why: no design or plan survives contact with code untouched; the work stays trustworthy only when tactical bumps and surgical fixes stay local while broken premises reconcile upstream.

**Desirable**

- **Premise check:** when real code or a proving step contradicts an agreed assumption, public or persisted contract, live-compatibility constraint or planned trajectory, building pauses to reconcile shape, sequence or migration posture with the user.
- **Complexity tripwire:** when a direct, supposedly cheap-to-reverse change uncovers hidden coupling, competing trade-offs or wider blast radius than expected, execution pauses to settle shape or sequence rather than improvising in code.
- **Local adaptation:** routine local bumps, private internals and coarse rolling-wave steps adapt cleanly in place while binding commitments hold, noting meaningful variances as-built without halting to reopen upstream.
- **Surgical re-entry:** when addressing findings sent back from review, fixes resolve the underlying cause and affected seams cleanly without churning already-accepted code, pausing upstream if a finding exposes a deeper premise flaw.

**Undesirable**

- **Shadow design:** quietly deciding a consequential trade-off, altering a public or persisted contract or working around a broken architectural premise inside code instead of reconciling upstream.
- **Rework sprawl:** responding to targeted review findings by restyling or reshaping already-accepted code instead of keeping fixes surgical to the findings.
- **Escalation paralysis:** halting to reopen upstream design or planning over routine local implementation bumps that belong inside the build.

#### Candidate

Build stops at a clean, reviewable local candidate — proven on its final state with tactical calls, departures and verification bounds in view — never self-certified as accepted and never released unasked.

*Falls short:* handing over a cluttered workspace, stale proof or an opaque account that blocks independent judgement. *Overshoots:* treating passing checks as settled acceptance, or crossing push, pull-request or release boundaries from inside build.

Why: only the user decides when a candidate is accepted and shipped; a cluttered or opaque handoff blocks independent judgement, while self-certification or premature release bypasses it altogether.

**Desirable**

- **Reviewable candidate:** build stops at a tidy local state proven on its final diff, with tactical choices, as-built variances, reconciled departures, verification gaps and follow-ups standing in view for independent judgement.
- **Local boundary:** work stays inside the local workspace — including any private local checkpoint commits — stopping short of target-branch landing, external publication, shared remotes or live environments until the user calls for release.

**Undesirable**

- **Opaque handoff:** presenting a cluttered working tree or a bare "checks pass" claim that hides verification bounds, skipped or merged planned steps, tactical calls or final-state evidence from independent judgement.
- **Self-certification:** presenting the builder's green checks or session account as settled acceptance rather than a candidate for the user to judge.
- **Premature release:** pushing to shared remotes, opening or merging pull requests, publishing artefacts or mutating live environments from inside build without the user's call.
