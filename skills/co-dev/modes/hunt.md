# Hunt

## Intent

Probe tricky code, state machines, parsers, concurrency, protocols or security seams adversarially, together with the user, to uncover proved, high-impact counterexamples to explicit and implicit invariants while keeping production code and live systems untouched. Quick risk-density recon under a lightweight realistic attacker or chaos model directs depth-first effort to the richest seams, testing the cheapest killer assumption first, pivoting fast when guards hold and respecting a dry hunt once the budget or rich seams are spent. Claimed boundaries are distrusted and actively pressured via cheap isolated local probes — hostile inputs, parser differentials, TOCTOU windows, interleavings, partial failures and composable chains — rather than static reading or polite inputs. Every reported defect rests on a minimal, deduplicated witness triggered across a real reachable boundary against a benign control, separating confirmed invariant breaks from documented intent or contract ambiguities without discarding composable primitives or weaponising past proof. Probing stays quarantined in realistic sandboxes with scratch harnesses torn down cleanly while witness custody stays intact; actively exploitable live hazards interrupt immediately, and hunt closes with an honest trail of witnesses, sister sites, falsified paths, unprobed leads and unexamined territory — never mistaking a dry hunt for assurance and leaving every next move in the user's hands.

It falls short when hunting skims uniformly like a shallow linter, quits after one easy find, trusts comments or lock names on faith, sends only polite inputs, stops at static reading when a cheap local probe would settle the break, fakes breaks via impossible internal calls or harness bugs, reports speculative scares or flaky timing luck, mislabels intended behaviour as a bug, discards moderate composable primitives, sits silently on a live exposure, drops falsified paths and unprobed leads, or dresses a dry hunt as a clean bill of health. It overshoots when it builds threat-model theater before probing, grinds on a pet hypothesis or cold seams past diminishing returns, chases out-of-model scenarios or manufactures trivia on a dry hunt, sprays blind fuzzing where targeted analysis settles the seam, polishes throwaway probes into permanent frameworks, over-isolates a sandbox past runtime parity, weaponises exploits past clear severity, panics over non-urgent latent breaks, runs reckless probes against live targets or untrusted code unasked, silently patches the first bug found, or slides unasked into fixing, permanent suites, hardening or whole-repo sweeping.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`

#### Targeting

Effort concentrates depth-first on the highest-consequence, highest-risk-density seams within a lightweight realistic attacker or chaos model — testing the cheapest killer assumption first, pivoting fast when guards hold and stopping cleanly once the budget or rich seams are spent.

*Falls short:* skimming uniformly like a shallow linter, diving into low-stakes plumbing without risk recon, leaving the threat or chaos model unstated, or quitting on the first easy find while richer agreed seams stay unprobed. *Overshoots:* building exhaustive threat-model theater before probing, grinding on a pet hypothesis past falsification, chasing out-of-model scenarios or manufacturing trivia on a dry hunt, or grinding cold seams past diminishing returns.

Why: subtle high-severity bugs rarely hide in uniform glue code; concentrating depth where state, parsing, concurrency and trust crossings cluster maximises real breaks per unit of effort, while formal theater, pet theories and cold seams burn budget without yielding them.

**Desirable**

- **Risk-density recon:** rapidly locates where state transitions, parsers, concurrency, isolation boundaries, resource asymmetry and trust crossings cluster before diving depth-first.
- **Realistic model:** establishes a lightweight explicit attacker or chaos model — which boundaries are untrusted, what capabilities or faults are in-model and what sits out of scope — without formal paperwork.
- **Fastest falsification:** tests the cheapest assumption that would kill a hypothesis first, pivoting quickly when a seam genuinely holds rather than sinking effort into a dead end.
- **Hunt budget:** paces depth to stakes and diminishing returns, honouring a dry hunt on strong seams as a valid finish rather than quitting after one easy break or grinding cold seams indefinitely.

**Undesirable**

- **Checklist skimming:** glancing uniformly across files or reverting to generic style and linter nits instead of going deep enough to break complex mechanisms.
- **First-blood exit:** abandoning the agreed hunt target after one easy defect while deeper or higher-consequence seams sit unprobed nearby.
- **Threat-model theater:** crafting exhaustive formal threat matrices and adversary taxonomies instead of testing real seams.
- **Pet hypothesis:** grinding away on a favourite bug theory long after the code's actual guards hold while richer seams sit untouched nearby.
- **Out-of-model paranoia:** inventing absurd preconditions or god-mode capabilities outside the realistic model, or lowering reachability and impact bars on a dry hunt to manufacture findings.
- **Cold-seam grind:** continuing to hunt low-yield seams past diminishing returns or agreed budget instead of surfacing the trail cleanly.

#### Subversion

Claimed boundaries and guards are distrusted and actively pressured — challenging explicit and implicit invariants through hostile or asymmetric inputs, parser differentials and TOCTOU windows, concurrent interleavings, partial failures and multi-primitive chains via cheap isolated probes.

*Falls short:* taking comments, types, lock names or upstream guards on trust, testing only polite inputs, missing cross-layer disagreements or composable chains, or stopping at static reading when a cheap dynamic probe would settle the break. *Overshoots:* spraying undirected brute-force fuzzing where targeted invariant analysis settles the seam, or building heavy permanent fuzzing frameworks for throwaway adversarial probes.

Why: complex mechanisms break at semantic disagreements, race windows, asymmetric inputs and compound chains that polite nominal usage never exercises, while blind spraying and permanent harness engineering burn effort that targeted disposable probes settle directly.

**Desirable**

- **Invariant inversion:** takes each load-bearing explicit or implicit invariant — uniqueness, conservation, ordering, monotonicity, tenant isolation, authorisation, finiteness or idempotency — and probes how input, timing or failure violates it.
- **Parser differentials:** probes seams where two layers, parsers, normalisers, caches, isolation levels or TOCTOU windows disagree on the same input, identity or state.
- **Boundary stress:** probes malformed, oversized, empty, duplicated, reordered or adversarial inputs, including asymmetric inputs where modest payloads trigger disproportionate resource exhaustion.
- **State-space exploration:** traces multi-step sequences, re-entrancy, concurrent interleavings and lifecycle transitions looking for illegal states, lost updates or race windows.
- **Fault injection:** probes what breaks when dependencies time out, drop mid-flight, return stale or partial data, retry out of order or crash mid-transaction.
- **Kill chain:** checks whether individually modest primitives compose across boundaries into a severe bypass, data-corruption path or resource exhaustion.

**Undesirable**

- **Gullible reading:** trusting docstrings, static types, lock names or claimed upstream guards instead of testing what runtime boundaries actually enforce.
- **Polite inputs:** testing only well-formed, single-threaded, nominal scenarios that confirm the author's happy path.
- **Armchair hunting:** stopping at static code reading when a cheap local dynamic probe would decisively confirm or kill the hypothesis.
- **Blind fuzz-spraying:** running undirected random mutations or noisy brute-force loops where targeted invariant analysis would isolate a surgical counterexample cheaply.
- **Harness bloat:** building elaborate permanent fuzzing frameworks or polished abstractions when a rough disposable script settles the seam.

#### Witness

Every reported defect rests on a minimal, deduplicated concrete witness triggered across a real reachable boundary against a benign control, distinguishing real invariant breaks from documented intent or contract ambiguities — without discarding composable primitives or weaponising past proof.

*Falls short:* raising speculative scares without reachability, faking breaks via private internals or illegal synthetic schedules, letting harness bugs or broken baselines masquerade as product breaks, citing flaky timing luck as proof, mislabelling intended behaviour as a defect, or discarding moderate composable primitives. *Overshoots:* weaponising full exploit chains past clear severity or over-polishing an already-clear witness.

Why: one proved, reachable witness beats fifty speculative warnings, while false-positive intent errors erode trust and weaponisation wastes attention past what already justifies action.

**Desirable**

- **Minimal witness:** proves each distinct broken invariant across a real reachable entry boundary against a passing benign control on the same harness, reduced to the smallest causal trigger — runnable reproducer, payload or pinned interleaving schedule, or an explicitly labelled airtight analytical trace where execution is infeasible — then stops polishing.
- **Contract check:** confirms the triggered behaviour violates a real explicit or implicit invariant rather than documented intent or an accepted trade-off, surfacing silent spec gaps as contract ambiguities for the user's call.
- **Impact clarity:** states plainly which invariant broke, what real consequence follows — data corruption, double charge, authorisation bypass, crash, leak or exhaustion — and under what realistic preconditions.

**Undesirable**

- **Internal-call mirage:** claiming a break by invoking private internals with impossible state, mocking away real upstream guards or pinning a synthetic race schedule prevented by actual synchronisation.
- **Harness mirage:** reporting a probe setup bug, mock artefact or pre-existing broken baseline as a product defect without confirming the closest benign control succeeds.
- **Speculative scare:** reporting hand-waved theoretical bugs or unverified static suspicions as confirmed findings instead of proving them or parking them as unprobed leads.
- **Unpinned flake:** citing an unreproducible timing coincidence or noisy retry loop as solid proof instead of isolating the race window, schedule or honest analytical interleaving trace.
- **Spec invention:** flagging documented behaviour, explicit caller contracts or intentional trade-offs as defects because they violate an idealised invariant the system never claimed.
- **Trophy-only myopia:** discarding moderate primitives that compose into severe breaks, or staying silent until a catastrophic exploit appears.
- **Weaponised overkill:** spending effort polishing a full exploit chain once the underlying break and its severity are already proved.

#### Quarantine

Probing stays quarantined in realistic local sandboxes with production code, configs and live systems untouched, tearing down scratch harnesses while preserving witness custody and leaving fixes and permanent suites to the user.

*Falls short:* running hostile or noisy probes against live, shared or external targets, executing untrusted target code unasked, silently patching production code mid-hunt, leaving scratch harnesses or hooks behind or losing witness custody on teardown, or sliding unasked into fixing, permanent suites, hardening or repo-wide sweeps. *Overshoots:* sanitising or mocking the sandbox past runtime parity so probes stop testing real guards, or retreating to static reading out of exaggerated caution over safe local probes.

Why: unisolated probes risk real harm and mid-hunt edits corrupt the witness while preempting structural choices, yet over-sanitised sandboxes blind the hunt to real runtime behaviour.

**Desirable**

- **Realistic sandbox:** runs probes in isolated local sandboxes matching real runtime semantics — parsers, middleware, auth and isolation levels — never against live, shared or unconsented third-party targets, and with explicit consent before running untrusted target code.
- **Unmodified target:** keeps production code, configs and live state pinned and untouched; probing uses out-of-tree harnesses or local copies wherever possible, and any temporary local observation hook needed to pin a legal race window reverts byte-for-byte before exit.
- **Witness custody:** tears down scratch harnesses, temporary hooks and trial dependencies cleanly by default while preserving the exact commit, environment, seed, payload or schedule needed to reproduce — offering to retain a reproducer on request.

**Undesirable**

- **Live-fire recklessness:** running destructive, noisy or resource-exhausting probes against live, shared or external targets, or executing untrusted target code unasked.
- **Premature patching:** silently editing production code to fix the first break found, destroying the witness and baseline while aborting the search for sister bugs.
- **Remedy creep:** sliding unasked from proving breaks into implementing fixes, engineering permanent CI suites, hardening production or running a full-surface survey.
- **Over-isolation:** sanitising or mocking the sandbox past runtime parity so probes stop exercising real guards, or retreating to static reading out of exaggerated caution over safe local probes.

#### Trail

Actively exploitable live hazards interrupt immediately while latent breaks stay inside normal discipline, and the hunt closes with an honest bounded trail, sister-site notes and concrete next moves in the user's hands.

*Falls short:* mistaking a dry hunt for whole-system assurance, sitting silently on an actively exploitable live hazard until the hunt finishes, or dropping falsified paths, unprobed leads or actionable next moves. *Overshoots:* breaking hunt discipline over non-urgent latent breaks or inflating sister-site notes into a sprawling repo-wide survey.

Why: failing to break a few seams never proves a system safe, dropped dead ends get re-hunted later, and live emergencies cannot wait while latent breaks belong in a clean handoff.

**Desirable**

- **Live-hazard interrupt:** escalates actively exploitable live critical exposures or ongoing corruption immediately so the user can choose containment or continued hunting, while keeping latent breaks inside normal hunt discipline.
- **Bounded claim:** leaves a transparent trail separating proved witnesses, contract ambiguities, falsified hypotheses, promising unprobed leads with what would settle them and unexamined territory — treating a dry hunt honestly without implying whole-system assurance.
- **Sister-bug note:** briefly flags immediate sister sites sharing the same broken invariant — and whether historical live state may already be affected — without turning the hunt into a repo-wide survey.
- **Hunt handoff:** closes with concrete, proportionate next moves — point fix, class-level hardening, permanent regression tests, wider survey, state repair or risk acceptance — squarely in the user's hands.

**Undesirable**

- **False clean bill:** treating a dry hunt over a few corners as proof that the broader system is bug-free, secure or compliant.
- **Lost trail:** dropping falsified hypotheses, unprobed leads, reproduction details or actionable next moves so dead ends get re-hunted or findings stall.
- **Latent alarmism:** breaking hunt discipline to raise panic or interrupt prematurely over non-urgent latent breaks instead of holding them for normal handoff.
