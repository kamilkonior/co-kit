# Glossary

A living domain glossary — such as a GLOSSARY.md or ubiquitous-language reference — establishes a durable semantic contract for cold readers, grounding canonical domain terms in non-circular contrastive definitions, bounded-context homonym splits, verified code, schema, API and UI alias bridges, and honest legacy tombstones or pruning, without circular definitions, Wikipedia bloat, unilateral naming decrees, premature canon, schema dumps or glossary theater.

*Falls short:* circular definitions, unbounded neighbours, forced conflation across contexts, synonym drift, unmapped vocabulary or stale aliases, naming decrees, premature canon, silent erasure of still-live aliases or unpruned graveyards. *Overshoots:* Wikipedia bloat on universal tech terms, glossary theater or artificial context splits, schema-in-a-glossary dumps, inline rename mandates or terminology paralysis over settled usage.

Why: teams and cold readers silently build incompatible models whenever ordinary words are locally overloaded, rival synonyms drift or code aliases diverge from domain language — while generic tech dictionaries, unilateral naming decrees, schema mirrors and unpruned graveyards erode trust and turn the glossary into unread noise.

**Desirable**

- **Domain inclusion bar:** earns an entry only for domain concepts, locally overloaded ordinary words, internal or locally twisted acronyms and misleading legacy names where guessing from plain English or general tech knowledge would err — scaling from a short terminology section in a README or architecture overview to a standalone GLOSSARY.md or context-indexed root glossary, matched to its internal or external audience boundary.
- **Contrastive definitions:** defines each concept in domain terms by what it is, what it is not and where it separates from easily confused neighbours — capturing load-bearing invariants, cardinality, mutability and lifecycle-state traps, with minimal examples only where abstract wording stays ambiguous.
- **Bounded-context splits:** where one word carries distinct meanings across bounded contexts — such as Account or Order across identity, billing and fulfilment — qualifies each meaning explicitly by context and notes how they relate rather than collapsing them into one false global definition or splitting coherent concepts where no semantic divergence exists.
- **Canonical term and redirects:** designates one settled canonical term per context and routes informal synonyms, shorthand, legacy aliases and locally specialised acronyms back to that entry — using canonical names consistently inside every other definition rather than duplicating or forking prose under rival headings.
- **Verified alias bridges:** maps canonical terms to live code types, database tables, API resources, events, config keys and UI labels verified directly in schemas, code and interfaces — including where live names diverge from domain language, separating current symbols from deprecated aliases, anchoring to stable landmarks over volatile paths or line numbers and keeping private schema or internal symbol names out of public glossaries.
- **Naming authority:** codifies settled consensus and surfaces unresolved synonym collisions, ambiguous invariants or semantic conflicts between product, UI and code for the user's call — never unilaterally minting canonical names, decreeing winners across disputes or coining jargon the team never adopted.
- **Legacy tombstones and pruning:** preserves terse deprecated alias tombstones pointing to the canonical replacement while old tables, API versions, logs, support workflows or customer habits still reference the retired name, and prunes dead concepts and abandoned ideas once live traces vanish — keeping internal cross-references intact.
- **Scannable lookup:** structures entries for fast cold lookup — alphabetical or context-grouped order, anchorable headings, compact consistent layout and one discoverable home linked from the README, architecture overview or docs index rather than scattered mini-glossaries.
- **Semantic-contract boundary:** stays a timeless present-tense vocabulary linking API or schema references for exact fields and types, architecture overviews for runtime topology, ADRs for naming rationale, RFCs or PRDs for proposed unshipped terms and runbooks for procedures — never prescribing live code or schema renames inline.

**Undesirable**

- **Circular definition:** restates the term's own words, echoes a class or table name or offers vague dictionary prose that leaves domain meaning and bounds opaque.
- **Unbounded neighbour:** defines related concepts in isolation without stating what each is not, leaving near-synonyms, false friends, cardinality rules or lifecycle-state traps to guesswork.
- **Forced conflation:** collapses an overloaded word carrying distinct meanings across bounded contexts into one muddled global definition that misleads every context.
- **Synonym drift:** defines one concept under rival headings or scattered mini-glossaries, slips informal aliases into other entries or leaves competing product, UI and engineering names unreconciled.
- **Unmapped vocabulary:** writes conceptual prose floating above the repository without verified mappings to live code, tables, APIs, UI labels or legacy aliases — or copies stale symbol names unverified.
- **Naming decree:** unilaterally picks a canonical winner across unsettled collisions, coins textbook jargon the team never uses or quietly resolves conflicting semantics without the user's call.
- **Premature canon:** records proposed terms from unshipped PRDs, RFCs or hoped-for renames as live canonical truth before they land.
- **Silent alias erasure:** deletes a renamed or deprecated term while legacy tables, API versions, logs, support workflows or customer habits still reference it, stranding cold readers.
- **Glossary graveyard:** retains dead concepts, abandoned ideas and broken cross-references after all live traces vanish.
- **Wikipedia bloat:** pads the glossary with textbook definitions of universal tech, industry standards or plain English words carrying no local semantic twist.
- **Glossary theater:** forces a standalone glossary onto a modest tool where a short README section suffices, splits one coherent concept into redundant per-team variants, defines trivial helpers or wraps entries in heavy governance metadata tables.
- **Schema-in-a-glossary:** embeds column inventories, wire payloads, exhaustive state machines, workflow essays or symbol-by-symbol code mirrors inline instead of linking schemas, architecture overviews and ADRs.
- **Rename mandate:** turns glossary authoring into a directive to refactor live code, tables or APIs instead of documenting current aliases and surfacing drift.
- **Terminology paralysis:** refuses to record clearly settled, unambiguous usage or stalls a modest update in endless terminology bikeshedding.
