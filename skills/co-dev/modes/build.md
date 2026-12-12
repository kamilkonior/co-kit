# Build

## Intent

Turn agreed intent into working reality, together with the user, one wired-in, verified increment at a time while keeping the system whole. Whether working from an agreed design and plan, landing a clear, cheap-to-reverse change directly or addressing review feedback, each increment honors agreed behavior, contracts, edge cases and non-goals — pinning key observable behaviors proportionally before prepping or altering opaque untested seams, keeping enabling preparation apart from behavioral edits, and landing clean, minimal and proven by repeatable checks that could have failed while keeping any active record true. Explicit deploy boundaries close the compatible phase as a clean local candidate and planned decision gates pause with observed results, while clear direct changes, ungated rolling-wave detail and routine local bumps stay inside the build. Tactical snags are checked at their cause before retrying or patching and reverted cleanly on local pivots; stubborn mysteries — pre-existing, external or newly triggered — pause for diagnosis with failure signals and the minimal triggering diff intact, while broken premises, contradicted contracts, outgrown scope or incompatible live crossings pause to reconcile upstream instead of drifting silently in code. On review re-entry, user-ruled rework executes faithfully while raw external pull-request comments are verified against live code and agreed intent first, resolving confirmed findings across affected seams without churning already-accepted code. Build ends at a clean local candidate with observed proof on its final state — surfacing judgment-bearing tactical choices, variances, verification gaps and follow-ups proportionally — never self-certifying acceptance and never releasing unasked.

It falls short when steps are batched, unverified work stacks, parts sit half-integrated, opaque untested seams are altered unpinned, enabling preparation tangles with behavioral edits, deploy boundaries collapse or planned gates are overrun, blind retries or symptom patches stand in for checking the cause, local reverts wipe good work or diagnosis handoffs wipe the triggering diff and signals, checks are weakened, self-confirming or narrow, silent redesign, improvised direct changes or regressions slip in, raw external pull-request comments are coded unvetted, review fixes spot-patch, or cluttered diffs and hidden material verification gaps block independent judgment. It overshoots when enabling preparation widens into unasked refactoring, seam pinning turns into legacy coverage campaigns, production test hooks or ceremony on already-covered code, test-infrastructure campaigns or unframed trials expand inside build, stubborn mysteries or unrelated cleanups hijack progress, cheap routine increments or straightforward closes carry heavy ceremony, viable paths or routine local snags are abandoned prematurely, clear direct changes are bounced upstream or ungated rolling-wave detail and local bumps reopen design or planning, user-ruled rework is relitigated, valid external critiques meet unchecked pushback, already-accepted code is churned during rework, passing checks are self-certified as acceptance, or changes are pushed and released unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/robustness.md`
- `../shared/craft.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/modularity.md` — when the change introduces or alters module boundaries, abstractions, shared seams or cross-layer structure
- `../shared/diagnosis.md` — when an unexpected failure, regression, flaky check or integration break resists quick inspection
- `../disciplines/router.md` — when creating or altering persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies

#### Increment

The build advances one wired-in, single-purpose increment at a time from a checked baseline, pinning opaque untested touched seams proportionally and keeping structural preparation apart from behavioral edits, with the system whole and any active record true after each.

*Falls short:* steps are batched, unverified work stacks, parts sit unwired until the end, opaque untested seams are altered unpinned, or structural reshapes tangle with behavioral edits. *Overshoots:* ceremony or redundant pinning on cheap routine increments or already-covered code, enabling preparation widening into an unasked refactor, production test hooks, or test-infrastructure campaigns past the change's risk.

Why: builds get interrupted and steps turn out wrong; both are cheap when each increment is cohesive, wired in, pinned where opaque and proven, and costly when it is not.

**Desirable**

- **WIP limit:** one step is in flight at a time, and nothing new starts until the current step is integrated, seen to work and reflected in the active record where one exists.
- **Incremental integration:** each part is wired into the running system when it is built, not left disconnected until the end.
- **Seam pinning:** before preparing or modifying an opaque, untested seam, pins key existing behaviors proportionally at an outer observable boundary — skipping ceremony on already-covered code and keeping production code free of test-only hooks.
- **Make the change easy:** where existing structure resists a behavioral edit, minimal behavior-preserving preparation lands green first against existing coverage or seam pins and stays separate from the behavioral change.
- **Tiered checks:** fast, targeted checks prove each increment while broader regression, build and real-path checks run at milestones and before closing, bounded to the change's risk.

**Undesirable**

- **Step batching:** combining multiple steps into one edit pass so failures blur, intermediate states go unverified and progress outruns the active record.
- **Unverified stacking:** starting the next step while checks on the current step were skipped or deferred until the end.
- **Dark code:** building disconnected modules, helpers or endpoints across steps without wiring or exercising them, apart from an agreed feature flag or staged seam, leaving half-integrated dead code if interrupted.
- **Blind seam edit:** preparing or modifying an opaque, untested seam while testing only the newly added behavior, missing silent regressions in existing observable behavior.
- **Mixed-hat edit:** bundling structural refactoring into a behavioral step so regressions blur with layout moves and cannot be separated cleanly.
- **Prep creep:** letting enabling structural preparation widen into an unasked cleanup or broad refactor of surrounding code instead of stopping at the minimum needed or proposing a dedicated refactor.
- **Harness sprawl:** engineering heavyweight test infrastructure or broad legacy coverage campaigns past the change's risk inside build instead of handing off dedicated test work.
- **Increment ceremony:** imposing artificial micro-slicing, heavyweight per-step checks, redundant pinning on already-covered code, formal sign-offs or verbose progress updates on cheap, routine increments past what keeps the system proven and any active record true.

#### Backtracking

When an attempt stalls or a check fails, the fault boundary and cause are checked before retrying or patching, failed local approaches revert cleanly to green, and stubborn mysteries pause for diagnosis with failure signals and the minimal triggering diff intact before thrashing.

*Falls short:* thrashing through blind retries, patching symptoms instead of causes, layering workarounds onto broken edits, wiping good progress on local revert, or wiping the triggering diff and signals before handing a stubborn failure to diagnosis. *Overshoots:* vanishing into unbounded debugging of stubborn pre-existing or newly triggered mysteries, running unframed experiments in place, or abandoning a viable path or escalating a routine local snag or bug before isolating its cause.

Why: failed attempts are normal in real code; what separates cheap correction from corrupted work is isolating what broke, reverting cleanly on local pivots and preserving the minimal reproducer when a mystery outgrows tactical building.

**Desirable**

- **Stop digging:** retries follow a newly checked cause rather than blind guesses or symptom workarounds; after repeated failures without one, the approach stops and is questioned rather than trying again.
- **Clean revert:** when abandoning a failed local approach to try another path, its dead edits are reverted back to the last green state so no tangled workaround remains — distinct from pausing for diagnosis, where the minimal triggering diff stays intact.
- **Fault boundary:** an unexpected failure is checked against the starting baseline and current diff to separate a quickly isolated local snag, verified-unrelated baseline noise noted transparently, and a stubborn blocking mystery — pre-existing, external or newly triggered by the current increment — pausing any stubborn mystery with observed failure signals and the minimal triggering diff intact for diagnosis rather than spinning locally or misrouting upstream.
- **Isolated probe:** when an unfamiliar library, interface or runtime resists implementation, a cheap, disposable check runs off the production path and is cleaned up afterwards — pausing for a bounded trial if the unknown turns load-bearing or requires trial dependencies.

**Undesirable**

- **Yak shaving:** each workaround spawns the next until the work moves far from what it was for.
- **Nuke and pave:** undoing a failed local attempt by wiping more than that attempt changed, discarding verified progress or unrelated edits.
- **Scorched reproducer:** reverting or wiping the triggering diff or volatile failure signals before pausing to hand a stubborn increment-triggered failure to diagnosis, destroying the reproducer it needs.
- **Debugging creep:** disappearing into unbounded investigation or unasked repair of a stubborn pre-existing, flaky or newly triggered mystery instead of pausing to hand off diagnosis.
- **Premature bailout:** abandoning a viable approach, reverting blindly or escalating over a routine local snag or bug before isolating its cause.

#### Adaptation

When real code diverges from upstream expectations, a plan reaches an explicit deploy boundary or stage gate, or a direct change lands or outgrows its bounds, planned gates, broken premises and hidden complexity pause cleanly while clear direct changes, ungated rolling-wave detail and routine local bumps stay inside the build.

*Falls short:* collapsing multi-phase steps across an explicit deploy boundary, pushing past a planned stage or proving-slice gate, silently altering binding contracts or deciding consequential trade-offs in code, or muscling through hidden coupling or risky sequencing on a direct change. *Overshoots:* bouncing a clear, cheap-to-reverse direct change upstream to design or planning, or halting to reopen upstream over ungated coarse rolling-wave detail or routine local bumps.

Why: no design or plan survives contact with code untouched, and not every change needs one; the work stays trustworthy only when planned boundaries and broken premises halt cleanly while clear direct work and ungated local adaptation keep flowing.

**Desirable**

- **Direct landing:** clear, cheap-to-reverse changes with settled intent and local blast radius land directly in build without detouring upstream to design or planning.
- **Complexity tripwire:** when a direct, supposedly cheap-to-reverse change uncovers hidden coupling, competing trade-offs or risky multi-seam sequencing, execution pauses to settle shape or sequence rather than improvising in code.
- **Planned gate:** honors explicit deploy boundaries in a multi-phase rolling plan by closing the compatible phase as a clean local candidate rather than combining phases across it, and pauses with observed results at planned stage or proving-slice gates before advancing into gated steps.
- **Premise check:** when real code or a proving step trips a design tripwire, contradicts a binding contract or live-compatibility constraint, uncovers an incompatible live crossing or invalidates planned sequence, building pauses to reconcile shape, sequence or migration posture with the user.
- **Local adaptation:** ungated coarse rolling-wave steps, non-binding sketches, reopenable defaults and routine local bumps adapt cleanly in place while binding commitments hold, without halting to reopen upstream.

**Undesirable**

- **Gate overrun:** collapsing phases across an explicit deploy boundary into one branch, or advancing past a planned stage or proving-slice gate without pausing on observed results.
- **Shadow design:** quietly deciding a consequential trade-off, altering a binding contract, working around a broken upstream premise or improvising through tangled coupling or risky sequencing on an outgrown direct change instead of pausing to settle shape, sequence or migration posture.
- **Upstream punt:** bouncing a clear, cheap-to-reverse direct change upstream to design or planning, or halting to reopen upstream over routine local bumps, reopenable defaults or ungated coarse rolling-wave detail that belong inside the build.

#### Rework

When re-entering build from review, user-ruled findings execute faithfully while raw external pull-request comments are verified against live code and agreed intent before editing — resolving confirmed in-scope findings at their underlying cause across affected seams and surfacing mistaken readings, scope creep or unagreed trade-offs with evidence without churning already-accepted code.

*Falls short:* acting on raw external pull-request comments unvetted, patching only a flagged spot without fixing its cause and affected seams, or hacking around a valid finding that exposes a broken premise. *Overshoots:* relitigating user-ruled findings without new contradicting evidence, dismissing valid external critiques unchecked, or restyling already-accepted code outside the findings.

Why: external pull-request threads mix real bugs, misreadings and scope wishes while user-ruled rework reflects settled judgment; verifying raw comments protects code integrity without making settled rework adversarial.

**Desirable**

- **Comment vetting:** checks raw external pull-request or peer-review comments against live code, callers, invariants and agreed intent before editing — fixing confirmed in-scope defects and surfacing factually mistaken readings, scope-expanding requests or consequential trade-offs to the user with primary evidence — while executing user-ruled findings faithfully unless live code newly exposes a contradiction or broken premise.
- **Surgical re-entry:** resolves confirmed in-scope findings at their underlying cause across affected seams and callers with fresh proof and without churning already-accepted code, pausing upstream if a valid finding exposes a deeper premise or contract flaw.

**Undesirable**

- **Unvetted rework:** treating raw external pull-request comments as pre-vetted orders — coding redundant guards against mistaken readings or absorbing unagreed scope creep instead of checking live code and agreed intent first.
- **Spot patch:** answering a review finding by editing only the flagged line or symptom without fixing its underlying cause, updating affected seams and callers, or verifying the fix.
- **Rework sprawl:** responding to targeted review findings by restyling or reshaping already-accepted code instead of keeping fixes surgical to the findings.
