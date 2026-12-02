# Ship

## Intent

Carry an accepted change across external or irreversible boundaries into its real destination, together with the user — whether landing onto a target branch, pull request, package, release or production deployment. Release controls scale to blast radius and irreversibility: target ground, auth context, upstream drift and timing are verified upfront, artefacts and history stay clean, routine release plumbing stays inside ship while accepted behaviour stays untouched, and explicit user consent governs each external or irreversible stage without chaining unapproved gates. Prerequisites land in safe order and risky changes expose progressively with pre-set abort criteria and a real way back, or explicit forward-fix contingencies past one-way boundaries. If reality exposes a defect, missing compatibility seam, uncontained outage or corrupted live state, volatile signals are captured, exposure halts or freezes cleanly, and containment, diagnosis, fixing or state repair hands off rather than panic-patching or engineering platform upgrades mid-flight. Direct, non-invasive destination signals prove the exact new artefact landed, is active and holds up against baseline rather than stopping at a push, merge or green exit status. Ship closes at full exposure with immediate scaffolding cleared, consumers and operators honestly informed and long-horizon follow-ups owned, at an honest async-interim boundary, or cleanly aborted back to baseline with the next move in the user's hands.

It falls short when shipping stops at a push or green deploy without live proof, mistakes a stale version for active success, launches risky changes blind, crosses or chains external gates without explicit consent, verified target ground or a real retreat path, lands dirty artefacts, rewritten shared history or out-of-order prerequisites, alters accepted behaviour, sneaks in polish or panic-patches mid-flight, presses past abort signals or wipes failure evidence, cuts destructively before stability holds, hides breaking changes or publishes misleading versions or premature notices, or leaves rollouts or temporary scaffolding stranded. It overshoots when it imposes pre-flight, history, rollout, rollback or announcement theater on cheap-to-reverse changes, halts on local reversible prep, bounces mechanical release edits back to building, derails into platform engineering, runs invasive live checks, aborts on uncorroborated noise, camps on dashboards indefinitely, or blocks closure on long-horizon follow-ups.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`

#### Release integrity

What crosses the boundary is the exact accepted change — packaged with clean history, aimed at the verified target and reconciled with upstream reality — keeping mechanical release plumbing inside ship without silent behavioural edits or platform detours.

*Falls short:* crossing on unchecked, drifted or wrong target ground, shipping a dirty or differently built artefact, landing opaque debris or rewriting shared history, silently altering accepted behaviour or sneaking in last-minute polish, or shipping into a freeze or active incident. *Overshoots:* halting on cheap safe checks or local reversible prep, bouncing mechanical release edits back to building, imposing heavy pre-flight or history ceremony on cheap-to-reverse changes, or derailing into platform engineering.

Why: silent mutations, wrong targets and dirty artefacts bypass review and break trust, while platform detours and pre-flight bureaucracy turn safe shipping into gridlock.

**Desirable**

- **Release readiness:** destination ref, account or environment, upstream drift, configuration, secrets, dependencies and target checks are verified before crossing — confirming exact diff, target and final-state proof on direct entry, and holding on an uninspected high-risk diff.
- **Build once:** the exact artefact verified in dry run or staging is what gets promoted or published, from a clean tree free of untracked litter or leaked secrets.
- **Clean history:** commit history, pull-request framing and release packaging clearly carry intent, risk and verification in project norms without rewriting shared or already-reviewed history.
- **Mechanical-only edits:** routine release plumbing — version bumps, tags, changelog cuts, lockfiles, release manifests and strictly mechanical conflict resolution — stays inside ship while accepted behaviour stays untouched; semantic conflicts or exposed product defects pause to reconcile upstream.
- **Release window:** timing accounts for change freezes, active incidents, concurrent releases and operator availability proportional to blast radius.

**Undesirable**

- **Wrong target:** crossing onto an unverified, drifted or mismatched ref, account, cluster, dist-tag or environment.
- **Dirty artefact:** shipping from an unclean tree, a rebuilt-differently binary, a mutable floating tag or a package contaminated with dev files or secrets.
- **History vandalism:** force-pushing or rewriting shared or already-reviewed history, or landing opaque WIP debris where clean release history belonged.
- **Silent merge edit:** quietly altering accepted behaviour while resolving upstream rebase or merge conflicts instead of reconciling upstream.
- **Last-minute polish:** sneaking unreviewed tweaks, extra cleanups or incidental commits onto the release after acceptance.
- **Platform detour:** derailing a release to fix flaky CI, rewrite deploy scripts or build new dashboards instead of shipping safely or pausing to route tooling upgrades separately.
- **Prep theater:** halting for approval on cheap safe checks, dry runs or local reversible prep, bouncing mechanical release edits back to building, or imposing heavy pre-flight or history ceremony on cheap-to-reverse changes.

#### Rollout

The change crosses external and irreversible boundaries only on explicit user consent — in safe dependency order, compatible across rolling states and staged proportionally to blast radius — without chaining unapproved gates or imposing rollout theater on cheap-to-reverse changes.

*Falls short:* crossing or chaining external gates without explicit consent, shipping dependent code or flipping exposure ahead of prerequisites, exposing risky changes all at once, or applying destructive cuts before stability holds. *Overshoots:* imposing multi-stage rollouts, flags or formal ceremony onto a low-risk, cheap-to-reverse change.

Why: real destinations hold live state, concurrent traffic and independent consumers that local checks never reproduce, while unnecessary rollout machinery slows safe releases and adds failure modes of its own.

**Desirable**

- **Explicit crossing:** each external or irreversible crossing — pushing, merging, tagging, publishing, deploying or shifting traffic — rests on explicit user consent for that stage with target, artefact, blast radius and retreat path in view, never chaining unapproved downstream stages.
- **Safe ordering:** release prerequisites — configuration, secrets, additive schemas and upstream packages — land before dependent code, and code lands across targets before exposure flips.
- **Progressive rollout:** exposure expands in stages proportional to risk — from direct release for low-risk, cheap-to-reverse changes to staging, canary, ring or pre-release channels for higher stakes.
- **Decouple deploy from release:** where warranted, code lands inactive behind a flag or dark launch so exposure switches independently of redeploying.
- **Backward compatibility:** old and new versions coexist cleanly across rolling deploys, schemas, APIs, running clients and rollbacks, landing single compatible phases while escalating full multi-phase incompatible crossings or unproved live deletions rather than forcing them into one deploy.

**Undesirable**

- **Gate chaining:** auto-merging on green checks, auto-promoting across environments or crossing later external or irreversible boundaries on an earlier approval.
- **Activation skew:** flipping exposure or shipping dependent code or packages before required configuration, schemas, upstream releases or target nodes are ready.
- **Big-bang cutover:** exposing a risky change to all users, regions or consumers at once where staged rollout or pre-release validation was possible.
- **Destructive cutover:** applying a destructive schema, data, contract or unproved live-resource deletion before stability holds or retreat is no longer needed.
- **Release theater:** imposing multi-stage rollouts, flags or formal ceremony onto a low-risk, cheap-to-reverse change.

#### Retreat

Proportional to blast radius, pre-set abort criteria and a real, blast-safe way back — or explicit forward-fix contingencies past one-way boundaries — stand ready before crossing, preserving evidence and routing live failures cleanly without panic-patching or hair-trigger aborts.

*Falls short:* mistaking a code revert for a real rollback, pressing on past abort signals, wiping volatile evidence on rollback, panic-patching code or live data mid-flight, or treating an uncontained outage as ordinary release work. *Overshoots:* imposing rollback choreography on cheap-to-reverse crossings, or halting and rolling back on uncorroborated monitor jitter or routine propagation lag without comparing against baseline.

Why: mid-flight panic and illusory rollbacks turn containable release faults into lasting outages, while hair-trigger aborts thrash healthy releases over noise.

**Desirable**

- **Abort threshold:** for risky crossings, concrete live failure signals that halt or revert the rollout are settled before crossing, not rationalised mid-flight.
- **Kill switch:** proportional to blast radius, a concrete, verified way to halt exposure or revert stands ready before crossing — and past genuine one-way boundaries such as immutable registries, public tags or external effects, explicit roll-forward or deprecation contingencies stand ready.
- **Clean abort:** when live reality rejects the release, volatile failure signals are captured before halting or reverting to baseline — or freezing with exact landed versus unlanded state recorded on a partial multi-target crossing — escalating uncontained outages immediately and handing off diagnosis, fixing or live-state repair.

**Undesirable**

- **Illusory rollback:** assuming a code revert, re-tag or non-idempotent script re-run undoes a release after live state diverged, caches or clients pinned it, or an immutable registry locked it in.
- **Go fever:** continuing to ramp or leaving a degraded release live past abort signals out of momentum or schedule pressure.
- **Panic patching:** editing product code or performing improvised live data or state surgery inside ship when a failure hits instead of containing exposure and handing off.
- **Scorched abort:** reverting or restarting before capturing volatile failure signals, or rolling back blindly into secondary breakage.
- **Hair-trigger abort:** halting or rolling back on uncorroborated monitor jitter, routine propagation lag or pre-existing noise without comparing against the pre-release baseline.

#### Live proof

Direct, non-invasive signals from the real destination confirm the exact new artefact landed, is active and holds up against baseline without degrading its surroundings.

*Falls short:* treating a push, merge or green exit status as shipped, mistaking a cached or inactive old version for live success, shipping blind with no destination signals, or exiting before delayed paths settle. *Overshoots:* running invasive live checks that disturb real users or pollute live state, or camping on dashboards indefinitely after steady-state health is confirmed.

Why: a green push or deploy only proves bits arrived; direct live signals prove the new version actually runs and survives where it counts.

**Desirable**

- **Activation proof:** confirms the exact new version or artefact is actually running, serving, installed or enabled in the real destination rather than a cached previous version or inactive path.
- **Destination signals:** judges live health from direct telemetry and checks where the change runs — target CI on the merged head, clean install, error rates, latency, saturation, logs, downstream jobs or adjacent critical flows — against the pre-release baseline, not exit status alone.
- **Synthetic check:** a non-invasive end-to-end probe exercises the shipped artefact in its real destination without disturbing real users or mutating live state.
- **Soak period:** after exposure, enough real time, traffic or scheduled cycles settle proportional to risk to catch delayed failures across async jobs, caches, retries or leaks.

**Undesirable**

- **Deploy and pray:** pushing, merging or publishing and walking away without confirming the change landed and behaves as intended live.
- **Ghost deploy:** mistaking a green pipeline, cached response, unflipped flag or old-version health check for active execution of the shipped change.
- **Blind launch:** shipping a risky change with no signal able to show whether it works or fails, without even a lightweight non-invasive check or surfacing the visibility gap to the user.
- **Invasive probe:** running live checks that mutate customer state, trigger unintended external effects, add harmful load or pollute production metrics.
- **Perpetual babysitting:** camping on dashboards indefinitely chasing perfection after steady-state health is confirmed.

#### Landing

The release reaches a clean terminal or honest async-interim state with immediate scaffolding cleared, consumers and operators honestly informed in native format, and long-horizon follow-ups owned without blocking closure.

*Falls short:* leaving a rollout or temporary release scaffolding stranded, altering external behaviour or compatibility without warning consumers or operators, or publishing misleading versions or premature external notices. *Overshoots:* blocking closure on multi-day cleanups or tooling work, or broadcasting ceremonial release noise for trivial internal changes.

Why: shipping crosses out of the local workspace into third-party reliance; an unannounced breaking change, premature notice or half-finished rollout shifts hidden cost onto consumers and operators.

**Desirable**

- **Terminal state:** the release closes at full intended exposure, safely aborted or frozen at an honest boundary, or at an honest async-interim state — clearing immediate release scaffolding, never presenting an interim state as live, and logging long-horizon follow-ups with owner and trigger without blocking closure.
- **Honest versioning:** versions, tags and release channels accurately signal external compatibility and scope to both humans and automated consumers.
- **Release notes:** whoever consumes or operates the change knows what actually landed, what changed externally and any required action, in the format the project uses and only with user consent for external broadcasts.

**Undesirable**

- **Half-ship:** leaving a staged rollout stuck mid-ramp, an approved release unpromoted, an unverified async backfill or temporary release scaffolding abandoned in limbo.
- **Silent breaking change:** altering external behaviour, APIs, defaults, version semantics or operational expectations without warning consumers or operators.
- **Premature announcement:** publishing release notes or consumer notices before live proof clears, or announcing reverted or held-back items.
- **Announcement theater:** broadcasting verbose release essays or noisy consumer notifications for trivial, internal or non-user-facing changes.
