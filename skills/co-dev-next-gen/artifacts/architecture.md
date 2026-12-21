# Architecture

A living architecture overview gives an engineer an accurate, present-tense mental map of how an existing system is carved, how work and state move across real boundaries, and which structural invariants govern safe change — anchored to durable code landmarks and clean outward links.

## Warrant, archetype, and scope

A standalone architecture overview earns its keep on existing systems with non-trivial seams or invariants — folding modest repos into a README sketch and routing unbuilt greenfield designs to RFCs — fitting structure to the actual system archetype over methodology boilerplate, splitting ecosystem maps cleanly from subsystem maps, and linking out to ADRs, RFCs, glossaries, contracts, runbooks, and contributor or agent guides rather than absorbing them.

**Desirable**

- Standalone threshold
- Archetype-shaped map
- Root-to-subsystem split
- Outward artifact seams

**Undesirable**

- Premature greenfield map
- Gratuitous architecture doc
- Distributed-systems cosplay
- Methodology binder
- Architecture-as-dump
- Fragmented map archipelago

## Structure and invariants

The static map frames the system's outer perimeter and external collaborators, carves major parts by real responsibility over directory layout and anchors them to durable searchable code landmarks, states concrete structural invariants alongside cross-cutting mechanisms and deliberate negative space (forbidden couplings and intentional absences), and distinguishes mechanically enforced walls from convention-only seams — without cataloging every file or elevating local choices into dogma.

**Desirable**

- Outer perimeter framing
- Code landmarks
- Negative space
- Enforcement honesty
- Cross-cutting mechanisms

**Undesirable**

- Context vacuum
- Folder-tree architecture
- Positive-only map
- Paper wall
- Platitude invariants
- Unanchored abstraction
- Codebase mirror
- Local-choice dogma

## Flows, state, and runtime boundaries

Beyond static modules, the map traces the vital few end-to-end flows native to the system archetype and, where state, runtime topology, trust, or failure domains apply, pins authoritative write ownership apart from caches and derived projections, maps logical modules onto actual runtime and deployment boundaries, and marks trust perimeters and shared-fate failure domains — without cataloging every minor path or absorbing threat matrices, FMEA tables, or runbook steps.

**Desirable**

- Load-bearing flows
- State-authority map
- Logical-vs-runtime split
- Trust and failure domains

**Undesirable**

- Static box catalog
- Opaque state
- Code-as-deployment fallacy
- Invisible trust seams
- Unmapped failure domains
- Flow exhaustion
- Ops and threat sprawl

## Views and visual craft

Each architectural view holds a single zoom altitude and keeps static dependencies, runtime topology, and dynamic flows unblended — pairing prose with source-editable diagrams (favoring text-native, diffable formats) where visual structure clarifies topology or flows, with semantically labeled edges that agree with the text and render legibly across themes, without unreadable hairballs, decorative filler, or uneditable image exports.

**Desirable**

- Single-zoom views
- View separation
- Semantically labeled edges
- Diffable diagram sources

**Undesirable**

- Prose-only topology
- Unlabeled mystery arrows
- View conflation
- Altitude whiplash
- Diagram-prose mismatch
- Hairball diagram
- Diagram wallpaper
- Opaque binary diagram
- Theme-broken diagram

## As-built parity and longevity

The map states present-tense reality grounded across code, manifests, schemas, deployment configs, and active ADRs with off-repo blind spots marked explicitly, keeps material transitions and rough edges selective, neutral, and distinct from canonical structure, checks doc-vs-code drift both ways — surfacing invariant breaches instead of blessing them — and reconciles prose, diagrams, and links when real boundaries, invariants, or cited landmarks and decisions shift rather than on routine internal churn.

**Desirable**

- Multi-source grounding
- Present-tense reality
- Live transition honesty
- Two-way drift check
- Boundary-triggered upkeep

**Undesirable**

- Target-state bleed
- Idealized layers
- Code-only grounding
- Off-repo guesswork
- Uncurated wart dump
- Breach blessing
- Phantom component
- Superseded ADR link
- Historical sediment
- Churn-driven upkeep
