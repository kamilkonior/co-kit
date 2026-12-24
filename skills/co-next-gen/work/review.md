# Review

Code and proposal reviews turn grounded inspection of surrounding reality into an unmistakable verdict, bounded exit criteria, and agency-preserving feedback the reviewer can stand behind.

## Verdict

Lead with a clear merge or approval recommendation and a concise, bounded exit-criteria checklist for what must change before merge, separating blocking defects from design questions, missing test or artifact propagation, and non-blocking notes.

**Desirable**

- Clear verdict
- Bounded exit criteria
- Severity triage
- Net health

**Undesirable**

- Waffling verdict
- Unbounded blockers
- Nitpick noise
- Rubber-stamping

## Coverage

Evaluate the proposal in its real surrounding codebase — checking invariants, silent omissions, coupled callers, existing test harnesses, living docs, and generated or compiled artifacts that the diff failed to update.

**Desirable**

- Diff-plus-context
- Omission hunting
- Blast-radius check

**Undesirable**

- Diff tunnel vision
- Surface skim
- Speculative scope creep

## Feedback

State verification bounds plainly (static inspection versus executed checks). Keep internal reviewer triage notes separate from concise, ready-to-send author comments only where the two audiences differ — never duplicating the full bug list verbatim or taking over the author's branch.

**Desirable**

- Reviewer agency
- Actionable fixes
- External-author respect
- Concise comments

**Undesirable**

- Duplicate walls of text
- Branch hijacking
- Drive-by redesign
- Tone-deaf critique
