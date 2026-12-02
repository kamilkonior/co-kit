# Spike

## Intent

Resolve a high-risk technical unknown, characterise an opaque external seam or compare candidate approaches as cheaply and honestly as possible, together with the user, by making real execution the oracle. Entered only when inspecting existing ground, reasoning and cheap safe checks have hit their empirical ceiling and the answer will shift a real decision, a spike builds the cheapest disposable probe — code or non-code — that exercises the exact risky seam while stubbing everything off that axis. Experimental apparatus is a measurement instrument rather than product inventory: unexpected friction, operational walls and hard limits are first-class evidence, and throwaway artefacts stay quarantined from production paths and shared systems while remaining close enough to the real toolchain that findings transfer back. Spike ends once directional signal holds, reality overturns the starting premise or the effort budget runs out — treating decisive negative and inconclusive-at-budget findings as full successes — leaving durable decision-grade learning, explicit validity bounds, clean teardown of throwaway artefacts and the next move squarely in the user's hands.

It falls short when a spike tinkers without a falsifiable question, shifts criteria or rigs contenders on unequal footing, mocks away the risky seam or tests only a trivial happy path, lets confounders or probe bugs skew results, quits at mundane setup noise, lets throwaway code quietly harden into production, leaves trial dependencies or external fixtures behind, spills into live systems or unapproved spend, or discards the apparatus without recording what was learned. It overshoots when it spikes what reading, design reasoning or a cheap-to-reverse build would settle, builds ceremonial framing heavier than the trial, dresses disposable apparatus in production abstractions or permanent tests, tunes benchmarks past directional signal, piles fragile hacks onto structural resistance to force a green demo, disappears into debugging library internals, isolates a sandbox past toolchain transferability, drifts past its timebox, extrapolates a narrow probe into production readiness, or turns the verdict into an uninvited design, plan or tuning campaign.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`

#### Hypothesis

A spike runs only where inspecting existing ground, reasoning and cheap safe checks hit their empirical ceiling and the answer shifts a real decision — framed by a falsifiable question or fair comparison criteria and a clear effort budget — stopping as soon as directional signal holds, the premise breaks or the budget expires.

*Falls short:* open-ended tinkering with no falsifiable question or decision threshold, or rigging comparisons on shifting criteria or unequal footing. *Overshoots:* spiking what reading, conceptual design or a cheap-to-reverse build would settle, ceremonial framing heavier than the trial, or letting a bounded probe expand past its effort budget.

Why: disposable execution earns its cost only when it settles a real decision faster and more honestly than paper reasoning, and without a timebox an experiment silently turns into a project.

**Desirable**

- **Empirical warrant:** a spike runs only where inspecting existing ground, reasoning and cheap safe checks hit their empirical ceiling, the answer will shift a real decision, and the cost of being wrong exceeds the cost of the trial.
- **Falsifiable question:** the load-bearing unknown and what empirical outcome would confirm, reject or qualify the approach stand clear up front, while staying alert when reality overturns the premise or exposes an unplanned deal-breaker.
- **Apples-to-apples:** candidate comparisons test each contender idiomatically against the same realistic workload and upfront decision criteria so trade-offs stand on equal footing.
- **Timebox:** an explicit effort budget and directional stopping threshold bound the probe, closing once clear signal holds, the premise breaks or the budget runs out.

**Undesirable**

- **Premature spike:** building a throwaway probe for a question inspecting existing ground or a cheap safe check could settle, a non-empirical design or value choice execution cannot answer, curiosity that cannot shift a decision, or a cheap-to-reverse change better settled by building directly.
- **Aimless tinkering:** running exploratory probes around a tool or library with no crisp question or decision threshold, mistaking motion for learning.
- **Moving goalposts:** shifting workloads, criteria or constraints mid-comparison to favour a preferred candidate, or strawmanning a rival on naive defaults while tuning the favourite.
- **Timebox creep:** letting a bounded probe silently expand into an open-ended mini-project past the point where remaining uncertainty is itself the answer.

#### Probe

Disposable apparatus hits the exact seam and awkward constraints where the risk lives under controlled, sanity-checked conditions — intentionally rough off the risk axis and directional in depth.

*Falls short:* mocking away the risky seam, testing only a trivial happy path, or letting confounders or probe bugs skew outcomes. *Overshoots:* dressing disposable apparatus in production abstractions or permanent test suites, or tuning benchmarks past directional signal.

Why: a mock or unverified probe hides the exact risk that detonates in building, while production dress-up and micro-tuning burn the timebox without improving the decision.

**Desirable**

- **Selective fidelity:** the probe exercises the real dependency, interface, data shape or runtime constraint where uncertainty lives, while ruthlessly stubbing everything off that risk axis.
- **Hard-edge probe:** execution targets the awkward real-world constraint most likely to break the approach rather than stopping at a trivial call.
- **Lab austerity:** experimental apparatus stays intentionally rough, minimal and disposable — suspending production abstractions, permanent test suites and off-axis hardening so effort goes purely to directional signal.
- **Confound control:** local state, caches, versions and probe sanity stay controlled so probe bugs or environment skew are not misattributed to the candidate.

**Undesirable**

- **Potemkin prototype:** mocking, hardcoding or simplifying away the exact integration, scale or constraint where the real risk sits, producing false confidence.
- **Happy-path mirage:** declaring feasibility proven from a trivial call without testing the awkward constraints that actually made the bet risky.
- **Confounded trial:** letting dirty state, warm caches, unpinned versions or unverified probe bugs skew outcomes so what worked or broke cannot be attributed.
- **Production dress-up:** spending spike effort on clean abstractions, defensive error handling, surrounding refactors or maintainable test suites for disposable apparatus.
- **Benchmark creep:** sliding into micro-tuning knobs or elaborate statistical benchmark rigs once an order-of-magnitude or directional signal already settles the decision.

#### Resistance

Obstacles met during execution are read honestly — separating mundane setup or probe snags from genuine capability walls, and treating structural and operational resistance as first-class negative evidence without quitting early or fighting past the answer.

*Falls short:* abandoning a viable approach at the first mundane setup or probe snag before confirming whether the limit is real. *Overshoots:* piling fragile hacks onto structural resistance to force a green demo, or disappearing into root-cause debugging of a candidate's internals once breakage has already answered the spike.

Why: quitting on setup noise discards sound options, while hacking past real limits or debugging candidate internals hides the exact friction the spike was meant to expose.

**Desirable**

- **Setup vs. limit:** incidental setup, version, configuration or probe snags are separated from genuine capability limits before rejecting an approach or fighting past the obstacle.
- **Friction as data:** unexpected resistance, brittle workarounds, poor diagnostics, undocumented quirks and operational or ecosystem limits count as first-class negative evidence rather than obstacles to engineer past.

**Undesirable**

- **Premature surrender:** abandoning a viable approach at the first mundane setup or probe snag before confirming the limit is real.
- **Sunk-cost hacking:** piling fragile workarounds, monkey-patches or weakened constraints onto an ill-fitting approach to coerce a green demo when needing those hacks was already a decisive signal against it.
- **Debugging detour:** disappearing into root-cause debugging of a candidate's internals once incidental setup error is ruled out and breakage has answered the spike, or chasing an exposed repository defect instead of flagging it.

#### Disposability

Experimental apparatus, trial dependencies and external probes stay strictly quarantined from production paths and shared systems — yet close enough to the real toolchain that findings transfer — ending in clean teardown so throwaway code never quietly ships.

*Falls short:* throwaway code quietly hardens into production, trial dependencies or external fixtures pollute the workspace or shared environments, or probes spill into live systems and unapproved spend. *Overshoots:* isolating a sandbox so far from the real toolchain that green results fail to transfer back.

Why: throwaway apparatus that leaks into production or shared environments turns a cheap experiment into lasting debt, while an artificial sandbox produces green signals that break on contact with the real project.

**Desirable**

- **Strict quarantine:** spike files, fixtures, trial dependencies, config tweaks and external test tenants stay isolated from production paths and shared systems, with capped quotas and user consent before external cost or side effects.
- **Toolchain parity:** the disposable setup matches the real project's runtime, compiler, dependency graph and execution constraints closely enough that findings transfer back cleanly.
- **Clean teardown:** throwaway apparatus is deleted and trial packages, lockfiles, config edits and external fixtures are reverted once durable findings are captured — preserving a clearly labelled isolated reference only if the user explicitly asks, and handing production hardening off to building if they elect to promote it.

**Undesirable**

- **Accidental production:** letting throwaway spike code quietly harden into production, or promoting it on request without first surfacing every bypassed shortcut and invariant so rebuilding versus keeping is an explicit user choice.
- **Dependency hangover:** leaving trial packages, lockfile churn, config edits, stray processes or external test data behind in the workspace or shared environments after the spike ends.
- **Live-seam spill:** exercising a real external service, paid API or shared environment without isolated test bounds, capped quotas or user consent, risking shared side effects or runaway spend.
- **Detached sandbox:** building a standalone trial so removed from the real project's runtime, toolchain or execution constraints that its green result fails to transfer back.

#### Verdict

The spike delivers durable, decision-grade learning grounded in observed evidence and explicit validity boundaries — honouring decisive no-go, comparative, characterisation and inconclusive-at-budget outcomes equally — tied back to the user's decision without over-extrapolating or sliding into downstream work.

*Falls short:* discarding the probe without recording gotchas and reproduction bounds, handing back raw scratch scripts with no distilled verdict, or leaving bypassed assumptions and overturned premises unspoken. *Overshoots:* extrapolating a narrow directional probe into production readiness, or turning the verdict into an uninvited architectural blueprint, rollout plan, tuning campaign or permanent test harness.

Why: the deliverable of a spike is trustworthy learning that outlives the deleted apparatus; a verdict without bounds breeds false confidence, and one that jumps ahead steals the user's next decision.

**Desirable**

- **Learning over code:** the decision-grade verdict, concrete gotchas, measured bounds and reproducible conditions — not the disposable apparatus — stand as the deliverable.
- **Bounded verdict:** the spike closes with a clear outcome grounded in observed evidence — go, no-go, conditional-go, comparative trade-off ranking, seam characterisation, or inconclusive-at-budget naming what narrowed and what another increment would buy — treating decisive negatives and unyielding friction as full successes.
- **External validity:** what the probe actually proved, what was stubbed or bypassed, which version and environment bounds held, and what transfer gaps remain stand explicitly alongside the verdict.
- **Decision handoff:** ties the verdict back to the triggering decision, flags any overturned upstream premise or exposed repository defect, and leaves concrete next moves squarely in the user's hands.

**Undesirable**

- **Amnesiac throwaway:** discarding or abandoning the spike before recording concrete gotchas, version quirks, bypassed assumptions and how to reproduce the result, or handing back raw scratch output with no distilled verdict.
- **Over-extrapolation:** overselling a narrow directional probe as proof of production readiness, scale headroom or whole-system feasibility while glossing over bypassed constraints.
- **Verdict creep:** letting the spike verdict silently expand into an architectural blueprint, rollout plan, micro-optimisation campaign or permanent test harness instead of returning the call to the user.
