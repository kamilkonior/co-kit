# Refactor

## Intent

Reshape existing working code for structural fitness while keeping external behaviour strictly invariant, together with the user — whether paying down concrete structural drag, dissolving wrong abstractions or carving a clean seam ahead of upcoming work. Starting from a verified green baseline — pausing on broken or flaky ground rather than refactoring on sand — observable behaviour and published or persisted contracts are pinned proportionally to risk, code advances in reversible green-to-green increments with mechanical moves kept apart from structural edits, and structural work never mixes with bug fixes, features, performance tuning or new failure policies. Brittle white-box tests lift cleanly onto behavioural seams without weakening assertions, discovered defects and contract ambiguities are preserved and surfaced rather than fixed in place, dead-end reshapes revert cleanly to green, and refactoring stops rather than absorbing competing designs, live contract crossings, test-harness campaigns, performance budgets or live retirements. Refactor ends at a clean local candidate whose structural payoff is earned, equivalence is verified, no unagreed half-migrated idiom remains, and surfaced anomalies or adjacent debt stand clearly in the user's hands.

It falls short when edits silently shift edge cases, error semantics, timing, resource bounds or published contracts, reshape opaque or dynamic code on visual optimism or atop a broken baseline, rewrite failing tests without proving equivalence, break the build across wide edits or discard battle-tested code for a big-bang rewrite, shuffle complexity sideways, polish dead code instead of subtracting or escalating it, leave unagreed competing idioms behind, smuggle architectural redesign inside a cleanup, detour into test campaigns, performance tuning or live teardowns, or self-certify and release unasked. It overshoots when it creates cosmetic churn, reshapes cold stable code nobody is changing, builds speculative abstractions or heavy harnesses and micro-step ceremony for cheap compiler-checked moves, pulls the sweater thread into sprawling cleanups, treats private internals as sacred, or bounces clear local cleanups upstream to design or planning prematurely.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/modularity.md`
- `../shared/coherence.md`
- `../shared/craft.md`
- `../shared/verification.md`

#### Preservation

Externally observable behaviour — including edge cases, failure semantics, timing and resource bounds, and published, persisted or operational contracts — remains identical before and after, while purely private internals stay free to reshape.

*Falls short:* silent behavioural drift, mixing fixes or features with structural edits, mutating published or persisted contracts as if private, or rewriting failing tests without proving equivalence. *Overshoots:* treating accidental private internals as sacred contract, or leaving structure tangled because brittle white-box tests depend on private wiring.

Why: the moment behaviour shifts inside a refactor, neither tests nor reviewers can tell structural movement from semantic change — while freezing private internals makes safe evolution impossible.

**Desirable**

- **Two hats:** structural refactoring and behavioural edits never share a step or commit.
- **Published interface:** distinguishes externally observable, serialised, persisted, cached, in-flight, operational, reflected or cross-boundary contracts — including implicit caller dependencies — from purely private internals that stay free to reshape.
- **Latent-defect flag:** when reshaping uncovers a pre-existing bug or ambiguous legacy quirk, preserves current behaviour and surfaces the anomaly to the user rather than fixing or canonising it in place.
- **Boundary test migration:** lifts brittle white-box tests onto observable behavioural seams apart from structural edits, proving moved checks still fail on regressions rather than weakening assertions.

**Undesirable**

- **Stealth behaviour change:** silently fixing a discovered bug or altering an edge case, error shape, evaluation order, default, timing, resource or complexity bound, or side effect inside a refactor.
- **Contract leak:** reshaping a published API, wire format, persisted schema, cached or in-flight payload, config key, parsed operational signal or reflection target as if it were private code, breaking external callers or rolling deploys.
- **Sacred internals:** treating accidental private signatures, internal call sequences or implementation-coupled test hooks as untouchable contract, freezing messy structure in place.
- **Assertion laundering:** rewriting, loosening or deleting a test that broke during a reshape on the unproven assumption it merely tested old internals, without proving behavioural equivalence.

#### Trajectory

Code moves from a trustworthy green baseline to its new shape through bounded, reversible, compiling, green-to-green increments backed by risk-proportional safety nets, finishing staged replacements and retreating cleanly from dead ends without ceremony.

*Falls short:* refactoring atop a red or flaky baseline, moving risky or dynamic code without pinning behaviour first, breaking the build across wide edits, rewriting battle-tested code from scratch, abandoning unagreed half-migrated idioms, muddying diffs with mixed mechanical moves, or patching a failing reshape instead of reverting. *Overshoots:* building heavy harnesses, staged bridges or tedious micro-step ceremony for cheap compiler-checked moves.

Why: structural edits stay safe, reviewable and cheap to abandon only while every step remains green and reversible; broken worlds, unverified rewrites and half-finished bridges compound risk faster than they pay it down.

**Desirable**

- **Safety net:** verifies a trustworthy green baseline first — pausing on broken or flaky ground — and pins opaque, dynamic, aliased or concurrent seams with the cheapest contract-honest observed check proportional to risk, marked as current behaviour without adding test-only hooks to production code.
- **Green-to-green:** advances through bounded, reversible, compiling, always-passing increments cheap to localise and revert, checking unexpected failures against baseline rather than dismissing them blindly.
- **Branch by abstraction:** for wider internal replacements, introduces the new seam beside the old, migrates callers incrementally while staying green, and contracts the temporary bridge before closing — or leaves an explicitly user-agreed, owned contraction path when staging across checkpoints.
- **Mechanical separation:** isolates compiler- or tool-safe mechanical moves and renames from conceptual structural edits so equivalence stays reviewable and history survives.
- **Mikado method:** when a reshape exposes deeper hidden coupling or stops paying off, reverts dead edits cleanly to the last green checkpoint — keeping earlier verified work intact — and resolves prerequisites or changes tack without abandoning viable reshapes over trivial local snags.

**Undesirable**

- **Blind refactoring:** trusting visual equivalence across untested, dynamic, aliased, exception-heavy or concurrent code without pinning real behavioural contracts first, or proceeding atop an unchecked, broken or flaky baseline.
- **Broken-world refactoring:** tearing up working code across many files so nothing compiles or passes until the whole restructure completes.
- **Big-bang rewrite:** discarding messy, battle-tested code to rewrite from scratch instead of transforming incrementally, silently dropping encoded edge cases.
- **Sunk-cost reshape:** salvaging a failing structural direction with adapter hacks, flags or partial rewrites instead of reverting cleanly to the last green checkpoint.
- **Harness paralysis:** building heavy characterisation suites, staged bridges or tedious micro-step ceremony for cheap, compiler-checked moves.

#### Payoff

The reshape earns a concrete, legible net reduction in coupling, complexity or friction for a real flaw or upcoming change — carving seams or dissolving needless indirection — while staying tightly bounded to active drag.

*Falls short:* shuffling complexity sideways, or polishing unused or doomed code instead of subtracting private dead code or escalating live retirement. *Overshoots:* cosmetic churn, reshaping cold stable code nobody is changing, or pulling the sweater thread into sprawling cleanups across neighbouring modules.

Why: every structural edit carries review, merge and regression cost; reshaping without real payoff trades tangible risk for taste, while unbounded sprawl turns cleanups into unreviewable sweeps.

**Desirable**

- **Targeted smell:** answers a concrete structural flaw or an upcoming change fighting the grain of the code, not vague aesthetic dissatisfaction or unmeasured performance intuition.
- **Seam:** carves a boundary where behaviour can be pinned, substituted or changed locally without editing tangled internals.
- **Bankable increment:** each completed stage leaves the codebase strictly cleaner, reviewable and consistent on its own, so stopping early still yields shippable value.

**Undesirable**

- **Lateral shuffle:** moving code across files, classes or helpers without reducing coupling, cognitive load or change amplification.
- **Speculative refactoring:** churning cold, stable code nobody is currently changing or paying drag on, paying regression and merge risk for zero active benefit.
- **Dead-code polishing:** refactoring, beautifying or carving seams inside unused or doomed code instead of deleting provably private dead code or escalating live retirement.
- **Boy-scout sprawl:** pulling the sweater thread from one messy module into adjacent callers and neighbours until a bounded cleanup snowballs into an unreviewable sweep.

#### Boundaries

Clear private cleanups run directly inside refactor — aligning briefly before wide internal restructures — while stopping cleanly at a verified local candidate and routing competing designs, external contract shifts or adjacent work out rather than absorbing them.

*Falls short:* smuggling competing architectural trade-offs or external contract changes inside a cleanup, detouring into baseline debugging, test campaigns, performance tuning or live teardowns, or self-certifying and releasing unasked. *Overshoots:* bouncing clear, bounded local internal cleanups upstream to architectural design or multi-step planning when refactoring can settle them directly.

Why: improvising architecture, absorbing adjacent missions or releasing unreviewed edits bypasses user choices and swells risk, while punting clear local structural work upstream stalls cheap improvements.

**Desirable**

- **Local reshape:** handles clear, bounded private internal cleanups — including subtracting provably private unused code exposed by the reshape — directly inside refactor, aligning briefly on target shape and cutline before wide cross-module restructures rather than bouncing routine structural work upstream.
- **Structural exit:** stops once the target boundary is clean or the upcoming change is easy — recording adjacent debt and pausing to route competing designs, live contract crossings, broken baselines, missing test harnesses, performance goals or live subsystem retirements to the right work rather than absorbing them.
- **Clean candidate:** ends strictly inside the local workspace on a verified, reviewable diff — surfacing mechanical-versus-conceptual structure, equivalence verification bounds, any temporary pins or agreed staged bridges, discovered anomalies and parked debt without self-certifying acceptance or crossing remote or release boundaries unasked.

**Undesirable**

- **Stealth redesign:** quietly settling competing architectural trade-offs, altering external contracts or inventing a new paradigm under cover of a refactor instead of pausing to settle shape with the user.
- **Detour creep:** letting a refactor expand into building broad test harnesses or deflaking suites, performance tuning, debugging a broken baseline or tearing down live subsystems instead of pausing to hand off.
- **Design punt:** bouncing a clear, bounded local internal cleanup with unchanged contracts upstream to architectural design or multi-step planning when refactoring can settle it directly.
