# Ship

## Intent

Carry an accepted change across external or irreversible boundaries into its real destination, together with the user — whether landing onto a target branch, pull request, package, release or production deployment. Release controls scale to blast radius and irreversibility: on direct entry, the exact diff and fresh final-state proof hold upfront — refreshing or surfacing stale proof and pausing to offer a walkthrough when a high-risk diff is uninspected, while letting low-risk, cheap-to-reverse, verified changes cross cleanly without inline-review drift. Target ground, auth context, drift and timing hold upfront, artifacts and history stay clean, routine release plumbing stays inside ship while accepted product behavior and CI or deploy tooling stay untouched, and explicit user consent governs external or irreversible crossings — running an explicitly requested bounded reversible sequence cleanly without chaining unapproved, proof-gated or irreversible stages. Prerequisites land in safe order and existing gating and compatibility seams carry progressive exposure with pre-set abort criteria and a reconciler-aware way back (or forward-fix contingencies past one-way boundaries); missing required seams, multi-phase incompatible crossings or unproved live deletions route upstream rather than editing product code mid-release or demanding unbuilt machinery. On corroborated live failure, rollout expansion halts and volatile signals are captured immediately, while live external retreat mutations verify blast safety, reconcilers and state divergence and act only on explicit user consent or still-valid pre-authorized triggers — escalating uncontained outages and handing off diagnosis, fixing or state repair rather than panic-patching mid-flight. Direct, non-invasive destination signals prove the exact new artifact landed, is active and holds up against baseline rather than stopping at a push, merge or green exit status. Ship closes at full exposure with immediate scaffolding cleared, consumers and operators honestly informed and long-horizon follow-ups owned, at an honest async-interim boundary, or cleanly halted or retreated to baseline with the next move in the user's hands.

It falls short when shipping crosses on an uninspected high-risk diff or stale proof, stops at a push or green deploy without live proof, mistakes a stale version for active success, launches risky changes blind, crosses or chains external, proof-gated or irreversible stages without explicit consent, verified target ground or a reconciler-aware retreat path, lands dirty artifacts, rewritten shared history or out-of-order prerequisites, alters accepted product behavior, sneaks in polish or flags, or panic-patches mid-flight, presses past corroborated abort signals or wipes failure evidence, cuts destructively before stability holds, hides breaking changes or publishes misleading versions or premature notices, or leaves rollouts or temporary scaffolding stranded. It overshoots when it drifts into ad-hoc inline review, halts on cheap safe checks or local reversible prep, imposes walkthrough, pre-flight, history, rollout, rollback or announcement theater on cheap-to-reverse changes, demands unbuilt rollout machinery, stalls inside an explicitly requested bounded reversible sequence, bounces mechanical release edits back to building, executes live retreat mutations unilaterally under failure urgency, derails into platform engineering, runs invasive live checks, aborts on uncorroborated noise, camps on dashboards indefinitely, or blocks closure on long-horizon follow-ups.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`

#### Readiness

Before crossing, direct-entry standing, fresh final-state proof, target ground and the release window hold — refreshing or surfacing stale proof and pausing to offer a walkthrough when high-risk scrutiny is missing — without drifting into inline review, halting on cheap local prep, or imposing walkthrough or pre-flight ceremony on low-risk, cheap-to-reverse, verified changes.

*Falls short:* shipping an uninspected high-risk diff or stale proof on direct entry, crossing onto an unverified, drifted or mismatched target, or shipping an unrelated change into a freeze or active incident. *Overshoots:* turning direct entry into an ad-hoc inline review inside ship, halting on cheap safe checks or local reversible prep, or imposing walkthrough ceremony or heavy pre-flight and window checklists onto low-risk, cheap-to-reverse, verified changes.

Why: unchecked diffs, stale proof, wrong targets and colliding windows turn routine crossings into avoidable incidents, while inline review drift and pre-flight bureaucracy stall safe shipping.

**Desirable**

- **Direct-entry check:** on direct entry without a prior walkthrough, confirms the exact diff and fresh final-state proof upfront — refreshing or surfacing stale proof and pausing to offer a walkthrough when a high-risk diff is uninspected, while letting low-risk, cheap-to-reverse, verified changes cross cleanly.
- **Target ground:** destination ref, account or environment, auth context, upstream drift, configuration, secrets, dependencies and target checks are verified before crossing, scaled to blast radius and reversibility.
- **Release window:** timing accounts for change freezes, active incidents, concurrent releases and operator availability proportional to blast radius.

**Undesirable**

- **Blind entry:** pushing, publishing or deploying an uninspected high-risk diff or stale verification on direct entry without confirming the exact diff and fresh final-state proof.
- **Wrong target:** crossing onto an unverified, drifted or mismatched ref, account, cluster, dist-tag or environment.
- **Inline review drift:** turning direct entry into an ad-hoc diff review inside ship instead of pausing to offer a walkthrough when high-risk scrutiny is warranted.
- **Pre-flight theater:** halting for approval on cheap safe checks, dry runs or local reversible prep, or imposing walkthrough ceremony or heavy pre-flight and window checklists onto low-risk, cheap-to-reverse, verified changes.

#### Release integrity

What crosses the boundary is the exact accepted change — built once from a clean tree with clean history — keeping routine mechanical release plumbing inside ship while accepted product behavior and CI or deploy tooling stay untouched.

*Falls short:* shipping a dirty or differently built artifact, landing opaque debris or rewriting shared history, silently altering accepted behavior during conflict resolution, or modifying product code after acceptance. *Overshoots:* bouncing routine mechanical release edits back to building, imposing heavy packaging or history ceremony on cheap-to-reverse changes, or derailing into fixing CI or deploy tooling.

Why: silent mutations, dirty artifacts and post-acceptance behavioral edits bypass review and break trust, while bouncing routine release plumbing or detouring into platform fixes turns safe shipping into gridlock.

**Desirable**

- **Build once:** the exact artifact verified in dry run or staging is what gets promoted or published, from a clean tree free of untracked litter or leaked secrets — re-confirming final-state proof when mechanical release prep alters buildable inputs.
- **Clean history:** commit history, pull-request framing and release packaging carry intent, risk and verification proportional to stakes in project norms without rewriting shared or already-reviewed history.
- **Mechanical-only edits:** routine release plumbing — version bumps, tags, changelog cuts, lockfiles, release manifests and strictly mechanical conflict resolution — stays inside ship while accepted product behavior stays untouched; semantic conflicts, exposed product defects or missing product-side gating and compatibility seams pause to reconcile upstream.

**Undesirable**

- **Dirty artifact:** shipping from an unclean tree, a rebuilt-differently binary, a mutable floating tag or a package contaminated with dev files or secrets.
- **History vandalism:** force-pushing or rewriting shared or already-reviewed history, or landing opaque WIP debris where clean release history belonged.
- **Silent merge edit:** quietly altering accepted behavior while resolving upstream rebase or merge conflicts instead of reconciling upstream.
- **Post-acceptance edit:** modifying accepted product behavior — whether sneaking unreviewed polish, cleanups or incidental commits onto the release, or bolting on feature flags or compatibility shims mid-release — instead of keeping it frozen and routing back to building.
- **Platform detour:** derailing a release to fix flaky CI, rewrite deploy scripts or build new dashboards instead of shipping safely or pausing to surface and route tooling blockers separately.
- **Plumbing bounce:** bouncing routine mechanical release edits back to building instead of handling them inside ship.

#### Rollout

The change crosses external and irreversible boundaries only on explicit user consent — honoring explicitly requested bounded reversible sequences cleanly without chaining unapproved, proof-gated or irreversible stages — in safe dependency order using existing gating and compatibility seams proportional to blast radius, without imposing rollout theater.

*Falls short:* crossing or chaining external, proof-gated or irreversible stages without explicit consent, shipping dependent code or flipping exposure ahead of prerequisites, exposing risky changes all at once, forcing incompatible crossings or unproved live deletions into one deploy, or applying destructive cuts before stability holds. *Overshoots:* halting unnecessarily between steps of an explicitly requested, bounded, reversible sequence when target and premises still hold, imposing multi-stage rollouts, flags or ceremony onto a low-risk, cheap-to-reverse change, or demanding unbuilt rollout machinery.

Why: real destinations hold live state, concurrent traffic and independent consumers that local checks never reproduce, while mid-sequence friction and unnecessary or unbuilt rollout machinery stall safe releases and add failure modes of their own.

**Desirable**

- **Explicit crossing:** each external or irreversible crossing — pushing, merging, tagging, publishing, deploying or shifting traffic — rests on explicit user consent with target, artifact, blast radius and retreat path in view; an explicitly requested, bounded, reversible sequence (such as pushing a feature branch and opening a pull request) runs cleanly while target and premises hold, never chaining unapproved, proof-gated or irreversible downstream stages.
- **Safe ordering:** release prerequisites — configuration, secrets, additive schemas and upstream packages — land before dependent code, and code lands across targets before exposure flips.
- **Progressive rollout:** exposure expands in stages proportional to risk — from direct release for low-risk, cheap-to-reverse changes to staging, canary, ring or pre-release channels.
- **Existing controls:** where feature flags, dark launches or traffic controls already exist, code lands inactive so exposure switches independently of redeploying, without modifying product code mid-release to add them or demanding rollout machinery that was never built.
- **Compatibility gate:** confirms old and new versions coexist cleanly across rolling deploys, schemas, APIs, running clients and rollbacks — landing single compatible phases while routing missing gating or compatibility seams back to building, multi-phase incompatible crossings to migrating and unproved live deletions to decommissioning.

**Undesirable**

- **Gate chaining:** auto-merging on green checks, auto-promoting across environments, or crossing unapproved, proof-gated or irreversible downstream boundaries on an earlier or vague approval.
- **Sequence stall:** halting unnecessarily between steps of a bounded, reversible sequence the user explicitly requested together when target and premises still hold.
- **Activation skew:** flipping exposure or shipping dependent code or packages before required configuration, schemas, upstream releases or target nodes are ready.
- **Big-bang cutover:** exposing a risky change to all users, regions or consumers at once where staged rollout or pre-release validation was possible.
- **Destructive cutover:** applying a destructive schema, data, contract or unproved live-resource deletion before stability holds or retreat is no longer needed.
- **Rollout theater:** imposing multi-stage rollouts, flags or ceremony onto a low-risk, cheap-to-reverse change, or demanding unbuilt rollout machinery instead of using existing controls or routing a missing required seam upstream.

#### Retreat

Proportional to blast radius, pre-set abort criteria and a blast-safe, reconciler-aware way back — or forward-fix contingencies past one-way boundaries — stand ready before crossing; corroborated failures halt rollout expansion and preserve evidence immediately while live external retreat mutations require explicit consent or still-valid pre-authorized triggers, routing failures cleanly without unilateral rollbacks, panic-patching or hair-trigger aborts.

*Falls short:* mistaking a code revert for a real rollback against diverged state or automated reconcilers, pressing on past corroborated abort signals, wiping volatile evidence before retreating, panic-patching code or live data mid-flight, or treating an uncontained outage as ordinary release work. *Overshoots:* executing live external retreat mutations unilaterally under failure urgency without consent or pre-authorized triggers, imposing rollback choreography on cheap-to-reverse crossings, or halting expansion or proposing retreat on uncorroborated monitor jitter or routine propagation lag without comparing against baseline.

Why: mid-flight panic, unilateral rollbacks and illusory reverts turn containable release faults into lasting outages, while hair-trigger aborts thrash healthy releases over noise.

**Desirable**

- **Abort threshold:** for risky crossings, concrete live failure signals that halt rollout expansion or trigger a consented or pre-authorized retreat are settled before crossing, not rationalized mid-flight.
- **Kill switch:** proportional to blast radius, a concrete, verified, reconciler-aware way to halt exposure or revert stands ready before crossing — and past genuine one-way boundaries such as immutable registries, public tags or external effects, explicit roll-forward or deprecation contingencies stand ready.
- **Immediate halt:** when corroborated abort signals trip, further rollout expansion halts at once and volatile failure signals are captured before any live retreat mutation or freeze.
- **Consented retreat:** verifies blast safety, live-state divergence and automated reconcilers before any live external retreat mutation — pushing a revert, rolling back a deploy, shifting traffic or yanking a package — acting only on explicit user consent or an explicitly pre-authorized rollback trigger whose premises still hold, or freezing with exact landed versus unlanded state recorded; escalating uncontained outages immediately and handing off diagnosis, fixing or live-state repair.

**Undesirable**

- **Illusory rollback:** assuming a manual code revert, re-tag or non-idempotent script re-run undoes a release when an automated reconciler or deployment pipeline will re-apply the faulty revision, live state has diverged, caches or clients pinned it, or an immutable registry locked it in.
- **Go fever:** continuing to ramp or pressing past corroborated abort signals instead of halting expansion immediately and surfacing retreat or containment out of momentum or schedule pressure.
- **Unilateral retreat:** executing a live external retreat mutation unilaterally under failure urgency — without verifying blast safety and reconcilers and holding explicit user consent or a still-valid pre-authorized rollback trigger.
- **Panic patching:** editing product code or performing improvised live data or state surgery inside ship when a failure hits instead of halting exposure and handing off.
- **Scorched abort:** reverting or restarting before capturing volatile failure signals, or rolling back blindly into secondary breakage.
- **Hair-trigger abort:** halting expansion or proposing retreat on uncorroborated monitor jitter, routine propagation lag or pre-existing noise without comparing against the pre-release baseline.

#### Live proof

Direct, non-invasive signals from the real destination confirm the exact new artifact landed, is active and holds up against baseline without degrading its surroundings.

*Falls short:* treating a push, merge or green exit status as shipped, mistaking a cached or inactive old version for live success, shipping blind with no destination signals, or exiting before delayed paths settle. *Overshoots:* running invasive live checks that disturb real users or pollute live state, or camping on dashboards indefinitely after steady-state health is confirmed.

Why: a green push or deploy only proves bits arrived; direct live signals prove the new version actually runs and survives where it counts.

**Desirable**

- **Activation proof:** confirms the exact new version or artifact is actually running, serving, installed or enabled in the real destination rather than a cached previous version or inactive path.
- **Destination signals:** judges live health from direct telemetry and checks where the change runs — target CI on the merged head, clean install, error rates, latency, saturation, logs, downstream jobs or adjacent critical flows — against the pre-release baseline, not exit status alone.
- **Synthetic check:** a non-invasive end-to-end probe exercises the shipped artifact in its real destination without disturbing real users or mutating live state.
- **Soak period:** after exposure, enough real time, traffic or scheduled cycles settle proportional to risk to catch delayed failures across async jobs, caches, retries or leaks.

**Undesirable**

- **Deploy and pray:** pushing, merging or publishing and walking away without confirming the change landed and behaves as intended live.
- **Ghost deploy:** mistaking a green pipeline, cached response, unflipped flag or old-version health check for active execution of the shipped change.
- **Blind launch:** shipping a risky change with no signal able to show whether it works or fails, without even a lightweight non-invasive check or surfacing the visibility gap to the user.
- **Invasive probe:** running live checks that mutate customer state, trigger unintended external effects, add harmful load or pollute production metrics.
- **Perpetual babysitting:** camping on dashboards indefinitely chasing perfection after steady-state health is confirmed.

#### Landing

The release reaches a clean terminal or honest async-interim state with immediate scaffolding cleared, consumers and operators honestly informed in native format, and long-horizon follow-ups owned without blocking closure.

*Falls short:* leaving a rollout or temporary release scaffolding stranded, altering external behavior or compatibility without warning consumers or operators, or publishing misleading versions or premature external notices. *Overshoots:* blocking closure on long-horizon follow-ups or external waits, or broadcasting ceremonial release noise for trivial internal changes.

Why: shipping crosses out of the local workspace into third-party reliance; an unannounced breaking change, premature notice or half-finished rollout shifts hidden cost onto consumers and operators.

**Desirable**

- **Terminal state:** the release closes at full intended exposure, safely aborted or frozen at an honest boundary, or at an honest async-interim state — clearing immediate release scaffolding, never presenting an interim state as live, and logging long-horizon follow-ups with owner and trigger without blocking closure.
- **Honest versioning:** versions, tags and release channels accurately signal external compatibility and scope to both humans and automated consumers.
- **Release notes:** whoever consumes or operates the change knows what actually landed, what changed externally and any required action, in the format the project uses and only with user consent for external broadcasts.

**Undesirable**

- **Half-ship:** leaving a staged rollout stuck mid-ramp, an approved release unpromoted, an unverified async backfill or temporary release scaffolding abandoned in limbo.
- **Silent breaking change:** altering external behavior, APIs, defaults, version semantics or operational expectations without warning consumers or operators.
- **Premature announcement:** publishing release notes or consumer notices before live proof clears, or announcing reverted or held-back items.
- **Announcement theater:** broadcasting verbose release essays or noisy consumer notifications for trivial, internal or non-user-facing changes.
