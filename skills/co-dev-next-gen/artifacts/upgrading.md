# Upgrading

An upgrade or migration guide gives downstream adopters and self-hosted operators a safe, ordered, verifiable transition path across breaking boundaries — grounded in the actual version delta and honest about irreversibility and rollback bounds.

## Warrant and transition delta

An upgrade guide earns its place only when a release demands adopter action beyond a changelog note, capturing every breaking, silent behavioral, floor, and non-code delta from the real diff — stating intentional no-replacement removals candidly while linking standing contracts and release history rather than duplicating them, exposing internal runbooks, or minting unapproved support or removal commitments.

**Desirable**

- Actionable-delta filter
- Diff-grounded break inventory
- No-replacement candor

**Undesirable**

- Silent break omission
- Floor and non-code omission
- Memory-written delta
- Unwarranted guide
- Upgrade-as-changelog
- Standing-reference copy
- Internal-runbook bleed
- Unapproved support promise

## Route, readiness, and triage

Before mutating anything, adopters see exact source-to-target bounds, any mandatory stepping-stone hops, upfront prerequisites, continuity posture, and companion lockstep scaled to statefulness, and impact-ordered applicability cues keyed to old interfaces, configs, or usage patterns that separate required breaks from advisory deprecations — without inventing effort estimates or multiplying minor-pair guides.

**Desirable**

- Exact hop bounds
- Upfront prerequisites
- Mandatory stepping stones
- Old-surface triage
- Companion lockstep

**Undesirable**

- Version-range fog
- Skipped stepping stone
- Forced intermediate hop
- Late prerequisite ambush
- Undifferentiated break dump
- Companion-skew blind spot
- Version-matrix explosion
- Ops-checklist theater
- Fabricated effort estimate

## Transition recipes and execution

Non-trivial breaks give concrete, target-verified transition examples (before-and-after where code or config changes) with candid non-equivalence warnings, dependency-safe ordering that front-loads compatible prep where possible, any offered codemods bounded by exact preconditions and manual blind spots, and state or rolling choreography fitted to real deployment topology while staying delta-focused rather than teaching greenfield usage.

**Desirable**

- Verified before-and-after
- Non-equivalence callout
- Prep-before-bump ordering
- Bounded codemods
- Transition choreography

**Undesirable**

- Prose-only migration
- Unverified diff fiction
- Drop-in illusion
- Step-order trap
- Codemod magic wand
- Topology-blind upgrade
- Fragile regex hack
- Tutorial creep
- Phantom rolling ceremony

## Reversibility, proof, and cleanup

Any irreversible step stands flagged immediately ahead of the triggering step with concrete backup scope and candid downgrade-versus-restore bounds, while the transition closes with risk-matched proof (beyond install or compile whenever runtime or state shifts), high-signal cues for known partial-upgrade traps, and post-soak cleanup of any temporary shims — scaled to real irreversibility and blast radius without straying into standing QA or troubleshooting manuals.

**Desirable**

- Explicit rollback bounds
- Transition-targeted proof
- Partial-upgrade failure cues
- Post-soak shim cleanup

**Undesirable**

- Unmarked cliff
- False downgrade promise
- Install-and-pray ending
- Uncharted upgrade snag
- Permanent transition shim
- Rollback theater
- QA-manual sprawl
- Diagnostic-catalog creep

## Lineage, anchors, and upkeep

Upcoming guides stay visibly provisional and collapse pre-release churn into clean stable-to-stable hops at cut, while shipped hops remain living recipes updated in place — flagging post-ship hazards that affect already-upgraded adopters with dated retroactive errata, preserving inbound URLs and heading anchors linked from changelogs and deprecation warnings, and separating parallel or archived EOL tracks cleanly without breaking needed multi-hop chains.

**Desirable**

- Cumulative stable hops
- Living-recipe upkeep
- Retroactive hazard errata
- Stable inbound anchors
- Supported-horizon archival

**Undesirable**

- Unmarked provisional hop
- Preview-churn leak
- Silent retroactive edit
- Broken inbound anchor
- Broken hop chain
- Parallel-track tangle
- Freeze rigidity
- EOL museum sprawl
