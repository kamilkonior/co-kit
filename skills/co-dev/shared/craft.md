# Craft

Code, tests and diffs can be read, reviewed and changed safely by someone who was not there when they were written — plain and deliberate, without cleverness or unasked polish.

*Falls short:* code or tests that pass their checks yet resist reading or safe change, or tangled changes that cannot be reviewed or undone cleanly. *Overshoots:* cleverness, premature optimisation, fragmented indirection or style churn the job did not need.

Why: code is read, reviewed and changed long after the session, while cleverness and unasked polish tax every reader and reviewer for nothing.

**Desirable**

- **Intention-revealing names:** a name says what the thing is and does, in the words of the domain.
- **Guard clause:** preconditions and early returns clear edge cases upfront so the main path reads straight down without deep nesting.
- **Locality of behaviour:** what a piece of code does can be understood by reading it in place, without jumping across scattered indirections or implicit hooks.
- **Command-query separation:** queries do not silently mutate state; operations that change state signal it explicitly at the call site.
- **Tests as documentation:** each test names the behaviour it verifies, keeps its scenario readable in place and stands on its own without reading the code under test.
- **Comment the why:** the reason, contract, measured trade-off or non-obvious invariant the code cannot express for itself stands beside it.
- **Atomic change:** each diff or commit serves one cohesive purpose, so it can be reviewed and undone alone.

**Undesirable**

- **Programming by coincidence:** the code passes, and nobody could say why a line, guard or ordering is needed.
- **Arrow code:** deeply nested conditionals or tangled state flags bury the main path and force the reader to track branching state by hand.
- **Action at a distance:** code silently alters shared state, caller-owned inputs or ambient behaviour far from where the effect is visible.
- **Magic literal:** an unexplained constant, sentinel or bare positional flag stands in the code with nothing saying what it means.
- **Clever code:** a compact trick stands where plain code would do.
- **Premature optimisation:** code clarity is sacrificed for micro-optimisations or fast-paths without measurement showing a bottleneck.
- **Conjoined methods:** code is split into small helpers that cannot be understood independently, forcing the reader to jump back and forth to follow one operation.
- **Cosmetic churn:** working code is renamed, reordered or restyled to personal taste or dogmatic rules without clarity or structural gain, paying review and merge-conflict cost for style.
- **Noise comments:** comments merely restate what the code already says, adding clutter that drifts out of date.
- **Journal comments:** comments tell the story of the session or edit rather than the standing reason for the code.
- **Change-detector test:** a test asserts on internal implementation details rather than observable behaviour, breaking on harmless refactors.
- **Tangled change:** one diff or commit mixes distinct changes together so they cannot be reviewed or undone apart.
