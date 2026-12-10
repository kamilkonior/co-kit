# co-kit

**Co**llaborative **Kit**, a.k.a. human in the loop.

The agent does the legwork. You make the calls.

A small set of agent skills for working *with* an agent instead of handing work over to it. The agent reads the code, lays out the options, recommends one and does the work. Whatever shapes the result waits for you.

The split is deliberate. An agent is fast, doesn't tire, and can keep a whole codebase in view. You know what the thing is for, and you are the one who has to live with it. These skills try to put each of you where you are strongest.

```
npx skills add kamilkonior/co-kit
```

## The skills

| Skill | What it does |
|---|---|
| `co-dev` | Develops software with you, one mode at a time. Six pipeline modes carry a change from first look to live, and eighteen side-kicks cover the work around it. Each mode sets what you are optimizing for, and the agent changes mode only with your agreement. |
| `co-design` | Designs something with you: an architecture, a feature, a process, a strategy, a document. Both of you bring ideas, you decide what is yours to decide, and the result is a written design that can be built from without the agent. |
| `grill-me` | Interviews you about a design, one question at a time, until it's settled. You decide; the agent looks things up, recommends and keeps the order. |
| `decision-tree` | A CLI memory for decisions: questions, options, selections and follow-ups in an append-only log. It answers what to decide next and what's already settled. |
| `decision-tree-v2` | The next version of `decision-tree`: it adds statements, a reason on every judgment, several operations in one call, and a write result that says what each change displaced or brought back. Its log format is not compatible with `decision-tree`'s. |

`grill-me` runs on `decision-tree`, so install those two together; that pair requires Node 20+. `decision-tree-v2` works on its own and also requires Node 20+. `co-dev` and `co-design` each work on their own.

## What to expect

The agent carries the work as far as it can on its own, and comes to you for what is yours: decisions that shape the result, and anything hard to undo.

## `co-dev` — Develop software

Say what you need and the agent picks the mode, or name the mode and/or artifact yourself:

- `/co-dev <mode> <what you need>`
- `/co-dev <mode> <artifact> <what you need>` (e.g. `/co-dev document pr`)
- `/co-dev <artifact> <what you need>` (e.g. `/co-dev message`, `/co-dev skill-feedback` — full list in [artifacts/router.md](skills/co-dev/artifacts/router.md))

New to the codebase, returning after time away, or touching an unfamiliar part? Start with `/co-dev onboard` to get your bearings first.

### Pipeline

Carries a change from first look to live — enter where you are, stop early if reality settles it: `explore` → `design` → `plan` → `build` → `walkthrough` → `ship`

| Mode | Use it when | Example |
|---|---|---|
| `explore` | you need grounded reality — constraints, leverage and tested premises — before deciding, or a deep trace of one mechanism | `/co-dev explore how events are stored today and what changing them would touch` |
| `design` | you need a shape for the change | `/co-dev design how we should store events` |
| `plan` | you need safe, verifiable steps that will get there | `/co-dev plan` |
| `build` | you want the change made and proven locally | `/co-dev build` |
| `walkthrough` | you want fresh-eyes inspection, ownership and a verdict on your branch or an inherited one | `/co-dev walkthrough` |
| `ship` | you want an accepted change landed, live and confirmed healthy | `/co-dev ship` |

To let the agent move through the six on its own, while decisions and go-aheads stay yours, ask for `/co-dev sdlc`.

### Side-kicks

These sit outside the pipeline. Enter one cold or mid-work, and return when it's done:

| Side-kick | Use it when | Example |
|---|---|---|
| **Find out** | | |
| `onboard` | you are new or returning to a repo, service or subsystem and need operational footing and wayfinding | `/co-dev onboard onto the billing service` |
| `spike` | a risky unknown needs a quick, throwaway experiment | `/co-dev spike whether NATS JetStream handles our replay volume and auth` |
| **Change what exists** | | |
| `refactor` | the structure needs cleaning and behavior must not change | `/co-dev refactor split event storage from transport` |
| `optimize` | something is too slow or costly and you want a measured gain | `/co-dev optimize event replay latency under 100ms p99` |
| `migrate` | live data, schemas, wire contracts, clusters, credentials or consumers must cross an incompatible change | `/co-dev migrate billing IDs from int32 to UUIDv7 with zero downtime` |
| `upgrade` | dependencies, frameworks, runtimes, base images, CI actions or CVEs need updating with behavior unchanged | `/co-dev upgrade resolve the Dependabot CVEs and bump Node from 18 to 22` |
| `harden` | it must survive faults, abuse and load spikes | `/co-dev harden the payment webhook consumer before launch` |
| `decommission` | dead code, flags, tables or services should go completely, with no replacement | `/co-dev decommission the legacy v1 export worker and its flags, queues and alerts` |
| **Check it** | | |
| `test` | tests need writing, strengthening, deflaking or pruning | `/co-dev test add contract and failure-mode tests for webhook retries` |
| `review` | someone else's PR, patch or RFC needs a verdict and author-facing feedback | `/co-dev review PR #412 for billing webhook idempotency` |
| `grill` | your own idea, design or plan needs pressure-testing before you commit | `/co-dev grill our plan to move billing webhooks to an outbox` |
| `audit` | you need assurance against security, reliability or quality standards | `/co-dev audit tenant isolation across billing endpoints` |
| `hunt` | tricky code may hide races or bugs worth proving | `/co-dev hunt for races or state corruption in the payment retry loop` |
| **Something is wrong** | | |
| `troubleshoot` | something is broken or flaky and you need the proved cause before fixing | `/co-dev troubleshoot why CI fails on event replay` |
| `triage` | a live outage, security incident or alert storm needs containing now | `/co-dev triage checkout 500s paging after release` |
| `recover` | live state went wrong (corrupted records, escaped effects or dropped work) and needs putting right | `/co-dev recover the 1,400 duplicated invoices created during yesterday's retry bug` |
| **Capture what was learned** | | |
| `document` | docs or scoped artifacts (PRDs, ADRs, runbooks) need writing, updating or pruning for a future reader | `/co-dev document the event replay runbook and recovery steps` |
| `retro` | your working system (checks, rules, tools or skills) should improve after friction, an incident or a win | `/co-dev retro why that migration check was missed` |

### Feedback

Hit friction or saw something work well in a real session? Draft an anonymized, transcript-grounded field report you can review and share in an issue:

```
/co-dev skill-feedback
```

## `co-design` — Design something together

```
/co-design how we should store events
```

## `grill-me` — Pressure-test a plan

```
/grill-me how we should store events
```

Each design you are grilled on gets its own log at `.co-kit/grill-me/<topic>.jsonl`. To continue one later, ask the agent to pick that session back up.

## `decision-tree` — Keep track of decisions

To use `decision-tree` on its own, ask the agent to keep track of a set of decisions.

## Star history

<p align="center">
  <img src="assets/stars-history-minimal.jpeg" alt="Hand-drawn star history chart showing 2 stars today and projected flight velocity after you star it" width="680" />
</p>

## License

[co-kit Source-Available License](LICENSE) — minimal MIT-based license. Free to use, fork and run with AI systems, personally or commercially, with attribution.

No AI/ML model training, training datasets or synthetic training data without permission (TDM reserved under EU Directive 2019/790 Art. 4(3)).
