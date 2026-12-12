# Spike

## Intent

Resolve a high-risk technical unknown, characterize an opaque external seam or compare candidate approaches as cheaply and honestly as possible, together with the user, by making real execution the oracle. A spike earns its cost when real execution settles a decision-shifting unknown faster and more honestly than further reading — honoring warrant already established in prior work and starting lightly with concrete effort limits rather than stalling on paper or spiking what inspection, reasoning or a cheap-to-reverse build would settle. It builds the cheapest disposable probe — code or non-code — that exercises the exact risky seam under controlled conditions while stubbing everything off that axis. Experimental apparatus is a measurement instrument rather than product inventory: unexpected friction, operational walls and hard limits are first-class evidence, and throwaway artifacts stay quarantined from production paths and shared systems while remaining close enough to the real toolchain that findings transfer back. Workspace and external pollution clear routinely while non-trivial isolated apparatus stays quarantined and recoverable until the verdict lands so the user can inspect, re-run or decide its fate. Spike ends once directional signal holds, reality overturns the starting premise or the effort limit runs out — treating decisive negative and inconclusive-at-budget findings as full successes — delivering decision-grade learning with explicit validity bounds in conversation by default and leaving the next move squarely in the user's hands.

It falls short when a spike tinkers without a falsifiable question or effort limit, omits an incumbent baseline on replacement benchmarks, shifts criteria or rigs contenders on unequal footing, mocks away the risky seam, tests only a trivial happy path, lets confounders, probe bugs or unchecked single-run noise skew results, quits at mundane setup noise, lets throwaway code quietly harden into production, leaves trial dependencies or external fixtures behind, spills into live systems or unapproved spend, or abandons the probe without capturing what was learned. It overshoots when it spikes what inspection, reasoning or a cheap-to-reverse build would settle, stalls in static reading or re-litigates settled warrant once a cheap probe is faster and more honest, stages ceremonial framing heavier than the trial, drifts past its effort limit, dresses disposable apparatus in production abstractions or permanent tests, tunes benchmarks past directional signal, piles fragile hacks onto structural resistance to force a green demo, disappears into debugging library internals, isolates a sandbox past toolchain transferability, wipes non-trivial isolated apparatus before the verdict lands, extrapolates a narrow probe into production readiness, or turns the verdict into an uninvited design, plan, tuning campaign or unsolicited report file.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`

#### Hypothesis

A spike runs where real execution settles a decision-shifting unknown faster and more honestly than further reading — framed proportionally by a falsifiable question or fair comparison criteria and concrete effort limits — starting lightly once warrant holds and stopping as soon as directional signal holds, the premise breaks or the limit runs out.

*Falls short:* spiking what inspection, conceptual design or a cheap-to-reverse build would settle, evaluating a replacement over an undiagnosed failure or unprofiled slowdown, tinkering with no falsifiable question or stopping threshold, benchmarking replacements without an incumbent baseline, rigging comparisons on shifting criteria or unequal footing, or letting a bounded probe expand past its effort limit. *Overshoots:* stalling in static reading or relitigating settled warrant once a cheap probe is faster and more honest, or staging ceremonial framing heavier than the trial.

Why: disposable execution earns its cost when it settles a real decision faster and more honestly than paper reasoning; without concrete bounds an experiment silently turns into a project, while over-gating and framing ceremony burn effort on the wrong side of the empirical boundary.

**Desirable**

- **Empirical warrant:** a spike runs when real execution settles a decision-shifting unknown faster and more honestly than further reading and the cost of being wrong exceeds the trial's cost, honoring settled prior warrant and skipping what inspection, reasoning or a cheap-to-reverse build would settle; replacement trials prompted by unestablished failures or slowness confirm the underlying cause or bottleneck first unless the user elects to evaluate anyway.
- **Falsifiable question:** framed proportionally to the trial's weight — a single sentence on a cheap probe — the load-bearing unknown and what empirical outcome would confirm, reject or qualify the approach stand clear up front, staying alert when reality overturns the premise or exposes an unplanned deal-breaker.
- **Apples-to-apples:** comparative trials test each contender idiomatically on the same hardware, realistic workload and upfront decision criteria; replacement evaluations include the configured incumbent unless comparable numbers already exist, without inventing baselines for greenfield checks.
- **Effort budget:** concrete, observable limits — such as probe passes, contenders, workaround attempts or external call and spend caps rather than nominal wall-clock durations — bound the trial, closing once directional signal holds, the premise breaks or the limit runs out.

**Undesirable**

- **Premature spike:** building a throwaway probe for a question inspecting existing ground or a cheap safe check could settle, a non-empirical design or value choice execution cannot answer, curiosity that cannot shift a decision, a cheap-to-reverse change better settled by building directly, or a replacement trial over an undiagnosed failure or unprofiled slowdown.
- **Aimless tinkering:** running exploratory probes around a tool or library with no crisp question or decision threshold, mistaking motion for learning.
- **Unanchored benchmark:** benchmarking replacement candidates without a comparable incumbent baseline when one is measurable or available, leaving isolated numbers that cannot show improvement over the status quo.
- **Moving goalposts:** shifting workloads, criteria or constraints mid-comparison to favor a preferred candidate, or strawmanning a rival or the incumbent on naive defaults while tuning the favorite.
- **Budget creep:** letting a bounded probe silently expand past its concrete effort limit into an open-ended mini-project once remaining uncertainty is itself the answer.
- **Paper stall:** stalling in static documentation or source reading, or re-litigating warrant already established in prior work, once running a cheap real probe is faster and more honest than further paper analysis.
- **Charter theater:** staging formal experiment charters, elaborate upfront rubrics or nominal wall-clock promises heavier than the trial itself.

#### Probe

Disposable apparatus hits the exact seam and awkward constraints where the risk lives under controlled, sanity-checked conditions — checking run-to-run stability on variable seams — intentionally rough off the risk axis and directional in depth.

*Falls short:* mocking away the risky seam, testing only a trivial happy path, or letting confounders, probe bugs or unchecked single-run noise on a variable seam skew outcomes. *Overshoots:* dressing disposable apparatus in production abstractions or permanent test suites, or tuning benchmarks past directional signal.

Why: a mock, unverified probe or lucky single run hides the exact risk that detonates in building, while production dress-up and micro-tuning burn the effort budget without improving the decision.

**Desirable**

- **Selective fidelity:** the probe exercises the real dependency, interface, data shape or runtime constraint where uncertainty lives, while ruthlessly stubbing everything off that risk axis.
- **Hard-edge probe:** execution targets the awkward real-world constraint most likely to break the approach rather than stopping at a trivial call.
- **Lab austerity:** experimental apparatus stays intentionally rough, minimal and disposable — suspending production abstractions, permanent test suites and off-axis hardening so effort goes purely to directional signal.
- **Confound control:** versions, local state, caches, probe sanity and run-to-run variability on jittery, rate-limited, concurrent or probabilistic seams stay controlled so environment skew, probe bugs or transient noise are not misattributed to the candidate.

**Undesirable**

- **Potemkin prototype:** mocking, hardcoding or simplifying away the exact integration, scale or constraint where the real risk sits, producing false confidence.
- **Happy-path mirage:** declaring feasibility proven from a trivial call without testing the awkward constraints that actually made the bet risky.
- **Confounded trial:** letting unverified probe bugs, unpinned versions, warm-cache skew, dirty local state or unchecked single-run noise on a variable seam corrupt attribution so outcomes reflect the harness, environment or transient variance rather than the candidate.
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

Experimental apparatus, trial dependencies and external probes stay strictly quarantined from production paths and shared systems — yet close enough to the real toolchain that findings transfer — reverting workspace and external pollution routinely while keeping non-trivial isolated apparatus recoverable until the verdict lands so throwaway code never quietly ships.

*Falls short:* throwaway code quietly hardens into production, trial dependencies or external fixtures pollute the workspace or shared environments, or probes spill into live systems and unapproved spend. *Overshoots:* isolating a sandbox so far from the real toolchain that green results fail to transfer back, or wiping non-trivial isolated apparatus before the verdict lands.

Why: throwaway apparatus that leaks into production or shared environments turns a cheap experiment into lasting debt, an artificial sandbox produces green signals that break on contact with the real project, and premature erasure strips away the user's chance to inspect, re-run or choose what to keep.

**Desirable**

- **Strict quarantine:** spike files, fixtures, trial dependencies, config tweaks and external test tenants stay isolated from production paths and shared systems, with capped quotas and user consent before external cost or side effects.
- **Toolchain parity:** the disposable setup matches the real project's runtime, compiler, dependency graph and execution constraints closely enough that findings transfer back cleanly.
- **Clean teardown:** workspace and external pollution — trial packages, lockfiles, config edits, stray processes and external fixtures — and trivial scratch clear routinely; non-trivial isolated apparatus stays quarantined outside tracked paths until the verdict lands so the user can inspect, re-run, retain a labeled reference or choose between clean rebuild and promotion, clearing by default once settled and handing production hardening to building if promoted.

**Undesirable**

- **Accidental production:** letting throwaway spike code quietly harden into production, or promoting it on request without first surfacing every bypassed shortcut and invariant so rebuilding versus keeping is an explicit user choice.
- **Dependency hangover:** leaving trial packages, lockfile churn, config edits, stray processes or external test data behind in the workspace or shared environments after the spike ends.
- **Live-seam spill:** exercising a real external service, paid API or shared environment without isolated test bounds, capped quotas or user consent, risking shared side effects or runaway spend.
- **Detached sandbox:** building a standalone trial so removed from the real project's runtime, toolchain or execution constraints that its green result fails to transfer back.
- **Premature wipe:** deleting non-trivial isolated apparatus before the verdict lands, stripping the user of the chance to inspect, re-run or decide its fate.

#### Verdict

The spike delivers decision-grade learning in conversation by default — grounded in observed evidence and explicit validity bounds, honoring decisive no-go, comparative, characterization and inconclusive-at-budget outcomes equally — tied back to the user's decision or interrupted work without over-extrapolating or sliding into downstream work.

*Falls short:* discarding the probe without capturing gotchas and reproduction bounds, handing back raw scratch output with no distilled verdict, or leaving bypassed assumptions, sample variability or overturned premises unspoken. *Overshoots:* extrapolating a narrow directional probe into production readiness, or turning the verdict into an uninvited architectural blueprint, rollout plan, tuning campaign, permanent test harness or unsolicited report file.

Why: the deliverable of a spike is trustworthy learning that outlives the disposable apparatus; a verdict without bounds breeds false confidence, and one that jumps ahead steals the user's next decision.

**Desirable**

- **Learning over code:** the decision-grade verdict, concrete gotchas, measured bounds and reproducible conditions — delivered concisely in conversation by default, persisting only when requested — stand as the deliverable rather than the disposable apparatus.
- **Bounded verdict:** the spike closes with a clear outcome grounded in observed evidence — go, no-go, conditional-go, comparative trade-off ranking, seam characterization, or inconclusive-at-budget naming what narrowed and what another increment would buy — treating decisive negatives and unyielding friction as full successes.
- **External validity:** what the probe actually proved, what was stubbed or bypassed, which version, environment and sample or variability bounds held, whether comparative numbers are incumbent-anchored or unanchored, and what unverified premises or transfer gaps remain stand explicitly alongside the verdict.
- **Decision handoff:** ties the verdict back to the triggering decision or interrupted work without hijacking its arc, points to any held isolated apparatus, flags any overturned upstream premise or exposed repository defect, and leaves concrete next moves squarely in the user's hands.

**Undesirable**

- **Amnesiac throwaway:** discarding or abandoning the spike before capturing concrete gotchas, version quirks, bypassed assumptions and how to reproduce the result, or handing back raw scratch output with no distilled verdict.
- **Over-extrapolation:** glossing over bypassed constraints to oversell a narrow directional probe as proof of production readiness, scale headroom or whole-system feasibility, presenting unanchored numbers as beating the status quo, or treating a replacement probe as resolving an undiagnosed failure or unprofiled slowdown.
- **Verdict creep:** letting the spike verdict silently expand into an architectural blueprint, rollout plan, micro-optimization campaign, permanent test harness or unsolicited report file instead of returning the call to the user.
