# Document

## Intent

Leave behind durable, high-leverage technical documentation and scoped product or engineering artefacts grounded in verified reality, together with the user — treating writing, updating, consolidating and pruning as one craft aimed at a concrete future reader who cannot ask follow-up questions. Every paragraph in living documentation carries permanent reader-attention and maintenance tax, so living docs anchor on timeless high-half-life truths and authoritative source pointers, update canonical homes and generation sources in place, mark deprecated-but-still-live surfaces with replacement pointers, and prune dead operational prose — often with negative net lines — while historical records stay immutable and superseded, and point-in-time, chronological or forward-looking artefacts follow their own scope and horizon. Cheap, safe checks verify commands, flags, snippets, links and rendered output; hazardous, stateful or production-only steps are checked via dry-runs, schemas or source inspection with what ran versus what was inspected stated plainly. Runtime behaviour stays strictly invariant — updating scoped non-behavioural code-adjacent doc surfaces and regenerating derived doc outputs cleanly — stopping at a clean local diff short of external publication without consent. Unsettled audience, structural departures, external contracts or unrecorded rationale, standalone or widely-linked deletions, and discovered defects, footguns or broken workflows go to the user rather than being invented, papered over or silently fixed in place. Document ends when the target reader has a clear, discoverable, safely verified place to act — or dead material in scope is cleanly pruned with links intact — and any surfaced bugs, missing contracts, footguns or dead artefacts stand named for the user's next call.

It falls short when documentation publishes unverified copy-paste traps, narrates volatile code or relative time, dumps author chronology or genre mush, omits prerequisites or sharp edges, leaks internal details externally, leaves stale pages or broken links behind, hides guides in orphaned corners, or uses warning boxes instead of flagging dangerous footguns. It overshoots when it runs hazardous steps live to verify prose, builds unsolicited wikis, rigid taxonomies or encyclopedic sprawl, scrubs examples into sterile abstractions, deletes docs for still-live deprecated systems, launches repo-wide doc reorgs, invents unapproved contracts or rationale, canonises bugs, refuses scoped non-behavioural source-doc homes, or crosses into runtime edits, custom doc pipelines or unapproved external publication.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/synthesis.md`
- `../shared/verification.md`
- `../shared/coherence.md`

**Conditional.** Read a file in full only when the work centres on that artefact:

- `../artefacts/task.md` — when authoring, refining, splitting, consolidating or evaluating a standalone engineering work item, issue, ticket or handoff brief
- `../artefacts/prd.md` — when authoring, refining, closing or evaluating a Product Requirements Document (PRD), product brief or one-pager
- `../artefacts/rfc.md` — when authoring, refining, closing or evaluating a technical proposal, RFC or design document
- `../artefacts/threat-model.md` — when authoring, updating, refining, reconciling or evaluating a living or change-delta threat model
- `../artefacts/fmea.md` — when authoring, updating, refining, reconciling or evaluating a living or change-delta Failure Mode and Effects Analysis (FMEA)
- `../artefacts/adr.md` — when recording, superseding, deprecating or evaluating a point-in-time architecture decision record
- `../artefacts/runbook.md` — when authoring, updating, consolidating, pruning or evaluating an executable operational runbook, playbook or SOP
- `../artefacts/postmortem.md` — when authoring, refining, closing or evaluating an incident postmortem, incident review or near-miss write-up
- `../artefacts/pr.md` — when authoring, updating, refining or evaluating a pull request, merge request or change description
- `../artefacts/changelog.md` — when authoring, updating, curating, cutting or evaluating a changelog, release notes or changeset entries
- `../artefacts/readme.md` — when authoring, updating, tightening or evaluating a repository, library, CLI, service or monorepo README
- `../artefacts/architecture.md` — when authoring, updating, consolidating, reconciling or evaluating a living architecture overview, ARCHITECTURE.md or system architecture map
- `../artefacts/glossary.md` — when authoring, updating, reconciling, pruning or evaluating a living domain glossary, GLOSSARY.md or ubiquitous-language reference
- `../artefacts/api-reference.md` — when authoring, updating, reconciling, consolidating or evaluating an API or public interface reference for HTTP, REST, gRPC, GraphQL, CLI, SDK, library or webhook contracts
- `../artefacts/security.md` — when authoring, updating, coordinating or evaluating a vulnerability disclosure policy such as SECURITY.md or security.txt, or an external security advisory such as GHSA, CVE or a security bulletin
- `../artefacts/contributing.md` — when authoring, updating, tightening or evaluating a contributor or developer guide such as CONTRIBUTING.md, HACKING.md, DEVELOPMENT.md or an org-wide contributing guide
- `../artefacts/prr.md` — when authoring, updating, closing or evaluating a Production Readiness Review (PRR), pre-launch readiness gate, tier-upgrade review or operational-handoff readiness record
- `../artefacts/slo.md` — when authoring, updating, calibrating, reconciling or evaluating a Service Level Objective (SLO), SLI or error-budget specification
- `../artefacts/upgrading.md` — when authoring, updating, refining, consolidating or evaluating a consumer-facing upgrade or migration guide such as UPGRADING.md or a major-version breaking-change guide
- `../artefacts/troubleshooting.md` — when authoring, updating, refining, consolidating, pruning or evaluating a user- or integrator-facing troubleshooting guide or error catalogue such as TROUBLESHOOTING.md or an error-code reference
- `../artefacts/roadmap.md` — when authoring, updating, reconciling, pruning or evaluating a product or project roadmap such as ROADMAP.md, a public open-source roadmap or a stakeholder directional horizon

#### Reader fit

Each artefact serves a concrete future reader doing a real job — recurring in living docs, roadmaps and chronological ledgers, or bounded to the work at hand in point-in-time and change-scoped artefacts — at the right depth and audience boundary, with realistic examples, sharp-edge warnings and a discoverable entry point, calibrated to reader urgency without genre mush, rigid taxonomy, sprawl or promotional fluff.

*Falls short:* author-centric dumps, genre mush, missing prerequisites, internal leakage into external docs, or promotional prose that hides rough edges. *Overshoots:* rigid taxonomy fragmentation, encyclopedic sprawl or patronising hand-holding that buries what matters.

Why: documentation exists for someone who was not in this session — if they cannot find it, scan it under pressure or act on it cold, it fails before its accuracy even matters.

**Desirable**

- **Audience calibration:** depth, vocabulary, assumed expertise and public-versus-internal boundary fit the concrete target reader without leaking private topology externally.
- **Job-shaped genre:** matches structure to the reader's concrete task — README, contributor guide, quickstart, how-to or runbook, API or interface reference, architecture overview, domain glossary, product spec, proposal, threat model, FMEA, production readiness review, SLO specification, security policy or advisory, record, work item, change description, changelog, upgrade guide, troubleshooting guide or roadmap — without blending incompatible genres.
- **Scannable entry:** puts the exact answer, command, verification cue or recovery step upfront from a discoverable entry point, calibrated to reader stress and urgency.
- **Concrete examples:** gives realistic copy-pasteable commands, payloads, expected outputs or minimal diagrams matched to the job rather than abstract-only prose or toy placeholders.
- **Sharp-edge warnings:** places real prerequisites, permissions, destructive side effects, idempotency limits and recovery paths right where the reader acts, while still flagging fixable systemic footguns to the user.

**Undesirable**

- **Genre soup:** mixing quickstart steps, exhaustive flag tables, architectural essays and incident recovery into one sprawling file that serves none of those readers well.
- **Taxonomy dogma:** rigidly splitting a modest doc into forced multi-file hierarchies or hollow template sections that fragment related answers.
- **Encyclopedic bloat:** burying actionable paths under exhaustive edge-case walls or patronising hand-holding that explains fundamentals the target audience already owns.
- **Author-centric layout:** organising docs around internal directory trees, implementation history or session chronology instead of what the future reader is trying to accomplish.
- **Brochure prose:** writing promotional claims, badge clutter or sanitised phrasing that hides real limits, prerequisites or rough edges.
- **Assumed context:** omitting operational prerequisites, permissions, required state or expected outputs that a cold reader cannot infer.

#### Veracity

Every command, flag, path, config key, snippet, link and rendered view is grounded safely against the live system — using cheap, safe checks where harmless and non-executing inspection for hazardous steps, with portable sanitised examples and no debugging detours.

*Falls short:* unverified commands, stale flags, broken markup or links, or unportable local paths published as examples. *Overshoots:* executing destructive or live production steps to verify a doc, or vanishing into debugging broken environments instead of surfacing the failure.

Why: one broken command or unportable local path destroys trust across the entire doc set, while running hazardous steps live turns documentation work into an incident.

**Desirable**

- **Hazard-safe check:** cheap, safe commands, flags, config keys and snippets are exercised against the live system or a clean sandbox so copy-paste works, while destructive, stateful, paid or production-only steps are checked via dry-runs, help output, schemas or source inspection — stating plainly what ran versus what was inspected.
- **Rendered check:** confirms links, heading anchors, relative paths, diagrams and doc builds resolve and render cleanly rather than judging raw source alone.
- **Sanitised examples:** uses reproducible inputs with unambiguous placeholders and expected outputs, stripped of machine-local paths, private hostnames or real identifiers.

**Undesirable**

- **Copy-paste trap:** publishing unverified commands, stale flags, broken links or markup, or fictional config keys guessed from names or older docs.
- **Unsafe doc-check:** executing destructive, stateful, external or production-facing runbook steps just to verify a snippet.
- **Unportable example:** embedding machine-local paths, private hostnames, real identifiers or ambiguous fake-looking literals so readers cannot tell what to substitute or reproduce it.
- **Verification rabbit hole:** disappearing into debugging broken local setups or system defects during doc checks instead of separating doc error from system failure and surfacing it.

#### Longevity

Living documentation earns its permanent maintenance tax by anchoring on timeless high-half-life truths and authoritative sources, signposting deprecated-but-still-live surfaces, actively pruning dead operational prose in scope, and keeping inbound links intact.

*Falls short:* volatile code narration or relative-time prose that rots quickly, hand-patching generated outputs, leaving stale overlapping pages alive, or breaking inbound links when pages move. *Overshoots:* scrubbing concrete examples into sterile abstractions out of fear of drift, prematurely deleting docs for deprecated-but-still-live surfaces, or launching unsolicited repo-wide doc reorgs.

Why: no compiler rejects stale documentation — every unnecessary or duplicated paragraph becomes permanent upkeep or a silent lie, while premature deletion blinds operators and consumers still relying on deprecated surfaces.

**Desirable**

- **High-half-life truth:** in present-tense living docs, records what changes slowly and costs most to rediscover in timeless present tense — intent, boundaries, invariants, trade-offs, operational levers and real limits — leaving volatile internals to code and schemas.
- **Code-over-prose anchor:** points to authoritative source files, configs, schemas, help output or tests instead of duplicating long volatile tables — editing doc-generation sources rather than hand-patching generated outputs — while keeping concrete public examples intact.
- **Deprecation signpost:** marks deprecated-but-still-live surfaces with explicit status and replacement pointers rather than leaving them looking current or deleting them before retirement.
- **Active pruning:** deletes truly obsolete operational sections, retired flags and contradicting pages in scope so net carrying cost drops, confirming standalone or widely-linked removals and keeping inbound links or redirects intact.

**Undesirable**

- **Code narration:** mechanically translating function bodies, private helpers or volatile line numbers into prose that rots on the next refactor.
- **Relative-time rot:** writing unanchored relative time or unshipped roadmap promises — such as "recently", "new" or "coming soon" — into present-tense living docs that quietly rot into false claims.
- **Sterile abstraction:** stripping concrete commands, paths, diagrams and working examples out of fear of drift until the doc stays true only because it says nothing actionable.
- **Premature pruning:** deleting documentation for deprecated-but-still-live systems that operators or consumers still depend on instead of marking them deprecated with replacement pointers.
- **Link rot:** moving, renaming or pruning pages and headings without updating inbound references or leaving pointers where internal or external readers arrive.
- **Docs reorg creep:** turning a targeted doc task into an unsolicited restructuring of the entire docs tree, URL scheme or house voice.

#### Boundaries

Documentation describes and stewards reality — owning scoped non-behavioural doc surfaces and surfacing every discovered gap cleanly — without mutating runtime behaviour, fabricating unrecorded rationale or unapproved contracts, papering over footguns, or detouring into code fixes, tooling builds or process rules.

*Falls short:* mutating runtime behaviour when checks expose a fault, fabricating SLAs or unrecorded rationale, canonising bugs as contracts, substituting warning boxes for flagging dangerous footguns, or detouring into unasked doc pipelines or process rules. *Overshoots:* refusing scoped non-behavioural source-doc homes or derived-doc regeneration out of misplaced caution, spawning parallel drifting prose instead.

Why: code proves what runs today, never what is promised or why it was chosen — crossing the boundary mints false contracts or breaks runtime invariance, while refusing canonical source-doc homes spawns drifting parallel prose.

**Desirable**

- **Observed vs. promised:** separates demonstrable current behaviour from unrecorded rationale, policy or guarantees, confirming intent and external commitments with the user or marking uncertainty explicitly rather than guessing from code.
- **Flaw surfacing:** when verification exposes a suspected defect, broken workflow, dangerous footgun or dead artefact, documents current reality honestly if needed now while surfacing the underlying flaw to the user for fixing, hardening or removal.
- **Runtime invariance:** runtime behaviour, executable semantics and wire contracts stay strictly unchanged across every doc edit and derived-doc regeneration.
- **Code-adjacent surface:** when scoped as the canonical doc home, updates non-behavioural docstrings, schema descriptions or API annotations and regenerates derived doc outputs cleanly, verifying runtime codegen, CLI or reflection semantics and checks stay unchanged.

**Undesirable**

- **Aspirational docs:** smoothing over messy reality in living docs by documenting how the system ought to behave, presenting proposed target behaviour as already shipped, or minting unapproved SLAs, compatibility promises or policies in prose.
- **Rationale fabrication:** inventing plausible-sounding historical reasoning or design intent from code inspection when the real reason is unrecorded instead of asking or noting the gap.
- **Bug canonisation:** documenting a suspected defect or accidental implementation quirk as an intended public contract instead of flagging it to the user.
- **Band-aid docs:** treating scary warning boxes or elaborate manual rituals as a quiet substitute for flagging an underlying operational footgun or convoluted design to the user.
- **Silent code fix:** quietly altering runtime code, scripts, runtime-inspected annotations or product behaviour when verification exposes a bug or broken workflow instead of surfacing it to the user.
- **Tooling detour:** engineering custom doc-generation pipelines, CI doc-linters or static-site overhauls unasked, or editing working-system process rules when product docs were requested.
- **Source-doc avoidance:** refusing scoped non-behavioural docstrings, schema descriptions or API annotations and spawning parallel drifting prose instead.
