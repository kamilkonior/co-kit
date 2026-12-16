# `co-dev`

Develop software with an agent, one mode at a time — knowing in each what you are optimizing for. *Part of [co-kit](https://github.com/kamilkonior/co-kit).*

Say what you need and the agent picks the mode, or steer directly:

```
/co-dev [mode] [artifact] <what you need>
```

Modes set what you optimize for, and change only with your agreement. Artifacts shape the output. Domain lenses load automatically when relevant.

## Pipeline

`explore` → `design` → `plan` → `build` → `walkthrough` → `ship`

Enter at the first unsettled step. Stop early if reality settles it or shows the change is not needed.

| Mode | Use it when | Example |
|---|---|---|
| `explore` | you need grounded reality — constraints, leverage and tested premises — before deciding, or a deep trace of one mechanism | `/co-dev explore how events are stored today and what changing them would touch` |
| `design` | you need a shape for what ought to exist before building | `/co-dev design how we should store events` |
| `plan` | you need safe, verifiable steps from the real codebase to the target shape | `/co-dev plan` |
| `build` | you want the change made and proven locally | `/co-dev build` |
| `walkthrough` | you want fresh-eyes inspection, ownership and an explicit verdict on a branch | `/co-dev walkthrough` |
| `ship` | you want an accepted change landed, live and confirmed healthy | `/co-dev ship` |

To let the agent move through the six on its own, while decisions and go-aheads stay yours, ask for `/co-dev sdlc`.

## How-tos

High-leverage combinations and habits that are not obvious from the mode names alone:

| What you want | Run | What you get |
|---|---|---|
| Audit an AI-written or inherited branch | `/co-dev walkthrough` | Cold-reset review from the diff and checks — not builder memory — until you own the verdict *(follow with `document pr`)* |
| Keep `AGENTS.md` lean from real friction | `/co-dev retro agents` | Inspects what slipped, prefers a check over prose, prunes stale rules, asks before editing *(or `document agents` from scratch)* |
| Pressure-test a plan or RFC | `/co-dev grill <plan or rfc>` | Pokes holes in assumptions, failure modes and unmade calls before you build |
| Hunt real races or security bugs | `/co-dev hunt <seam>` | Proved, minimal-witness counterexamples in tricky code — not a list of hypotheticals |
| Prove a bug or flake before patching | `/co-dev troubleshoot <symptom>` | Proves root cause from live evidence before editing *(live outage: `triage`; corrupted live state: `recover`)* |
| Test an unknown without polluting your branch | `/co-dev spike <unknown>` | Cheap, bounded throwaway experiment that settles feasibility and cleans up after itself |
| Ramp onto a cold or unfamiliar codebase | `/co-dev onboard <repo or service>` | Real boundaries, verified local loop and live vs legacy idioms — or just quiet drift when returning |
| Write an async message that lands | `/co-dev message <context>` | Copy-ready update, review reply, escalation or bug report — ask upfront, facts apart from guesses |

## Side-kicks

Eighteen modes outside the pipeline. Enter cold or mid-work; return when done.

| Side-kick | Use it when | Example |
|---|---|---|
| **Find out** | | |
| `onboard` | you are new or returning to a repo, service or subsystem and need operational footing and wayfinding | `/co-dev onboard onto the billing service` |
| `spike` | a risky unknown needs a cheap, bounded, throwaway experiment | `/co-dev spike whether NATS JetStream handles our replay volume and auth` |
| **Change what exists** | | |
| `refactor` | the structure needs cleaning and external behavior must stay unchanged | `/co-dev refactor split event storage from transport` |
| `optimize` | something is too slow or costly and you want a measured gain | `/co-dev optimize event replay latency under 100ms p99` |
| `migrate` | live data, schemas, wire contracts, clusters, credentials or consumers must cross an incompatible boundary | `/co-dev migrate billing IDs from int32 to UUIDv7 with zero downtime` |
| `upgrade` | dependencies, frameworks, runtimes, base images, CI actions or CVEs need updating with behavior unchanged | `/co-dev upgrade resolve the Dependabot CVEs and bump Node from 18 to 22` |
| `harden` | it must survive real faults, abuse, overload and unattended operations | `/co-dev harden the payment webhook consumer before launch` |
| `decommission` | dead code, flags, endpoints, tables or services should go completely, with no replacement | `/co-dev decommission the legacy v1 export worker and its flags, queues and alerts` |
| **Check it** | | |
| `test` | tests need writing, strengthening, characterizing, deflaking or pruning with production code unchanged | `/co-dev test add contract and failure-mode tests for webhook retries` |
| `review` | someone else's PR, patch or RFC needs a verdict and calibrated author-facing feedback | `/co-dev review PR #412 for billing webhook idempotency` |
| `grill` | your own idea, design, architecture or plan needs pressure-testing before committing | `/co-dev grill our plan to move billing webhooks to an outbox` |
| `audit` | you need calibrated assurance against security, reliability, privacy, compliance or quality standards | `/co-dev audit tenant isolation across billing endpoints` |
| `hunt` | tricky code may hide races, invariant breaks or security bugs worth proving | `/co-dev hunt for races or state corruption in the payment retry loop` |
| **Something is wrong** | | |
| `troubleshoot` | something is broken or flaky and you need the proved cause before fixing | `/co-dev troubleshoot why CI fails on event replay` |
| `triage` | a live outage, degrading service, security incident or alert storm needs containing now | `/co-dev triage checkout 500s paging after release` |
| `recover` | live state went wrong (corrupted records, escaped effects or dropped work) and needs putting right | `/co-dev recover the 1,400 duplicated invoices created during yesterday's retry bug` |
| **Capture what was learned** | | |
| `document` | docs or scoped artifacts (PRDs, ADRs, runbooks, `AGENTS.md`) need writing, updating or pruning for a future reader | `/co-dev document the event replay runbook and recovery steps` |
| `retro` | your working system (checks, rules, tools or local skills) should improve after friction, a near miss or a win | `/co-dev retro why that migration check was missed` |

## Artifacts

Pair any of the 24 shaped artifacts with a mode (`document` to write or prune, `review`/`grill` to critique, `retro` for `agents`), or call `/co-dev <artifact>` directly. Full criteria live in [artifacts/router.md](https://github.com/kamilkonior/co-kit/blob/main/skills/co-dev/artifacts/router.md).

| Area | Artifacts |
|---|---|
| **Planning & architecture** | `task`, `prd`, `rfc`, `architecture`, `adr`, `roadmap` |
| **Risk & operations** | `threat-model`, `fmea`, `prr` *(production readiness)*, `slo`, `runbook`, `postmortem`, `security` |
| **Code, releases & docs** | `pr`, `changelog`, `readme`, `api-reference`, `contributing`, `upgrading`, `troubleshooting`, `glossary` |
| **Communication & memory** | `message` *(async note)*, `agents` *(`AGENTS.md`/`CLAUDE.md`)*, `skill-feedback` *(upstream skill report)* |

## Automatic domain lenses

You do not invoke these. When work touches **data & state**, **contracts**, **concurrency & distribution**, **security & privacy**, **interaction**, **scale & performance**, **operability** or **probabilistic/AI systems**, `co-dev` loads the matching discipline from [disciplines/router.md](https://github.com/kamilkonior/co-kit/blob/main/skills/co-dev/disciplines/router.md) automatically.

## Feedback

Hit friction or saw something work well? Draft an anonymized, session-grounded field report you can review and share:

```
/co-dev skill-feedback
```
