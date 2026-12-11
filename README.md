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

Say what you need and the agent picks the mode, or steer directly:

```
/co-dev [mode] [artifact] <what you need>
```

See the [co-dev guide](docs/co-dev.md) for how-tos, all 18 side-kicks, 24 artifacts and automatic domain lenses.

### Pipeline

`explore` → `design` → `plan` → `build` → `walkthrough` → `ship` — enter where you are, stop early if reality settles it.

| Mode | Use it when | Example |
|---|---|---|
| `explore` | you need grounded reality — constraints, leverage and tested premises — before deciding, or a deep trace of one mechanism | `/co-dev explore how events are stored today and what changing them would touch` |
| `design` | you need a shape for the change | `/co-dev design how we should store events` |
| `plan` | you need safe, verifiable steps that will get there | `/co-dev plan` |
| `build` | you want the change made and proven locally | `/co-dev build` |
| `walkthrough` | you want fresh-eyes inspection, ownership and a verdict on your branch or an inherited one | `/co-dev walkthrough` |
| `ship` | you want an accepted change landed, live and confirmed healthy | `/co-dev ship` |

Ask for `/co-dev sdlc` to let the agent move through the six on its own while direction, acceptance and shipping stay yours.

### Beyond the pipeline

Eighteen [side-kicks](docs/co-dev.md#side-kicks) cover the work around delivery:

- **Find out:** `onboard`, `spike`
- **Change:** `refactor`, `optimize`, `migrate`, `upgrade`, `harden`, `decommission`
- **Check:** `test`, `review`, `grill`, `audit`, `hunt`
- **Fix & recover:** `troubleshoot`, `triage`, `recover`
- **Capture:** `document`, `retro`

Modes also pair with [24 shaped artifacts](docs/co-dev.md#artifacts) (`agents`, `pr`, `rfc`, `adr`, `runbook`, `message`, …):

```
/co-dev retro agents
/co-dev document pr
/co-dev grill rfc
```

### Feedback

Hit friction or saw something work well? Draft an anonymized, session-grounded field report you can review and share:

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
