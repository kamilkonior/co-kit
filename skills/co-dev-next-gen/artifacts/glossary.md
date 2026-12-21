# Glossary

A living domain glossary establishes a durable, system-grounded semantic contract for load-bearing project vocabulary — disambiguating overloaded words, bounded-context splits, and live aliases across people, docs, APIs, and code without turning into a textbook dictionary or absorbing system specs.

## Warrant and curation

A standalone glossary earns its keep only where domain ambiguity, local word overloading, insider acronyms, or cross-surface vocabulary weight demand a canonical home — folding a handful of premise terms into a README on modest repos, keeping local glossaries delta-only above authoritative org glossaries or external standards, enforcing public-versus-internal visibility cuts, and linking out to architecture, API contracts, schemas, ADRs, and metrics specs rather than absorbing them.

**Desirable**

- Domain inclusion bar
- Audience visibility cut
- Upstream delta scope

**Undesirable**

- False-friend omission
- Acronym blind spot
- Internal-name exposure
- Hidden local override
- Gratuitous glossary
- Wikipedia bloat
- Implementation-symbol catalog
- Schema-in-a-glossary
- Upstream duplication

## Definitions and lookup

Each entry opens with a self-contained, falsifiable operational meaning legible on a cold jump, draws contrastive lines against confusable sibling concepts (including what the term excludes), and stays predictably organized with clean, stable deep-linkable headings — without circular prose, mini-specs, decision history, or academic taxonomy theater.

**Desirable**

- Cold-jump lead
- Contrastive definitions
- Stable heading anchors

**Undesirable**

- Circular definition
- Near-synonym blur
- Author-centric ordering
- Fragile heading anchors
- Entry-as-mini-spec
- Ontology theater
- Inline decision chronicle

## Contexts, aliases, and alignment

The glossary scopes polysemous words explicitly by bounded context where models genuinely differ, records one settled canonical term per context with direct lookup redirects from non-canonical aliases or acronyms and preferred-versus-discouraged guidance, maps canonical concepts across divergent UI, API, code, and data names appropriate to the glossary's audience, and surfaces unresolved naming conflicts neutrally for owner resolution — without collapsing distinct models, chaining redirects, decreeing unapproved canon, mandating code renames, or stalling work over terminology.

**Desirable**

- Bounded-context splits
- Canonical term and redirects
- Cross-layer surface map
- Candid conflict surfacing

**Undesirable**

- Forced conflation
- Split synonym definitions
- Unmarked synonym sprawl
- Hop-chain lookup
- Layer blindness
- Naming decree
- Rename mandate
- Terminology paralysis
- Bounded-context theater
- Exhaustive identifier dump

## Grounding and lifecycle

The glossary grounds definitions and surface maps in live domain types, schemas, APIs, UI copy, and active docs (marking external or off-repo semantics honestly), anchors code references to durable searchable concepts, separates live transitions from unshipped rebrands or provisional terms, checks semantic drift both ways so rogue code redefinitions surface instead of getting blessed, retains terse deprecation or rename tombstones only while live residue persists, and reconciles entries and inbound anchors when domain semantics, live aliases, or cited landmarks shift — without churning on routine internal refactors.

**Desirable**

- Multi-surface verification
- Durable concept anchors
- Two-way semantic check
- Residue-bounded tombstones
- Semantic-triggered upkeep

**Undesirable**

- Doc-only transcription
- Semantic drift blessing
- Aspirational term bleed
- Silent alias erasure
- Glossary graveyard
- Broken inbound anchors
- Volatile path pinning
- Non-semantic churn
