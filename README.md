# co-kit

**Stay sane working with coding agents.**

Working with an agent on real software shouldn't leave you tired, lost in your own codebase, and signing off on changes you don't fully hold. Demos optimize for spectacle; real engineering still leaves you accountable for what ships.

**`co-dev`** turns the agent back into genuine leverage — one mode at a time, switching only when you agree — so the agent does the legwork while your understanding, confidence, and craft grow with the work.

```bash
npx skills add kamilkonior/co-kit --skill co-dev
# or: npx skills add kamilkonior/co-kit
```

Works with Claude Code, Codex, Antigravity, Cursor, and any agent supporting `SKILL.md`. No extra runtime.

## Start here

You do not need to learn 24 modes on day one. Keep coding however you already do, and try **`co-dev`** at the four moments where agents usually cost you the most:

| Moment | Run | What feels different |
|---|---|---|
| **Before you decide** | `/co-dev onboard <area>` | Builds working footing in unfamiliar or drifted code — **spine first**, interactively, not a folder tour or file dump — so you hold the ground before deciding instead of letting the agent decide for you. |
| **Before you build** | `/co-dev grill <plan or RFC>` | Checks the repo first, then pressure-tests assumptions, pitfalls, and unmade forks **one turn at a time** — no polite nodding, no 20-question walls. |
| **Before you open a PR** | `/co-dev walkthrough` | Cold-reads an agent-written (or inherited) branch against untouched callers and omissions, builds the mental model in *your* head, and stops until the verdict is genuinely yours. |
| **When something breaks** | `/co-dev troubleshoot <symptom>` | Proves root cause from live evidence before editing a single line — stopping the agent's guesswork patch-loops. |

## What changes in practice

Same code ([decision-tree-v2](skills/decision-tree-v2), a 17k-line single-file CLI), zero extra prompting:

| | Vanilla `"i need to understand it"` | `/co-dev onboard` |
|---|---|---|
| **Pacing** | Reference dump of every type, op, and query at once | Calibrated first slice to act safely, plus concrete paths for deeper dives |
| **Verification** | Parroted `SKILL.md` and handed you `--test` to run | Checked `SKILL.md` & `.ts`/`.js` parity live, ran 822 tests, mapped safe vs. mutating commands |
| **Boundaries** | Sounded complete; left you lost in 17k lines | Named what stayed uninspected and gave a line-range map to navigate without the agent |

## When you want the full workflow

Say what you need and the agent picks the fitting mode, or steer directly (see the [co-dev guide](docs/co-dev.md)):

```
/co-dev [mode] [artifact] <what you need>
```

- **Pipeline:** `explore` → `design` → `plan` → `build` → `walkthrough` → `ship` — enter at the first unsettled step, stop early if reality settles it. Ask for `/co-dev sdlc` to let the agent move through the six while direction, acceptance, and shipping stay yours.
- **18 side-kicks** for everything around delivery:
  - **Find out:** `onboard`, `spike`
  - **Change:** `refactor`, `optimize`, `migrate`, `upgrade`, `harden`, `decommission`
  - **Check:** `test`, `review`, `grill`, `audit`, `hunt`
  - **Fix & recover:** `troubleshoot`, `triage`, `recover`
  - **Capture:** `document`, `retro`
- **24 [shaped artifacts](docs/co-dev.md#artifacts)** (`pr`, `rfc`, `adr`, `runbook`, `agents`, `message`, …) & **[automatic domain lenses](docs/co-dev.md#automatic-domain-lenses)**.

## Feedback

Hit friction or saw something work well? Draft an anonymized, session-grounded field report you can review and share:

```
/co-dev skill-feedback
```

## Star history

<p align="center">
  <img src="assets/stars-history-minimal.jpeg" alt="Hand-drawn star history chart showing 2 stars today and projected flight velocity after you star it" width="680" />
</p>

## Standalone utilities

`co-dev` is the main skill in this repository and supersedes `co-design` and `grill-me` for full workflows. These smaller standalone skills remain available if you want a single-purpose tool on its own:

| Skill | What it does | Usage |
|---|---|---|
| `co-design` | Designs an architecture, feature, process, strategy, or document into a self-standing written design. | `/co-design <topic>` |
| `grill-me` | Interviews you about a design, one question at a time, saving each session to `.co-kit/grill-me/<topic>.jsonl`. | `/grill-me <topic>` |
| `decision-tree` | Append-only CLI memory for decisions (`grill-me` runs on this; requires Node 20+). | Ask the agent to track decisions |
| `decision-tree-v2` | Next version of `decision-tree`: adds statements, a reason on every judgment, multi-op calls, and displacement reporting (Node 20+; log format not compatible with `decision-tree`). | Ask the agent to track decisions |

## License

[co-kit Source-Available License](LICENSE) — minimal MIT-based license. Free to use, fork and run with AI systems, personally or commercially, with attribution.

No AI/ML model training, training datasets or synthetic training data without permission (TDM reserved under EU Directive 2019/790 Art. 4(3)).
