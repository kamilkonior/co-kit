---
title: "Agents: great at codegen, poor at collaboration"
description: High codegen capability is not enough — drift and poor collaboration create friction that drowns the net advantage.
date: 2026-12-16 10:00:00 +0100
---

Coding agents were supposed to feel like a game changer. On real software, they too often bury you in plausible output dumps, erode your grip on the codebase, and turn engineering into sifting through changes you barely recognize.

Demos burn limitless tokens for spectacle. Real engineering still leaves you accountable for what ships — in PR review, six months later, and at 3 AM.

## The four asymmetries

The problem isn't that models are weak — they don't come with real engineering collaboration out of the box:

- **Knowledge & cooperation:** The agent throws prose over the wall instead of collaborating — dumping information while staying quiet on pitfalls unless asked.
- **Transfer & output:** Fast generation produces plausible-but-wrong dumps. Unpacking them to spot a miss wastes time, triggers thrashing, and pushes toward rubber-stamping — moving faster in the wrong direction.
- **Understanding:** Output arrives in an agent-friendly format that is suboptimal for human comprehension, widening the gap between what was generated and what the team actually holds.
- **Accountability:** The team is accountable, not the agent — yet moving faster without a real collaboration layer steadily erodes their grip on the codebase.

Generating plausible output got cheap. Untangling plausible-but-wrong work got harder.

## Why today's baselines miss

- **Plain chat** mixes exploring, designing, editing, and self-reviewing into one loop. Without a 15-line reminder prompt on every turn, you get reference dumps and guesswork patch-loops.
- **Plan mode** jumps into sequencing on insufficient information and throws a large plan over the wall. One small correction from you triggers a massive rewrite — and another round of re-reading. Good for demos.
- **Spec-driven development (SDD)** works well for execution and persistence once a shape is settled, not for forming one: generated specs and artifacts are still an agent dump, and another agent reviewing them only lints consistency. You still spend real effort reading the dump just to catch where it missed the goal, rewrite it again, and accumulate markdown slop that drifts as fast as the agent edits it.

## A different baseline: `co-dev`

**`co-dev`** keeps the work interactive until it settles — **one mode at a time**, switching only when you agree. Instead of freezing big artifacts while ideas are still moving, it separates understanding from shaping, shaping from sequencing, and building from cold review.

Next: **[co-dev in practice: four everyday moments]({{ '/articles/co-dev-in-practice-four-everyday-moments/' | relative_url }})** — four low-risk ways to try `co-dev` on your existing codebase and what actually changes in practice.
