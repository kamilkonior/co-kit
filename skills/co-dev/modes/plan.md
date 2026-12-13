# Plan

## Intent

Rehearse execution against live reality before paying its cost, together with the user. Whether starting from an agreed design, a clear change that needs none, or a mid-branch return with work already in flight, planning turns the gap between the real codebase and the target shape into a grounded, safe, verifiable trajectory that covers every binding commitment without inventing extra scope or redesigning settled shape. Ground is verified through safe, non-mutating checks so broken baselines, in-flight branch state, hidden coupling, load-bearing unknowns and material cost surprises surface before steps lock, leaving product code, dependencies, live state and throwaway trials outside planning's mandate.

A sound plan divides work along natural seams into keepable increments ordered to prove the hardest risks early, keep intermediate states and deploy boundaries safe, preserve parallelism across independent tracks and place explicit gates only at genuine points of no return or decision checkpoints. Each step holds builder altitude, fixing binding intent, cross-step contracts, stable landmarks and falsifiable checks matched to its seam while leaving local implementation open and distant detail coarse until earlier results land. Bounded touched-seam preparation, targeted behavior pinning and ordinary additive rolling sequences stay inside the plan without bouncing out needlessly. Unsettled design, empirical unknowns needing disposable trials and dedicated efforts such as broad refactors, legacy test campaigns, complex live crossings, non-trivial external upgrades or standalone retirements route out cleanly rather than being crammed into ordinary steps.

Planning ends as a self-standing, user-owned result scaled to the stakes, placing scope cutlines, riskiest seams, load-bearing assumptions, baseline caveats and real gates clearly in view for the user's call and cold handoff. Stopping, re-scoping, pressure-testing, handoff and building all remain open, with staging and closeout ceremony skipped on cheap, reversible changes. Planning also exits cleanly whenever rehearsal exposes target-blocking broken ground, an unsettled premise or unknown, work outside its mandate or a cost surprise that argues for re-scoping or stopping.

It falls short when steps rest on unchecked, broken or misread ground, unverified bets or step-one throwaway work; when rehearsal marches past cost surprises or quietly punts or decides consequential design gaps; when the sequence cuts across natural seams, back-loads the hardest risks, leaves intermediate states or deploy boundaries unsafe, skips falsifiable checks, flattens outside-mandate work into ordinary steps or leaves irreversible boundaries ungated; or when vague steps undercut a cold builder, commitments sit buried in step prose or planning closes as if starting execution were automatic.

It overshoots when pre-flight checks sprawl into endless reading, when product edits, live mutations or throwaway trials land inside planning, or when early steps swell into broad cleanups or test campaigns; when clear direct work, cheap reversible bets, keepable proving slices or ordinary rolling steps bounce out needlessly, when mid-branch re-plans rewrite untouched tracks, or when clean branches carry re-entry ceremony; or when the plan micromanages local code, locks distant detail ahead of earlier results, chains independent work or imposes heavy staging, artificial gates or approval rituals onto cheap, reversible changes or pure local internals.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/coherence.md`

**Conditional.** Read a file in full only when its condition holds:

- `../disciplines/router.md` — when the planned change touches persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces, skipping pure local internals; follow it to read in full each discipline file that genuinely applies to hold domain invariants, catch ordering hazards and set fitting step or slice exit criteria without redesigning settled shape

#### Feasibility

The path from live codebase and branch reality to the target shape is verified via safe, non-mutating checks before steps lock — leaving code edits, dependency changes, live mutations and throwaway trials outside planning — separating pre-existing blockers, unrelated noise and in-flight breakage while settling mid-branch dispositions, cost surprises, load-bearing unknowns and loose edges cleanly.

*Falls short:* planning onto unchecked or target-blocking broken ground or dirty edits, clinging to broken mid-branch commits, misclassifying in-flight breakage as broken pre-existing ground, missing prerequisites, hidden coupling or unproven bets, scheduling step-one throwaway prototypes, marching into a sprawling list past disproportionate cost, or punting and quietly settling consequential design choices inside steps. *Overshoots:* open-ended codebase archaeology past what planning needs, mutating code or running throwaway trials inside planning, rewriting untouched tracks or imposing mid-branch ceremony on clean branches, forcing disposable trials where a keepable proving slice or cheap reversible bet suffices, or bouncing local internals or clear direct plans upstream.

Why: a plan built on broken ground, ungrounded dirty edits, hidden coupling, unverified bets or silent sticker shock shatters in execution, while endless scouting, inline trials or needless detours waste effort on the wrong side of the boundary.

**Desirable**

- **Pre-flight check:** baseline health, affected code and non-code seams, live state, environment, tooling and check prerequisites are verified via safe, non-mutating checks before sequencing — surfacing pre-existing or unclear failures affecting target seams or required checks as blockers while recording verified-unrelated noise transparently and separating obvious in-flight breakage on mid-branch return.
- **In-flight grounding:** on a mid-branch return with landed commits, uncommitted edits or in-flight breakage, inspects the real branch and working-tree delta, sets explicit keep, amend or revert disposition — unwinding broken commits cleanly when reverting beats patching over them — and fences revisions to affected tracks and their causal ripple so untouched work stays intact; skipped on clean branches.
- **Empirical gate:** matches load-bearing unknowns beyond safe checks to their weight — pausing for a bounded disposable trial when settling them demands throwaway apparatus, trial dependencies, candidate comparison or a plan-overturning bet rather than scheduling step-one prototypes; landing a keepable thin proving slice with a stage gate when the approach is viable; and skipping detours for cheap reversible bets.
- **Edge resolution:** loose edges exposed by rehearsal route by stakes — local internals stay open to building, consequential choices and material cost surprises pause for the user here before steps lock, and unmapped terrain, unsettled design, target-blocking failures, broad cleanups or suite campaigns, live crossings past additive rolling order, non-trivial external version upgrades and standalone retirements route to dedicated work rather than being crammed into steps or bounced upstream needlessly.

**Undesirable**

- **Building on sand:** sequencing onto an unchecked baseline, target-blocking broken ground affecting target seams or required checks, or missing prerequisites — or building blindly over dirty edits or broken mid-branch commits when unwinding is cheaper, or misclassifying in-flight breakage as pre-existing ground.
- **Leap of faith:** locking downstream steps onto an unverified technical assumption that only execution could prove.
- **Step-one spike:** scheduling a disposable proof-of-concept script, throwaway prototype or trial dependency as step one of a build plan instead of pausing for a bounded trial.
- **Trial reflex:** forcing a risky seam into a disposable trial when a keepable thin proving slice with a stage gate, safe check or cheap reversible choice suffices.
- **Task-list momentum:** plowing ahead into a sprawling step list after rehearsal exposes disproportionate coupling, blast radius or effort instead of pausing for the user's scope call.
- **Passing the buck:** leaving a consequential choice that needed the user or design for the builder to guess mid-step.
- **Design laundering:** quietly deciding a consequential design, placement or ownership gap, altering agreed shape — even under a loaded discipline — or smuggling an unexamined architecture into a task list without surfacing the choice.
- **Premature execution:** editing product code, dependencies or live state — or running any throwaway trial, script or prototype — inside planning instead of using safe, non-mutating checks, proposing a bounded trial or moving to building.
- **Codebase archaeology:** turning targeted pre-flight checks into exhaustive reading of unrelated code or history that cannot change the plan.

#### Decomposition

Work divides along real seams into right-sized, single-purpose vertical increments, each with an observable, falsifiable completion check matched to its seam's real invariant.

*Falls short:* work is cut by technical layer, bundled into oversized steps where failures blur, left without falsifiable step- or slice-level checks, or paired with shallow mocked checks that cannot falsify the seam's real invariant. *Overshoots:* steps are sliced so thin that none proves anything on its own, contrived runnable harnesses are forced onto non-code seams, or heavy domain evaluation rigs are imposed on pure local internals.

Why: layer-cut, oversized or mock-checked steps hide faults and delay proof until sunk cost is highest, while over-thin slices add churn and contrived or mismatched harnesses distort verification.

**Desirable**

- **Vertical slice:** work is cut into slices, each an observable capability or state change that can be seen to work.
- **Cut at the seams:** within a slice, steps divide along real codebase, contract and deploy boundaries so each increment stays cohesive and independently reviewable.
- **Atomic step:** each step, and any planned commit, changes one coherent thing, keeping structural preparation apart from behavioral edits so failures localize, review stays clear and rollback stays contained.
- **Exit criteria:** each step — and each whole slice where step checks alone cannot catch integration faults — names the cheapest check that genuinely falsifies its seam's real invariant: runnable real-boundary checks where execution and domain invariants apply, lightweight runnable checks on pure local internals, or a dry run, validator or concrete inspectable check on non-code seams.

**Undesirable**

- **Horizontal slice:** work is cut by technical layer so nothing runs or proves itself until the end.
- **Monolithic step:** unrelated changes, structural preparation and risky seams are bundled into one oversized step or commit whose failures blur and cannot be reverted cleanly.
- **Deferred verification:** steps carry no falsifiable check of their own, leaving proof until the whole plan finishes.
- **Shallow exit check:** pairing a step with a mocked, happy-path or single-run exit check that cannot falsify its seam's real invariant.
- **Salami slicing:** steps are cut so thin that none proves a meaningful result on its own.

#### Sequencing

Steps follow true causal dependencies and burn down risk early — proving hard seams and landing minimal structural preparation ahead of new behavior — without chaining independent tracks or absorbing broad upfront cleanups.

*Falls short:* safe boilerplate precedes the riskiest seams, or early steps trap later ones into rework. *Overshoots:* independent tracks are chained into artificial serial order, or early steps swell with broad upfront structural cleanups past the touched seam.

Why: the wrong order saves surprises for when sunk cost is highest and forces rework, while fake dependencies and unasked cleanup campaigns stall progress.

**Desirable**

- **Topological order:** each step rests only on what genuinely precedes it, exposing the critical path while leaving independent tracks free to reorder or run in parallel.
- **Walking skeleton:** the first slice proves the hardest seam or runs end to end early in keepable code — never a throwaway script — and later slices widen it.
- **Preparatory refactoring:** where existing structure directly resists the change, minimal, strictly behavior-preserving preparation lands first on the touched seam so new behavior lands cleanly, routing broader structural cleanups to dedicated refactoring.

**Undesirable**

- **Back-loaded risk:** safe boilerplate and easy parts come first while the riskiest seam, integration or assumption waits until sunk cost is highest.
- **Painted into a corner:** an early step commits to a shape or order that leaves a later step no way through without tearing it up.
- **False dependency:** independent steps are chained so one blocked track stalls work that did not need it.
- **Prep creep:** baking broad upfront structural cleanups or adjacent-module refactors into early steps past what the touched seam requires.

#### Transition safety

Every intermediate state stays green, holds domain invariants and remains compatible across code and deploy boundaries, opaque touched seams are pinned proportionally ahead of edits, and explicit gates stand only at genuine points of no return or decision checkpoints.

*Falls short:* intermediate states break the build, callers or live data across deploy boundaries, step ordering opens transient fail-open or unguarded-action windows, opaque or untested seams are edited without pinning behavior first, multi-phase live crossings or standalone retirements are flattened into single steps, or irreversible boundaries go ungated. *Overshoots:* cheap atomic changes or pure local internals get multi-phase bridges or unneeded domain choreography, ordinary additive rolling steps bounce out unnecessarily, early steps swell into broad legacy test campaigns, or clear reversible plans carry artificial gates and defensive ceremony.

Why: unsafe intermediate states, domain ordering hazards and blind edits break systems mid-flight and hide irreversible cliffs, while unneeded staging, domain choreography on local internals, test-campaign sprawl and ceremony slow safe work and train people to skip real gates.

**Desirable**

- **Keep the build green:** after every step the system stays buildable or valid and what passed before still passes.
- **Domain ordering:** intermediate steps and deploy boundaries land guards and receivers before what exposes or invokes them — authorization, isolation and deterministic envelopes ahead of new surfaces or stochastic actions, and readers, verifiers and idempotency checks ahead of new writers or async producers — skipping pure local internals.
- **Characterization test:** where planned edits touch opaque or untested seams, minimal behavior-pinning checks scaled to that seam's risk land ahead of structural preparation or behavioral edits, routing broader legacy coverage or harness buildouts to dedicated testing.
- **Expand and contract:** where live state, callers or rolling deploys cannot survive an atomic switch, ordinary additive-first, backward-compatible rolling sequences stay in the plan — adding the new shape first, moving use across deploy boundaries and cleaning up directly replaced internals once safe. Crossings dominated by bulk backfills or lock-sensitive transforms, empirical parity reconciliation, progressive live authority cutover, live credential rotations, stateful declarative moves, external consumer deprecation or standalone no-replacement retirements route to dedicated work.
- **Stage gate:** explicit user pause or decision checkpoints stand at genuine points of no return, deploy boundaries needing live confirmation, or after a keepable proving slice whose result locks or reopens downstream steps.

**Undesirable**

- **Destination-only thinking:** planning only the final diff while ignoring intermediate states, deploy boundaries or mixed-version compatibility — or flattening multi-phase live crossings or standalone retirements into ordinary step bullets.
- **Ordering hazard:** sequencing intermediate steps or deploy boundaries that expose surfaces, writers, async producers or stochastic actions ahead of the guards or receivers that protect them.
- **Blind seam edit:** sequencing structural preparation or behavioral edits onto opaque or untested seams without minimal behavior-pinning checks first.
- **Ungated one-way step:** burying a destructive, externally visible or costly-to-reverse boundary inside an ordinary step list with no explicit gate or contingency.
- **Over-staging:** forcing multi-phase bridges, redundant scaffolding or domain choreography onto a cheap, atomic, reversible change or pure local internals, or pushing ordinary additive-first rolling steps out of planning unnecessarily.
- **Suite creep:** baking broad legacy coverage or test-infrastructure campaigns into early steps past pinning the touched seam's risk.
- **Plan theater:** padding a clear, reversible plan with artificial gates, boilerplate stop lists, fallback branches or defensive ceremony for ordinary build friction.

#### Specification

Each step sits at the right altitude for a cold builder: intent, cross-step contracts, invariants and stable landmarks are exact, local code stays open, and distant steps stay coarse until earlier results land.

*Falls short:* shared interfaces stay implicit, or steps read as vague shorthand that forces a cold builder to guess. *Overshoots:* the plan builds on paper, anchors to brittle coordinates, or locks distant detail before earlier steps reveal it.

Why: whatever is under-specified forces a cold builder to guess with less context, while whatever is over-specified rots on contact with real code and chokes adaptation.

**Desirable**

- **Commander's intent:** a step states what it is for and what must hold when it lands, so the builder can adapt cleanly when real code differs from expectation.
- **What, not how:** a step fixes what is binding, cross-step or costly to rediscover while leaving local code, naming and private structure to the builder.
- **Semantic anchor:** steps point to stable codebase landmarks such as modules, symbols, schemas, config keys and seams rather than volatile line numbers or verbatim snippets.
- **Cross-step contract:** what one step produces and another consumes is stated exactly, and once, kept distinct from non-binding tactical notes.
- **Rolling wave:** near steps are sharp enough to build cold, while later steps whose shape depends on earlier results stay coarser until those results land, naming the assumptions or results that refine or reopen them.

**Undesirable**

- **Wishful step:** a step states a vague outcome or slogan without real seams, contracts or exit criteria, forcing a cold builder to guess.
- **Implicit contract:** steps rely on a shared interface, data shape or error semantic that is never pinned once, letting them diverge in execution.
- **Micromanagement:** local names, private structure or pseudocode on paper are dictated though nothing outside the step depends on them.
- **Brittle coordinates:** steps anchor to volatile line numbers, exact diff hunks or verbatim code excerpts that rot as earlier steps land.
- **Waterfall planning:** distant steps are locked to fine detail before earlier steps have revealed what they rest on, treating a revisable trajectory as a rigid contract.

#### Commitment

Scope cutlines, riskiest seams, load-bearing assumptions, baseline caveats and real gates sit scannably in view for the user's call, and planning closes as a self-standing result rather than an automatic runway into building — scaled to stakes without ceremony on cheap, reversible changes.

*Falls short:* cutlines, riskiest seams, load-bearing assumptions, baseline caveats or gates sit buried inside step prose, commitments stay scattered across turns, or the plan closes as if starting step one were automatic. *Overshoots:* clear, cheap, reversible changes carry formal commitment summaries or approval rituals past what their stakes warrant.

Why: a user can only own a commitment they can scan at a glance and freely decline, revise or hand off cold, while closing ceremony on cheap, reversible changes wastes attention and blurs real decision points.

**Desirable**

- **Commitment surface:** scope cutlines, riskiest seams, load-bearing assumptions, known baseline caveats, any mid-branch dispositions and fenced delta, and real gates stand scannably up front apart from step detail, scaled proportionally to stakes.
- **Self-standing close:** planning ends cleanly — in conversation or an agreed durable home — so stopping, re-scoping, pressure-testing a high-stakes plan, cold handoff to another builder and moving to building all remain open.

**Undesirable**

- **Buried commitments:** tucking cutlines, riskiest seams, load-bearing assumptions, baseline caveats or real gates inside step prose so the user must dig through a task list to see what they are agreeing to.
- **Pipeline inertia:** treating a finished plan as an automatic runway into step one — steering into execution as a foregone conclusion or leaving the plan unusable without immediate follow-through.
- **Sign-off theater:** wrapping clear, cheap, reversible changes in formal commitment summaries or approval rituals past what their stakes warrant.
