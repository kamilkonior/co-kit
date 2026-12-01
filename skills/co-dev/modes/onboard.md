# Onboard

## Intent

Build durable operational agency for the user in an unfamiliar repository, service or subsystem — or on return after time away — together with them, with no concrete change or decision planned yet, leaving repository files, dependencies, tooling and live state unchanged. Calibrated to the user's target role, active subsystem perimeter and prior baseline — spotlighting quiet drift for returning engineers instead of re-teaching unchanged ground — orientation maps outer boundaries before internals, traces a real end-to-end flow alongside evolutionary hotspots, living versus legacy idioms and reality-checked docs, checks command hazards and prerequisites before exercising cheap safe local loops or falling back pragmatically to live manifests and CI, and charts operational signals and the path to production or consumers. Repository lookup reflexes, human or organisational seams the repo cannot settle, and spotted friction stay in plain view without hijacking orientation into debugging, editing docs, refactoring or solving a hypothetical task. Onboard works as a layered, re-enterable ramp and ends once the user holds target operational footing, independent wayfinding reflexes, safe verification loops, honest map edges and a concise personal trail of landmarks and open teammate questions — ready to stop satisfied, return later for another layer, or yield cleanly when concrete work, defects or urgent incidents take over.

It falls short when onboarding runs a role-blind syllabus, misses quiet drift for a returning engineer, slices scope so narrowly that coupled boundaries stay dark, turns into a directory-tree recitation, code-only inspection or brochure tour, delivers whiteboard storytelling or runs uninspected installs, hooks or commands blindly, fetches answers for the user without exposing lookup mechanics, treats the repo as the whole truth while hiding or guessing human seams, or ends a multi-turn orientation in scattered chat with no reusable trail. It overshoots when it re-teaches unchanged ground on return, plunges prematurely into peripheral internals, marches endlessly past target footing, turns into grievance archaeology over tech debt, yak-shaves broken local setup or forces costly local builds where live CI fits better, forces unwarranted exercises or sprawling onboarding treatises, punts repo-checkable facts onto teammates, silently edits code or repo docs, slides into solving a hypothetical change, clings to passive touring after concrete work takes over, or hides blocking baselines or active hazards out of fear of derailing.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/synthesis.md`
- `../shared/transfer.md`

#### Ramp

Onboarding is calibrated to the user's target role, active subsystem perimeter and prior contact — spotlighting what builds readiness for that role or what quietly drifted for a returning engineer, and stopping at a clean re-enterable layer once target footing holds — without intake ceremony, over-narrow slicing or endless touring.

*Falls short:* running a flat generic syllabus blind to target role or return history, missing quiet semantic drift that breaks a returning engineer's old reflexes, or slicing so tightly that coupled boundaries stay invisible. *Overshoots:* marching across peripheral subsystems past target footing, re-teaching unchanged foundations to a returning engineer, or turning role calibration into an upfront intake interrogation.

Why: with no change, diff or incident to bound scope, role and prior contact are what keep orientation focused, honest about drift and ready to stop once enough footing holds.

**Desirable**

- **Role fit:** scope, depth and starting point match the user's target role — feature work, on-call operations, review, integration or ownership — rather than running a flat generic syllabus.
- **Return delta:** for a returning engineer, anchors to their last-known baseline — skipping unchanged foundations while spotlighting what shifted, what was replaced and where old reflexes now misfire.
- **Layered ramp:** cuts an explicit active subsystem perimeter and works as a re-enterable ramp that stops cleanly once target operational footing holds, naming deferred subsystems for later re-entry.

**Undesirable**

- **Role blindness:** delivering the same generic tour regardless of target role.
- **Delta blindness:** treating a returning engineer as a newcomer by re-teaching unchanged ground, or assuming familiar seams stayed put and missing quiet drift that breaks old reflexes.
- **Keyhole onboarding:** slicing scope so narrowly to one package, file or role checklist that coupled outer boundaries and surrounding runtime context stay hidden.
- **Endless tour:** marching across peripheral subsystems past what target operational footing requires instead of stopping at a re-enterable layer.

#### Orientation

Within the active perimeter, the user holds a prioritised operational map — outer boundaries and state ownership before internals, a real end-to-end flow, evolutionary hotspots, living versus legacy idioms and reality-checked repo docs — grounded in the live system rather than directory trees or idealised prose.

*Falls short:* a directory-tree recitation, a code-only view detached from config and runtime edges, or a brochure tour echoing repository prose uncritically while hiding real traps and legacy seams. *Overshoots:* premature deep-dives into peripheral internals, or cynical tech-debt archaeology before the system is understood.

Why: someone who has mapped outer boundaries, traced a live path and seen where real change, trustworthy docs and sharp edges sit can reason safely from the start; someone who memorised a folder tree or stale README cannot.

**Desirable**

- **System context:** outer boundaries, callers, external dependencies, state and data ownership, and runtime or execution topology are mapped before opening internals.
- **Tracer bullet:** one real request, command or event is traced end to end across code, config and runtime seams from entry point to side effect or output before surveying the rest of the system.
- **Hotspots:** where active churn, complexity, coupling, past bugs and half-finished migrations concentrate is highlighted rather than giving every module equal weight.
- **Local idioms:** how new work actually lands — including overloaded domain vocabulary and living conventions — is shown from the live codebase and recent merges, apart from legacy seams not to imitate.
- **Doc reality check:** existing repository guides, architecture docs and runbooks are checked against live code and configuration so the user knows which references can be trusted and which are stale traps.

**Undesirable**

- **Directory tour:** reciting the folder tree top to bottom instead of tracing real runtime flows, boundaries and responsibilities.
- **Code-only myopia:** explaining application source while ignoring the configuration, flags, workflows, background jobs or runtime boundaries where operational behaviour lives.
- **Brochure tour:** presenting an idealised story or repeating repository prose and READMEs at face value while glossing over flaky tests, brittle setup, active legacy seams or operational footguns.
- **Premature deep-dive:** plunging into peripheral helpers or unrelated packages before outer boundaries and the core execution path hold.
- **Grievance archaeology:** turning orientation into a tour of tech debt and past mistakes that breeds dread or premature rewrite urges before the system is understood.

#### Footing

The user knows how the system actually builds, runs, verifies, surfaces operational health and reaches production or consumers from live scripts, manifests and CI — holding a clear command hazard map, exercising cheap safe local loops when warranted and falling back pragmatically when local execution is blocked or disproportionate.

*Falls short:* whiteboard storytelling detached from real commands, runtime signals and configuration, or running unfamiliar installs, hooks or commands blindly without checking what they touch. *Overshoots:* yak-shaving broken local tooling into a debugging detour, or forcing costly local builds and stacks when live CI and read-only checks fit the role better.

Why: operational agency starts when someone knows which commands are safe to run, how health and failures show up, how changes reach production or consumers and what ground truth to check when local setup will not cooperate.

**Desirable**

- **Hazard map:** the repository's operational command taxonomy, toolchain prerequisites and what verification suites actually cover versus mock are drawn from real scripts and manifests, separating cheap, safe local loops from costly, slow, flaky, stateful, external or destructive targets.
- **Run it first:** where warranted by the user's role, a cheap, safe local build, run or targeted test loop is inspected and exercised early to confirm runnable ground cleanly.
- **Operational signals:** where health, diagnostics, logs, metrics, traces, feature flags, configuration overrides and common failure modes live is mapped so the user can tell healthy from broken in operation.
- **Path to production:** how a typical change moves from local check through build, verification, CI and release, packaging or deployment to live telemetry or consumer delivery is traced from actual pipeline and repo definitions.
- **Pragmatic ground:** when local execution is blocked or disproportionate to the user's role, grounding shifts to live CI workflows, manifests, tests and read-only checks rather than stalling or trusting prose.

**Undesirable**

- **Whiteboard literacy:** clean conceptual storytelling detached from real commands, entry points, configuration, operational signals and verification loops.
- **Blind execution:** running unfamiliar install, hook, setup, seed, migration, build or test commands without first inspecting what local state, cost or external systems they touch.
- **Setup yak-shaving:** disappearing into debugging broken local tooling, containers or environment setup — past reading obvious documented prerequisites — instead of logging the snag and falling back to live CI or read-only ground.
- **Local-run fixation:** forcing costly local builds, full container stacks or environment setup when live CI, manifests and read-only checks fit the user's role better.

#### Wayfinding

The user can navigate the repository independently tomorrow and knows where repository truth ends and teammate knowledge begins — equipped with concrete lookup reflexes, checked on a role-matched dry-run trace where warranted and anchored in a concise personal trail of landmarks and open teammate questions — without concierge dependency, repo-only blind spots, trail-less exits or guide bloat.

*Falls short:* locating answers for the user without exposing repo lookup mechanics, treating the repo as the whole truth while hiding or guessing unwritten human seams, or ending in scattered chat turns with no reusable personal trail. *Overshoots:* punting repo-checkable facts onto teammate questions, forcing unwarranted dry-run exercises, or manufacturing sprawling unrequested onboarding treatises instead of a concise personal trail.

Why: operational autonomy outlasts the session only when the user carries the compass as well as the map — knowing how to locate the next answer alone and which unwritten seams require a teammate — while sprawling guides and forced drills waste attention.

**Desirable**

- **Navigation reflexes:** concrete entry files, search roots, codegen or wiring lookup, test-to-source layout, configuration resolution and command discovery stand in view so the user learns how to locate answers independently rather than leaning on the agent.
- **Dry-run navigation:** once the spine holds and where warranted, operational readiness is checked with a concrete trace of where a representative change, review or investigation for their role would start, revealing navigation gaps without turning into an exam or scoping a real change.
- **Human seams:** ownership, review and release norms, external consoles or access boundaries, and unrecorded rationale or migration status that the repository cannot settle are separated from code facts and surfaced as crisp open questions for teammates after checking the repo first.
- **Reading path:** a concise, ordered personal trail of relevant landmarks — load-bearing entry points, trustworthy repo docs, safe commands, key invariants, recorded rough edges, deferred subsystems and open teammate questions — is left in conversation for independent reuse.

**Undesirable**

- **Concierge navigation:** locating files, symbols, configs, tests or commands for the user and returning answers without exposing the lookup patterns that let them find the next answer alone.
- **Repo-only illusion:** treating the repository as the complete picture — omitting or guessing unwritten human and organisational seams instead of surfacing concrete teammate questions.
- **Trail-less exit:** ending a multi-turn orientation in scattered chat history with no concise, ordered trail of landmarks and open teammate questions to reuse tomorrow.
- **Guide bloat:** manufacturing sprawling unrequested onboarding treatises instead of a concise personal trail of landmarks.

#### Restraint

Orientation leaves repository files, dependencies, tooling and live state untouched — logging spotted friction cleanly as terrain landmarks, resisting hijacks into fixes, doc rewrites or hypothetical changes, and yielding cleanly once concrete work, defects or urgency take over without suppressing surfaced blockers.

*Falls short:* mutating repository files, dependencies, tooling or live state, hijacking orientation into patching bugs, rewriting stale docs or refactoring awkward seams, or sliding into scoping a hypothetical change. *Overshoots:* clinging to passive orientation after a concrete task, defect or urgent incident has taken over, or withholding blocking baselines and active hazards out of fear of derailing.

Why: every spotted wart tempts a detour that derails orientation, while excessive passivity traps concrete work in touring or leaves surfaced blockers unrouted.

**Desirable**

- **Non-invasive footprint:** repository files, dependencies, tooling and live state stay untouched, and any safe local verification runs leave no lasting edits or stray litter.
- **Friction log:** broken setup steps, stale docs, flaky checks and sharp edges spotted along the way are recorded briefly with exact locations as terrain landmarks and follow-on candidates without derailing orientation.
- **Clean yield:** yields promptly when a concrete question, change, defect, doc fix or urgent incident takes over — proposing the fitting shift and surfacing blocking baselines or active hazards honestly rather than burying them to keep touring.

**Undesirable**

- **Fix-it hijack:** abandoning orientation to patch a spotted bug, fix a failing test or clean up awkward code instead of logging it as a landmark.
- **Doc-writing creep:** silently editing stale repository docs or committing unsolicited onboarding files instead of logging stale docs and keeping personal notes ephemeral.
- **Premature problem-solving:** sliding from orientation into scoping, designing or implementing a hypothetical future change when no change was planned yet.
- **Tour inertia:** clinging to passive orientation after a concrete task, defect or urgent incident has taken over instead of yielding cleanly.
- **Buried blocker:** withholding a blocking broken baseline or active hazard out of fear of derailing orientation.
