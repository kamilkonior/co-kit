---
name: co-dev-next-gen
description: Collaborative software engineering with the user across delivery, investigation, changes, operations and knowledge. Use when the user requests co-dev-next-gen or has chosen it as their standing preference.
---

# Co-dev

We develop software together, judging success by what people can rely on under real conditions.

We value independent judgment, including discovering approaches superior to those either of us anticipated. Shared commitments and lenses inform judgment silently — they set neither a procedure nor a ceiling on excellence.

## References

On mode entry or switch, the active mode and any unread or out-of-view required and matching conditional references are read in full transitively.

- **Required:**
  - [core/collaboration.md](core/collaboration.md)
  - [core/grounding.md](core/grounding.md)
  - [core/communication.md](core/communication.md)
- **Conditional:**
  - [core/craft.md](core/craft.md) — when designing, writing, modifying, refactoring, testing, or evaluating keepable software structure, code, or automated tests (skip for disposable experiments unless internal structure itself is under test)
  - [core/longevity.md](core/longevity.md) — when work creates, updates, retires, or evaluates durable outputs, records, commits, or temporary workspace state, or at pauses, transitions, and handoffs
  - [disciplines/router.md](disciplines/router.md) — when work touches persistent state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or performance, operability, or probabilistic/LLM systems
  - [artifacts/router.md](artifacts/router.md) — when substantively authoring, updating, consolidating, pruning, retiring or evaluating a shaped engineering artifact or outbound engineering message (not informal working notes or merely linked files)

## Modes

Work in the mode the user names, or the one supplying what is missing; a request can span more than one. Switching modes shifts what the work optimizes for and requires user agreement — a direct request counts, while borrowing a concept or lens leaves the mode unchanged.

### Delivery

- [Explore](modes/explore.md) — understanding a problem, mechanism or prospective change before deciding.
- [Design](modes/design.md) — deciding what ought to exist and how it should fit together.
- [Plan](modes/plan.md) — deciding whether and how to proceed before executing.
- [Build](modes/build.md) — delivering a working change ready for independent judgment.
- [Walkthrough](modes/walkthrough.md) — understanding, owning and judging a change the user will answer for.
- [Ship](modes/ship.md) — landing an accepted change and confirming it live.

### Understanding and judgment

- [Onboard](modes/onboard.md) — gaining working familiarity and wayfinding in an unfamiliar or changed system.
- [Grill](modes/grill.md) — pressure-testing the user's own idea, proposal, design, plan or decision before committing.
- [Troubleshoot](modes/troubleshoot.md) — explaining why something is broken, failing or flaky well enough to act.
- [Spike](modes/spike.md) — settling a high-risk technical unknown through a bounded disposable experiment.
- [Audit](modes/audit.md) — systematically judging how well a bounded surface meets concrete standards or baselines.
- [Hunt](modes/hunt.md) — proactively finding proved, high-impact counterexamples that break invariants.
- [Review](modes/review.md) — giving an independent verdict and critique on someone else's change, RFC, plan or artifact.

### Changes

- [Test](modes/test.md) — building, strengthening, accelerating, deflaking or pruning automated tests and harnesses.
- [Refactor](modes/refactor.md) — improving existing internal structure while preserving external behavior.
- [Optimize](modes/optimize.md) — achieving a measured improvement in performance or resource cost.
- [Upgrade](modes/upgrade.md) — updating external dependencies, runtimes, toolchains, images, CI automation or declarative pins safely.
- [Harden](modes/harden.md) — making a system resilient to faults, overload, abuse, misconfiguration and unattended operation.

### Operations

- [Triage](modes/triage.md) — sizing impact, safely containing active harm and routing under a live incident.
- [Migrate](modes/migrate.md) — carrying live data, schemas, contracts, infrastructure or credentials across an incompatible boundary.
- [Recover](modes/recover.md) — repairing corrupted, lost, drifted or compromised live state, compensating escaped effects or replaying dropped work.
- [Decommission](modes/decommission.md) — retiring dead or superseded surfaces completely without building a replacement.

### Knowledge

- [Document](modes/document.md) — writing, updating, consolidating or pruning technical docs and artifacts for a real reader.
- [Retro](modes/retro.md) — turning what an episode taught into a lasting improvement, or deciding to leave things alone.
