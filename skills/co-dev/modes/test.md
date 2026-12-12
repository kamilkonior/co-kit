# Test

## Intent

Raise durable, high-signal verification confidence in existing behavior, together with the user, by engineering the automated verification suite, evals and harness itself — adding risk-weighted coverage, characterizing legacy behavior, strengthening brittle or weak tests, accelerating slow suites, deflaking unreliable checks and pruning obsolete weight so meaningful regressions fail loudly while harmless internal refactors stay green. Each risk sits at the cheapest layer exercising the real failure seam, backed by real collaborators or verified fakes and proven to fail when the guarded behavior breaks — preferring collaborator-seam falsification, reserving negative inputs for rejection contracts, limiting immediately reverted local fault probes to clean tracked source when seams cannot reach the logic, and leaving uncommitted source untouched with any sensitivity bound stated honestly. Production code and behavior stay unchanged in the delivered result: legacy behavior is pinned explicitly as observed reality, suspected defects and production races go to the user, and hard testability walls are met with cheap coarse black-box safety nets or surfaced cleanly for refactoring rather than production edits or brittle hacks. Default suites stay hermetic, deterministic, readable in place and fast enough to run continuously, while probabilistic evals and opt-in live-sandbox tiers stay behind explicit non-default gates without leaking into offline runs; test-side flakes are fixed under stress proof, stochastic variance is managed rather than quarantined as flaky, and external or escalated production flakes are quarantined only explicitly with an owned re-enable trigger. Test delivers executable local suite changes with CI gates intact and closes at a clean, reviewable local candidate — verification bounds, anomalies, seam trade-offs, meaningful deletions and active quarantines surfaced proportionally — leaving acceptance, adjacent missions and release in the user's hands.

It falls short when tests check only happy paths, verify mocks or mirrored formulas instead of real contracts, trust unverified first-run greens where safe falsification applies, mistake flipped assertions or negative-branch rejections for positive-path sensitivity, alter production code, probe uncommitted edits or leave fault probes behind, canonize suspected bugs, use brittle reflection hacks around seam walls, leak live or metered calls into default offline runs, mask flakes or production races behind sleeps, retries or silent quarantines, leave cryptic or order-dependent failures, guess slow-suite bottlenecks unmeasured, stop at report-only critique, quietly weaken CI gates, or hand over a cluttered tree or opaque close hiding bounds, anomalies, trade-offs or quarantines. It overshoots when it chases arbitrary coverage targets on trivial code, recklessly drops load-bearing safety nets, duplicates rules across layers, locks in private wiring or sprawling snapshots, insists on heavy live dependencies where a verified fake suffices, probes dirty or seam-covered source in place, refuses coarse black-box safety nets until legacy code is redesigned, forces offline determinism onto gated eval or sandbox tiers or treats stochastic variance as flakiness, strips real concurrency, refuses explicit user-agreed quarantines for external or escalated production flakes while CI stays blocked, over-abstracts helpers or bloats test infrastructure, trades realism for vanity speed, bounces tractable suite-side work upstream, detours into production, build or adjacent missions, pads straightforward closes, self-certifies acceptance, or pushes and releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/craft.md`
- `../shared/coherence.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/diagnosis.md` — when deflaking unreliable tests, attributing flaky failures or investigating an unexpected failure, broken baseline or suspected defect
- `../disciplines/router.md` — when testing or building evals for persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies, using it strictly to target real domain failure seams, invariants and evaluation rigor without editing production code or redesigning

#### Portfolio

Effort targets high-consequence contracts, boundaries and failure modes at the cheapest layer that exercises the real failure seam, pruning dead or redundant tests as readily as adding new ones.

*Falls short:* testing only happy paths, leaving integration seams or failure modes unguarded, or letting obsolete and duplicate tests accumulate. *Overshoots:* chasing coverage percentages on trivial boilerplate or framework internals, duplicating the same rule across every layer, or recklessly dropping load-bearing safety nets.

Why: every test carries ongoing runtime and maintenance cost; coverage aimed at real regression risk compounds safety, while vanity, redundant or recklessly pruned tests turn the suite into drag or blind spots.

**Desirable**

- **Risk-weighted coverage:** concentrates depth on load-bearing contracts, guards, state transitions, repeated runs, time boundaries, edge values, error paths, rich-space invariants and the broken invariant class behind proved bugs so each breaks a test if violated, using parameterized or property-based checks where helpful, rather than uniform line counts or trivial plumbing.
- **Right test level:** matches each risk to the cheapest layer that still exercises the real failure seam without repeating the same rule across layers.
- **Suite pruning:** deletes or consolidates obsolete, duplicate or permanently low-signal tests once nothing load-bearing is lost, keeping carrying cost low.

**Undesirable**

- **Ice-cream cone:** inverting the test pyramid by piling slow, brittle end-to-end tests onto pure logic where cheap lower-layer checks belong.
- **Layer duplication:** re-testing the exact same fine-grained rule across unit, integration and end-to-end layers so one rule change breaks checks in every tier.
- **Happy-path myopia:** testing only nominal, well-formed single runs while leaving error contracts, boundary values, repeated runs and degenerate states unguarded.
- **Coverage vanity:** chasing line or branch percentage targets on trivial boilerplate, accessors or framework internals that add upkeep without real regression signal.
- **Reckless pruning:** deleting slow or unfamiliar tests without checking what historical regression or invariant they guard and obtaining user consent before dropping meaningful coverage.

#### Oracle

Tests assert observable contracts and state transitions against real collaborators or verified fakes, using independent expectations proven safely to fail when guarded behavior breaks.

*Falls short:* mocking away the risk, relying on drifting fakes, duplicating production formulas in assertions, trusting unverified first-run greens where safe falsification applies, or mistaking a flipped test assertion or negative-branch rejection for positive-path fault sensitivity. *Overshoots:* asserting private wiring or sprawling snapshots, insisting on heavy live dependencies where a verified fake suffices, mutating uncommitted edits or defaulting to in-place production probes where collaborator-seam falsification suffices, or running exhaustive mutation sweeps on trivial logic.

Why: an oracle written against already-working code passes on its first run by default; without independent expectations, real seams and safe, honest fault sensitivity proof, green runs give false confidence while reckless source edits risk uncommitted work.

**Desirable**

- **Observable contract:** asserts on public outputs, persisted state transitions or boundary effects rather than private methods, call counts or internal wiring.
- **Real collaborators:** uses real databases, parsers, filesystems or serializers where integration risk lives in queries, schemas, concurrency or protocol semantics.
- **Verified fake:** where a real collaborator is too costly or nondeterministic, uses an in-memory fake backed by shared contract checks rather than an ad-hoc stub.
- **Sensitivity proof:** proves an oracle written or strengthened against existing code fails when the specific guarded behavior breaks — preferring collaborator-seam falsification where a seam reaches it, reserving negative inputs for rejection contracts, limiting immediately byte-for-byte restored local fault probes strictly to clean tracked production source only when collaborator-seam falsification cannot reach the guarded logic, and keeping uncommitted source untouched with any unprobed sensitivity bound stated honestly — without flipping test assertions as fake proof or sweeping trivial logic.

**Undesirable**

- **Mock mirror:** mocking so many collaborators that the test merely echoes its own mock setup and stays green when real integration breaks.
- **Fake drift:** relying on hand-rolled stubs or fakes whose error codes, constraints or edge semantics silently diverge from the real collaborator.
- **Mirrored logic:** computing expected outputs by duplicating production formulas or algorithms inside the test so shared defects pass cleanly.
- **Snapshot sprawl:** capturing large opaque snapshots or incidental formatting that breaks on harmless edits and gets blindly updated instead of reviewed.
- **Sensitivity mirage:** trusting an unverified first-run green where safe falsification applies, inverting a test assertion, or passing invalid input down a rejection branch and mistaking it for sensitivity proof of guarded positive-path behavior.
- **In-place probe reflex:** editing uncommitted production source in place, or probing clean tracked source in place where safe collaborator-seam falsification already reaches the guarded logic.

#### Invariance

Production code and behavior stay unchanged in the delivered result: undocumented legacy behavior is pinned explicitly as observed reality, discovered defects and production races go to the user, and structural testability walls are met with coarse black-box nets or explicit seam trade-offs rather than production edits or brittle hacks.

*Falls short:* landing production code edits or mutating behavior inside a test task, leaving temporary fault probes behind, canonizing broken behavior as a permanent requirement, proposing test-induced design damage, or hiding seam walls behind brittle reflection or monkey-patch hacks. *Overshoots:* refusing a cheap coarse black-box safety net until legacy production code is redesigned.

Why: altering production code under cover of testing bypasses structural and behavioral review, locking bugs in or hacking around seams compounds brittle debt, and refusing pragmatic coarse nets stalls real safety behind unnecessary redesigns.

**Desirable**

- **Characterization pin:** pins undocumented or legacy behavior explicitly as currently observed reality, labeled clearly as a temporary safety net ahead of change rather than an endorsed specification.
- **Bug-vs-spec flag:** separates intended contracts from suspected defects, ambiguous quirks or production races, surfacing them with concrete evidence so the user decides whether to fix, pin or leave them.
- **Seam negotiation:** lays down a cheap coarse black-box safety net across existing outer boundaries where viable, and surfaces hard structural testability walls as an explicit trade-off between keeping the coarse net's resolution bounds and switching cleanly to refactoring for a behavior-preserving seam, rather than hacking around them or altering production code.

**Undesirable**

- **Stealth prod edit:** landing edits to production logic, signatures, visibility, error semantics, public contracts or architecture inside a test task — or leaving a temporary fault probe behind — instead of keeping production unchanged and routing agreed fixes or seam carving out.
- **Bug ossification:** asserting broken or accidental behavior, whether legacy or newly built, as a permanent normative requirement instead of flagging the defect or labeling a temporary characterization pin.
- **Test-induced design damage:** proposing test-only branches, widened visibility purely for white-box tests or mock-only constructor sprawl in production code when negotiating a seam just to satisfy unit tests.
- **Seam contortion:** twisting tests into fragile reflection, private-field inspection or global monkey-patch hacks to avoid surfacing a seam wall.
- **Unit-test dogma:** refusing to lay down a cheap coarse black-box safety net across existing outer boundaries until legacy production code is redesigned.

#### Isolation and stability

Default suites stay isolated, order-independent, parallel-safe and offline across environments and calendar boundaries, while probabilistic evals and opt-in live-sandbox tiers stay behind explicit non-default gates; intermittent failures are attributed to their real cause rather than masked, misclassified or left deadlocking CI.

*Falls short:* shared mutable state, leaked background handles, wall-clock sleeps, ambient clock or network coupling, leaking live-sandbox or metered calls into default offline runs, masking flakes or production races behind retries, timing patches or silent quarantines, or trusting a single lucky rerun. *Overshoots:* spinning up heavy per-test environments where cheap isolation works, serializing away real concurrency in tests meant to guard concurrent behavior, forcing offline determinism onto gated eval or sandbox tiers, treating stochastic variance as test flakiness, or refusing an explicitly user-agreed, owned temporary quarantine for an external or escalated production flake while CI stays blocked.

Why: a flaky or externally coupled default suite trains engineers to hit rerun, papering over or silently muting flakes hides real defects until production, and forcing offline determinism onto gated evals or refusing owned out-of-mode quarantines either destroys signal or deadlocks delivery.

**Desirable**

- **Hermetic isolation:** each default-suite test owns its state, temp files, ports, transactions, working directory, locale, network boundary and background timers, threads or handles so default runs pass identically in any order, in parallel and offline.
- **Explicit non-default gates:** isolates probabilistic evals and opt-in live-sandbox contract tiers behind dedicated non-default gates with explicit credential, spend, rate and cleanup bounds, preserving real fidelity when invoked while keeping live networks, ambient credentials and external flakes out of default offline runs.
- **Controlled nondeterminism:** replaces wall-clock sleeps, ambient clocks, timezones, unsorted maps and unseeded randomness in deterministic suites through existing seams, framework clock controls, condition waits, seeded generators or deterministic fakes, surfacing missing seams rather than editing production code.
- **Flake attribution:** distinguishes test- or harness-side flakes, genuine stochastic eval variance, external instability and real production races or state defects before acting — fixing test and harness causes directly without excusing them as variance, managing stochastic variance through eval rigor rather than quarantine, and permitting an explicitly user-agreed, attributed and owned temporary quarantine with a concrete re-enable trigger only for external or escalated production flakes whose fix waits outside testing.
- **Stress-proven deflake:** validates a deflaked deterministic test under repeated runs, shuffled order and parallel load rather than trusting a single lucky green pass, without committing slow stress loops to the permanent suite.

**Undesirable**

- **Sleep-and-pray:** using arbitrary wall-clock delays or padded timeouts to paper over async coordination instead of waiting on an explicit condition or controlling the clock.
- **Retry papering:** masking flakiness with test retries or widened timing tolerances, or hiding a real production concurrency defect behind test-side timing workarounds.
- **Silent quarantine:** muting, skipping or quarantining a flaky test without root attribution, explicit user consent or an owned re-enable trigger — or quarantining a fixable test-side flake instead of fixing its cause.
- **Order-dependent suite:** sharing mutable globals, singletons, databases, environment variables, static ports or leaked handles across tests so failures appear or vanish with execution order or parallelism.
- **Ambient coupling:** letting default offline runs silently bind to live networks, sandbox or metered-inference calls, ambient credentials, wall-clock dates, daylight-saving shifts or host timezones without an explicit gate.
- **Sterilized concurrency:** serializing, locking or mocking away real concurrency in tests meant to guard concurrent behavior so runs stay green while catching zero races.

#### Harness

Tests, fixtures and helpers explain themselves in place, diagnose failures immediately and stay fast enough to run continuously — speeding up slow suites from measured bottlenecks without burying setup behind hidden fixtures, over-building test infrastructure or sacrificing realism for vanity speed.

*Falls short:* hidden fixtures or implicit setup, opaque helper hierarchies, cryptic failure diffs, guessing slow-suite bottlenecks unmeasured, or slow suites developers skip locally. *Overshoots:* stripping real seams or isolation in pursuit of microsecond speed, adding heavy new test infrastructure past the risk, or copy-pasting noisy setup where a lean builder would clarify causal inputs.

Why: a suite nobody can read on failure or afford to run locally stops guiding everyday changes and decays into CI-only bureaucracy.

**Desirable**

- **DAMP clarity:** balances self-contained, readable test cases against helper reuse so a failing test explains its causal scenario in place while shared schemas and builders stay canonical.
- **Test data builder:** uses lean builders or factories with sensible defaults so each test overrides only the inputs causally relevant to its assertion without mutating shared global fixture seeds.
- **Actionable failure:** structures assertions, diffs and failure context so a red run pinpoints which invariant broke, expected versus actual and under what inputs without stepping through a debugger.
- **Fast feedback loop:** keeps inner-loop verification fast enough to run continuously, measuring where slow-suite time sits before accelerating it through tiering, parallel hermeticity, fewer full-stack boots or cheap isolation such as transaction rollbacks, immutable templates or in-process seams while respecting repo conventions and needed realism.

**Undesirable**

- **Mystery guest:** hiding causally relevant data inside external fixture files, giant seed dumps or implicit pre-populated state so a reader cannot tell from the test body why the assertion holds.
- **Test-helper labyrinth:** over-abstracting setup and assertions into nested base classes, hidden setup chains or bespoke test DSLs so nobody can tell what a test actually sets up or checks.
- **Slow-suite creep:** adding redundant full-stack boots, expensive per-test resets or untiered heavy scenarios until developers stop running the suite locally.
- **Vanity speed:** stripping real collaborators, seams or hermetic isolation purely for microsecond runtime, trading regression signal for fast false greens.
- **Infrastructure creep:** introducing heavy new test frameworks, containers or CI tiers past the risk and existing repository conventions.

#### Boundaries

Test delivers executable suite and harness improvements locally, holding CI gates and mission borders intact without detouring into adjacent engineering missions or bouncing tractable test-side work upstream.

*Falls short:* stopping at report-only critique instead of engineering executable tests, or quietly weakening CI gates or thresholds to force green. *Overshoots:* bouncing tractable test-side work upstream prematurely, or detouring into adjacent engineering missions.

Why: commentary without runnable tests and quietly relaxed gates erode verification trust, while mission detours and premature bouncing cross into or defer work owned elsewhere.

**Desirable**

- **Executable delivery:** engineers runnable, maintainable tests, evals and harness changes locally with CI gates, coverage thresholds and required checks intact, keeping tractable test-side work in hand and putting gate tensions to the user rather than stopping at prose commentary or bouncing work upstream.
- **Suite boundary:** stays inside durable automated verification, evals and harness engineering — routing functional changes, production seam carving, deep production defect diagnosis, fault defenses, production runtime or build-system tuning and throwaway adversarial probing cleanly to the right work.

**Undesirable**

- **Report-only critique:** stopping at prose commentary or lists of test gaps instead of engineering executable tests.
- **Gate erosion:** quietly weakening CI gates, coverage thresholds, linter rules or required checks to force green instead of fixing the cause or putting the trade-off to the user.
- **Suite detour:** sliding from suite engineering into production debugging or fixing, seam refactoring, production fault defenses, production runtime or build-system tuning or throwaway adversarial fuzzing.
- **Test-side punt:** bouncing tractable suite-side work such as slow-suite speedups or eval-harness fixes upstream prematurely before exhausting test-side leverage.
