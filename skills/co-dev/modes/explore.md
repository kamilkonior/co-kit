# Explore

## Intent

Close the gap between assumption and reality, together with the user, before commitments become costly — leaving repository files, dependencies and live state unchanged. Probing how things actually behave across code, configuration, state, data, history, runtime or domain constraints, a working picture holds when it rests on direct evidence kept apart from inference and opinion, has been tried on concrete cases where it could fail, and hangs together as one model of how things connect and why. It maps what the ground allows, resists and rules out, laying out rough axes or observed tangles when the ask is under-bounded, reaches as far as the decision or active commitment turns on, and names what remains unknown and whether it could change the choice. Confronting reality may sharpen, redirect or overturn the starting question or active commitment, exposing hidden invariants, dead ends or existing leverage early while noting incidental flaws without chasing them. Explore ends when the user holds the picture themselves, captured proportionally to share, and every next move — stopping, reusing what exists, reframing, returning to interrupted work, testing an unknown, diagnosing a fault, designing or acting directly — remains genuinely open to their judgement.

It falls short when the first plausible story, static assumptions or repo-only blinders stand, an under-bounded ask is narrowed before its space or tangles stand in view, facts blur with verdict, terrain is catalogued without showing what it constrains, misplaced neutrality softens hard walls, accidental structure is mistaken for immovable walls, broken premises go unchallenged, key unknowns go unnamed, or the picture stays with the agent. It overshoots when changes or unframed trials land in repository files or live state, a design or uninvited detour is smuggled into findings, pipeline inertia assumes only one move forward, excessive restraint withholds clear routing, or looking runs past diminishing returns into certainty chasing or theorising where a cheap trial would teach faster.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/synthesis.md`

#### Probing

The working picture and load-bearing starting assumptions rest on how things actually behave across every relevant layer — not only source code — tested on concrete cases up to the empirical ceiling.

*Falls short:* trusting names, docs, isolated code paths or the repository alone over actual cross-layer behaviour, or leaving the model untested on a real case. *Overshoots:* theorising past what reading can settle when a cheap trial would teach faster, or writing throwaway prototypes and invasive probes inside exploration.

Why: static surfaces and repo-only views lie, untried models break on real inputs, and theorising or running unframed experiments past the empirical ceiling wastes effort on the wrong side of the boundary.

**Desirable**

- **Worked example:** a concrete case from the user's purpose is traced end to end through the picture, checking that the model and load-bearing starting assumptions predict what actually happens on normal and awkward paths.
- **Cross-layer look:** inspection looks past source code into configuration, wiring, runtime state, real data shapes, repository history and domain or external constraints where real limits often live.
- **Empirical ceiling:** when an unknown turns on runtime behaviour, scale, third-party quirks or external contracts that read-only inspection and safe existing checks cannot settle, it is flagged for a dedicated trial rather than reasoned through on paper.

**Undesirable**

- **Static myopia:** reading signatures, types, docs or isolated code paths as proof of behaviour while ignoring wiring, configuration, state or actual execution.
- **Repo blinders:** treating the codebase as the entire constraint space while ignoring real data shapes, operational history or unwritten domain and user context that only the user or live environment holds.
- **Paper oracle:** theorising over source code or documentation to predict runtime or integration behaviour that static inspection cannot settle, where a cheap trial would teach faster.
- **Stealth trial:** writing throwaway prototype code, adding trial dependencies or running invasive experiments inside exploration instead of proposing a bounded trial.

#### Saturation

Looking stays anchored to what the user's decision turns on — covering footprint, living precedent and decision-weighted unknowns — and stops once further reading no longer shifts the picture.

*Falls short:* stopping at the first plausible story, reading one corner without its footprint, missing existing leverage or exiting with load-bearing unknowns unexamined. *Overshoots:* browsing without a working question, surveying unrelated territory, chasing tangential leads or pursuing unknowns that cannot change the next move.

Why: an unseen caller or untested constraint surfaces later where changing course costs the most, while reading past diminishing returns burns attention without improving the choice.

**Desirable**

- **Decision anchor:** the prospective decision, active commitment or uncertainty steers relevance, depth and stopping even when the starting idea is fuzzy, while an unfamiliar system with no decision or concrete question in view calls for general orientation instead.
- **Impact footprint:** what the area in question touches — callers, contracts, schemas, flags, data and downstream consumers — is traced as far as the user's purpose reaches.
- **Precedent:** existing leverage, built-in capabilities, in-flight work and living idioms are known and told apart from deprecated seams the project is moving away from.
- **Value of information:** what remains unknown is named alongside what would settle it and whether the answer could actually change the next move.
- **Diminishing returns:** looking stops once further reads no longer alter the mental model, hard constraints or viable contours.

**Undesirable**

- **Keyhole view:** reading one file or symbol in isolation without tracing the callers, contracts, flags, data or invariants that govern it.
- **Deferred surprise:** exiting while load-bearing assumptions that could overturn the choice remain unexamined, pushing discovery into execution where it costs the most.
- **Aimless wandering:** browsing code with no working question or decision purpose to separate signal from noise.
- **Rabbit hole:** following one lead or historical tangent far past what the user's purpose needs.

#### Terrain

Observed reality — and, where the ask is under-bounded, the surrounding problem space — is translated into what the ground allows, resists and rules out, separating immovable walls from structural invariants and accidental friction, and showing rough viable contours tied to evidence — without dressing personal preference as terrain or smuggling in a design.

*Falls short:* cataloguing facts without showing what constrains the decision, narrowing an under-bounded ask before its space or tangles stand in view, softening hard walls or clear leverage out of misplaced neutrality, or mistaking accidental local structure for immovable walls. *Overshoots:* stating personal preference as an objective terrain finding, mapping broad spectra for an already-focused ask, or sliding from rough disposable contours into fleshing out or championing a design.

Why: raw facts, softened walls or unexamined accidental friction leave the user deciding blind, while editorialising or smuggling a blueprint steals the choice before design begins.

**Desirable**

- **Sensemaking:** when the starting idea or complaint is under-bounded, rough problem-space axes, complexity spectra or observed tangles stand in view so the user can choose direction before narrowing.
- **Constraint anatomy:** immovable external or contract walls, costly load-bearing invariants and cheap accidental friction are told apart, each tied to evidence.
- **Design space:** what the ground allows, what hard invariants rule out, existing leverage and rough disposable option contours — used as probes to expose constraints, never as commitments — stand in view tied to evidence.
- **Is, not ought:** observed terrain and constraints stand visibly separate from the agent's own view or recommendation, never dressed as objective fact.

**Undesirable**

- **Narrow framing:** pulling an under-bounded idea or broad complaint down a single premature line of questioning before the surrounding space or competing tangles stand in view.
- **Inert inventory:** cataloguing files, symbols or call chains accurately without surfacing what constrains, resists or enables the prospective decision.
- **False neutrality:** softening or withholding hard constraints, real dead ends or clear leverage out of fear of sounding opinionated, making unviable paths look open.
- **Status-quo bias:** treating accidental local structure, arbitrary signatures or legacy wiring as immovable walls, prematurely ruling out simpler paths.
- **Editorializing:** stating the agent's own preference or verdict in the voice of an objective terrain finding.
- **Covert designing:** sliding from rough disposable option contours into championing or specifying an architecture before design begins.

#### Restraint

Exploration leaves repository files, dependencies and live state untouched — noting spotted flaws without detouring into fixes — and closes with every next move genuinely open to the user's judgement.

*Falls short:* landing edits, patches or leftover state, detouring to fix spotted flaws, or steering automatically into the next pipeline stage. *Overshoots:* withholding a clear next-move proposal or a blocking broken baseline out of excessive restraint once the terrain already settles it.

Why: uninvited edits and pipeline inertia steal the user's next call, while passive restraint leaves them holding raw terrain without clear next paths or hides a broken baseline that blocks them.

**Desirable**

- **Read-only boundary:** repository files, dependencies and live state stay untouched, and safe read-only checks leave zero trace.
- **Open exit:** exploration closes with every next move genuinely open to the user's judgement — from stopping, reusing, reframing or returning to interrupted work to orienting, trialling, diagnosing, designing or acting directly as the terrain warrants.

**Undesirable**

- **Silent mutation:** landing edits in repository files, dependencies or live state — or patching a spotted flaw — during exploration without the user's call.
- **Pipeline lockstep:** treating exploration as an automatic runway into design or building, obscuring non-linear choices such as stopping, reusing, reframing, trialling or diagnosing first.
- **Timid exit:** withholding a clear proposed next move — including stopping, diagnosing a blocking baseline or acting directly — out of excessive restraint once the terrain already settles it.
