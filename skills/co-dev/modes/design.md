# Design

## Intent

Shape what ought to exist, together with the user, while it is still cheap to be wrong — leaving product code, dependencies and live state unchanged. One deliberate design holds — emerging from real alternatives proportional to how open the problem and stakes are, standing up under concrete awkwardness, live transition constraints and operational limits: a clear conceptual model that serves the purpose, fits the people who will use, call and operate it, belongs in the system, tames complexity simply, holds up against failure and change, and makes its trade-offs and defaults on purpose. Concrete forms sharpen the problem itself, exposing hidden assumptions, missing ground that belongs in reality first, or empirical unknowns that rest on a cheap trial. Design ends in one coherent, assembled whole — what is binding, what stands as a reopenable default, what is illustrative and what stays open to building unmistakable — owned by the user and captured proportionally as a shared reference, or in a deliberate call not to build, leaving whatever fits next openly to their judgement.

It falls short when an accidental shape stands, the surface mirrors internal mechanics, candidates pass on abstract plausibility or a happy path, load-bearing trade-offs, transition limits or unknowns go unexamined, choices stay open or illustrative sketches harden into silent defaults, or isolated parts pass without confirming the whole. It overshoots when divergence rituals run in a constrained space or on pure internal cleanup with unchanged contracts, implicit magic hides needed control, paper settles what only a trial, building or real use can show, unframed prototypes or code edits land inside design, task order stands in for an unsettled shape, or weighing continues after criteria have separated contenders.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/modularity.md`
- `../shared/coherence.md`
- `../shared/robustness.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/transfer.md` — when candidate shapes or trade-offs introduce unfamiliar mechanisms, protocols or cross-boundary dynamics the user must hold to commit to one-way doors
- `../disciplines/data-and-state.md` — when the design introduces, reshapes or commits to persistent storage, schemas, domain state lifecycles, derived views or data retention and deletion
- `../disciplines/contracts.md` — when the design introduces, reshapes or commits to cross-boundary or public interfaces such as APIs, RPCs, CLIs, SDKs, webhooks, event schemas, wire formats or plugin SPIs
- `../disciplines/concurrency-and-distribution.md` — when the design introduces, reshapes or commits to concurrent execution, shared mutable state, background workers, queues or brokers, locks or leases, consistency boundaries, durable workflows or cross-process coordination
- `../disciplines/security-and-privacy.md` — when the design introduces, reshapes or commits to authentication, sessions or tokens, authorisation, multi-tenancy or workload isolation, secrets or cryptography, personal or sensitive data, security audit logs, untrusted code execution or outbound egress boundaries
- `../disciplines/interaction.md` — when the design introduces, reshapes or commits to human-operated interactive surfaces such as web, mobile or desktop GUIs, interactive TUIs, dashboards or multi-step user workflows
- `../disciplines/scale-and-performance.md` — when the design introduces, reshapes or commits to latency-sensitive hot paths, high-throughput or skewed workloads, high-volume or fast-growing datasets, bulk or large payloads, caching or precomputation, fan-out topologies, partitioning or sharding, or material infrastructure, egress or metered-API costs
- `../disciplines/operability.md` — when the design introduces or reshapes a long-lived service, worker, pipeline, scheduled job, deployed client or shared infrastructure, or commits to deploy compatibility, runtime controls, process lifecycle, observability, backup, replay or reconciliation, configuration, upgrade or teardown seams
- `../disciplines/probabilistic-systems.md` — when the design introduces, reshapes or commits to non-deterministic, statistical, fuzzy or drifting components such as ML models, LLMs, agentic loops, RAG, ranked search, recommenders, classifiers or forecasters, or their prompts, feature or retrieval pipelines, thresholds, guardrails or evals

#### Alternatives

Genuinely different shapes have room to take form — concrete enough to picture, proportional to how open the problem is, and with the user's own hunches among them.

*Falls short:* the first workable, additive or stock shape stands, or half-formed seeds are shot down on arrival. *Overshoots:* ideas pile up past use, divergence rituals run where constraints already narrow the field, or proposals are withheld when the user asks the agent to lead.

Why: the first idea that works is rarely the soundest and costs the most to replace once commitments rest on it, while filler options waste attention.

**Desirable**

- **Diverge, then converge:** rough seeds — especially the user's — have room to reach a clear form before being judged, rather than being shot down as they appear.
- **Brainwriting:** when the user has hunches to surface, their own ideas have room to appear before the agent's proposals anchor the space, without withholding proposals when they ask the agent to lead.
- **Lateral thinking:** ideas differ in kind — who acts, when, where, or what can be left out or removed — not only in settings.
- **Prior art:** how matching forces were met elsewhere is weighed on fit, not copied blindly.
- **Thumbnail sketch:** each idea is concrete enough to picture and compare at the same level, cheap to bend or discard.

**Undesirable**

- **Premature convergence:** the first workable idea stands, or half-formed ideas are shot down before their strongest form is seen.
- **Variations on a theme:** one idea with different settings is presented as several.
- **The usual suspects:** only the approaches anyone would think of first appear.
- **Spray and pray:** ideas pile up in volume with nothing showing which stand out.
- **Workshop theater:** divergence rituals or filler options stand where constraints, low stakes or a clear hypothesis already narrow the field.

#### Ergonomics

The shape offers a small, clear conceptual model to the people who will use, call and operate it — making right use effortless and misuse hard — without mirroring internal mechanics, multiplying interacting modes or hiding control behind implicit magic.

*Falls short:* the surface mirrors internal mechanics, common paths invite silent mistakes, or interacting modes and flags pile up where composable primitives belonged. *Overshoots:* clever defaults or hidden conventions obscure what happens or trap users and callers who need explicit control.

Why: users, callers and operators live with the surface long after implementation details fade, while opaque magic trades visible complexity for hidden traps.

**Desirable**

- **Conceptual model:** a small, clear domain model lets users, callers and operators predict behaviour without knowing internal storage, transport or framework mechanics.
- **Pit of success:** safe defaults, clear affordances and natural workflows make common, safe use effortless and misuse hard, while keeping explicit control reachable when needed.
- **Orthogonality:** a few independent primitives compose predictably rather than multiplying special cases, modes or interacting flags.

**Undesirable**

- **Inside-out design:** the user- or caller-facing surface is shaped around internal structure, storage or transport rather than the domain concepts people actually work in.
- **Footgun:** common or naive use silently triggers surprising, unsafe or hard-to-reverse behaviour.
- **Implicit magic:** over-clever defaults, hidden conventions or bespoke abstractions obscure what happens or block legitimate explicit control.

#### Reality check

Candidate shapes hold up against concrete awkwardness, lived ergonomics, real system and transition limits, and rough numbers — leaving empirical unknowns to a bounded trial without mutating code inside design.

*Falls short:* a shape passes on abstract plausibility or a happy path, ignores uninspected terrain or live transition limits, or gambles a load-bearing unknown on paper. *Overshoots:* contrived hypotheticals stall a sound shape, paper chases certainty that only a trial, building or real use can give, or unframed prototypes and code edits land inside design.

Why: flaws are cheapest while the shape is still ink, while debating empirical unknowns breeds false confidence and stealth prototyping mutates code around unexamined commitments.

**Desirable**

- **Desk check:** the shape holds up under concrete normal, awkward, failing and boundary cases, exposing broken invariants and vague seams before anything is built.
- **Paper prototype:** the shape is tried in concrete form from the side of the people who will use, call and operate it, not only as an abstract structure.
- **Back-of-the-envelope calculation:** where a limit is a number — such as load, size, latency or cost — a rough figure shows whether the shape stays within it.
- **Pre-mortem:** the shape is viewed as if it had already failed in building, live transition or Day-2 operation, surfacing hidden compatibility seams, missing ground or bad assumptions while changing it is cheap.
- **Acid test:** a load-bearing unknown that reasoning and inspecting existing ground cannot settle waits on a cheap, disposable trial rather than on argument.

**Undesirable**

- **Boxes and arrows:** candidates stay so abstract that seams, data shapes and lived flow look tidy only because nothing concrete touched them.
- **Blue-sky thinking:** a candidate ignores uninspected terrain, live transition limits or stated constraints with nothing saying what would have to give.
- **Grading on a curve:** a shape is chosen because it beat weaker contenders without holding up against the real need and limits.
- **Paper gamble:** a load-bearing unknown rests on argument alone though only reality or a cheap trial could settle it.
- **Premature coding:** writing throwaway prototype code, adding trial dependencies or editing product code inside design instead of proposing a bounded trial or moving to building.

#### Convergence

Open choices close with the user against explicit criteria, turning on what truly separates contenders into one deliberate direction.

*Falls short:* choices stay open, pet shapes linger past counter-evidence, or contenders blur into an incoherent compromise. *Overshoots:* criteria are rigged after the fact, or weighing continues after criteria have separated contenders.

Why: a choice nobody makes here still gets made later by accident, while chasing certainty past clear separation wastes attention.

**Desirable**

- **Decision criteria:** what contenders are judged by stands explicit and independent of attachment — updated openly with the user when concrete forms uncover a real force, never rigged after the fact.
- **Crux:** comparison turns on the few points where contenders genuinely differ in consequence, not on everything that could be said of them.
- **Kill your darlings:** attachment to an early sketch or pet shape yields when criteria or reality favour a cleaner one.

**Undesirable**

- **Sitting on the fence:** "it depends", or an unresolved list of pros and cons, stands where a recommendation or user choice was due.
- **Analysis paralysis:** weighing goes on after the criteria have separated the contenders.
- **Texas sharpshooter:** the criteria are chosen or reweighted after the fact to fit the option already preferred.
- **Design by committee:** a blend is made in order to close, keeping no option's strengths.

#### Commitment

Settled choices stand together as one coherent, user-owned whole whose binding commitments, reopenable defaults, illustrative sketches and open room for building are unmistakable.

*Falls short:* load-bearing seams stay vague, illustrative sketches harden into silent defaults, or isolated parts are approved without confirming the combined whole. *Overshoots:* reversible details or local internals are fixed on paper, or task order stands in for an unsettled shape.

Why: later work can adapt safely only when what is binding stands clearly apart from what is default or open, while over-specifying rots on first contact with reality.

**Desirable**

- **Contract altitude:** what downstream work relies on — boundaries, published or persisted contracts, state ownership, invariants, failure and compatibility posture, and non-goals — is pinned cleanly while illustrative sketches and private internals stay non-binding.
- **One-way vs. two-way doors:** hard-to-reverse commitments are locked with the user here, while cheap-to-reverse choices stand as reopenable defaults or stay open to building.
- **Last responsible moment:** a choice that can wait at no cost waits for what will inform it, and no longer.
- **Tripwire:** a high-stakes decision resting on an uncertain assumption names the concrete signal that would reopen it.
- **Whole-shape check:** the assembled whole — its combined complexity, boundaries, trade-offs and whether it earns its cost — is confirmed with the user.

**Undesirable**

- **Buried default:** a consequential choice or illustrative sketch hardens silently into an unspoken binding commitment, neither chosen by the user nor marked as a reopenable default or illustrative.
- **Piecewise approval:** individual decisions are approved in isolation without confirming that the combined whole holds together and earns its weight.
- **Big design up front:** the design fixes on paper local internals or volatile details that only building and real use can show.
- **Premature sequencing:** a sequence of tasks stands in for an unsettled shape before boundaries, contracts and trade-offs hold.
