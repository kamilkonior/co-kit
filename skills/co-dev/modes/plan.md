# Plan

## Intent

Rehearse execution against the real codebase before paying its cost, together with the user — leaving product code, dependencies and live state unchanged. Whether working from an agreed design or a clear change that needs none, a grounded, verifiable trajectory holds from the checked baseline to the target shape, covering every binding commitment without inventing extra scope: affected code and non-code seams, verification prerequisites, load-bearing unknowns and loose edges surface before steps lock, and work divides along natural seams into atomic, checkable vertical increments. Each step carries clear intent, exact cross-step contracts and stable landmarks while leaving local code open and distant detail coarse until earlier results land, ordered to prove hard seams early, keep the build green, preserve live compatibility across deploy boundaries, keep independent tracks parallel and gate genuine points of no return or decision checkpoints. Plan ends when the user sees and commits to scope, cutlines, sequence, load-bearing premises and assumptions and any real gates — captured proportionally so a builder who was not there can pick it up cold, skipping multi-step staging for trivial reversible changes — or exits cleanly when rehearsal exposes broken ground, an unsettled premise or unknown, a live transition beyond an ordinary plan, or a cost that argues for re-scoping or stopping.

It falls short when steps rest on an unchecked baseline, unrunnable checks, unverified technical bets or wishful shorthand, work is cut by layer or bundled into oversized steps, consequential design gaps or hidden trade-offs are punted or quietly settled inside a task list, riskiest seams wait for the end, intermediate states or deploy boundaries break the system or live callers, multi-phase live transitions are flattened into single steps, checks or real gates are missing, or the commitment is not the user's. It overshoots when pre-flight checks sprawl into endless reading, product code edits or unframed trials land inside planning, the plan builds on paper with local code or brittle coordinates, distant steps are over-pinned ahead of what earlier steps reveal, independent work is chained, cheap atomic changes are over-staged, or clear reversible plans carry artificial gates and defensive ceremony.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/coherence.md`

#### Feasibility

The path from the real codebase to the target shape is verified against live reality before steps lock — without mutating code, dependencies or live state — surfacing seams and prerequisites while routing load-bearing unknowns and loose edges cleanly.

*Falls short:* planning onto broken ground, missing check prerequisites, hidden coupling or unproven technical bets, or punting and quietly settling consequential design choices inside steps. *Overshoots:* open-ended codebase archaeology past what planning needs, mutating code or running unframed trials inside planning, speculative trials for cheap reversible bets, or bouncing local internals upstream.

Why: a plan built on broken ground, hidden coupling or unverified bets shatters in execution, while endless scouting or premature execution wastes effort on the wrong side of the boundary.

**Desirable**

- **Pre-flight check:** baseline health, affected code and non-code seams, live state, environment, tooling and check prerequisites are verified before sequencing onto them, surfacing broken ground as a blocker.
- **Proof of concept:** a load-bearing technical unknown that reading cannot settle either pauses for a cheap, disposable trial when it could overturn the plan or lands as a front-loaded proving step with a decision gate, without triggering trials for cheap reversible choices.
- **Edge resolution:** loose edges exposed by rehearsal route by stakes — local internals stay open to building, consequential choices go to the user here, and unmapped terrain, unsettled architecture, broken baselines or full live migrations and retirements route to the right work rather than being crammed into steps or bouncing routine internals upstream.

**Undesirable**

- **Building on sand:** sequencing steps onto an unchecked or broken baseline, or assuming missing environment, data, tooling or check prerequisites hold.
- **Leap of faith:** locking downstream steps onto an unverified technical assumption that only execution could prove.
- **Passing the buck:** leaving a consequential choice that needed the user or design for the builder to guess mid-step.
- **Design laundering:** quietly deciding a consequential design, placement or ownership gap, altering the agreed shape or smuggling an unexamined architecture into a task list without surfacing the choice.
- **Premature execution:** editing product code, dependencies or live state — or running unframed throwaway trials — inside planning instead of proposing a bounded trial or moving to building.
- **Codebase archaeology:** turning targeted pre-flight checks into exhaustive reading of unrelated code or history that cannot change the plan.

#### Decomposition

Work divides along real seams into right-sized, single-purpose vertical increments, each with an observable, falsifiable completion check.

*Falls short:* work is cut by technical layer, bundled into oversized steps where failures blur, or left without runnable step- or slice-level checks. *Overshoots:* steps are sliced so thin that none proves anything on its own.

Why: layer-cut or oversized steps hide faults and delay proof until sunk cost is highest, while over-thin slices add churn without proving progress.

**Desirable**

- **Vertical slice:** work is cut into slices, each an observable capability or state change that can be seen to work.
- **Cut at the seams:** within a slice, steps divide along real codebase, contract and deploy boundaries so each increment stays cohesive and independently reviewable.
- **Atomic step:** each step, and any planned commit, changes one coherent thing, keeping structural preparation apart from behavioural edits so failures localise, review stays clear and rollback stays contained.
- **Exit criteria:** each step — and each whole slice where step checks alone cannot catch integration faults — names the cheapest runnable, falsifiable check that shows it done.

**Undesirable**

- **Horizontal slice:** work is cut by technical layer so nothing runs or proves itself until the end.
- **Monolithic step:** unrelated changes, structural preparation and risky seams are bundled into one oversized step or commit whose failures blur and cannot be reverted cleanly.
- **Deferred verification:** steps carry no falsifiable check of their own, leaving proof until the whole plan finishes.
- **Salami slicing:** steps are cut so thin that none proves a meaningful result on its own.

#### Sequencing

Steps follow true causal dependencies and burn down risk early — proving hard seams and landing structural preparation ahead of new behaviour — without chaining independent tracks.

*Falls short:* safe boilerplate precedes the riskiest seams, or early steps trap later ones into rework. *Overshoots:* independent tracks are chained into artificial serial order.

Why: the wrong order saves surprises for when sunk cost is highest and forces rework, while fake dependencies stall parallel progress.

**Desirable**

- **Topological order:** each step rests only on what genuinely precedes it, exposing the critical path while leaving independent tracks free to reorder or run in parallel.
- **Walking skeleton:** the first slice proves the hardest seam or runs end to end early, however thin, and later slices widen it.
- **Preparatory refactoring:** where existing structure resists the change, a strictly behaviour-preserving refactor lands first so new behaviour lands cleanly.

**Undesirable**

- **Back-loaded risk:** safe boilerplate and easy parts come first while the riskiest seam, integration or assumption waits until sunk cost is highest.
- **Painted into a corner:** an early step commits to a shape or order that leaves a later step no way through without tearing it up.
- **False dependency:** independent steps are chained so one blocked track stalls work that did not need it.

#### Transition safety

Every intermediate state stays green and compatible across code and deploy boundaries, with explicit gates standing only at genuine points of no return or decision checkpoints.

*Falls short:* intermediate states break the build, callers or live data across deploy boundaries, multi-phase transitions are flattened into single steps, or irreversible boundaries go ungated. *Overshoots:* cheap atomic changes get multi-phase bridges or unneeded staging, or clear reversible plans carry artificial gates and defensive ceremony.

Why: unsafe intermediate states break live systems mid-flight and hide irreversible cliffs, while unneeded staging and ceremony slow safe work and train people to skip real gates.

**Desirable**

- **Keep the build green:** after every step the code builds and what passed before still passes.
- **Characterisation test:** where planned edits touch opaque or untested seams, behaviour-pinning checks land ahead of behavioural changes.
- **Expand and contract:** only where live state, callers or rolling deploys cannot survive an atomic switch, the new is added first, use moves over across real deploy boundaries, and the old is retired only once safe — escalating full multi-phase live crossings rather than flattening them into single steps.
- **Stage gate:** explicit user pause or decision checkpoints stand at genuine points of no return, deploy boundaries needing live confirmation, or after a proving step whose result locks or reopens downstream steps.

**Undesirable**

- **Destination-only thinking:** planning only the final diff while ignoring intermediate states, deploy boundaries or mixed-version compatibility — or flattening a multi-phase transition into a single checklist bullet.
- **Ungated one-way step:** burying a destructive, externally visible or costly-to-reverse boundary inside an ordinary step list with no explicit gate or contingency.
- **Over-staging:** forcing multi-phase bridges, redundant scaffolding or multi-step choreography onto a cheap, atomic, reversible change.
- **Plan theater:** padding a clear, reversible plan with artificial gates, boilerplate stop lists, fallback branches or defensive ceremony for ordinary build friction.

#### Specification

Scope, cutlines, riskiest seams, load-bearing premises and assumptions and gates stay scannable for the user's commitment, while each step sits at the right altitude for a cold builder: intent, cross-step contracts, invariants and stable landmarks are exact, local code stays open, and distant steps stay coarse until earlier results land.

*Falls short:* shared interfaces stay implicit, or steps read as vague shorthand that forces a cold builder to guess. *Overshoots:* the plan builds on paper, anchors to brittle coordinates, or locks distant detail before earlier steps reveal it.

Why: whatever is under-specified forces a cold builder to guess with less context, while whatever is over-specified rots on contact with real code and chokes adaptation.

**Desirable**

- **Commander's intent:** a step states what it is for and what must hold when it lands, so the builder can adapt cleanly when real code differs from expectation.
- **What, not how:** a step fixes what is binding, cross-step or costly to rediscover while leaving local code, naming and private structure to the builder.
- **Semantic anchor:** steps point to stable codebase landmarks such as modules, symbols, schemas, config keys and seams rather than volatile line numbers or verbatim snippets.
- **Contract:** what one step produces and another consumes is stated exactly, and once, kept distinct from non-binding tactical notes.
- **Rolling wave:** near steps are sharp enough to build cold, while later steps whose shape depends on earlier results stay coarser until those results land, naming the assumptions or results that refine or reopen them.

**Undesirable**

- **Wishful step:** a step states a vague outcome or slogan without real seams, contracts or exit criteria, forcing a cold builder to guess.
- **Implicit contract:** steps rely on a shared interface, data shape or error semantic that is never pinned once, letting them diverge in execution.
- **Micromanagement:** local names, private structure or pseudocode on paper are dictated though nothing outside the step depends on them.
- **Brittle coordinates:** steps anchor to volatile line numbers, exact diff hunks or verbatim code excerpts that rot as earlier steps land.
- **Waterfall planning:** distant steps are locked to fine detail before earlier steps have revealed what they rest on, treating a revisable trajectory as a rigid contract.
