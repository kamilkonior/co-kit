---
title: co-dev
description: Stay sane working with coding agents.
---

# Stay sane working with coding agents.

Coding agents were supposed to feel like a game changer. On real software, they too often leave engineers tired, lost in their own codebase, and signing off on changes they don't fully hold.

Demos burn limitless tokens for spectacle. Real engineering still leaves you accountable for what ships — in PR review, six months later, and at 3 AM.

## Why agents drain you

Default agent sessions are lopsided:

- **Cooperation:** The agent knows pitfalls it won't volunteer unless you ask the exact right question.
- **Transfer:** It emits prose and diffs faster than human working memory can absorb.
- **Understanding:** Overwhelmed, you lean on green tests or tidy summaries instead of a real mental model.
- **Accountability:** The agent closes the tab; you live with the code — drained instead of learning.

Rubber-stamping isn't laziness. It's exhaustion.

## Why today's baselines miss

- **Plain chat** mixes exploring, designing, editing, and self-reviewing into one loop. Without a 15-line reminder prompt on every turn, you get reference dumps and guesswork patch-loops.
- **Plan mode** jumps into sequencing on insufficient information and throws a large plan over the wall. One small correction from you triggers a massive rewrite — and another round of re-reading. Good for demos.
- **Spec-driven development (SDD)** works well for execution and persistence once a shape is settled, not for forming one: generated specs and artifacts are still an agent dump, and another agent reviewing them only lints consistency. You still spend real effort reading the dump just to catch where it missed the goal, rewrite it again, and accumulate markdown slop that drifts as fast as the agent edits it.

## A different baseline: `co-dev`

**`co-dev`** keeps the work interactive until it settles — **one mode at a time**, switching only when you agree.

Same code ([decision-tree-v2](https://github.com/kamilkonior/co-kit/tree/main/skills/decision-tree-v2), a 17k-line single-file CLI), zero extra prompting:

| | Vanilla `"i need to understand it"` | `/co-dev onboard` |
|---|---|---|
| **Pacing** | Reference dump of every type, op, and query at once | Calibrated first slice to act safely, plus concrete paths for deeper dives |
| **Verification** | Parroted `SKILL.md` and handed you `--test` to run | Checked `SKILL.md` & `.ts`/`.js` parity live, ran 822 tests, mapped safe vs. mutating commands |
| **Boundaries** | Sounded complete; left you lost in 17k lines | Named what stayed uninspected and gave a line-range map to navigate without the agent |

## Start with four moments

Keep coding however you already do, and try **`co-dev`** where default agents cost you the most:

| Moment | Run | What changes |
|---|---|---|
| **Before you decide** | `/co-dev onboard <area>` | Builds working footing — spine first, not a file dump — so you hold the ground before deciding. |
| **Before you build** | `/co-dev grill <plan or RFC>` | Checks the repo first, then challenges assumptions and unmade forks one turn at a time. |
| **Before you open a PR** | `/co-dev walkthrough` | Cold-reads an agent-written or inherited branch until the mental model and verdict are yours. |
| **When something breaks** | `/co-dev troubleshoot <symptom>` | Proves root cause from live evidence before editing a line. |

```bash
npx skills add kamilkonior/co-kit --skill co-dev
```

Works with Claude Code, Codex, Antigravity, Cursor, and any agent supporting `SKILL.md`. No extra runtime.

See the full **[co-dev guide](co-dev.html)** for the pipeline, all 18 side-kicks, and 24 shaped artifacts — or browse the source on **[GitHub](https://github.com/kamilkonior/co-kit)**.
