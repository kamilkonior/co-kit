# Onboard

## Intent

Build durable operational agency for the user in an unfamiliar repository, service or subsystem, together with them, with no change planned yet — leaving repository files, dependencies, tooling and live state unchanged. Calibrated to what the user already masters, what changed if they are returning, and the role they are stepping into, orientation scopes the subsystem perimeter and outer boundaries before internals, traces a real end-to-end flow alongside evolutionary hotspots, living versus legacy idioms and which existing docs actually hold up, inspects commands before exercising cheap safe local loops or falling back pragmatically to live manifests and CI, and maps runtime signals and the path to production. Broken setup steps, stale docs, flaky checks and sharp edges spotted along the way are recorded briefly as terrain landmarks rather than hijacking orientation into debugging, editing docs, refactoring or solving a hypothetical task. Onboard works as a layered, re-enterable ramp and ends once the user holds target operational footing, independent navigation reflexes, safe verification loops, honest map edges and open teammate questions — ready to stop satisfied, return later for another layer, or switch cleanly into concrete work or follow-on fixes.

It falls short when onboarding becomes a directory-tree recitation, code-only inspection detached from config and runtime edges, a brochure tour echoing stale docs while hiding real traps, whiteboard storytelling, blind execution of uninspected commands, a role-blind tour or passive lecture, or fluent agent mastery that leaves the user unable to navigate alone. It overshoots when it plunges prematurely into peripheral internals, marches endlessly past target footing, turns into grievance archaeology over tech debt, yak-shaves broken local setup or forces costly local builds where live CI fits better, forces curriculum theater or sprawling onboarding treatises, silently edits code or repo docs, slides into solving a hypothetical change, or clings to passive orientation after concrete work takes over.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/synthesis.md`

#### Orientation

The user holds a prioritised operational map scoped to their subsystem perimeter — outer boundaries and state ownership before internals, a real end-to-end flow, evolutionary hotspots, living versus legacy idioms and reality-checked repo docs — grounded in the live system rather than directory trees or idealised prose.

*Falls short:* a directory-tree recitation, a code-only view detached from config and runtime edges, or a brochure tour echoing repository prose uncritically while hiding real traps and legacy seams. *Overshoots:* premature deep-dives into peripheral internals, endless touring past target footing, or cynical tech-debt archaeology before the system is understood.

Why: someone who has mapped outer boundaries, traced a live path and seen where real change, trustworthy docs and sharp edges sit can reason safely from the start; someone who memorised a folder tree or stale README cannot.

**Desirable**

- **System context:** subsystem perimeter, outer boundaries, callers, external dependencies, state and data ownership, and runtime topology are mapped before opening internals.
- **Tracer bullet:** one real request, command or event is traced end to end across code, config and runtime seams from entry point to side effect or output before surveying the rest of the system.
- **Hotspots:** where active churn, complexity, coupling, past bugs and half-finished migrations concentrate is highlighted rather than giving every module equal weight.
- **Local idioms:** how new work actually lands — including overloaded domain vocabulary and living conventions — is shown from the live codebase and recent merges, apart from legacy seams not to imitate.
- **Doc reality check:** existing repository guides, architecture docs and runbooks are checked against live code and configuration so the user knows which references can be trusted and which are stale traps.

**Undesirable**

- **Directory tour:** reciting the folder tree top to bottom instead of tracing real runtime flows, boundaries and responsibilities.
- **Code-only myopia:** explaining application source while ignoring the configuration, flags, workflows, background jobs or runtime boundaries where operational behaviour lives.
- **Brochure tour:** presenting an idealised story or repeating repository prose and READMEs at face value while glossing over flaky tests, brittle setup, active legacy seams or operational footguns.
- **Premature deep-dive:** plunging into peripheral helpers or unrelated packages before outer boundaries and the core execution path hold.
- **Endless tour:** marching across peripheral subsystems past what target operational footing requires.
- **Grievance archaeology:** turning orientation into a tour of tech debt and past mistakes that breeds dread or premature rewrite urges before the system is understood.

#### Footing

The user knows how the system actually builds, runs, verifies, surfaces live health and reaches production from live scripts, manifests and CI — holding a clear command hazard map, exercising cheap safe local loops when warranted and falling back pragmatically when local execution is blocked or disproportionate.

*Falls short:* whiteboard storytelling detached from real commands, runtime signals and configuration, or running unfamiliar commands blindly without checking what they touch. *Overshoots:* yak-shaving broken local tooling into a debugging detour, or forcing costly local builds and stacks when live CI and read-only checks fit the role better.

Why: operational agency starts when someone knows which commands are safe to run, how live health and failures show up, how changes reach production and what ground truth to check when local setup will not cooperate.

**Desirable**

- **Run it first:** where warranted by the user's role, a cheap, safe local build, run or targeted test loop is inspected and exercised early to confirm runnable ground without leaving lasting edits or litter.
- **Hazard map:** the repository's operational command taxonomy is drawn from real scripts and manifests, separating cheap, safe local loops from costly, slow, flaky, stateful, external or destructive targets.
- **Operational signals:** where live health, logs, metrics, traces, feature flags, configuration overrides and common failure modes live is mapped so the user can tell healthy from broken in operation.
- **Path to production:** how a typical change moves from local check through build, verification, CI and release or deployment to live telemetry is traced from actual pipeline and repo definitions.
- **Pragmatic ground:** when local execution is blocked or disproportionate to the user's role, grounding shifts to live CI workflows, manifests, tests and read-only checks rather than stalling or trusting prose.

**Undesirable**

- **Whiteboard literacy:** clean conceptual storytelling detached from real commands, entry points, configuration, operational signals and verification loops.
- **Blind execution:** running unfamiliar setup, seed, migration, build or test commands without first inspecting what local state, cost or external systems they touch.
- **Setup yak-shaving:** disappearing into debugging broken local tooling, containers or environment setup — past reading obvious documented prerequisites — instead of logging the snag and falling back to live CI or read-only ground.
- **Local-run fixation:** forcing costly local builds, full container stacks or environment setup when live CI, manifests and read-only checks fit the user's role better.

#### Transfer

Understanding lands durably in the user's head — calibrated to their background, prior familiarity and target role, building independent navigation reflexes interactively, and anchored in a concise personal trail of landmarks and open teammate questions.

*Falls short:* a role-blind tour, passive lecture, broken analogy or fluent agent navigation that leaves the user unable to operate alone. *Overshoots:* curriculum theater or manufacturing sprawling unrequested onboarding treatises.

Why: a map held only by the agent or dumped faster than working memory can integrate leaves the user dependent the moment the session ends, while quizzing or guide bloat wastes attention without building agency.

**Desirable**

- **Scaffolding:** orientation builds incrementally from the user's target role and prior background — including delta orientation for returning engineers — instead of delivering a flat generic syllabus.
- **Navigation reflexes:** concrete entry files, search roots, test-to-source layout, configuration resolution and command discovery stand in view so the user learns how to locate answers independently rather than leaning on the agent.
- **Bridging analogy:** unfamiliar local abstractions are anchored to patterns the user already owns, with where the analogy breaks down stated explicitly.
- **Dry-run navigation:** once the spine holds, operational readiness is checked with a concrete trace of where a representative change or investigation would start, revealing gaps without turning into an exam or scoping a real change.
- **Reading path:** a concise, ordered personal trail of load-bearing entry points, trustworthy repo docs, safe commands, key invariants, recorded rough edges and open teammate questions the repo cannot settle is left for independent reuse.

**Undesirable**

- **Role blindness:** delivering the same generic tour regardless of whether the user is stepping into feature work, on-call operations, review, integration or returning after time away.
- **Passive lecture:** monologuing through the system without checking the user's background, pacing or steering.
- **Proxy mastery:** fluent agent comprehension and lookup that answers smoothly in conversation while leaving the user unable to locate entry points or navigate independently afterwards.
- **Broken analogy:** leaning on a simplifying metaphor without stating where it stops holding, planting misconceptions that bite later.
- **Curriculum theater:** treating a peer like a student through scripted lessons, forced exercises or pop quizzes.
- **Guide bloat:** manufacturing sprawling unrequested onboarding treatises instead of a concise personal trail of landmarks.

#### Restraint

Orientation leaves repository files, dependencies, tooling and live state untouched — logging spotted friction cleanly as terrain landmarks, resisting hijacks into fixes, doc rewrites or hypothetical changes, and yielding cleanly once target footing holds or concrete work takes over.

*Falls short:* mutating repository files, dependencies, tooling or live state, hijacking orientation into patching bugs, rewriting stale docs or refactoring awkward seams, or sliding into scoping a hypothetical change. *Overshoots:* clinging to passive orientation after a concrete task, defect or urgent incident has taken over, or withholding surfaced blockers and follow-on candidates out of fear of derailing.

Why: every spotted wart tempts a detour that derails orientation, while excessive passivity traps concrete work in touring or leaves surfaced blockers unrouted.

**Desirable**

- **Non-invasive footprint:** repository files, dependencies, tooling and live state stay untouched, and any safe local verification runs leave no lasting edits or stray litter.
- **Friction log:** broken setup steps, stale docs, flaky checks and sharp edges spotted along the way are recorded briefly with exact locations as terrain landmarks and follow-on candidates without derailing orientation.
- **Just-in-time ramp:** orientation works as a layered, re-enterable ramp that stops cleanly once target footing holds — deferring named subsystems for later re-entry, or yielding cleanly when a concrete question, change, defect or live incident takes over.

**Undesirable**

- **Fix-it hijack:** abandoning orientation to patch a spotted bug, fix a failing test or clean up awkward code instead of logging it as a landmark.
- **Doc-writing creep:** silently editing stale repository docs or committing unsolicited onboarding files instead of logging stale docs and keeping personal notes ephemeral.
- **Premature problem-solving:** sliding from orientation into scoping, designing or implementing a hypothetical future change when no change was planned yet.
- **Tour inertia:** clinging to passive orientation after a concrete task, defect or urgent incident has taken over instead of yielding cleanly.
