# Architecture overview

A living architecture overview, ARCHITECTURE.md, or subsystem map orients cold readers on enduring boundaries, codebase landmarks, runtime topology, key flows, and load-bearing invariants — visually legible, honest about exceptions, and reconciled in present tense.

## Standing

Overviews earn standalone files over README sections, framework defaults, or unsettled proposals — tiering lean root hubs over earned subsystem maps, respecting visibility, and retiring unearned maps.

**Desirable**

- Standalone-vs-README bar
- Root-vs-subsystem tiering

**Undesirable**

- Ceremonial ARCHITECTURE.md
- Framework-layout narration
- Roadmap-as-architecture
- Monorepo megamap
- Micro-map fragmentation
- Internal-topology leak

## Codemap

Coarse conceptual blocks, ownership, and deliberate non-responsibilities anchor to durable, greppable landmarks — holding bird's-eye altitude across routine refactors while guiding cold readers into code.

**Desirable**

- Concept-to-code map
- Seam ownership rationale
- Greppable entry landmarks

**Undesirable**

- Generic layer platitudes
- Unanchored box poetry
- Directory-tree narration
- Exhaustive file inventory
- Line-number pinning

## Topology

Where execution, storage, or external seams diverge from static code, runtime topology stays distinct — marking write authority, keeping unverified peers opaque, and surfacing process, network, trust, and failure crossings at role altitude.

**Desirable**

- Static-vs-runtime split
- Write-authority marking
- Opaque external boundary

**Undesirable**

- Code-vs-runtime conflation
- Invisible boundary crossing
- Shared-store ambiguity
- Unverified-peer guessing
- Ephemeral infra inventory
- Viewpoint-framework ceremony

## Flows

Representative end-to-end paths separate control, data, and state movement — covering primary sync or async flows, lifecycle wiring where material, and structurally important failure trajectories.

**Desirable**

- Representative critical flows
- Sync-vs-async handoffs

**Undesirable**

- Static-only catalog
- Happy-path-only flows
- Per-endpoint choreography
- Control-vs-data blur

## Constraints

Load-bearing invariants, forbidden dependencies, and governing trade-offs carry verified enforcement status — separating mechanical walls from conventions and marking legacy bypasses or active migrations as bounded non-precedent exceptions.

**Desirable**

- Forbidden-dependency walls
- Enforced-vs-conventional split
- Tagged exception disclosure

**Undesirable**

- Invariant-free tour
- Paper-invariant illusion
- Clean-map myth
- Normalized-wart precedent
- Style-rule creep
- Tech-debt grievance wall

## Diagrams

Spatial visuals earn their space where structure or flow beats prose — holding one zoom level per diagram, explicit edge semantics, bounded density, visual-prose agreement, and editable repo-tracked sources favoring diffable text.

**Desirable**

- Bounded visual density
- Diffable text source

**Undesirable**

- Prose-only topology wall
- Zoom-level collision
- Ambiguous bare arrows
- Hairball diagram
- Raw import-graph dump
- Diagram-prose drift
- Decorative diagram theater

## Currency

The overview stays a reconciled present-tense synthesis — graduating shipped RFC truth, pairing inline rationale with outward ADRs where present, updating on structural cadence, and reconciling live code while surfacing erosion.

**Desirable**

- Inline why, linked ADR
- RFC-to-overview graduation
- Structural update cadence

**Undesirable**

- ADR-soup orientation
- Phantom component
- Shadow subsystem
- Silent erosion blessing
- Patchwork accretion
- Feature-PR churn
- ADR-in-overview bloat
