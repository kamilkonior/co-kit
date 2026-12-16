---
title: "co-dev in practice: four everyday moments"
description: Four practical ways to try co-dev without overhauling your workflow — and what actually changes in practice.
date: 2026-12-16 12:00:00 +0100
---

You do not need to learn 24 modes on day one or throw away how you already work. Keep your current editor and agent, and try **`co-dev`** at the four moments where agents usually cost you the most:

| Moment | Run | What feels different |
|---|---|---|
| **Before you decide** | `/co-dev onboard <area>` | Builds working footing in unfamiliar or drifted code — **spine first**, interactively, not a file dump — so you hold the ground before deciding instead of letting the agent decide for you. |
| **Before you build** | `/co-dev grill <plan or RFC>` | Checks the repo first, then pressure-tests assumptions, pitfalls, and unmade forks **one turn at a time** — no polite nodding, no 20-question walls. |
| **Before you open a PR** | `/co-dev walkthrough` | Cold-reads an agent-written or inherited branch against untouched callers and omissions, builds the mental model in *your* head, and stops until the verdict is genuinely yours. |
| **When something breaks** | `/co-dev troubleshoot <symptom>` | Proves root cause from live evidence before editing a single line — stopping guesswork patch-loops. |

## What changes in practice

Same code ([decision-tree-v2](https://github.com/kamilkonior/co-kit/tree/main/skills/decision-tree-v2), a 17k-line single-file CLI), zero extra prompting:

| | Vanilla `"i need to understand it"` | `/co-dev onboard` |
|---|---|---|
| **Pacing** | Reference dump of every type, op, and query at once | Calibrated first slice to act safely, plus concrete paths for deeper dives |
| **Verification** | Parroted `SKILL.md` and handed you `--test` to run | Checked `SKILL.md` & `.ts`/`.js` parity live, ran 822 tests, mapped safe vs. mutating commands |
| **Boundaries** | Sounded complete; left you lost in 17k lines | Named what stayed uninspected and gave a line-range map to navigate without the agent |

You didn't have to write a careful 15-line prompt to get that — entering the right mode set the posture automatically, and left you in command of where to dig next.

## When you want the full workflow

Once those four moments click, `co-dev` covers the whole lifecycle — one mode at a time, switching only when you agree:

```
/co-dev [mode] [artifact] <what you need>
```

- **Pipeline:** `explore` → `design` → `plan` → `build` → `walkthrough` → `ship` — enter at the first unsettled step, stop early if reality settles it.
- **18 side-kicks** for everything around delivery: `onboard`, `spike`, `refactor`, `optimize`, `migrate`, `upgrade`, `harden`, `decommission`, `test`, `review`, `grill`, `audit`, `hunt`, `troubleshoot`, `triage`, `recover`, `document`, `retro`.
- **24 [shaped artifacts]({{ '/co-dev.html#artifacts' | relative_url }})** (`pr`, `rfc`, `adr`, `runbook`, `agents`, `message`, …) & **[automatic domain lenses]({{ '/co-dev.html#automatic-domain-lenses' | relative_url }})**.

```bash
npx skills add kamilkonior/co-kit --skill co-dev
```

Works with Claude Code, Codex, Antigravity, Cursor, and any agent supporting `SKILL.md`. No extra runtime.

See the full **[co-dev guide]({{ '/co-dev.html' | relative_url }})** or browse the source on **[GitHub](https://github.com/kamilkonior/co-kit)**.
