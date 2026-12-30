# API reference

An API or interface reference gives cold callers and machine consumers a truthful, lookup-first, audience-scoped contract across network, CLI, SDK, event, or config surfaces — tethered to live execution and one curated source.

## Perimeter

A reference admits the intended surface for its audience — keeping out-of-audience, private, and debug interfaces off the ledger while marking opaque handles, unstable formatting, and additive extensions non-contractual.

**Desirable**

- Audience-scoped surface
- Normative-vs-opaque split

**Undesirable**

- Shadow-API omission
- Out-of-audience exposure
- Accidental-detail freeze
- Internal-mechanics bleed

## Runtime truth

Documented behavior traces effective execution past handlers and schemas — through gateways, middleware, serializers, error mappers, wrappers, and CLI loaders — reconciling runtime, schema, and doc drift, surfacing defects, and bounding uninspectable layers.

**Desirable**

- Full-boundary trace
- Three-way drift triage
- Bounded edge unknowns

**Undesirable**

- Handler-signature myopia
- Spec-as-primary-source
- Codified runtime defect
- Guessed operational bound

## Specification

Entries specify the behavioral contract types cannot carry — defaults, presence, units, precedence, auth and webhook verification, side effects, operational bounds, and operation-specific failures with recovery cues.

**Desirable**

- Beyond-signature semantics
- Caller security contract
- Operational bounds
- Operation-specific failures

**Undesirable**

- Signature-tautology wallpaper
- Unstated auth or scope
- One-sided webhook spec
- Omitted failure paths
- Generic error table

## Lookup

Cold callers jump straight to any operation, command, symbol, or event via medium-native indexing — stating shared conventions once upfront while entries carry concise deltas and link guides outward.

**Desirable**

- Medium-native indexing
- Shared-conventions layer
- Reference-vs-guide split

**Undesirable**

- Prose-summary reference
- Scattered ambient rules
- Medium-mismatched layout
- Boilerplate repetition drift
- Tutorial-stuffed reference

## Examples

Paired nominal and edge specimens match live schemas and signatures with realistic synthetic values and copy-paste-safe invocations — illustrating pagination, error envelopes, piping, and boundary cases beside formal rules.

**Desirable**

- Contract-valid specimens
- Paired edge specimens

**Undesirable**

- Placeholder-data slop
- Contract-drifted example
- Nominal-only examples
- Insecure invocation snippet
- Example-as-spec substitute
- Multi-language snippet sprawl

## Versioning

Living references hold current version truth — isolating release lines, marking preview and live deprecated entries with replacements and agreed sunset bounds, gating unshipped surfaces, and routing history outward.

**Desirable**

- Version-clean views
- Deprecation continuity

**Undesirable**

- Unmarked preview surface
- Version-blended reference
- Premature deprecation erasure
- Dead-end deprecation
- Premature live publication
- Inline changelog sediment

## Derivation

Reference truth curates in one source — schemas, IDLs, CLI metadata, exported contract docstrings, or a canonical doc — serving human and machine consumers with thin overlays and codegen-safe edits where generated.

**Desirable**

- Curated contract source
- Schema-plus-overlay split
- Codegen-safe doc edit

**Undesirable**

- Shadow-reference mirror
- Uncurated generator dump
- Overlay-schema drift
- Codegen-hostile schema
- Doc-edit contract break
