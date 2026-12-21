# RFC

A technical proposal, RFC, or design document settles whether and how to build or change a technical system while changing course is still cheap — leaving product bets to briefs and PRDs, single-decision logs to ADRs, execution slices to work items, and steady-state maps to living documentation — then freezes cleanly once closed.

## Warrant and grain

The proposal earns its review and coordination cost from irreversibility, blast radius, and cross-boundary impact — capturing pre-build scrutiny when shared risk demands it while sizing down to a technical one-pager or direct change when stakes are small (or a standalone ADR for a self-contained architectural choice), scoping one coherent change in fitting local conventions, and treating reuse, spike deferral, or withdrawal as full wins.

**Desirable**

- Irreversibility warrant
- One-pager to full RFC
- Single-change grain
- Reuse, spike, or withdraw

**Undesirable**

- Unreviewed one-way door
- Fragmented proposal
- Disguised fait accompli
- Overweight RFC
- Mega-RFC
- RFC theater

## Problem and contenders

The proposal anchors in verified current-system state, a rough quantitative envelope checked against the design where scale, latency, or cost matters, and traceable upstream goals (pushing back when technical cost bends product scope) — weighing structurally distinct contenders including an honest incremental reuse baseline, stating candid downsides, the deciding crux, and a recommendation (unless scoped as open options), and gating unmeasured physics on a bounded spike rather than paper speculation.

**Desirable**

- Verified current baseline
- Quantitative envelope
- Upstream scope pushback
- Honest reuse baseline
- Symmetric contenders
- Spike-gated unknowns

**Undesirable**

- Solution-first RFC
- Envelope-free design
- Stealth product rewrite
- NIH reflex
- Strawman contenders
- Sales pitch
- Stanceless menu
- Paper speculation
- Theoretical debate stall

## Blueprint and boundaries

Scaled to proposal stage, binding boundaries and irreversible commitments — component responsibilities, authoritative data ownership, cross-boundary contracts, core invariants, existing-system integration footprint, and worked awkward or failure traces — are concrete enough to judge risk before build while leaving reopenable defaults and internal code structure open.

**Desirable**

- Boundary-altitude contracts
- Worked failure traces
- Existing-system footprint

**Undesirable**

- Slideware
- Hidden one-way door
- Greenfield diagram illusion
- Diagram-prose drift
- Code-in-prose

## Risk and operability

Proportionate to system criticality and exposure, steady-state failure behavior, security and privacy boundary deltas, architectural verification and observability posture, day-2 ownership and cost deltas, and accepted residual risks are settled before commitment — routing deep specialist analysis to dedicated records when depth warrants it rather than padding checkbox filler, cataloging routine tests, or over-armoring low-risk surfaces.

**Desirable**

- Degradation posture
- Trust-boundary delta
- Invariant verification plan
- Day-2 owner and cost
- Explicit residual risk

**Undesirable**

- Post-hoc risk punt
- Checkbox risk filler
- Ship-and-forget surface
- Unstated residual risk
- Test-case catalog
- Tier-0 over-armor

## Transition and reversibility

Where live systems, persisted state, or external consumers must cross safely — scaling down when greenfield or cleanly cuttable — the proposal settles mixed-version coexistence, staged exposure and parity checks, true rollback versus forward-fix boundaries, coarse milestone phasing, and eventual retirement of temporary bridges without sliding into sprint schedules or operator playbooks.

**Desirable**

- Mixed-version posture
- Staged exposure and parity
- Reversibility boundary
- Bridge retirement milestone

**Undesirable**

- Destination-only RFC
- Lockstep cutover illusion
- Paper rollback
- Orphaned bridge
- Big-bang cutover
- Rollout ceremony
- Sprint-plan creep
- Playbook creep

## Review and lifecycle

Direction aligns before deep specification with unmistakable decider, required approvers, affected system owners, owned open forks, and visible objection closure without consensus paralysis or committee patchwork — amending consequential post-approval shifts while reconciling minor local tweaks lightly, and freezing closed proposals with final delta or rejection rationale as enduring truth graduates to canonical homes.

**Desirable**

- Direction-before-spec
- Named decider and approvers
- Owned open forks
- Amendment threshold
- Frozen close and graduation

**Undesirable**

- Big-bang spec ambush
- Stakeholder blindside
- Sign-off fog
- Consensus paralysis
- Committee patchwork
- Unamended drift
- Amendment theater
- Zombie RFC
- Trapped truth
- Forever-living RFC
