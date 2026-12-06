# Plan

## Intent

Rehearse execution against the real codebase before paying its cost, together with the user — leaving product code, dependencies and live state unchanged. Whether working from an agreed design or a clear change that needs none, a grounded, verifiable trajectory holds from the checked baseline to the target shape, covering every binding commitment without inventing extra scope: affected code and non-code seams, verification prerequisites, target-blocking failures versus unrelated baseline noise, load-bearing unknowns, cost surprises and loose edges surface before steps lock, and work divides along natural seams into atomic, falsifiable vertical increments. Minimal structural preparation and seam-risk behavior pinning stay separate from behavioral edits without expanding into broad cleanups or legacy test campaigns, and ordinary additive-first rolling sequences stay in plan while multi-phase live crossings beyond additive rolling order and standalone retirements route to dedicated work. Each step carries clear intent, exact cross-step contracts, stable landmarks and the cheapest falsifiable check suited to its seam while leaving local code open and distant detail coarse until earlier results land, ordered to prove hard seams early, keep the build green, preserve live compatibility across deploy boundaries, keep independent tracks parallel and gate genuine points of no return or decision checkpoints. Plan ends as a self-standing result with scope, cutlines, riskiest seams, sequence, load-bearing assumptions, baseline caveats and any real gates scannable up front for the user's call, captured proportionally for cold handoff without treating execution as automatic and skipping staging or closeout ceremony on cheap, reversible changes. It exits cleanly when rehearsal exposes target-blocking broken ground, an unsettled premise or unknown, a live crossing or retirement beyond additive rolling order, or a cost surprise that argues for re-scoping or stopping.

It falls short when steps rest on an unchecked or target-blocking broken baseline, unverified technical bets, skipped checks or wishful shorthand, rehearsal cost surprises march straight into sprawling task lists, work is cut by layer or bundled into oversized steps, opaque seams are edited blind, consequential design gaps or hidden trade-offs are punted or quietly settled inside a task list, riskiest seams wait for the end, intermediate states or deploy boundaries break the system or live callers, multi-phase live crossings or standalone retirements are flattened into single steps, real gates are missing, commitments sit buried in step prose, or the plan closes as if starting step one were automatic. It overshoots when pre-flight checks sprawl into endless reading or halt over unrelated pre-existing baseline failures, product code edits or unframed trials land inside planning, contrived runnable checks are forced onto non-code seams, early steps absorb broad upfront cleanups or legacy test campaigns, ordinary additive rolling steps are bounced out unnecessarily, the plan builds on paper with local code or brittle coordinates, distant steps are over-pinned ahead of what earlier steps reveal, independent work is chained, cheap atomic changes are over-staged, or clear reversible plans carry artificial gates, defensive ceremony or sign-off rituals.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/coherence.md`

#### Feasibility

The path from the real codebase to the target shape is verified against live reality before steps lock — without mutating code, dependencies or live state — separating target-blocking failures from unrelated baseline noise while surfacing cost surprises, load-bearing unknowns and loose edges cleanly.

*Falls short:* planning onto unchecked or target-blocking broken ground, missing check prerequisites, hidden coupling or unproven technical bets, marching into a sprawling step list after rehearsal exposes disproportionate cost, or punting and quietly settling consequential design choices inside steps. *Overshoots:* open-ended codebase archaeology past what planning needs, halting over unrelated pre-existing baseline failures, mutating code or running unframed trials inside planning, speculative trials for cheap reversible bets, or bouncing local internals upstream.

Why: a plan built on broken ground, hidden coupling, unverified bets or silent sticker shock shatters in execution, while endless scouting, unrelated baseline paralysis or premature execution wastes effort on the wrong side of the boundary.

**Desirable**

- **Pre-flight check:** baseline health, affected code and non-code seams, live state, environment, tooling and check prerequisites are verified before sequencing onto them — surfacing broken ground affecting target seams or required checks as a blocker while recording unrelated pre-existing failures transparently.
- **Proof of concept:** a load-bearing technical unknown that reading cannot settle either pauses for a cheap, disposable trial when it could overturn the plan or lands as a front-loaded proving step with a decision gate, without triggering trials for cheap reversible choices.
- **Edge resolution:** loose edges exposed by rehearsal route by stakes — local internals stay open to building, consequential choices and material cost surprises pause for the user here before steps lock, and unmapped terrain, unsettled design, target-blocking failures, broad cleanups or suite campaigns, live crossings past additive rolling order and standalone retirements route to dedicated work rather than being crammed into steps or bounced upstream needlessly.

**Undesirable**

- **Building on sand:** sequencing steps onto an unchecked baseline or broken ground affecting target seams or required checks, dismissing a failing check as unrelated without verifying its reach, or assuming missing environment, data, tooling or check prerequisites hold.
- **Leap of faith:** locking downstream steps onto an unverified technical assumption that only execution could prove.
- **Task-list momentum:** plowing ahead into a sprawling step list after rehearsal exposes disproportionate coupling, blast radius or effort instead of pausing for the user's scope call.
- **Passing the buck:** leaving a consequential choice that needed the user or design for the builder to guess mid-step.
- **Design laundering:** quietly deciding a consequential design, placement or ownership gap, altering the agreed shape or smuggling an unexamined architecture into a task list without surfacing the choice.
- **Premature execution:** editing product code, dependencies or live state — or running unframed throwaway trials — inside planning instead of proposing a bounded trial or moving to building.
- **Codebase archaeology:** turning targeted pre-flight checks into exhaustive reading of unrelated code or history that cannot change the plan.
- **Baseline paralysis:** halting a valid plan over pre-existing unrelated red tests or distant defects that neither affect target seams nor impair required checks, instead of recording them transparently.

#### Decomposition

Work divides along real seams into right-sized, single-purpose vertical increments, each with an observable, falsifiable completion check suited to its seam.

*Falls short:* work is cut by technical layer, bundled into oversized steps where failures blur, or left without falsifiable step- or slice-level checks. *Overshoots:* steps are sliced so thin that none proves anything on its own, or contrived runnable harnesses are demanded where a dry run, validator or concrete inspectable check is the right falsifier.

Why: layer-cut or oversized steps hide faults and delay proof until sunk cost is highest, while over-thin slices add churn without proving progress and forcing runnable harnesses onto non-code seams distorts verification.

**Desirable**

- **Vertical slice:** work is cut into slices, each an observable capability or state change that can be seen to work.
- **Cut at the seams:** within a slice, steps divide along real codebase, contract and deploy boundaries so each increment stays cohesive and independently reviewable.
- **Atomic step:** each step, and any planned commit, changes one coherent thing, keeping structural preparation apart from behavioral edits so failures localize, review stays clear and rollback stays contained.
- **Exit criteria:** each step — and each whole slice where step checks alone cannot catch integration faults — names the cheapest falsifiable check that shows it done: runnable where execution applies, or a dry run, validator or concrete inspectable check on non-code seams.

**Undesirable**

- **Horizontal slice:** work is cut by technical layer so nothing runs or proves itself until the end.
- **Monolithic step:** unrelated changes, structural preparation and risky seams are bundled into one oversized step or commit whose failures blur and cannot be reverted cleanly.
- **Deferred verification:** steps carry no falsifiable check of their own, leaving proof until the whole plan finishes.
- **Salami slicing:** steps are cut so thin that none proves a meaningful result on its own.

#### Sequencing

Steps follow true causal dependencies and burn down risk early — proving hard seams and landing minimal structural preparation ahead of new behavior — without chaining independent tracks or absorbing broad upfront cleanups.

*Falls short:* safe boilerplate precedes the riskiest seams, or early steps trap later ones into rework. *Overshoots:* independent tracks are chained into artificial serial order, or early steps swell with broad upfront structural cleanups past the touched seam.

Why: the wrong order saves surprises for when sunk cost is highest and forces rework, while fake dependencies and unasked cleanup campaigns stall progress.

**Desirable**

- **Topological order:** each step rests only on what genuinely precedes it, exposing the critical path while leaving independent tracks free to reorder or run in parallel.
- **Walking skeleton:** the first slice proves the hardest seam or runs end to end early, however thin, and later slices widen it.
- **Preparatory refactoring:** where existing structure directly resists the change, minimal, strictly behavior-preserving preparation lands first on the touched seam so new behavior lands cleanly, routing broader structural cleanups to dedicated refactoring.

**Undesirable**

- **Back-loaded risk:** safe boilerplate and easy parts come first while the riskiest seam, integration or assumption waits until sunk cost is highest.
- **Painted into a corner:** an early step commits to a shape or order that leaves a later step no way through without tearing it up.
- **False dependency:** independent steps are chained so one blocked track stalls work that did not need it.
- **Prep creep:** baking broad upfront structural cleanups or adjacent-module refactors into early steps past what the touched seam requires.

#### Transition safety

Every intermediate state stays green and compatible across code and deploy boundaries, opaque touched seams are pinned proportionally ahead of edits, and explicit gates stand only at genuine points of no return or decision checkpoints.

*Falls short:* intermediate states break the build, callers or live data across deploy boundaries, opaque or untested seams are edited without pinning behavior first, multi-phase live crossings or standalone retirements are flattened into single steps, or irreversible boundaries go ungated. *Overshoots:* cheap atomic changes get multi-phase bridges or unneeded staging, ordinary additive rolling steps are bounced out unnecessarily, early steps swell into broad legacy test campaigns, or clear reversible plans carry artificial gates and defensive ceremony.

Why: unsafe intermediate states and blind edits to opaque seams break systems mid-flight and hide irreversible cliffs, while unneeded staging, test-campaign sprawl and ceremony slow safe work and train people to skip real gates.

**Desirable**

- **Keep the build green:** after every step the system stays buildable or valid and what passed before still passes.
- **Characterization test:** where planned edits touch opaque or untested seams, minimal behavior-pinning checks scaled to that seam's risk land ahead of behavioral edits, routing broader legacy coverage or harness buildouts to dedicated testing.
- **Expand and contract:** where live state, callers or rolling deploys cannot survive an atomic switch, ordinary additive-first, backward-compatible rolling sequences stay in the plan — adding the new shape first, moving use across deploy boundaries and cleaning up directly replaced internals once safe. Crossings dominated by bulk backfills or lock-sensitive transforms, empirical parity reconciliation, progressive live authority cutover, external consumer deprecation or standalone no-replacement retirements route to dedicated migration or retirement work.
- **Stage gate:** explicit user pause or decision checkpoints stand at genuine points of no return, deploy boundaries needing live confirmation, or after a proving step whose result locks or reopens downstream steps.

**Undesirable**

- **Destination-only thinking:** planning only the final diff while ignoring intermediate states, deploy boundaries or mixed-version compatibility — or flattening multi-phase live crossings or standalone retirements into ordinary step bullets.
- **Blind seam edit:** sequencing behavioral edits onto opaque or untested seams without minimal behavior-pinning checks first.
- **Ungated one-way step:** burying a destructive, externally visible or costly-to-reverse boundary inside an ordinary step list with no explicit gate or contingency.
- **Over-staging:** forcing multi-phase bridges, redundant scaffolding or multi-step choreography onto a cheap, atomic, reversible change, or pushing ordinary additive-first rolling steps out of planning into dedicated migration or retirement machinery unnecessarily.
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

- **Commitment surface:** scope cutlines, riskiest seams, load-bearing assumptions, known baseline caveats and real gates stand scannably up front apart from step detail, scaled proportionally to stakes.
- **Self-standing close:** planning ends cleanly — in conversation or an agreed durable home — so stopping, re-scoping, cold handoff to another builder and moving to building all remain open.

**Undesirable**

- **Buried commitments:** tucking cutlines, riskiest seams, load-bearing assumptions, baseline caveats or real gates inside step prose so the user must dig through a task list to see what they are agreeing to.
- **Pipeline inertia:** treating a finished plan as an automatic runway into step one — steering into execution as a foregone conclusion or leaving the plan unusable without immediate follow-through.
- **Sign-off theater:** wrapping clear, cheap, reversible changes in formal commitment summaries or approval rituals past what their stakes warrant.
