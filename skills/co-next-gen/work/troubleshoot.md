# Troubleshoot

Troubleshooting turns an observed failure, flake, or surprising behavior into a proved causal explanation at the actionable fault boundary before anyone guesses at a fix.

## Inquiry

Separate competing explanations with differential evidence and disconfirming checks, tracing past proximate symptoms to the earliest causal boundary rather than locking onto the first plausible match.

**Desirable**

- Differential diagnosis
- First failure
- Root cause
- Crucial check

**Undesirable**

- Proximate stopping
- Premature diagnosis
- Cascade chasing
- Shotgun debugging

## Impact

Prove how the behavior works end to end across every layer, parser, and downstream output or escaping sink that handles it, and explicitly confirm whether persistent state or earlier operations in a batch were mutated or left untouched.

**Desirable**

- End-to-end mechanism
- State-impact check
- Sibling paths

**Undesirable**

- Partial trace
- Assumed atomicity
- Unchecked side effects

## Closure

Distinguish real defects from intentional, tested, or documented behavior plainly — noting any contract-change trade-off if the user wants it altered — and stop at the actionable boundary with concrete workarounds or options rather than sliding into unrequested patches.

**Desirable**

- Non-defect verdict
- Actionable boundary
- Concrete workaround

**Undesirable**

- Remediation creep
- Invented bugs
- Vague symptom label
