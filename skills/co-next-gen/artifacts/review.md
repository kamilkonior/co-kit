# Review guidelines

Standing code-review guidelines and automated PR-review configs focus human and automated reviewers on CI-uncaught merge risks at high signal — checkable, cleanly scoped, human-accountable, repo-coherent, and empirically tuned.

## Remit

Standing review prose targets recurring or high-consequence, CI-uncaught risks — leaving mechanical checks to CI, ownership to CODEOWNERS, and authoring rules to AGENTS.md, or taking no-rulebook or suppression-only exits.

**Desirable**

- CI-before-prose bar
- Suppression-only exit
- No-rulebook exit

**Undesirable**

- Ceremonial REVIEW.md
- Generic-craft boilerplate
- Prose-for-CI duplication
- Authoring-rule clone
- Prose-for-CODEOWNERS routing
- Mechanization paralysis

## Precision

Review posture protects trust — declaring silence bounds against nits and summary filler, separating blockers from advisories, grouping repeated patterns, and abstaining or asking on uncertainty.

**Desirable**

- Explicit silence bar
- Calibrated review abstention

**Undesirable**

- Nit-flood fatigue
- Walkthrough-summary wallpaper
- Unranked severity soup
- Quota-comment compulsion
- False-certainty assertion
- Over-suppression blind spot

## Criteria

Rules pair triggers with diff-inspectable cues and terse rationale — naming coupled surfaces and carve-outs, anchoring scrutiny to delta risk, and routing non-diff checks to manual or live verification.

**Desirable**

- Coupled-surface pairing
- Explicit rule carve-out

**Undesirable**

- Cue-less subjective rule
- Uncheckable oracle rule
- Untouched-legacy policing

## Filtering

Rules bind to narrow stable paths, exclude mechanical churn without blinding sensitive surfaces, pace draft, bot, revert, hotfix, and stacked PRs, and converge across pushes on fresh deltas.

**Desirable**

- Churn-surface exclusion
- PR-archetype pacing

**Undesirable**

- Global rule dump
- Draft or bot PR spam
- Wrong-base stack review
- Re-review nag loop
- Blind security-surface ignore
- Glob-file sprawl

## Oversight

Where automated review runs, it defaults to advisory under human accountability — keeping architecture, trade-offs, and merge approval human-owned, escalating high-stakes seams to owners, and never equating silent or truncated runs with sign-off.

**Desirable**

- Advisory-over-blocking default
- Owner escalation handoff

**Undesirable**

- Bot-as-approver
- Clean-bot sign-off illusion
- Unverified auto-commit
- Automated merge gridlock

## Quarantine

Internal context stays off public threads; where automated review runs, PR diffs, titles, and comments stay untrusted inside least-privilege bounds — base-pinned under protected ownership with isolated fork secrets and spend.

**Desirable**

- Base-branch rule pinning
- Protected rule ownership

**Undesirable**

- Self-modifying rulebook bypass
- Privileged fork-PR review
- Private-context thread leak
- Uncapped fork-trigger spend
- Anti-injection prose theater
- External-contributor lockout

## Ecosystem

Guidelines and review tools cohere with sibling docs — aligning with authoring rules and PR templates, keeping one charter per active reviewer, keeping human etiquette off bot prompts, favoring native toggles, and verifying discovery.

**Desirable**

- Single-charter reviewer layout
- Native config over prose

**Undesirable**

- Multi-bot pile-on
- Author-vs-reviewer whipsaw
- Human-etiquette prompt bloat
- Silent schema or glob miss
- Speculative multi-bot sprawl

## Tuning

Guidelines evolve on PR evidence — seeding from observed misses, pruning on dismissal signals, replaying edits on recent PRs or narrow pilots, graduating mechanizable rules, and retiring temporary guardrails.

**Desirable**

- Historical-PR replay
- Dismiss-signal pruning

**Undesirable**

- Wishlist rule authoring
- Blind repo-wide rollout
- One-way rule ratchet
- Ghost-rule rot
- Prompt-wording churn
- Eval-harness overbuild
