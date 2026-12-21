# PR

A pull request, merge request, stacked-PR slice, or change description frames one coherent diff within repository visibility bounds so a cold reviewer can grasp intent, navigate high-risk seams, weigh current proof and landing risk, and give stage-calibrated feedback or merge safely — staying true to `HEAD` across review rounds and landing cleanly in permanent history.

## Intent and grain

Title, summary, scope boundaries, and issue links derive directly from the current diff against its base — distilling why and the observable behavioral delta (or verified no-behavior-change invariant and any manual revert, backport, or codemod edits) inline in proportion to stakes, linking durable homes instead of hoarding them, honoring repo conventions without filler, and proposing a split or stack when unrelated concerns are tangled.

**Desirable**

- Final-diff grounding
- Blame-ready title
- Inline why and delta
- Split or stack warrant
- Scoped issue link
- Canonical-home link

**Undesirable**

- Link-only stub
- Commit-log dump
- Tangled cover-up
- Premature auto-close
- PR-as-RFC
- PR-as-docs
- Micro-PR fragmentation
- Template filler

## Review guidance

On non-trivial diffs, reviewer attention routes directly to entry points or commit order, high-risk seams, non-obvious tactical trade-offs, and stack slice boundaries — separating mechanical, generated, or rename bulk from hand-authored logic and naming the exact stage-calibrated feedback sought (including unfinished bounds on drafts).

**Desirable**

- Guided diff map
- Mechanical-semantic split
- Stack-slice orientation
- Surfaced tactical trade-offs
- Stage-calibrated ask

**Undesirable**

- Blind multi-file drop
- Buried subtlety
- Unfocused draft
- Unscoped stack diff
- Diff parrot
- Self-comment spam

## Verification and proof

Confidence rests on concrete checks observed passing on the current revision — distinguishing pending CI and candid untested bounds, leaving unconfirmed template checkboxes unticked, and pairing proportional reproducible manual steps or concise before-and-after visual, behavioral, or workload-grounded performance evidence where fitting.

**Desirable**

- Revision-tied proof
- Explicit untested bounds
- Before-and-after capture
- Reproducible review steps

**Undesirable**

- Vague local test
- Hidden test gap
- Prose-only visual change
- Phantom proof
- Stale proof
- Ungrounded benchmark
- Evidence dump
- Test-plan theater

## Risk and landing

Post-merge impact surfaces ahead of approval in proportion to blast radius — calling out breaking shifts, rolling compatibility, flag, config, or migration prerequisites, realistic revertability (or honest non-revertibility with forward-fix plans), watch signals, and owned cleanup for temporary scaffolding.

**Desirable**

- Breaking-shift callout
- Landing prerequisites
- Realistic revert path
- Watch signals

**Undesirable**

- Risk smuggling
- Hidden deploy prerequisite
- Fake revert claim
- Orphaned scaffolding
- Ceremonial rollout plan

## Lifecycle and history

The top-level title, body, draft state, and stack base stay synchronized with `HEAD` across rework while round-over-round deltas and material mid-review shifts live in concise comments — promoting comment-settled rationale before merge, fitting permanent history to the repo's merge strategy (stripping template prompts and ephemeral chatter ahead of squash-merge), and closing split or superseded PRs cleanly rather than recycling them.

**Desirable**

- Living-body sync
- Comment round delta
- Rationale promotion
- Merge-history hygiene

**Undesirable**

- Stale framing
- Silent mid-review shift
- Stale stack target
- Dirty squash message
- PR recycling
- Session diary
