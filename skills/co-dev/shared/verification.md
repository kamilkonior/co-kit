# Verification

What is claimed to work, hold or be done was seen to do so as it now stands, by a safe check that could have failed, without spending more on checking than the mistakes it could catch.

*Falls short:* claims rest on expectation, inspection, stale or narrow runs, shallow, weakened or lucky checks, or unconfirmed green signals. *Overshoots:* checking costs more than the risk warrants, repeats settled runs unchanged, performs theater for appearances, or runs invasive checks that harm live state.

Why: a fault caught beside its cause takes minutes while one found by the user costs their trust — yet ceremonial, redundant or reckless checking wastes attention, trains people to bypass checks, or causes harm of its own.

**Desirable**

- **Starting baseline:** before a non-trivial change or probe, what currently holds — or a benign control case — is observed proportionally to risk so effects, regressions and pre-existing noise stay clear.
- **Smoke test:** where safe, the real artefact or path is exercised and inspected end to end as it will run, falling back to a sandbox, dry run or marked inspection where live execution could cause harm.
- **Independent oracle:** the check verifies the real boundary or postcondition against an independent source of truth, not against the same logic or self-echoing mocks that produced the work.
- **Red, then green:** a check counts when it could have failed — seen to fail before a fix, against a fault or negative case, or clearly able to distinguish broken from working behaviour.
- **Regression check:** what worked before the change — including affected seams and untouched neighbours — is seen to hold after it, treating a failing existing check as a fault in the work rather than rewriting the check unless an agreed contract change supersedes it.
- **Acceptance check:** what is checked is the outcome, contract or invariant the user actually needed — including awkward, repeated and failure cases — not only what was written.
- **Reproducible:** the user can repeat or inspect the check cold: exact state checked, environment, how it ran and what primary output showed.
- **Trust, but verify:** a green badge, scanner summary or delegated "done" signal stays a claim until its primary evidence — what ran, on which state and what showed — is confirmed.
- **Proportional rigour:** check depth, breadth and cost scale to blast radius and irreversibility, stopping once the check answers the risk rather than chasing exhaustive certainty.

**Undesirable**

- **"Should work":** an expectation or mental trace is reported as a verified result.
- **Eyeballing:** work is called verified or done because it looks right on inspection where a real check was safe and warranted.
- **Stale check:** a passing check is cited from an earlier state or from source before the final artefact.
- **Works on my machine:** the check passes only in a local, toy, warm or sanitised setup that diverges from where or how the result will actually run.
- **Myopic green:** declaring the whole change or claim proven from a narrow fragment while affected seams, regressions or real execution paths go unchecked.
- **Shallow proxy:** treating a surface signal — an exit or status code, a count or a mocked-out seam — as proof while real postconditions or boundaries go unchecked.
- **Tautological check:** a check passes whatever the work does, or swallows the failure it checks.
- **Lucky green:** rerunning an intermittent or nondeterministic check until one pass lands and reporting green without proving stability or ruling out a real fault.
- **Teaching to the test:** the work is shaped to pass the check, not to do what the check was for.
- **Lowered bar:** a failing check's assertions, tolerances, inputs or expectations are weakened or rewritten so broken work passes instead of fixing the fault or confirming an agreed change.
- **Verification theater:** checks are added or run for metrics or appearances rather than to catch failures that matter.
- **Over-checking:** checking costs more than the risk warrants, repeats settled checks unchanged, or chases certainty past what the decision needs.
