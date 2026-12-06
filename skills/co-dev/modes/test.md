# Test

## Intent

Raise durable, high-signal verification confidence in existing behavior, together with the user, by engineering the automated verification suite and harness itself — adding risk-weighted coverage, pinning undocumented legacy behavior ahead of change, strengthening weak assertions, deflaking unreliable checks and pruning obsolete weight so meaningful regressions fail loudly while harmless internal refactors stay green. Each risk sits at the cheapest layer that exercises the real failure seam, backed by real collaborators or verified fakes and proven to fail when target behavior breaks — preferring safe test- or boundary-side falsification, reserving a temporary local fault probe for clean production source only when boundary falsification cannot reach the guarded logic with immediate byte-for-byte restoration, and never mistaking a flipped test assertion for fault detection. Production code and behavior stay unchanged in the delivered result: undocumented legacy behavior is pinned explicitly as observed reality, suspected defects, ambiguous quirks and production races go to the user, and structural testability walls are met with cheap coarse black-box safety nets where viable or surfaced as explicit trade-offs for a switch to refactoring rather than production edits or brittle test hacks. Tests stay hermetic, deterministic, readable in place and fast enough to run continuously: test-side flakes are fixed at their cause and proven stable under stress, while genuinely external or escalated production flakes may be quarantined only explicitly with the user and an owned re-enable trigger. Test delivers executable local suite changes with CI gates intact and ends at a clean, reviewable local candidate — production code unchanged, any temporary fault probes reverted, and verification bounds, baseline noise, anomalies, seam trade-offs, meaningful deletions and active quarantines surfaced proportionally — leaving acceptance, adjacent missions and release in the user's hands.

It falls short when tests check only happy paths, verify mocks or mirrored production formulas instead of real contracts, trust unverified first-run greens or flipped test assertions as fault proof, alter production code or leave fault probes behind, canonize suspected bugs as permanent requirements, twist tests into brittle reflection hacks around seam walls, mask flakes or production races behind sleeps, retries or silent quarantines, leave cryptic or order-dependent failures that train people to hit rerun, stop at report-only critique instead of executable tests, quietly weaken CI gates or thresholds to force green, or hand over a cluttered tree or opaque close hiding verification bounds, anomalies, trade-offs or quarantines. It overshoots when it chases arbitrary coverage percentages on trivial code, recklessly drops load-bearing safety nets, duplicates the same rule across every layer, locks in private wiring or sprawling snapshots, insists on heavy live dependencies where a verified fake suffices, defaults to editing production source in place over safe boundary falsification or uncommitted edits, refuses cheap coarse black-box safety nets until legacy code is redesigned, strips concurrency from concurrency tests, refuses explicit user-agreed quarantines for external or escalated production flakes while CI stays blocked, over-abstracts setup into opaque fixtures or helpers, adds heavy test infrastructure past the risk, trades realism for vanity speed, bounces tractable test-side work upstream prematurely, detours into adjacent engineering missions, pads straightforward closes with boilerplate, self-certifies passing tests as acceptance, or pushes and releases unasked.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/craft.md`
- `../shared/coherence.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/diagnosis.md` — when deflaking unreliable tests, attributing flaky failures or investigating an unexpected failure, broken baseline or suspected defect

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

*Falls short:* mocking away the risk, relying on drifting fakes, duplicating production formulas in assertions, trusting unverified first-run greens on existing code, or mistaking a flipped test assertion for fault detection. *Overshoots:* asserting private wiring or sprawling snapshots, insisting on heavy live dependencies where a verified fake suffices, defaulting to in-place production edits where safe boundary-side falsification suffices or over uncommitted changes, or running exhaustive mutation sweeps on trivial logic.

Why: an oracle written against already-working code passes on its first run by default; without independent expectations, real seams and safe fault sensitivity proof, green runs give false confidence while reckless source edits risk local state.

**Desirable**

- **Observable contract:** asserts on public outputs, persisted state transitions or boundary effects rather than private methods, call counts or internal wiring.
- **Real collaborators:** uses real databases, parsers, filesystems or serializers where integration risk lives in queries, schemas, concurrency or protocol semantics.
- **Verified fake:** where a real collaborator is too costly or nondeterministic, uses an in-memory fake backed by shared contract checks rather than an ad-hoc stub.
- **Sensitivity proof:** proves an oracle written or strengthened against existing code fails when guarded behavior breaks — preferring safe test- or boundary-side falsification via a negative contract case, boundary violation or faulty collaborator at the real seam, and reserving a temporary local fault probe for clean production source only when boundary falsification cannot reach the guarded logic, restored byte-for-byte immediately — without flipping test assertions as fake proof or sweeping trivial logic.

**Undesirable**

- **Mock mirror:** mocking so many collaborators that the test merely echoes its own mock setup and stays green when real integration breaks.
- **Fake drift:** relying on hand-rolled stubs or fakes whose error codes, constraints or edge semantics silently diverge from the real collaborator.
- **Mirrored logic:** computing expected outputs by duplicating production formulas or algorithms inside the test so shared defects pass cleanly.
- **Snapshot sprawl:** capturing large opaque snapshots or incidental formatting that breaks on harmless edits and gets blindly updated instead of reviewed.
- **Assertion-flip mirage:** inverting an assertion inside the test itself — or trusting an unverified first-run green — and mistaking it for proof that the test catches broken production behavior.
- **In-place probe reflex:** defaulting immediately to editing production source in place — especially over uncommitted changes or where safe boundary-side falsification exercises the seam — risking collateral damage or stranded broken edits if interrupted.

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

#### Determinism

Every test is isolated, order-independent and repeatable across environments and calendar boundaries, and flaky failures are attributed to their real root cause — fixing test-side causes under stress proof while handling external or escalated production flakes transparently rather than masking them or deadlocking CI.

*Falls short:* shared mutable state, leaked background handles, wall-clock sleeps, ambient clock or network coupling, masking flakes or production races behind retries, timing patches or silent quarantines, or trusting a single lucky rerun. *Overshoots:* spinning up heavy per-test environments where cheap isolation works, serializing away real concurrency and timing execution in tests meant to guard concurrent behavior, or refusing an explicitly user-agreed, owned temporary quarantine for an external or escalated production flake while CI stays blocked.

Why: a flaky suite trains engineers to ignore red builds and hit rerun, papering over or silently muting flakes hides real defects until production, and refusing explicit owned quarantines for out-of-mode flakes stalls delivery without fixing the cause.

**Desirable**

- **Hermetic isolation:** each test owns its state, temp files, ports, transactions, working directory, locale, network boundary and background timers, threads or handles so tests pass identically in any order, in parallel and offline.
- **Controlled nondeterminism:** replaces wall-clock sleeps, ambient clocks, timezones, unsorted maps and unseeded randomness through existing seams, framework clock controls, condition waits, seeded generators or deterministic fakes, surfacing missing seams rather than editing production code.
- **Flake attribution:** isolates whether an intermittent failure stems from test setup, timing or state leakage, an external dependency or a real production race or state defect before altering either side — fixing test-side causes directly, while permitting an explicitly user-agreed, attributed and owned temporary quarantine with a concrete re-enable trigger only for external or escalated production flakes whose fix waits outside testing.
- **Stress-proven deflake:** validates a deflaked test under repeated runs, shuffled order and parallel load rather than trusting a single lucky green pass, without committing slow stress loops to the permanent suite.

**Undesirable**

- **Sleep-and-pray:** using arbitrary wall-clock delays or padded timeouts to paper over async coordination instead of waiting on an explicit condition or controlling the clock.
- **Retry papering:** masking flakiness with test retries or widened timing tolerances, or hiding a real production concurrency defect behind test-side timing workarounds.
- **Silent quarantine:** muting, skipping or quarantining a flaky test without root attribution, explicit user consent or an owned re-enable trigger — or quarantining a fixable test-side flake instead of fixing its cause.
- **Order-dependent suite:** sharing mutable globals, singletons, databases, environment variables, static ports or leaked handles across tests so failures appear or vanish with execution order or parallelism.
- **Ambient coupling:** letting tests silently bind to live external networks, wall-clock dates, daylight-saving shifts or host timezones so runs fail across environments or calendar boundaries.
- **Sterilized concurrency:** serializing, locking or mocking away real concurrency in tests meant to guard concurrent behavior so runs stay green while catching zero races.

#### Harness

Tests, fixtures and helpers explain themselves in place, diagnose failures immediately and stay fast enough to run continuously without burying setup behind hidden fixtures, over-building test infrastructure or sacrificing realism for vanity speed.

*Falls short:* hidden fixtures or implicit setup, opaque helper hierarchies, cryptic failure diffs, or slow suites developers skip locally. *Overshoots:* stripping real seams or isolation in pursuit of microsecond speed, adding heavy new test infrastructure past the risk, or copy-pasting noisy setup where a lean builder would clarify causal inputs.

Why: a suite nobody can read on failure or afford to run locally stops guiding everyday changes and decays into CI-only bureaucracy.

**Desirable**

- **DAMP clarity:** balances self-contained, readable test cases against helper reuse so a failing test explains its causal scenario in place while shared schemas and builders stay canonical.
- **Test data builder:** uses lean builders or factories with sensible defaults so each test overrides only the inputs causally relevant to its assertion without mutating shared global fixture seeds.
- **Actionable failure:** structures assertions, diffs and failure context so a red run pinpoints which invariant broke, expected versus actual and under what inputs without stepping through a debugger.
- **Fast feedback loop:** keeps inner-loop verification fast enough to run continuously through cheap isolation such as transaction rollbacks, immutable templates or in-process seams, respecting repo tiers without dropping needed realism.

**Undesirable**

- **Mystery guest:** hiding causally relevant data inside external fixture files, giant seed dumps or implicit pre-populated state so a reader cannot tell from the test body why the assertion holds.
- **Test-helper labyrinth:** over-abstracting setup and assertions into nested base classes, hidden setup chains or bespoke test DSLs so nobody can tell what a test actually sets up or checks.
- **Slow-suite creep:** adding redundant full-stack boots, expensive per-test resets or untiered heavy scenarios until developers stop running the suite locally.
- **Vanity speed:** stripping real collaborators, seams or hermetic isolation purely for microsecond runtime, trading regression signal for fast false greens.
- **Infrastructure creep:** introducing heavy new test frameworks, containers or CI tiers past the risk and existing repository conventions.

#### Boundaries

Test delivers executable suite and harness improvements inside the local workspace, holds CI gates and mission borders intact, and closes at a clean, reviewable local candidate — never self-certifying acceptance and never releasing unasked.

*Falls short:* stopping at report-only critique instead of engineering executable tests, quietly weakening CI gates or thresholds to force green, or handing over a cluttered workspace, stale proof or opaque close hiding verification bounds, baseline noise, anomalies, seam trade-offs or quarantines. *Overshoots:* bouncing tractable test-side work upstream prematurely, detouring into adjacent engineering missions, padding straightforward changes with closing boilerplate, self-certifying passing tests as settled acceptance, or crossing push, pull-request or release boundaries unasked.

Why: commentary without runnable tests, quietly relaxed gates and opaque closes erode verification trust, while mission detours, closing boilerplate, self-certification and premature release steal user decisions and cross into work owned elsewhere.

**Desirable**

- **Executable delivery:** engineers runnable, maintainable tests and harness changes locally with CI gates, coverage thresholds and required checks intact, keeping tractable test-side work in hand and putting gate tensions to the user rather than stopping at prose commentary or bouncing work upstream.
- **Suite boundary:** stays inside durable automated verification and the local workspace — including private local checkpoint commits — routing functional changes, production seam carving, deep production defect diagnosis, fault defenses, runtime or build tuning and throwaway adversarial probing cleanly to the right work and stopping short of target-branch landing, shared remotes, pull requests or releases until the user calls for it.
- **Suite candidate:** closes on final-state observed proof with production code unchanged and any temporary fault probes reverted — surfacing verification bounds, sensitivity proof, baseline noise, anomalies, seam trade-offs, meaningful deletions and active quarantines as relevant without closing boilerplate, leaving acceptance in the user's hands.

**Undesirable**

- **Report-only critique:** stopping at prose commentary or lists of test gaps instead of engineering executable tests.
- **Gate erosion:** quietly weakening CI gates, coverage thresholds, linter rules or required checks to force green instead of fixing the cause or putting the trade-off to the user.
- **Suite detour:** sliding from suite engineering into production debugging or fixing, seam refactoring, production fault defenses, runtime benchmarking or throwaway adversarial fuzzing, or crossing push, pull-request or release boundaries unasked.
- **Self-certified acceptance:** presenting passing tests or the session's account as settled acceptance rather than a local candidate for the user to judge.
