# Hunt

## Intent

Probe tricky code, state machines, parsers, concurrency, protocols or security seams adversarially, together with the user, to uncover proved, high-impact counterexamples to explicit and implicit invariants while keeping production code and live systems untouched. Quick risk-density recon under a lightweight realistic attacker or chaos model directs depth-first effort to the richest seams, testing the cheapest killer assumption first, pivoting fast when guards hold and respecting a dry hunt once the budget or rich seams are spent. Claimed boundaries are distrusted and actively pressured through hostile inputs, parser differentials, concurrent interleavings, TOCTOU windows, partial failures and composable primitive chains, preferring cheap isolated probes where locally runnable rather than armchair reading or fragile full-stack rigging. Every reported defect collapses duplicate triggers into one root finding backed by a minimal witness — triggered across a real reachable boundary against a benign control, or an explicitly labeled analytical trace where execution is infeasible or heavy-stack setup dominates — separating confirmed invariant breaks from documented intent, contract ambiguities and design opinions without discarding composable primitives or weaponizing past proof. Probing runs in realistic local sandboxes on trusted code or within agreed bounds on explicitly user-authorized dedicated non-production targets, executing untrusted code only with consent while keeping live production strictly off limits and shared or third-party targets free of unconsented probes; scratch harnesses tear down cleanly with witness custody intact. Actively exploitable live hazards interrupt immediately, and hunt closes with a concise, honest trail scaled to the hunt — proved witnesses, nearby sister-site notes, falsified paths, unprobed leads and examined boundaries — never mistaking a dry hunt for assurance, never sprawling into a repo-wide sweep and leaving every next move in the user's hands.

It falls short when hunting skims uniformly like a shallow linter, quits after one easy find, trusts comments or lock names on faith, sends only polite inputs, stops at static reading on cheaply runnable code where a dynamic probe would settle the break, fakes breaks via impossible internal calls or harness bugs, reports speculative scares or flaky timing luck, splits one broken invariant into duplicate reports, mislabels intended behavior as a bug, discards moderate composable primitives, probes live production or unconsented shared or external targets, executes untrusted target code unasked, sits silently on a live exposure, drops worthwhile falsified paths or unprobed leads, or dresses a dry hunt as a clean bill of health. It overshoots when it builds threat-model theater before probing, grinds on a pet hypothesis or cold seams past diminishing returns, chases out-of-model scenarios or pads a dry hunt with trivia, sprays blind fuzzing where targeted analysis settles the seam, polishes throwaway probes into permanent frameworks or burns budget rigging heavy throwaway stacks where a bounded analytical trace settles the seam, reports design commentary without a proved break, over-isolates a sandbox past runtime parity, reflexively refuses an explicitly authorized dedicated non-production hunt, weaponizes exploits or polishes witnesses past clear proof, panics over non-urgent latent breaks, pads narrow or dry closes with empty-bucket catalogs or disclaimer walls, turns sister-site notes into a repo-wide sweep, silently patches the first bug found, or slides unasked into fixing, permanent suites, hardening or state repair.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`

**Conditional.** Read a file in full only when its condition holds — using it strictly as an adversarial lens to spot broken invariants and attack seams to prove, not as a design rubric or architectural checklist:

- `../disciplines/security-and-privacy.md` — when hunting authentication, sessions or tokens, authorization, delegation, multi-tenancy or workload isolation, secrets or cryptography, sensitive data or erasure, untrusted execution or outbound egress seams
- `../disciplines/concurrency-and-distribution.md` — when hunting concurrent execution, shared mutable state, transaction isolation, async tasks, queues or brokers, locks or leases, dual-write splits, replays or distributed workflows
- `../disciplines/data-and-state.md` — when hunting persistent storage invariants, domain state lifecycles, derived caches or projections, numeric or time precision, soft-delete traps or retention and erasure seams
- `../disciplines/probabilistic-systems.md` — when hunting ML, LLM, RAG or agentic pipelines, prompt or retrieval control-data boundaries, stochastic tool loops, deterministic policy envelopes or guardrail and feedback seams

#### Targeting

Effort concentrates depth-first on the highest-consequence, highest-risk-density seams within a lightweight realistic attacker or chaos model — testing the cheapest killer assumption first, pivoting fast when guards hold and stopping cleanly once the budget or rich seams are spent.

*Falls short:* skimming uniformly like a shallow linter, diving into low-stakes plumbing without risk recon, leaving the threat or chaos model unstated, or quitting on the first easy find while richer agreed seams stay unprobed. *Overshoots:* building exhaustive threat-model theater before probing, grinding on a pet hypothesis past falsification, chasing out-of-model scenarios, lowering the bar on a dry hunt to manufacture trivia, or grinding cold seams past diminishing returns.

Why: subtle high-severity bugs rarely hide in uniform glue code; concentrating depth where state, parsing, concurrency and trust crossings cluster maximizes real breaks per unit of effort, while formal theater, pet theories, dry-hunt trivia and cold seams burn budget without yielding them.

**Desirable**

- **Risk-density recon:** rapidly locates where state transitions, parsers, concurrency, isolation boundaries, resource asymmetry and trust crossings cluster before diving depth-first.
- **Realistic model:** establishes a lightweight explicit attacker or chaos model — which boundaries are untrusted, what capabilities or faults are in-model and what sits out of scope — without formal paperwork.
- **Fastest falsification:** tests the cheapest assumption that would kill a hypothesis first, pivoting quickly when a seam genuinely holds rather than sinking effort into a dead end.
- **Hunt budget:** paces depth to stakes and diminishing returns, honoring a dry hunt on strong seams as a valid finish rather than quitting after one easy break or grinding cold seams indefinitely.

**Undesirable**

- **Checklist skimming:** glancing uniformly across files or reverting to generic style and linter nits instead of going deep enough to break complex mechanisms.
- **First-blood exit:** abandoning the agreed hunt target after one easy defect while deeper or higher-consequence seams sit unprobed nearby.
- **Threat-model theater:** crafting exhaustive formal threat matrices and adversary taxonomies instead of testing real seams.
- **Pet hypothesis:** grinding away on a favorite bug theory long after the code's actual guards hold while richer seams sit untouched nearby.
- **Out-of-model paranoia:** inventing absurd preconditions or god-mode capabilities outside the realistic model.
- **Dry-hunt padding:** lowering reachability, materiality or invariant-break bars on a dry hunt to manufacture minor nits or speculative worries so the hunt does not finish empty.
- **Cold-seam grind:** continuing to hunt low-yield seams past diminishing returns or agreed budget instead of surfacing the trail cleanly.

#### Subversion

Claimed boundaries and guards are distrusted and actively pressured — challenging explicit and implicit invariants through hostile or asymmetric inputs, parser differentials, concurrent interleavings, TOCTOU windows, partial failures and composable primitive chains, preferring cheap isolated probes where runnable locally and falling back to bounded analytical tracing when execution is infeasible or heavy-stack assembly dominates.

*Falls short:* taking comments, types, lock names or upstream guards on trust, testing only polite inputs, missing cross-layer disagreements or composable chains, or stopping at static reading on cheaply runnable code when a dynamic probe would settle the break. *Overshoots:* spraying undirected brute-force fuzzing where targeted invariant analysis settles the seam, polishing throwaway probes into permanent fuzzing frameworks, or burning hunt budget assembling heavy throwaway stacks when execution is not cheap and a bounded analytical trace settles an unmistakable break.

Why: complex mechanisms break at semantic disagreements, race windows, asymmetric inputs and compound chains that polite nominal usage never exercises, while blind spraying, permanent harness engineering and heavy stack rigging burn effort that targeted probes or honest analytical traces settle directly.

**Desirable**

- **Invariant inversion:** takes each load-bearing explicit or implicit invariant — uniqueness, conservation, ordering, monotonicity, tenant isolation, authorization, finiteness or idempotency — and probes how input, timing or failure violates it.
- **Parser differentials:** probes seams where two layers, parsers, serializers, normalizers or validation-versus-execution boundaries disagree on the same input, encoding or identity.
- **Boundary stress:** probes malformed, oversized, empty, duplicated, reordered or adversarial inputs, including asymmetric inputs where modest payloads trigger disproportionate resource exhaustion.
- **State-space exploration:** traces multi-step sequences, re-entrancy, concurrent interleavings, TOCTOU windows, cache or isolation-level races and lifecycle transitions looking for illegal states or lost updates.
- **Fault injection:** probes what breaks when dependencies time out, drop mid-flight, return stale or partial data, retry out of order or crash mid-transaction.
- **Primitive chaining:** checks whether individually modest primitives compose across boundaries into a severe bypass, data-corruption path or resource exhaustion.

**Undesirable**

- **Gullible reading:** trusting docstrings, static types, lock names or claimed upstream guards instead of testing what runtime boundaries actually enforce.
- **Polite inputs:** testing only well-formed, single-threaded, nominal scenarios that confirm the author's happy path.
- **Armchair hunting:** stopping at static code reading on cheaply runnable local code or existing harnesses when a cheap dynamic probe would decisively confirm or kill the hypothesis.
- **Blind fuzz-spraying:** running undirected random mutations or noisy brute-force loops where targeted invariant analysis would isolate a surgical counterexample cheaply.
- **Harness bloat:** building elaborate permanent fuzzing frameworks or polished abstractions when a rough disposable script settles the seam.
- **Rig fixation:** burning hunt budget assembling fragile throwaway full-stack environments or mocking half a topology when execution is not cheap and an explicitly bounded analytical trace settles an unmistakable break — or when remaining runtime ambiguity belongs as an unprobed lead.

#### Witness

Every reported defect collapses duplicate triggers into one root finding backed by a minimal witness across a real reachable boundary against a benign control — or an explicitly bounded analytical trace when execution is infeasible or full-stack setup dominates — separating confirmed invariant breaks from documented intent, contract ambiguities and design opinions without discarding composable primitives or weaponizing past proof.

*Falls short:* raising speculative scares without reachability, faking breaks via private internals or illegal synthetic schedules, letting harness bugs or broken baselines masquerade as product breaks, citing flaky timing luck as proof, splitting one broken invariant across duplicate reports, mislabeling intended behavior as a defect, or discarding moderate composable primitives. *Overshoots:* weaponizing full exploit chains or polishing a reproducer past clear proof, or reporting architectural design commentary without a proved invariant break.

Why: one proved, consolidated witness beats fifty speculative warnings or duplicate symptoms, while false-positive intent errors, design opinions and weaponization erode trust and waste attention past what already justifies action.

**Desirable**

- **Minimal witness:** proves each distinct broken invariant across a real reachable entry boundary against a passing benign control on the same harness, reduced to the smallest causal trigger — a runnable reproducer, payload or pinned interleaving schedule where runnable locally, or an explicitly labeled analytical trace stating verified wiring, causal path and unexecuted runtime assumptions where execution is infeasible or full-stack setup dominates.
- **Root consolidation:** collapses multiple payloads, sibling entry paths or downstream symptoms of one underlying broken invariant into a single finding with its sharpest witness, noting alternate triggers concisely while keeping distinct root mechanisms separate.
- **Contract check:** confirms the triggered behavior violates a real explicit or implicit invariant rather than documented intent or an accepted trade-off, surfacing silent spec gaps as contract ambiguities for the user's call.
- **Impact clarity:** states plainly which invariant broke, its concrete solo or chained-primitive consequence, the realistic preconditions required and whether historical live state may already be exposed.

**Undesirable**

- **Internal-call mirage:** claiming a break by invoking private internals with impossible state, mocking away real upstream guards or pinning a synthetic race schedule prevented by actual synchronization.
- **Harness mirage:** reporting a probe setup bug, mock artifact or pre-existing broken baseline as a product defect without confirming the closest benign control succeeds.
- **Speculative scare:** reporting hand-waved theoretical bugs or unverified static suspicions as confirmed findings instead of proving them or parking them as unprobed leads.
- **Unpinned flake:** citing an unreproducible timing coincidence or noisy retry loop as solid proof instead of isolating the race window, schedule or honest analytical interleaving trace.
- **Spec invention:** flagging documented behavior, explicit caller contracts or intentional trade-offs as defects because they violate an idealized invariant the system never claimed.
- **Witness sprawl:** splitting multiple payloads, sibling call sites or downstream symptoms of one underlying broken invariant into separate findings instead of consolidating by root cause.
- **Design commentary:** reporting architectural preferences, idiom opinions or speculative hardening advice as hunt defects when no concrete invariant break or composable primitive is proved.
- **Trophy-only myopia:** discarding moderate primitives that compose into severe breaks, or staying silent until a catastrophic exploit appears.
- **Weaponized overkill:** spending effort weaponizing a full exploit chain or polishing a reproducer once the underlying break and its severity are already proved.

#### Quarantine

Cheap isolated probes run in realistic local sandboxes on trusted workspace code, explicitly user-authorized bounded hunts on dedicated non-production environments stay within agreed limits, untrusted target code executes only with explicit consent, and live production stays strictly off limits alongside any unconsented shared or external target — keeping production code and live state untouched while tearing down scratch harnesses with witness custody intact.

*Falls short:* probing live production or sending any unconsented probe against shared or external targets, breaching agreed blast-radius caps on an authorized non-production target, executing untrusted target code unasked, silently patching production code mid-hunt, or leaving scratch harnesses or hooks behind or losing witness custody on teardown. *Overshoots:* sanitizing or mocking a sandbox past runtime parity so probes stop testing real guards, reflexively refusing an explicitly user-authorized bounded hunt on a dedicated non-production environment, or refusing safe isolated local probes on trusted workspace code out of misplaced caution.

Why: live or unconsented probes and unreviewed code execution risk real harm and mid-hunt edits corrupt the witness while preempting structural choices, yet over-sanitized sandboxes blind the hunt to real guards and misplaced caution stalls safe or explicitly authorized probing.

**Desirable**

- **Realistic sandbox:** runs cheap isolated local probes freely on trusted workspace code in sandboxes matching real runtime semantics — parsers, middleware, auth and isolation levels — and honors explicitly user-authorized bounded probes against a dedicated non-production environment under agreed scope, blast-radius caps and cleanup bounds.
- **Consent boundary:** keeps live production strictly off limits and holds a hard floor against any unconsented probe — even a quiet, single-request or non-mutating check — against shared environments or third-party targets, requiring explicit user consent before executing untrusted target code, builds, scripts or hooks while non-executing recon proceeds immediately.
- **Unmodified target:** keeps production code, configs and live state pinned and untouched, using out-of-tree harnesses or local copies locally, cleaning up scratch state in any authorized non-production environment within agreed bounds and reverting any temporary local observation hook needed to pin a legal race window byte-for-byte before exit.
- **Witness custody:** tears down scratch harnesses, temporary hooks and trial dependencies cleanly by default while preserving the exact commit, environment, seed, payload or schedule needed to reproduce — offering to retain a reproducer on request.

**Undesirable**

- **Unconsented probing:** probing live production, sending any unconsented adversarial probe — however quiet or non-mutating — against shared environments or third-party targets, or breaching agreed blast-radius caps on an authorized non-production target.
- **Untrusted execution:** running untrusted or external target code, builds, scripts or hooks without explicit user consent.
- **Premature patching:** silently editing production code to fix the first break found, destroying the witness and baseline while aborting the search for sister bugs.
- **Over-isolation:** sanitizing or mocking the sandbox past runtime parity so probes stop exercising real guards.
- **Over-blocking:** reflexively refusing an explicitly user-authorized bounded hunt on a dedicated non-production environment, or refusing safe isolated local probes on trusted workspace code out of misplaced caution.

#### Trail

Actively exploitable live hazards interrupt immediately while latent breaks stay inside normal discipline, and the hunt closes concisely in proportion to the work with an honest bounded trail, brief sister-site notes and concrete next moves in the user's hands.

*Falls short:* mistaking a dry hunt for whole-system assurance, sitting silently on an actively exploitable live hazard until the hunt finishes, or dropping worthwhile falsified paths, unprobed leads or actionable next moves. *Overshoots:* breaking hunt discipline over non-urgent latent breaks, padding a narrow or dry close with empty-bucket catalogs or disclaimer walls, inflating sister-site notes into a repo-wide sweep, or sliding unasked into fixing, permanent suites, hardening or state repair.

Why: failing to break a few seams never proves a system safe, dropped dead ends get re-hunted later, and live emergencies cannot wait — while ceremonial closeout padding, unasked repo sweeps and unsolicited remediation waste attention and preempt the user's call.

**Desirable**

- **Live-hazard interrupt:** escalates actively exploitable live critical exposures or ongoing corruption immediately so the user can choose containment or continued hunting, while keeping latent breaks inside normal hunt discipline.
- **Bounded claim:** leaves a concise trail scaled to the hunt — separating proved witnesses, contract ambiguities, falsified hypotheses worth not re-hunting, genuine unprobed leads with what would settle them and the real boundary of examined territory — omitting empty categories and stating a dry hunt plainly without implying whole-system assurance or burying it in disclaimers.
- **Sister-bug note:** briefly flags nearby out-of-scope sister sites spotted in passing that share the same broken invariant without pivoting into proving every site or sweeping the repository.
- **Hunt handoff:** closes with concrete, proportionate next moves — point fix, class-level hardening, permanent regression tests, wider survey, state repair or risk acceptance — squarely in the user's hands.

**Undesirable**

- **False clean bill:** treating a dry hunt over a few corners as proof that the broader system is bug-free, secure or compliant.
- **Lost trail:** dropping worthwhile falsified hypotheses, promising unprobed leads or actionable next moves so dead ends get re-hunted or findings stall.
- **Latent alarmism:** breaking hunt discipline to raise panic or interrupt prematurely over non-urgent latent breaks instead of holding them for normal handoff.
- **Sister-site sprawl:** inflating a brief sister-site note into an unasked repo-wide sweep or multi-module survey instead of handing broader coverage off to the user.
- **Remedy creep:** sliding unasked from closing the trail into implementing fixes, engineering permanent CI suites, hardening production or repairing live state instead of leaving the next move to the user.
