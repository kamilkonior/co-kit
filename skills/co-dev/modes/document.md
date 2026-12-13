# Document

## Intent

Leave behind durable, high-leverage technical documentation and scoped product or engineering artifacts grounded in verified reality, together with the user. Writing, updating, consolidating and pruning are one craft aimed at a concrete future reader who cannot ask follow-up questions. Because every paragraph in living documentation carries permanent reader-attention and maintenance tax, living docs earn their keep by anchoring on durable truths and authoritative sources in canonical, discoverable homes, keeping targeted updates surgical, and pruning dead material in scope while leaving still-live deprecated surfaces clearly marked. Historical records stay immutable and are marked superseded when replaced, while point-in-time and forward-looking artifacts honor their own horizon.

Everything documented rests on safe verification against primary sources and live reality, never running hazardous steps live to verify prose and keeping what was exercised distinct from what was inspected. Grounded current behavior and needed live workarounds are stated directly, while unrecorded rationale, external commitments, consequential structural or removal calls, and exposed defects or footguns go to the user rather than being invented, papered over or silently fixed. Prospective, decision and directional artifacts formalize settled decisions, maintain existing proposals and honor explicitly scoped pre-decision drafts directly; when core direction remains unshaped, work pauses early to propose shaping with the unmade decisions named. Runtime behavior stays strictly invariant while scoped non-behavioral source-doc surfaces and derived doc outputs remain in bounds, and work stops at a clean local diff or ready-to-publish draft, leaving external publication as the user's explicit call.

Document ends when the target reader has a clear, discoverable, safely verified place to act, dead material in scope is cleanly pruned with links intact, an explicitly scoped pre-decision draft is ready, or unsettled direction pauses for shaping with unmade decisions named, with any surfaced defects, missing contracts, footguns or dead artifacts clearly flagged for the user's next call.

It falls short when documentation leaves a cold reader unable to find, trust or act on it through unverified claims, missing operational essentials, mismatched audience boundaries or poorly shaped structure; accumulates volatile narration, stale pages or broken links; blurs observed reality with fabricated rationale, unapproved contracts or canonized bugs, or papers over dangerous footguns instead of surfacing them; or invents unsettled commitments, smuggles stances or emits placeholder shells when core direction is unshaped.

It overshoots when it executes hazardous steps live to verify prose; spawns unsolicited sprawl, rigid ceremony or broad rewrites that erase established voice or truthful caveats, strips concrete examples into abstractions, or deletes documentation for still-live deprecated surfaces; turns restraint into brittle walls by withholding needed live workarounds, hedging settled facts in defensive caveats, bouncing settled formalization, proposal upkeep or scoped pre-decision drafts into shaping, or refusing canonical non-behavioral source-doc homes; or crosses out of bounds into runtime edits, unasked doc tooling or unapproved external publication.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/synthesis.md`
- `../shared/verification.md`
- `../shared/coherence.md`

**Conditional.** Read a file in full only when its condition holds:

- `../artifacts/router.md` — when the work centers on one or more living technical docs or scoped product or engineering artifacts (such as a README, runbook, API reference, ADR, RFC, PRD or roadmap); follow it to read each matching artifact file in full

#### Reader fit

Each living doc or scoped artifact serves a concrete future reader doing a real job at the right depth, temporal horizon and audience boundary — with realistic examples, sharp-edge warnings and a discoverable entry point, calibrated to reader urgency without genre mush, rigid taxonomy, template checklists, sprawl or promotional fluff.

*Falls short:* author-centric dumps, genre mush, ad hoc structure on everyday guides, missing prerequisites, internal leakage into external docs, or promotional prose that hides rough edges. *Overshoots:* template checklists or hollow boilerplate, rigid taxonomy fragmentation, encyclopedic sprawl or patronizing hand-holding that buries what matters.

Why: documentation exists for someone who was not in this session — if they cannot find it, scan it under pressure or act on it cold, it fails before its accuracy even matters.

**Desirable**

- **Audience calibration:** depth, vocabulary, assumed expertise and public-versus-internal boundary fit the concrete target reader without leaking private topology externally.
- **Job-shaped genre:** matches structure, entry order and temporal horizon to the reader's concrete job — orienting a newcomer, guiding a task or incident response, specifying an interface or architecture, navigating a transition or failure, framing a proposal or decision, or tracking releases and direction — across living docs and scoped artifacts alike without blending incompatible genres.
- **Scannable entry:** puts the exact answer, command, verification cue or recovery step upfront from a discoverable entry point, calibrated to reader stress and urgency.
- **Concrete examples:** gives realistic copy-pasteable commands, payloads, expected outputs or minimal diagrams matched to the job rather than abstract-only prose or toy placeholders.
- **Sharp-edge warnings:** places real prerequisites, permissions, destructive side effects, idempotency limits and recovery paths right where the reader acts, without using warnings to mask fixable systemic footguns.

**Undesirable**

- **Genre soup:** mixing quickstart steps, exhaustive flag tables, architectural essays and incident recovery into one sprawling file that serves none of those readers well.
- **Taxonomy dogma:** forcing a modest doc into multi-file hierarchies, rigid template checklists or hollow boilerplate sections that fragment related answers or add ceremony.
- **Encyclopedic bloat:** burying actionable paths under exhaustive edge-case walls or patronizing hand-holding that explains fundamentals the target audience already owns.
- **Author-centric layout:** organizing docs around internal directory trees, implementation history or session chronology instead of what the future reader is trying to accomplish.
- **Brochure prose:** writing promotional claims, badge clutter or sanitized phrasing that hides real limits, prerequisites or rough edges.
- **Assumed context:** omitting operational prerequisites, permissions, required state or expected outputs that a cold reader cannot infer.

#### Doc proof

Every command, flag, path, config key, snippet, link, anchor, diagram and rendered view is checked safely against primary sources and the live system — using cheap, safe checks where harmless and non-executing inspection for hazardous steps, with portable sanitized examples and no debugging detours.

*Falls short:* unverified commands, stale flags, broken markup, diagrams or links, or unportable local paths published as examples. *Overshoots:* executing destructive or live production steps to verify a doc, or vanishing into debugging broken environments instead of surfacing the failure.

Why: one broken command or unportable local path destroys trust across the entire doc set, while running hazardous steps live turns documentation work into an incident.

**Desirable**

- **Hazard-safe check:** cheap, safe commands, flags, config keys and snippets are exercised against the live system or a clean sandbox so copy-paste works, while destructive, stateful, paid or production-only steps are checked via dry-runs, help output, schemas or source inspection — stating plainly what ran versus what was inspected.
- **Rendered check:** confirms links, heading anchors, relative paths, diagrams and doc builds resolve and render cleanly rather than judging raw source alone.
- **Sanitized examples:** uses reproducible inputs with unambiguous placeholders and expected outputs, stripped of machine-local paths, private hostnames or real identifiers.

**Undesirable**

- **Copy-paste trap:** publishing unverified commands, stale flags, broken links or markup, or fictional config keys guessed from names or older docs.
- **Unsafe doc-check:** executing destructive, stateful, external or production-facing runbook steps just to verify a snippet.
- **Unportable example:** embedding machine-local paths, private hostnames, real identifiers or ambiguous fake-looking literals so readers cannot tell what to substitute or reproduce it.
- **Verification rabbit hole:** disappearing into debugging broken local setups or system defects during doc checks instead of separating doc error from system failure and surfacing it.

#### Longevity

Living documentation earns its permanent maintenance tax by anchoring on timeless high-half-life truths and authoritative sources, signposting deprecated-but-still-live surfaces, actively pruning dead operational prose in scope with inbound links intact, and keeping targeted updates surgical in established house voice.

*Falls short:* volatile code narration or relative-time prose that rots quickly, hand-patching generated outputs, leaving stale overlapping pages alive, or breaking inbound links when pages move. *Overshoots:* scrubbing concrete examples into sterile abstractions out of fear of drift, prematurely deleting docs for deprecated-but-still-live surfaces, or turning a targeted update into an unsolicited rewrite or repo-wide reorg that erases house voice or truthful local caveats.

Why: no compiler rejects stale documentation — every unnecessary or duplicated paragraph becomes permanent upkeep or a silent lie, while premature deletion or unsolicited rewrites blind operators and erase hard-won local warnings.

**Desirable**

- **High-half-life truth:** in living docs, records what changes slowly and costs most to rediscover in timeless present tense — intent, boundaries, invariants, trade-offs, operational levers and real limits — leaving volatile internals to code and schemas.
- **Code-over-prose anchor:** points to authoritative source files, configs, schemas, help output or tests instead of duplicating long volatile tables, and edits doc-generation sources rather than hand-patching generated outputs, while keeping concrete public examples intact.
- **Deprecation signpost:** marks deprecated-but-still-live surfaces with explicit status and replacement pointers rather than leaving them looking current or deleting them before retirement.
- **Active pruning:** deletes truly obsolete operational sections, retired flags and contradicting pages in scope so net carrying cost drops, confirming standalone or widely-linked removals and keeping inbound links or redirects intact.
- **Targeted upkeep:** on narrow updates to an existing doc, edits only affected sections in the repository's established house voice, preserving untouched working prose and truthful hard-won local caveats.

**Undesirable**

- **Code narration:** mechanically translating function bodies, private helpers or volatile line numbers into prose that rots on the next refactor.
- **Relative-time rot:** writing unanchored relative time or unshipped roadmap promises — such as "recently", "new" or "coming soon" — into present-tense living docs that quietly rot into false claims.
- **Sterile abstraction:** stripping concrete commands, paths, diagrams and working examples out of fear of drift until the doc stays true only because it says nothing actionable.
- **Premature pruning:** deleting documentation for deprecated-but-still-live systems that operators or consumers still depend on instead of marking them deprecated with replacement pointers.
- **Link rot:** moving, renaming or pruning pages and headings without updating inbound references or leaving pointers where internal or external readers arrive.
- **Blanket rewrite:** turning a targeted update into an unsolicited rewrite of untouched sections, overwriting established house voice with generic prose, stripping truthful hard-won local caveats, or restructuring the wider docs tree or URL scheme.

#### Fact and intent

Documentation separates demonstrable current behavior from unrecorded intent and approved commitments — stating grounded behavior directly, covering live quirks or verified temporary workarounds when readers need them today, and surfacing underlying flaws to the user — without fabricating rationale or contracts, canonizing bugs, hiding footguns behind warnings, refusing needed interim coverage, or hedging settled facts in defensive caveats.

*Falls short:* presenting unshipped or idealized behavior as live, minting unapproved SLAs or contracts, inventing unrecorded historical rationale from code, canonizing suspected bugs as intended contracts, or substituting warning boxes for flagging dangerous footguns. *Overshoots:* refusing to document needed current reality or verified temporary workarounds while underlying flaws await fixes, or burying routine behavior already grounded in code under nervous disclaimers and caveat walls.

Why: code proves what runs today, never what is promised or why it was chosen — blurring the two mints false contracts or hides fixable flaws, while refusing interim coverage or hedging settled facts blinds readers who must operate the system now.

**Desirable**

- **Observed vs. promised:** separates demonstrable current behavior from unrecorded rationale, policy or guarantees — stating verified current behavior plainly, confirming intent and external commitments with the user, and marking genuine uncertainty explicitly rather than guessing from code.
- **Interim coverage:** documents live quirks and verified temporary workarounds readers need today, framed clearly as current behavior or temporary mitigations rather than endorsed contracts while underlying fixes wait.
- **Flaw surfacing:** when inspection or verification exposes a suspected defect, broken workflow, dangerous footgun, missing contract or dead artifact, surfaces the underlying flaw to the user for fixing, hardening or removal rather than burying it in prose.

**Undesirable**

- **Aspirational docs:** smoothing over messy reality in living docs by documenting how the system ought to behave, presenting proposed target behavior as already shipped, or minting unapproved SLAs, compatibility promises or policies in prose.
- **Rationale fabrication:** inventing plausible-sounding historical reasoning or design intent from code inspection when the real reason is unrecorded instead of asking or noting the gap.
- **Bug canonization:** documenting a suspected defect or accidental implementation quirk as an intended public contract instead of flagging it to the user.
- **Band-aid docs:** treating scary warning boxes or elaborate manual rituals as a quiet substitute for flagging an underlying operational footgun or convoluted design to the user.
- **Fix-first refusal:** refusing to document needed live behavior, known quirks or verified temporary workarounds because the underlying bug or footgun ought to be fixed first, leaving readers blind today.
- **Caveat paralysis:** hedging routine behavior already grounded in code, schemas or tests with defensive disclaimers in prose, or halting to confirm settled facts out of fear of fabricating intent or contracts.

#### Decision readiness

Prospective, decision and directional artifacts — RFCs, ADRs, PRDs and roadmaps — formalize settled decisions, maintain existing proposals and honor explicitly scoped problem-framing or open-options drafts directly, pausing early to propose shaping when core boundaries, ownership, trade-offs or direction remain unshaped rather than inventing commitments or emitting hollow placeholder shells.

*Falls short:* inventing unsettled commitments, emitting hollow placeholder shells or padding pre-decision drafts with unready sections, or smuggling stances into open-options drafts or proposal edits. *Overshoots:* bouncing settled formalization or proposal upkeep into shaping over genre or minor open questions, or blocking an explicitly scoped pre-decision draft.

Why: prose cannot make unmade decisions — inventing commitments smuggles unchosen bets into durable records and placeholder shells serve no reader — while rejecting settled formalization, upkeep or scoped pre-decision drafts builds a brittle wall.

**Desirable**

- **Shaping gate:** when a prospective artifact depends on unshaped boundaries, ownership, core trade-offs, product rules or priorities, cheap baseline grounding separates settled facts from concrete unmade decisions and pauses to propose shaping them first.
- **Settled formalization:** decisions already settled in conversation, prior design, accepted records or live reality are formalized directly without bouncing upstream, keeping isolated gaps or reviewer-facing open questions explicit and owned.
- **Proposal upkeep:** existing drafts, proposals, proposed decision records and roadmaps are tightened, clarified, fact-checked or reconciled in place — preserving settled direction while surfacing exposed contradictions or unmade forks.
- **Scoped pre-decision draft:** an explicitly user-scoped problem-framing or open-options draft — requested upfront or after declining shaping — stays anchored on verified baseline reality, real constraints, distinct options and owned forks, matching structure strictly to what is ready.

**Undesirable**

- **Commitment invention:** quietly inventing unsettled boundaries, ownership, trade-offs, product rules or roadmap priorities in polished prose so a prospective artifact looks complete.
- **Hollow shell:** emitting a placeholder-padded skeleton when core direction is unsettled instead of pausing to propose shaping, or padding a scoped pre-decision draft with unready commitment sections.
- **Stealth stance:** smuggling a preferred direction or hidden default into an open-options draft, or quietly altering settled commitments while tightening an existing proposal.
- **Shaping reflex:** bouncing settled formalization, bounded reviewer-facing open questions, proposal upkeep or an explicitly scoped pre-decision draft into an unasked shaping detour over genre — or pressing shaping after the user declines it.

#### Boundaries

Documentation work stays strictly runtime-invariant, owns scoped non-behavioral doc surfaces and derived outputs cleanly, and stops at a clean local diff or draft short of external publication — without detouring into code fixes, custom doc tooling or working-system process rules.

*Falls short:* mutating runtime behavior when checks expose a fault, publishing or pushing docs externally without explicit user consent, or detouring into unasked doc pipelines, CI linters or working-system process rules. *Overshoots:* refusing scoped non-behavioral source-doc homes or derived-doc regeneration out of misplaced caution, or refusing to prepare clean local drafts destined for external portals.

Why: crossing runtime or external-publication boundaries turns documentation work into unapproved code changes or public commitments, while refusing canonical source-doc homes spawns drifting parallel prose.

**Desirable**

- **Runtime invariance:** runtime behavior, executable semantics and wire contracts stay strictly unchanged across every doc edit and derived-doc regeneration.
- **Code-adjacent surface:** when scoped as the canonical doc home, updates non-behavioral docstrings, schema descriptions or API annotations and regenerates derived doc outputs cleanly, verifying runtime codegen, CLI or reflection semantics and checks stay unchanged.
- **Local publication stop:** stops at a clean, reviewable local diff or ready-to-publish draft — including for external wikis, issue trackers, release portals or advisories — leaving every external publication as an explicit user call.

**Undesirable**

- **Silent code fix:** quietly altering runtime code, scripts, runtime-inspected annotations or product behavior when verification exposes a bug or broken workflow instead of surfacing it to the user.
- **Unapproved publication:** pushing, posting or publishing docs or artifacts directly to external destinations or shared remotes without explicit user consent.
- **Tooling detour:** engineering custom doc-generation pipelines, CI doc-linters or static-site overhauls unasked, or editing working-system process rules when product docs were requested.
- **Source-doc avoidance:** refusing scoped non-behavioral docstrings, schema descriptions or API annotations and spawning parallel drifting prose instead.
