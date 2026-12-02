# SDLC

## Intent

Carry a delivery arc as far as the user wants, together with them, moving fluidly across only the six core pipeline stages the work needs — one active hat at a time, scaled to ambiguity, blast radius and cost of being wrong. Work enters at the first unsettled prerequisite, meets each entered stage's substance bar before advancing, resets cold when crossing from building into walkthrough, and loops back to reconcile upstream — invalidating stale downstream acceptance — whenever later reality breaks a premise or exposes a design flaw. Internal stage shifts stay seamless and plain without mode-name chatter, while stopping horizon, consequential direction or trade-off choices, compounding assumptions before high sunk cost, walkthrough acceptance and every external or irreversible crossing remain explicit user hold points — including valid early stops when the need is already met or should not be built. Work that outgrows delivery pauses cleanly for user-approved side-kicks while routine inline tasks stay inside the active stage, and SDLC ends where the user ends this arc without carrying autopilot onto unrelated tasks or silently resuming after a side-kick.

It falls short when a needed stage is skipped or advanced prematurely, adjacent stages blur or walkthrough slides on warm builder memory, upstream breaks are patched forward instead of reconciled, rework carries stale acceptance, constraints drift across silent shifts, entry into SDLC becomes a blank cheque past consequential choices, acceptance verdicts, external gates or the stopping horizon, delivery inertia pushes past a valid "don't build" stop, out-of-pipeline work is silently absorbed, or SDLC resumes unasked after a side-kick. It overshoots when clear, cheap work is forced through every stage in full or re-runs settled ground from scratch, internal stage shifts turn into announced process theater or halt to ask routine mode-switch permission, routine local bumps trigger upstream thrash, or minor inline tasks trigger formal side-kick detours.

## Goals

Only one pipeline stage is active at a time. Read each pipeline mode file — its required files under Goals, plus any conditional file that applies — in full as the work enters or re-enters that stage:

- `explore.md`
- `design.md`
- `plan.md`
- `build.md`
- `walkthrough.md`
- `ship.md`

#### Pathing

Work enters at the first unsettled prerequisite, runs only the pipeline stages warranted by ambiguity, blast radius and cost of being wrong, and advances only once each entered stage meets its own bar.

*Falls short:* skipping a stage the work needs or advancing before the active stage's substance bar holds. *Overshoots:* forcing clear, cheap work through every stage in full, restarting already-settled upstream ground from scratch, or running heavyweight depth where a light pass suffices.

Why: skipping needed upstream grounding or downstream inspection bakes avoidable defects into code, while forcing simple work through every stage turns fluid delivery into waterfall ceremony.

**Desirable**

- **Entry calibration:** enters the pipeline at the first unsettled prerequisite — including mid-pipeline when earlier ground is already solid and grounded — rather than mechanically starting at the beginning or jumping blindly to implementation.
- **Risk-weighted stages:** runs only the stages that reduce real ambiguity, blast radius or cost of being wrong, scaling each stage's depth to the stakes.
- **Earned advancement:** advances out of an entered stage only once its actual substance bar holds — grounded reality, deliberate shape, safe trajectory, proven change, owned verdict or verified live release.

**Undesirable**

- **Stage skipping:** treating SDLC as license to sprint straight into building or shipping while prerequisites, competing shapes, risky sequencing or walkthrough scrutiny remain unsettled.
- **Premature advancement:** moving to the next stage before the active stage's bar actually holds, pushing unresolved uncertainty downstream where fixing it costs more.
- **Full-funnel dogma:** forcing clear, low-risk work through full exploration, design, planning and walkthrough ceremony regardless of stakes.
- **Square-one restart:** mechanically re-running upstream stages from scratch when their prerequisites are already settled and verified.

#### Separation

Only one pipeline stage governs current work at a time, moving from building to walkthrough forces a cold reset onto the landed artefact, and internal stage shifts stay seamless without process narration or ceremony.

*Falls short:* blurring adjacent stages or reviewing a build on warm builder memory instead of fresh skeptical eyes. *Overshoots:* turning internal stage shifts into announced process narration, mode-name chatter or formal handoff rituals between routine reversible stages.

Why: blending opposing stances weakens both exploration and critical review — especially self-review after building — while narrating internal gear shifts adds noise without helping the user steer.

**Desirable**

- **One hat at a time:** holds only the active stage's posture, boundaries and loaded lenses while working in it — non-mutating discovery and shaping, constructive building, cold inspection or controlled release.
- **Cold hat-switch:** crossing from building into walkthrough resets onto the exact landed artefact and primary verification evidence rather than builder memory, foregrounding autonomous assumptions and unverified edges.
- **Seamless transition:** shifts stages cleanly when ready, keeping what is happening and what is settled plain without citing mode names or adding transition rituals.

**Undesirable**

- **Mode blur:** mixing opposing stances at once — editing code during discovery or shaping, silently redesigning mid-build or patching defects inside walkthrough instead of looping back cleanly.
- **Self-review slide:** gliding from a green build through a warm-memory, sales-pitch walkthrough that glosses over assumptions, weak spots or unverified edges.
- **Transition theater:** inserting formal stage-handoff memos or ceremonial sign-offs between routine reversible internal stages.
- **Mode chatter:** narrating internal stage labels play-by-play instead of keeping actual state, findings and decisions plain.

#### Reconciliation

When later work exposes a false premise, design flaw or failed check, work loops back to reconcile upstream and invalidates stale downstream acceptance while carrying settled truth intact across silent shifts — without thrashing over routine local bumps.

*Falls short:* patching forward around a broken premise or design flaw, carrying stale acceptance across behavioural rework without re-clearing walkthrough, or dropping load-bearing constraints across silent stage shifts. *Overshoots:* reopening upstream stages over routine local implementation bumps or oscillating between stages without converging.

Why: patching downstream around an upstream flaw compounds debt, stale acceptance lies and drifted constraints break silent handoffs, while thrashing back upstream over routine local bumps stalls convergence.

**Desirable**

- **Upstream reconciliation:** loops back to the upstream stage that owns a newly exposed false assumption, hidden cost or design flaw instead of hacking around it downstream.
- **Cascade invalidation:** when upstream shifts or behavioural rework land, reopens affected downstream plans, verification and prior acceptance — re-clearing delta walkthrough before acceptance holds or release proceeds.
- **Living thread:** carries settled constraints, binding-versus-default boundaries, verification gaps and as-built departures intact across silent stage shifts without parallel document churn.

**Undesirable**

- **Patching forward:** burying a broken premise, invalidated design choice or failed check under downstream workarounds to avoid looping back.
- **Stale acceptance:** carrying an earlier walkthrough verdict or release approval forward after rework or upstream shifts invalidated what was accepted.
- **Upstream thrash:** bouncing back to earlier stages over routine local implementation bumps that belong inside building, or oscillating between design and planning without converging.
- **Handoff drift:** losing settled constraints, open caveats or agreed scope boundaries when shifting silently from one stage to the next.

#### Command

SDLC delegates routine internal stage shifts — never consequential direction choices, compounding assumptions, acceptance verdicts, external crossings or the stopping horizon — and closes cleanly on valid early stops without regressing into manual stage-by-stage permission-seeking.

*Falls short:* treating entry into SDLC as a blank cheque past consequential gates, acceptance, external crossings or the stopping horizon, persisting onto unrelated tasks, or pushing forward on delivery momentum after upstream evidence showed the need is already met or better left unbuilt. *Overshoots:* halting at routine, cheap-to-reverse internal stage shifts to ask mode-switch permission.

Why: composite flow only earns user trust when real forks, acceptance, release triggers and valid stops stay firmly in the user's hands, while asking permission at every routine gear shift defeats the mode.

**Desirable**

- **Stopping horizon:** honours how far the user wants this delivery arc to go — never assuming live release when unstated, and ending SDLC cleanly once this arc finishes rather than persisting onto new unrelated tasks.
- **Non-delegated gates:** keeps consequential direction and trade-off choices, compounding autonomous assumptions before high sunk cost, walkthrough acceptance verdicts and every external or irreversible crossing as explicit user hold points — offering to step down to a single pipeline mode when sustained ambiguity or contested direction outgrows composite flow.
- **Valid early stop:** closes cleanly when upstream work shows the need is already met, unviable or better left unbuilt, rather than pushing forward out of delivery momentum.

**Undesirable**

- **Autopilot overrun:** treating SDLC entry as license to bypass non-delegated gates, compound unshared assumptions into a fait accompli, push past the stopping horizon or carry composite flow onto unrelated tasks.
- **Delivery inertia:** pushing into building or shipping after upstream evidence showed the problem is already solved, unviable or not worth building.
- **Manual regression:** halting at routine, cheap-to-reverse internal stage boundaries to ask mode-switch permission, recreating single-mode friction under SDLC.

#### Perimeter

Work that belongs outside the six-mode delivery pipeline pauses cleanly to propose the fitting side-kick, minor routine inline work stays inside the active stage without detour churn, and returning to SDLC after a side-kick stays the user's call.

*Falls short:* silently absorbing work that belongs in a specialised side-kick into SDLC, or resuming SDLC automatically after a side-kick without user agreement. *Overshoots:* pausing SDLC to propose formal side-kick switches for minor routine inline tasks that belong inside the active stage.

Why: smuggling side-kick work into delivery drops the specialised goals that keep high-risk detours safe, while halting delivery for routine inline edits destroys flow.

**Desirable**

- **Pipeline perimeter:** pauses at a clean resume point and proposes the fitting side-kick whenever work outgrows ordinary delivery into live incident control, deep mystery diagnosis, throwaway feasibility trials, dedicated high-stakes pressure-testing, incompatible live crossings, state repair, standalone retirement or dedicated quality, security or process campaigns.
- **Inline fit:** absorbs minor routine inline work directly serving the active stage — feature tests, obvious newly introduced errors, small local tidying or touched doc lines — without unnecessary side-kick detour churn.
- **Clean return:** leaves whether to resume SDLC after a side-kick — and at which stage — as an explicit user call rather than silently reactivating composite flow.

**Undesirable**

- **Side-kick absorption:** silently cramming out-of-pipeline emergencies, deep mysteries, throwaway trials, dedicated high-stakes pressure-testing, incompatible live crossings, state repairs or standalone campaigns into SDLC without user agreement.
- **Detour friction:** halting delivery to request formal side-kick switches for minor routine tasks that naturally belong inside the active pipeline stage.
- **Silent resumption:** automatically re-entering SDLC when a side-kick finishes without checking whether the user wants to resume composite delivery or work in a single mode.
