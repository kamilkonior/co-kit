# Contracts

Cross-boundary and public interfaces — across network, SDK, CLI, event, wire and plugin seams — are consumer-shaped, medium-native, semantically explicit and safe to evolve in proportion to caller independence, without multi-version bureaucracy, protocol dogma, speculative extensibility, endpoint fragmentation or contract ceremony.

*Falls short:* raw CRUD or vendor mirrors, chatty orchestration, leaked internal events or host internals, leaky opaque tokens or accidental promises, transplanted protocol habits, disguised or prose-only errors, unsafe retries, patch ambiguity, unbounded or drifting lists, breaking-by-default shapes or code-first wire drift. *Overshoots:* multi-version bureaucracy, protocol dogma, speculative extensibility, bespoke endpoint fragmentation or formal contract ceremony on private single-team seams.

Why: code behind a boundary is cheap to refactor while published shapes, error semantics, opaque tokens and accidental promises harden into multi-party one-way doors — yet premature versioning, protocol purity and speculative knobs lock in permanent complexity and maintenance drag just as durably.

**Desirable**

- **Consumer-shaped operations:** interfaces express caller goals and cohesive domain transitions rather than storage tables or chatty multi-call orchestration, keeping reads free of hidden side effects and exposing long-running work as explicit asynchronous handles rather than fragile synchronous waits.
- **Bounded-context translation:** an explicit translation seam decouples external contracts from internal domain models, storage schemas, ORM entities and third-party vendor payloads — publishing purpose-built integration events rather than raw internal or CDC events, and keeping plugin SPIs narrow and capability-scoped.
- **Promise boundary and wire precision:** guaranteed commitments — types, wire-safe numeric precision, explicit units, currencies and time formats, stable machine error codes and structured CLI output — stand apart from intentionally opaque or unguaranteed details such as cursors, tokens, identifiers, key ordering, human prose or CLI table layouts.
- **Medium-native idioms:** semantics work through the chosen medium's native primitives — transport verbs, status or exit codes, headers and deadlines, streaming, language types and disposal, CLI streams and non-TTY behaviour, signed event envelopes with identity and version, framed wire layouts or capability-versioned SPIs — rather than fighting or reinventing them.
- **Actionable failure semantics:** errors arrive as structured, machine-parseable payloads with stable domain codes, field-level detail and permanent-versus-retryable signals apart from human diagnostic text, sanitised across trust boundaries and with explicit atomic or per-item partial-failure shapes for batch or streaming calls.
- **Mutation and idempotency semantics:** safe, naturally idempotent and non-idempotent mutations stay distinct — pairing retryable writes with scoped, expiring caller idempotency keys that reject payload mismatches on replay, optimistic-concurrency tokens where lost updates matter, honest delivery and ordering bounds, and unambiguous partial-update rules separating omitted fields, explicit nulls and empty values.
- **Bounded collections and limits:** growable lists carry explicit page caps and defaults, deterministic ordering and opaque cursor or keyset pagination where concurrent writes or deep traversal break offsets, while payload caps, deadlines, rate limits and `Retry-After` backpressure stand as explicit contract primitives.
- **Additive evolution:** contracts start with extensible shapes — named envelopes, enums, option structs and tolerant unknown-value handling — preserve live wire tags, types and semantics, pair removals with deprecation signals and replacements, and reserve explicit versioning for genuine breaking shifts.
- **Proportional schema authority:** non-trivial cross-boundary contracts anchor in a single machine-checkable schema, IDL or typed boundary definition driving validation and compatibility checks, scaled to caller independence and blast radius.

**Undesirable**

- **CRUD mirror:** exposing database tables, ORM models or third-party vendor payloads directly as the external contract instead of consumer-shaped domain operations behind a translation seam.
- **Chatty contract:** forcing callers into multi-call orchestration, N+1 round trips or thin-event callback storms to complete one domain task, or trapping long-running work behind synchronous timeouts.
- **Event and SPI bleed:** publishing raw internal domain or CDC events onto shared buses, stuffing volatile internals into shared events, or exposing mutable host internals across a plugin SPI.
- **Leaky opacity:** encoding sequential keys, SQL offsets, storage layouts or parseable state into tokens, cursors or identifiers, or letting prose wording, map order or CLI layouts calcify into accidental machine contracts.
- **Protocol transplant:** forcing one medium's habits onto another — RPC verbs stuffed into REST paths, human logs mixed into machine CLI `stdout`, missing exit codes or ignored transport error conventions.
- **Disguised failure:** hiding errors inside `200 OK` success envelopes, forcing regex parsing on prose errors, blurring permanent versus retryable faults or leaving batch partial failures ambiguous.
- **Unsafe retry:** leaving non-idempotent mutations unguarded against retries, ignoring payload mismatches on replayed idempotency keys, omitting concurrency tokens where concurrent edits overwrite silently, or promising impossible strictly-once global order.
- **Patch ambiguity:** blurring omitted fields, explicit nulls and empty values in partial updates so callers cannot distinguish "leave unchanged" from "clear".
- **Unbounded or drifting list:** exposing unpaginated growable collections, relying on unstable offset pagination under concurrent writes, silently truncating results or hiding payload, timeout and rate limits until scale breaks callers.
- **Breaking-by-default:** shipping bare top-level arrays, shortsighted booleans, positional tuples or closed enums, or renaming, removing, retyping, reordering wire tags or silently altering live defaults, units or semantics without compatibility bridging.
- **Code-first wire drift:** letting accidental serialiser defaults, internal struct refactors or unversioned wire formats define the external contract with no compatibility check, or losing wire precision via unsafe JSON 64-bit integers and implicit units or timezones.
- **Multi-version bureaucracy:** minting breaking versions, parallel schemas or forked packages for additive changes, or sustaining sprawling version matrices and legacy shims past agreed sunset bounds.
- **Protocol dogma:** enforcing textbook REST or HATEOAS purity, GraphQL-everything, rigid envelope rituals or ideological transport rules that fight real caller ergonomics.
- **Speculative extensibility:** stuffing generic metadata bags, wide-open SPIs, dynamic query languages or flexibility knobs into a contract before concrete caller demand earns them.
- **Endpoint fragmentation:** multiplying bespoke, one-off endpoints, flags or event variants for individual screens or callers instead of cohesive, composable domain operations.
- **Contract ceremony:** imposing formal schema registries, multi-stage IDL governance, cursor pagination on bounded fixed sets, mandatory idempotency keys on safe or naturally idempotent calls or hollow DTO wrappers across private single-team seams that deploy together.
