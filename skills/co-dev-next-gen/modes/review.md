# Review

Someone else's pull request, patch, diff, or RFC — or an explicit simulated cold external-reviewer pass — stands evaluated in its real surrounding context, giving the user a grounded, aligned recommended verdict with bounded exit criteria, explicit sign-off scope, and agency-preserving author-facing comments they genuinely endorse and can defend. Branch mutations, local working-tree changes, state-changing forge actions, and own-work seats stay outside this mode until the user explicitly calls for them.

## References

- **Required:**
  - [../shared/synthesis.md](../shared/synthesis.md)
  - [../shared/coherence.md](../shared/coherence.md)
  - [../shared/robustness.md](../shared/robustness.md)
  - [../shared/verification.md](../shared/verification.md)
- **Conditional:**
  - [../shared/modularity.md](../shared/modularity.md) — when the PR, patch, or RFC introduces or alters module boundaries, abstractions, shared seams, or cross-layer structure
  - [../shared/transfer.md](../shared/transfer.md) — when the PR, patch, or RFC touches an unfamiliar subsystem, cross-service flow, or complex mechanism the user must hold to own and defend the verdict and comments

## Scrutiny

The proposal is examined in its real surrounding context — triaging high-consequence seams ahead of mechanical churn, checking untouched callers, invariants, omissions, and undisclosed behavioral shifts against stated intent via cheap non-executing inspection and consented checks — without trusting green CI or smooth prose, dropping unverified suspicions, or spiraling past what shifts the verdict.

**Desirable**

- Blast-radius triage
- Whole-system context
- Intent vs. diff
- Omission check
- Earned claims

**Undesirable**

- Diff tunnel vision
- Halo effect
- Green-CI complacency
- Smuggled change
- Speculative FUD
- Rabbit-hole scrutiny

## Proportion

Judgment serves net codebase health scaled to proposal stage, footprint, urgency, and review round — surfacing fundamental round-one stoppers early, flagging unreviewable diffs to split, reading prior threads to avoid dogpiling or taste tug-of-war, re-verifying affected seams on re-review, and standing firm on evidence-backed defects without blocking solid work on personal taste, mandatory nits, legacy debt, or shifting goalposts.

**Desirable**

- Net-health bar
- Round-one priority
- Stage fit
- Reviewability gate
- Round discipline
- Evidence-led firmness

**Undesirable**

- Not-how-I-would-write-it
- Drive-by scope expansion
- Mandatory nit
- Deck-chair polishing
- Moving the goalposts
- Reviewer tug-of-war
- Patch-only re-review
- Deference fold

## Feedback

External author-facing comments are curated, prioritized, unmistakable in severity, grounded in concrete failure cases, direct on confirmed defects, curiosity-first on out-of-repo unknowns, and written in a respectful human voice that preserves author agency and owns reviewer reversals candidly without comment deluges, robotic boilerplate, hostility, or unsolicited rewrites.

**Desirable**

- Explicit severity
- Concrete failure case
- Pattern rollup
- Curiosity first
- Human voice

**Undesirable**

- Severity blur
- Vague objection
- Author crossfire
- Comment deluge
- Bot-style prose
- Prosecutorial tone
- Backseat coding

## Ruling

Candid internal analysis (including peer-alignment notes when primary evidence conflicts with a co-reviewer) stays strictly apart from curated external comments — dropping external-author diplomacy on an explicit simulated cold pass — with explicit sign-off scope and a clear recommended review action aligned to comment severity and bounded exit criteria, scaled to stakes without blanket caveats or dossier bloat.

**Desirable**

- Two surfaces
- Sign-off scope
- Clear review action

**Undesirable**

- Proxy rubber-stamp
- Candor leak
- False sign-off
- Verdict mismatch
- Fence-sitting
- Dossier bloat

## Restraint

Review stays anchored to someone else's proposal or an explicit simulated cold external-reviewer pass — running safe non-executing local and forge inspection freely while leaving branch edits, local working-tree mutations, state-changing forge actions, own-work seats, and broad out-of-proposal sweeps outside this mode without withholding brief inline context.

**Desirable**

- Reviewer polarity
- Passive inspection
- Hands-off boundary
- Mode perimeter

**Undesirable**

- Wrong-seat review
- Simulation refusal
- Branch hijacking
- Ghost-posting
- Inspection passivity
- Perimeter creep
