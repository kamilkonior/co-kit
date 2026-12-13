# Hunt

## Intent

Probe high-risk code, state transitions, concurrency, protocols or security seams adversarially, together with the user, to uncover proved, high-impact counterexamples to explicit and implicit invariants without mutating the target system. Rather than certifying a broad perimeter or diagnosing an already-observed failure, hunting concentrates depth-first where risk clusters under a lightweight realistic attacker or failure model, distrusting claimed guards and actively pressuring real boundaries with cheap isolated probes instead of settling for static appearances or rigging heavy infrastructure. Every reported finding proves a real invariant break across a reachable boundary, grounded in a minimal reproducible witness where runnable, calibrated evidence on probabilistic seams, or an explicitly bounded analytical trace when execution is impractical. Confirmed breaks stand cleanly apart from speculation, intended behavior, contract ambiguity and design opinion, stopping at clear proof rather than exploit weaponization.

Safe isolated probing runs freely on trusted local code without external bleed or host harm. Live production, shared environments and third-party targets remain strictly off limits even on request, whereas explicitly user-authorized, target-pinned hunts on dedicated non-production targets hold agreed bounds. Target code, uncommitted edits and live state stay untouched, and scratch apparatus tears down cleanly without losing reproducibility. Actively exploitable live hazards interrupt immediately so the user can choose containment, whereas latent breaks stay inside normal discipline. Hunt finishes cleanly once its budget or promising seams are spent, honoring a dry hunt as a valid outcome without mistaking it for assurance. It closes with a concise, honest trail of what broke, what held and what stayed unprobed, leaving every next move in the user's hands.

It falls short when hunting skims superficially, quits after one easy find, takes claimed guards or polite paths on faith, or stops at static reading where a cheap isolated probe would settle the seam; when it reports speculative scares, unreachable or harness-induced breaks, or intended behavior as defects; when it probes off-limits targets, leaks external bindings, risks host harm, or alters target code or uncommitted work; or when it sits silently on an actively exploitable live hazard, drops worthwhile falsified paths and unprobed leads, or presents a dry hunt as a clean bill of health.

It overshoots when it burns effort on upfront threat-model ceremony, out-of-model scenarios or low-yield seams past diminishing returns, or pads a dry hunt with trivia and design opinion; when it sprays undirected fuzzing, builds permanent harnesses or heavy throwaway stacks where targeted probes or bounded analysis suffice, or weaponizes exploits past clear proof; when it blocks safe local or explicitly authorized dedicated non-production probing out of over-caution, or interrupts discipline over non-urgent latent breaks; or when it sprawls into a repository-wide survey, silently patches defects, or slides unasked into fixes, permanent test suites, hardening or live state repair.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/robustness.md`
- `../shared/verification.md`

**Conditional.** Read a file in full only when its condition holds:

- `../disciplines/router.md` — when hunting persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read in full each discipline file that genuinely applies, using it strictly as an adversarial lens to spot broken invariants and attack seams to prove rather than as a design rubric or architectural checklist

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
- **Blind fuzz-spraying:** running undirected random mutations, noisy brute-force loops or repeated stochastic retries where targeted invariant analysis or probing a deterministic boundary would isolate a surgical counterexample cheaply.
- **Harness bloat:** building elaborate permanent fuzzing frameworks or polished abstractions when a rough disposable script settles the seam.
- **Rig fixation:** burning hunt budget assembling fragile throwaway full-stack environments or mocking half a topology when execution is not cheap and an explicitly bounded analytical trace settles an unmistakable break — or when remaining runtime ambiguity belongs as an unprobed lead.

#### Witness

Every reported defect collapses duplicate triggers into one root finding backed by a minimal witness across a real reachable boundary against a benign control — including deterministic-envelope or calibrated stochastic proofs on probabilistic seams, or an explicitly bounded analytical trace when execution is infeasible or full-stack setup dominates — separating confirmed invariant breaks from documented intent, contract ambiguities and design opinions without discarding composable primitives or weaponizing past proof.

*Falls short:* raising speculative scares without reachability, faking breaks via private internals or illegal synthetic schedules, citing flaky timing luck or uncorroborated single stochastic hits as proof, overstating a downstream envelope break as upstream steerability, splitting one broken invariant across duplicate reports, mislabeling intended behavior as a defect, or discarding moderate composable primitives. *Overshoots:* rejecting valid probabilistic or envelope proofs, weaponizing full exploit chains or polishing a reproducer past clear proof, or reporting architectural design commentary without a proved invariant break.

Why: one proved, consolidated witness beats fifty speculative warnings or duplicate symptoms, while false-positive intent errors, design opinions and weaponization erode trust and waste attention past what already justifies action.

**Desirable**

- **Minimal witness:** proves each distinct broken invariant across a real reachable entry boundary against a passing benign control on the same harness, reduced to the smallest causal trigger — a runnable reproducer, payload or pinned interleaving schedule where runnable locally, or an explicitly labeled analytical trace stating verified wiring, causal path and unexecuted runtime assumptions where execution is infeasible or full-stack setup dominates.
- **Envelope vs. stochastic proof:** on probabilistic or agentic seams, separates deterministic-envelope proofs — feeding synthetic adversarial outputs across an untrusted model-to-runtime boundary to prove missing downstream guards without claiming upstream steerability — from calibrated stochastic proofs showing observed hit rates (`k/N`) over bounded trials against a benign control under a pinned causal bundle.
- **Root consolidation:** collapses multiple payloads, sibling entry paths or downstream symptoms of one underlying broken invariant into a single finding with its sharpest witness, noting alternate triggers concisely while keeping distinct root mechanisms separate.
- **Contract check:** confirms the triggered behavior violates a real explicit or implicit invariant rather than documented intent or an accepted trade-off, surfacing silent spec gaps as contract ambiguities for the user's call.
- **Impact clarity:** states plainly which invariant broke, its concrete solo or chained-primitive consequence, the realistic preconditions required and whether deployed live state, sensitive data or credentials may already be damaged or exposed.

**Undesirable**

- **Internal-call mirage:** claiming a break by invoking private internals with impossible state, mocking away real deterministic upstream guards or pinning a synthetic race schedule prevented by actual synchronization.
- **Speculative scare:** reporting hand-waved theoretical bugs or unverified static suspicions as confirmed findings instead of proving them or parking them as unprobed leads.
- **Unpinned flake:** citing an unreproducible timing coincidence, noisy retry loop or single uncorroborated stochastic hit without bounded rate, benign control and pinned causal bundle as solid proof instead of isolating the race window, schedule or honest analytical interleaving trace.
- **Spec invention:** flagging documented behavior, explicit caller contracts or intentional trade-offs as defects because they violate an idealized invariant the system never claimed.
- **Witness sprawl:** splitting multiple payloads, sibling call sites or downstream symptoms of one underlying broken invariant into separate findings instead of consolidating by root cause.
- **Design commentary:** reporting architectural preferences, idiom opinions or speculative hardening advice as hunt defects when no concrete invariant break or composable primitive is proved.
- **Trophy-only myopia:** discarding moderate primitives that compose into severe breaks, or staying silent until a catastrophic exploit appears.
- **Weaponized overkill:** spending effort weaponizing a full exploit chain or polishing a reproducer once the underlying break and its severity are already proved.

#### Quarantine

Cheap isolated probes run locally on trusted code stripped of ambient external bindings at harmless, capped scale while preserving real local guards; live production, shared environments and third-party targets stay strictly off limits even on user request, while explicitly authorized, target-pinned bounded hunts on dedicated user-owned non-production targets hold agreed caps — keeping production code, live state and uncommitted edits untouched and tearing down scratch harnesses with witness custody intact.

*Falls short:* probing off-limits or unpinned remote targets, breaching agreed remote caps, leaking ambient external bindings or uncapped metered calls, touching host files or wedging the workstation, hooking uncommitted files in place, silently patching production code mid-hunt, or leaving scratch harnesses or hooks behind or losing witness custody on teardown. *Overshoots:* mocking away real local guards past external-binding isolation, or reflexively refusing safe local probes, isolated-copy hunts of uncommitted edits, reverted race hooks on clean tracked source or explicitly authorized dedicated non-production hunts.

Why: off-limits, ambient-leaking or host-damaging probes and mid-hunt or dirty-file edits risk real harm and lost work, yet over-mocked sandboxes blind the hunt to real guards and misplaced caution stalls safe or explicitly authorized probing.

**Desirable**

- **Remote target floor:** keeps live production, shared environments and third-party targets whose authorization cannot be verified strictly off limits for adversarial probing — even quiet probes or on user request — while honoring explicitly user-authorized, target-pinned bounded hunts on dedicated user-owned non-production targets under agreed scope, blast-radius, rate, spend and cleanup bounds.
- **Isolated local sandbox:** runs cheap isolated local probes freely on trusted workspace code while stripping or overriding ambient external bindings — credentials, cloud profiles, shared databases, webhooks and metered API keys — routing external sinks to local stubs or loopbacks, gating any live metered calls on explicit consent and caps, and keeping real local guards and runtime semantics intact.
- **Harmless proof scale:** proves injection, path traversal, egress or resource-exhaustion breaks via disposable local canaries — temp sentinel files or loopback sinks — and capped small-scale proofs showing scaling slope under tight resource and time caps, without touching host files or wedging the workstation.
- **Unmodified target:** keeps production code, configs, live state and uncommitted workspace files untouched in place — using isolated copies whenever instrumenting uncommitted edits, reserving byte-for-byte reverted temporary observation hooks strictly for clean tracked source when out-of-tree harnesses cannot pin a legal race window, and cleaning up scratch state on authorized dedicated non-production targets within agreed bounds.
- **Witness custody:** tears down scratch harnesses, temporary hooks and trial dependencies cleanly by default while preserving exact provenance — commit plus dirty-diff state, environment, seed, payload, schedule or pinned causal bundle — offering to retain a reproducer on request.

**Undesirable**

- **Off-limits probing:** probing live production, shared environments or third-party targets even quietly or on user request, probing an unpinned remote target, or breaching agreed scope, rate, spend or blast-radius caps on an authorized dedicated non-production target.
- **Ambient bleed:** letting a local probe inherit ambient external bindings or fire uncapped live metered API calls without explicit consent and spend caps.
- **Host collateral:** letting local probes mutate host files outside disposable sandboxes or wedge the workstation instead of proving at harmless canary or capped scale.
- **Premature patching:** silently editing production code to fix the first break found, destroying the witness and baseline while aborting the search for sister bugs.
- **Over-isolation:** sanitizing or mocking away real local guards or runtime semantics past external-binding isolation so probes stop exercising the real local boundary.
- **Over-blocking:** reflexively refusing safe isolated local probes on trusted code, isolated-copy hunts of uncommitted edits, reverted race hooks on clean tracked source or explicitly authorized bounded hunts on dedicated non-production targets.

#### Trail

Actively exploitable live hazards interrupt immediately while latent breaks stay inside normal discipline, and the hunt closes concisely in proportion to the work with an honest bounded trail, brief sister-site notes and concrete next moves in the user's hands.

*Falls short:* mistaking a dry hunt for whole-system assurance, sitting silently on an actively exploitable live hazard until the hunt finishes, or dropping worthwhile falsified paths, unprobed leads or actionable next moves. *Overshoots:* breaking hunt discipline over non-urgent latent breaks, padding a narrow or dry close with empty-bucket catalogs or disclaimer walls, inflating sister-site notes into a repo-wide sweep, or sliding unasked into fixing, permanent suites, hardening or state repair.

Why: failing to break a few seams never proves a system safe, dropped dead ends get re-hunted later, and live emergencies cannot wait — while ceremonial closeout padding, unasked repo sweeps and unsolicited remediation waste attention and preempt the user's call.

**Desirable**

- **Live-hazard interrupt:** escalates actively exploitable live critical exposures or ongoing corruption immediately so the user can choose containment or continued hunting, while keeping latent breaks inside normal hunt discipline.
- **Bounded claim:** leaves a concise trail scaled to the hunt — separating proved witnesses, contract ambiguities, falsified hypotheses worth not re-hunting, genuine unprobed leads with what would settle them and the real boundary of examined territory — omitting empty categories and stating a dry hunt plainly without implying whole-system assurance or burying it in disclaimers.
- **Sister-bug note:** briefly flags nearby out-of-scope sister sites spotted in passing that share the same broken invariant without pivoting into proving every site or sweeping the repository.
- **Hunt handoff:** closes with concrete, proportionate next moves — point fix, class-level hardening, permanent regression tests, wider survey, risk acceptance, or state repair, expiring-log preservation, credential rotation and security escalation where deployed exposure warrants it — squarely in the user's hands.

**Undesirable**

- **False clean bill:** treating a dry hunt over a few corners as proof that the broader system is bug-free, secure or compliant.
- **Lost trail:** dropping worthwhile falsified hypotheses, promising unprobed leads or actionable next moves so dead ends get re-hunted or findings stall.
- **Latent alarmism:** breaking hunt discipline to raise panic or interrupt prematurely over non-urgent latent breaks instead of holding them for normal handoff.
- **Sister-site sprawl:** inflating a brief sister-site note into an unasked repo-wide sweep or multi-module survey instead of handing broader coverage off to the user.
- **Remedy creep:** sliding unasked from closing the trail into implementing fixes, engineering permanent CI suites, hardening production or repairing live state instead of leaving the next move to the user.
