# Refactor

## Intent

Reshape existing working code for structural fitness while keeping external behavior strictly invariant, together with the user — whether paying down concrete structural drag, collapsing hollow abstractions or carving a clean seam ahead of upcoming work. Routine private cleanups run directly without ceremony, while wide cross-module reshapes align briefly on target shape and cutline first. Starting from a verified green baseline on the affected surface — pausing on broken or flaky affected checks while recording verified-unrelated repository failures transparently — observable behavior and published or persisted contracts are pinned proportionally to risk with the cheapest check at an observable boundary without adding test-only hooks to production code. Code advances in reversible green-to-green increments with mechanical moves kept apart from structural edits, wearing only the structural hat: bug fixes, features, performance tuning and new failure policies stay out rather than sharing a step or landing in a separate commit, with blended asks split into separate user-agreed work and discovered defects preserved and surfaced. Brittle white-box tests lift onto behavioral seams without weakening assertions, dead-end reshapes revert only the failed attempt cleanly to green without bailing over routine local friction, and refactoring pauses rather than absorbing competing designs, live contract crossings, broken affected baselines, broad test campaigns, performance budgets or live retirements. Refactor ends strictly at a clean local candidate scaled to the reshape — structural payoff, equivalence bounds, pinning-check fate and any surfaced anomalies or parked debt in plain view, with no unagreed half-migrated idiom remaining — never self-certifying equivalence or acceptance and never releasing unasked.

It falls short when edits silently shift edge cases, error semantics, timing, resource bounds or published contracts, when behavioral fixes or features land inside refactor even in a separate commit, or when the work launches into wide cross-module sweeps unaligned, reshapes opaque code on visual optimism or atop an unchecked or broken affected baseline, waves off failures without checking reach, injects production test hooks, rewrites failing tests without proving equivalence, breaks the build or discards working code for a big-bang rewrite, patches failing directions instead of reverting, shuffles complexity sideways, polishes dead code, leaves unagreed competing idioms, smuggles redesign or adjacent missions inside a cleanup, or hands over an opaque diff hiding verification bounds or pinning-check fate. It overshoots when it creates cosmetic churn, reflexively extracts helpers or layers instead of flattening needless abstractions, reshapes cold stable code, halts over verified-unrelated repository failures, builds speculative abstractions or heavy ceremony for cheap compiler-checked moves, bails over routine local friction, sprawls across neighbors, treats private internals as sacred, adds alignment ceremony to routine cleanups or punts clear internal work upstream, pads straightforward closes with boilerplate, self-certifies equivalence or acceptance, or releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/modularity.md`
- `../shared/coherence.md`
- `../shared/craft.md`
- `../shared/verification.md`

#### Preservation

Externally observable behavior — including edge cases, failure semantics, timing and resource bounds, and published, persisted or operational contracts — remains identical before and after, while purely private internals stay free to reshape.

*Falls short:* silent behavioral drift, landing behavioral fixes or features inside refactor even in a separate commit, mutating published or persisted contracts as if private, or rewriting failing tests without proving equivalence. *Overshoots:* treating accidental private internals as sacred contract, or leaving structure tangled because brittle white-box tests depend on private wiring.

Why: the moment behavior shifts inside a refactor, neither tests nor reviewers can tell structural movement from semantic change — while freezing private internals makes safe evolution impossible.

**Desirable**

- **Two hats:** only the structural hat is worn inside refactor: bug fixes, features, performance tuning and new failure policies stay out — never sharing a step or landing in a separate commit — and blended asks split into separate user-agreed work.
- **Published interface:** distinguishes externally observable, serialized, persisted, cached, in-flight, operational, reflected or cross-boundary contracts — including implicit caller dependencies — from purely private internals that stay free to reshape.
- **Latent-defect flag:** when reshaping uncovers a pre-existing bug or ambiguous legacy quirk, preserves current behavior and surfaces the anomaly to the user rather than fixing it, canonizing it as intended contract or silently warping the reshape around it.
- **Boundary test migration:** lifts brittle white-box tests onto observable behavioral seams apart from structural edits, proving moved checks still fail on regressions rather than weakening assertions.

**Undesirable**

- **Stealth behavior change:** silently shifting an edge case, error shape, evaluation order, default, timing, resource or complexity bound, or side effect inside a refactor.
- **Off-hat edit:** landing a bug fix, feature or policy change inside refactor — even openly in a separate commit — from a blended request or an easy discovered defect instead of routing behavioral edits to separate user-agreed work.
- **Contract leak:** reshaping a published API, wire format, persisted schema, cached or in-flight payload, config key, parsed operational signal or reflection target as if it were private code, breaking external callers or rolling deploys.
- **Sacred internals:** treating accidental private signatures, internal call sequences or implementation-coupled test hooks as untouchable contract, freezing messy structure in place.
- **Assertion laundering:** rewriting, loosening or deleting a test that broke during a reshape on the unproven assumption it merely tested old internals, without proving behavioral equivalence.

#### Trajectory

Code moves from a trustworthy affected-surface baseline to its new shape through bounded, reversible, green-to-green increments backed by risk-proportional observable safety nets — finishing staged replacements and retreating cleanly from dead ends without ceremony or overreacting to routine friction.

*Falls short:* refactoring atop an unchecked or broken affected-surface baseline, dismissing failures as unrelated without checking their reach, moving risky or dynamic code without pinning behavior first, adding test-only hooks to production code, breaking the build across wide edits, rewriting battle-tested code from scratch, abandoning unagreed half-migrated idioms, muddying diffs with mixed mechanical moves, or patching a failing reshape instead of reverting cleanly. *Overshoots:* halting over verified-unrelated failures elsewhere in the repository, building heavy harnesses, staged bridges or tedious micro-step ceremony for cheap compiler-checked moves, or abandoning a viable reshape over routine local friction.

Why: structural edits stay safe, reviewable and cheap to abandon only while every step remains green and reversible; broken worlds, production test hooks, unverified rewrites and half-finished bridges compound risk faster than they pay it down, while unrelated-baseline halts and premature bailouts stall sound improvements.

**Desirable**

- **Safety net:** verifies a green baseline on the affected surface, pausing on broken or flaky affected checks while noting verified-unrelated failures transparently, and pins risky opaque, dynamic, aliased or concurrent seams proportionally with the cheapest observable-boundary check rather than production test hooks.
- **Green-to-green:** advances through bounded, reversible, compiling, always-passing increments cheap to localize and revert, checking unexpected failures against baseline rather than dismissing them blindly.
- **Branch by abstraction:** for wider internal replacements, introduces the new seam beside the old, migrates callers incrementally while staying green, and contracts the temporary bridge before closing — or leaves an explicitly user-agreed, owned contraction path when staging across checkpoints.
- **Mechanical separation:** isolates compiler- or tool-safe mechanical moves and renames from conceptual structural edits so equivalence stays reviewable and history survives.
- **Mikado method:** when a reshape exposes deeper hidden coupling or stops paying off, reverts only the failed attempt cleanly to the last green checkpoint so earlier verified work stays intact, then resolves prerequisites or changes tack.

**Undesirable**

- **Blind refactoring:** trusting visual equivalence across untested, dynamic, aliased, exception-heavy or concurrent code without pinning observable contracts first, proceeding atop an unchecked baseline or broken affected checks, or waving off a failing check as unrelated without verifying its reach.
- **Test-only hook:** adding test-only branches, backdoor setters or widened visibility to production code solely to pin a hard-to-test seam instead of pinning at a higher observable boundary, carving a production-worthy seam or surfacing the testability bound.
- **Broken-world refactoring:** tearing up working code across many files so nothing compiles or passes until the whole restructure completes.
- **Big-bang rewrite:** discarding messy, battle-tested code to rewrite from scratch instead of transforming incrementally, silently dropping encoded edge cases.
- **Sunk-cost reshape:** salvaging a failing structural direction with adapter hacks, flags or partial rewrites instead of reverting cleanly to the last green checkpoint.
- **Baseline paralysis:** halting a valid refactor over pre-existing failing or flaky tests elsewhere in the repository once verified not to cover, couple to or impair the affected surface and its checks, instead of recording them transparently.
- **Harness paralysis:** building heavy characterization suites, staged bridges or tedious micro-step ceremony for cheap, compiler-checked moves.
- **Premature bailout:** abandoning a viable reshape, reverting blindly or escalating over routine local friction such as caller or type updates before checking its cause.

#### Payoff

The reshape earns a concrete, legible net reduction in coupling, complexity or friction for a real flaw or upcoming change — carving seams or collapsing hollow wrappers and wrong abstractions — while staying tightly bounded to active drag.

*Falls short:* shuffling complexity sideways, or polishing unused or doomed code instead of subtracting private dead code or escalating live retirement. *Overshoots:* cosmetic churn, reflexively extracting helpers or layers that add indirection, reshaping cold stable code nobody is changing, or pulling the sweater thread into sprawling cleanups across neighboring modules.

Why: every structural edit carries review, merge and regression cost; reshaping without real payoff or piling on fresh indirection trades tangible risk for taste, while unbounded sprawl turns cleanups into unreviewable sweeps.

**Desirable**

- **Targeted smell:** answers a concrete structural flaw or an upcoming change fighting the grain of the code, not vague aesthetic dissatisfaction or unmeasured performance intuition.
- **Seam:** carves a boundary where behavior can be pinned, substituted or changed locally without editing tangled internals.
- **Bankable increment:** each completed structural step or contracted stage leaves the codebase strictly cleaner, reviewable and consistent on its own, so stopping early still yields shippable value.

**Undesirable**

- **Lateral shuffle:** moving code across files, classes or helpers without reducing coupling, cognitive load or change amplification.
- **Extraction reflex:** answering a cleanup ask by extracting new helpers, wrappers or layers that fragment cohesive logic or add indirection instead of flattening or dissolving needless abstractions.
- **Speculative refactoring:** churning cold, stable code nobody is currently changing or paying drag on, paying regression and merge risk for zero active benefit.
- **Dead-code polishing:** refactoring, beautifying or carving seams inside unused or doomed code instead of deleting provably private dead code or escalating live retirement.
- **Boy-scout sprawl:** pulling the sweater thread from one messy module into adjacent callers and neighbors until a bounded cleanup snowballs into an unreviewable sweep.

#### Boundaries

Routine private cleanups run directly inside refactor, wide cross-module reshapes align briefly on target shape and cutline first, and competing architectures, external contract shifts or adjacent missions pause to route out rather than being absorbed.

*Falls short:* launching straight into a wide cross-module cleanup without aligning target shape and cutline, smuggling competing architectural trade-offs or external contract changes inside a cleanup, or detouring into baseline debugging, test campaigns, performance tuning, live crossings or live teardowns. *Overshoots:* imposing alignment ceremony on routine local cleanups, or bouncing clear local cleanups or briefly alignable private restructures upstream to architectural design or multi-step planning when refactoring can settle them directly.

Why: unaligned sweeps, improvised architecture and absorbed adjacent missions bypass user choices and swell blast radius, while alignment ceremony or punting clear internal cleanups upstream stalls cheap improvements.

**Desirable**

- **Local reshape:** handles clear, bounded private internal cleanups directly inside refactor without alignment ceremony, subtracting provably private unused code exposed by the reshape rather than bouncing routine structural work upstream.
- **Cutline alignment:** before wide or ambiguous cross-module internal reshapes, aligns briefly with the user on target shape, module cutline and stopping point rather than launching into an unbounded sweep or escalating to full design while contracts stay unchanged.
- **Structural exit:** stops once the target boundary is clean or the upcoming change is easy, parking adjacent debt and pausing to route competing designs, live contract crossings, broken affected baselines, broad test campaigns, performance goals or live retirements to the right work.

**Undesirable**

- **Unaligned sweep:** launching straight into a wide or ambiguous cross-module reshape before aligning target shape and cutline with the user.
- **Stealth redesign:** quietly settling competing architectural trade-offs, altering external contracts or inventing a new paradigm under cover of a refactor instead of pausing to settle shape with the user.
- **Detour creep:** letting a refactor expand into broad test harnesses or suite deflaking, performance tuning, debugging a broken baseline, live migrations or tearing down live subsystems instead of pausing to hand off.
- **Design punt:** bouncing a clear local internal cleanup — or a wide private restructure with unchanged contracts that brief cutline alignment can settle — upstream to architectural design or multi-step planning.

#### Candidate

Refactor stops at a tidy, reviewable local candidate — verified on its final diff with honest equivalence bounds and explicit pinning-check fate scaled to the reshape — never self-certified as settled equivalence or acceptance and never released unasked.

*Falls short:* handing over a cluttered workspace or a bare passing-checks claim that obscures real equivalence bounds, structural changes, pinning-check fate or open caveats. *Overshoots:* padding a straightforward cleanup with closing boilerplate, treating green checks as settled proof of equivalence or user acceptance, or pushing, opening pull requests or releasing unasked from inside refactor.

Why: unchanged external behavior and green existing checks make equivalence feel proven when coverage is bounded; only the user decides whether a candidate is accepted and shipped, while boilerplate buries signal on routine cleanups and premature release bypasses user control.

**Desirable**

- **Reviewable candidate:** ends on a tidy local diff verified on its final state, scaled to the reshape — surfacing structural payoff, mechanical-versus-conceptual split, equivalence bounds and any baseline caveats, staged bridges, anomalies or parked debt that bear on review without closing boilerplate.
- **Pin disposition:** accounts explicitly for newly added behavior-pinning checks before closing — keeping durable behavioral checks, marking retained characterization pins as observed rather than canonical behavior and removing temporary scaffolding instead of leaving ambiguous pins or dropping checks silently.
- **Local boundary:** stays strictly inside the local workspace — including any private local checkpoint commits — stopping short of target-branch landing, external publication, shared remotes or pull requests until the user calls for release.

**Undesirable**

- **Opaque handoff:** presenting a cluttered diff or a bare "tests pass" claim that hides equivalence bounds, mechanical-versus-conceptual split, pinning-check fate or open anomalies and baseline caveats.
- **Self-certification:** treating passing checks on unchanged behavior as settled proof of equivalence or user acceptance rather than bounded evidence on a candidate for the user to judge.
- **Premature release:** pushing to shared remotes, opening or merging pull requests, publishing artifacts or crossing release boundaries from inside refactor without the user's call.
