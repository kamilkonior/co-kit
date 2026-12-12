# Ship

## Intent

Carry an accepted change across external or irreversible boundaries into its real destination, together with the user — whether landing onto a target branch, pull request, package, release or production deployment. Release controls scale to blast radius and irreversibility: on fresh local direct entry, the exact diff and fresh final-state proof hold upfront — refreshing or surfacing stale proof and pausing to offer a walkthrough when a high-risk diff is uninspected, while letting low-risk, cheap-to-reverse, verified changes cross cleanly without inline-review drift. Shared-trunk deploys, release tags and emergency hotfixes keep the full live-to-candidate delta in view without auditing private PRs or reviewing teammates' merged code; cold resumptions of staged promotions or partial multi-target publishes anchor on the pinned staged artifact rather than rebuilding locally or running walkthrough ceremony. Target crossing ground, clean artifacts and history hold upfront — keeping routine release plumbing inside ship while accepted product behavior, external dependency pins and CI or deploy tooling stay untouched — and explicit user consent governs external or irreversible crossings without chaining unapproved stages or stalling explicitly requested bounded reversible sequences. Prerequisites land in safe order and existing gating and live-overlap compatibility seams carry progressive exposure with verified retreat or forward-fix contingencies — preserving active containment overrides until live proof holds, letting deliberate non-overlapping breaking majors cross directly, and routing incompatible live crossings, missing seams or unproved live deletions upstream. On corroborated live failure, rollout halts and volatile evidence is preserved immediately, with consented, live-confirmed retreat and clean handoff of diagnosis, fixes or state repair alongside live exposure bounds rather than panic-patching mid-flight. Direct, non-invasive destination signals prove the exact new artifact landed, is active and holds up against baseline rather than stopping at a push, merge or green exit status. Ship closes at full intended exposure with immediate scaffolding cleared, consumers and operators honestly informed and long-horizon follow-ups owned, at an honest async-interim boundary, or cleanly halted or retreated with the next move in the user's hands.

It falls short when shipping crosses on uninspected high-risk diffs, stale proof, trunk stowaways or blind resumptions, crosses or chains gated stages without consent, verified target ground or a retreat path, lands dirty artifacts, floated dependencies, rewritten history, out-of-order prerequisites, clobbered overrides or post-acceptance behavioral edits, panic-patches or skips live-confirmed retreat and exposure handoff on failure, stops at exit status or override-masked paths without live proof, launches risky changes blind, cuts destructively before stability holds, hides breaking changes or publishes misleading versions or premature notices, or strands rollouts, partial publishes, overrides or scaffolding. It overshoots when it drifts into inline or teammate code review, runs delta or walkthrough ceremony on private PRs, staged resumes or cheap-to-reverse verified changes, imposes rollout, rollback, override or announcement theater, bounces mechanical release edits or non-overlapping breaking majors, demands unbuilt rollout machinery, stalls bounded reversible sequences, executes unilateral retreats or invasive live checks, derails into platform tooling, camps on dashboards indefinitely, or blocks closure on long-horizon follow-ups.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/fidelity.md`
- `../shared/verification.md`
- `../shared/crossing.md`
- `../shared/retreat.md`

#### Readiness

Before crossing, direct-entry standing, full release-delta scope on shared trunks or hotfixes, fresh final-state proof and release ground hold — pausing to offer a walkthrough when high-risk local scrutiny is missing — without drifting into inline review, halting on cheap local prep, or imposing walkthrough, rebuild or delta ceremony where it does not belong.

*Falls short:* shipping an uninspected high-risk local diff or stale proof on direct entry, inspecting only the latest PR diff on shared-trunk deploys, tags or hotfixes so unrelated commits hitchhike, treating an already-staged promotion or partial publish resume like a fresh local branch, or crossing onto drifted configuration, missing secrets, broken dependencies or failing target checks. *Overshoots:* turning direct entry into an ad-hoc inline review or reviewing teammates' merged commits inside ship, running trunk-delta audits on private feature-branch PRs, offering walkthrough ceremony on an already-staged artifact, halting on cheap safe checks or local reversible prep, or imposing heavy pre-flight checklists onto low-risk, cheap-to-reverse, verified changes.

Why: unchecked diffs, trunk stowaways, ungrounded resumptions, stale proof and drifted release prerequisites turn routine crossings into avoidable incidents, while inline review drift and pre-flight bureaucracy stall safe shipping.

**Desirable**

- **Direct-entry check:** on fresh local direct entry without a prior walkthrough, confirms the exact diff and fresh final-state proof upfront — refreshing or surfacing stale proof and pausing to offer a walkthrough when a high-risk diff is uninspected, while letting low-risk, cheap-to-reverse, verified changes cross cleanly; on cold resumption of an already-staged promotion or partial multi-target publish, anchors on the pinned staged artifact identity rather than running walkthrough ceremony or rebuilding locally.
- **Release delta:** on shared-trunk deploys, release tags or emergency hotfixes, inspects the full live-to-candidate delta — surfacing merged-but-unreleased commits, SemVer and breaking scope, prerequisites and whether a hotfix should cut cleanly from the live ref — without running trunk-delta audits on private feature-branch PRs or reviewing teammates' merged code.
- **Release ground:** upstream drift, configuration, secrets, dependencies and target checks are verified before crossing, scaled to blast radius and reversibility.

**Undesirable**

- **Blind entry:** pushing, publishing or deploying an uninspected high-risk local diff or stale verification on direct entry without confirming the exact diff and fresh final-state proof.
- **Trunk stowaway:** inspecting only the latest PR diff on a shared-trunk deploy, release tag or emergency hotfix so unrelated merged-but-unreleased commits ride out silently or skew versioning and release notes.
- **Inline review drift:** turning direct entry into an ad-hoc diff review inside ship instead of pausing to offer a walkthrough when high-risk scrutiny is warranted, or drifting from release-delta awareness into reviewing teammates' already-merged commits.
- **Pre-flight theater:** halting for approval on cheap safe checks, dry runs or local reversible prep, running trunk-delta audits on private feature-branch PRs, offering walkthrough ceremony on an already-staged artifact, or imposing walkthrough or pre-flight ceremony onto low-risk, cheap-to-reverse, verified changes.

#### Release integrity

What crosses the boundary is the exact accepted change — built once from a clean tree with clean history — keeping routine mechanical release plumbing inside ship while accepted product behavior, external dependency pins and CI or deploy tooling stay untouched.

*Falls short:* shipping a dirty or differently built artifact, floating external dependencies in lockfiles during release plumbing, landing opaque debris or rewriting shared history, silently altering accepted behavior during conflict resolution, or modifying product code after acceptance. *Overshoots:* bouncing routine mechanical release edits back to building, imposing heavy packaging or history ceremony on cheap-to-reverse changes, or derailing into fixing CI or deploy tooling.

Why: silent mutations, dirty artifacts, floated dependencies and post-acceptance behavioral edits bypass review and break trust, while bouncing routine release plumbing or detouring into platform fixes turns safe shipping into gridlock.

**Desirable**

- **Build once:** the exact artifact verified in dry run or staging, pinned by immutable digest, build ID or tag, is what gets promoted or published from a clean tree free of untracked litter or leaked secrets — never rebuilding locally on a staged promotion or partial-publish resume, and re-confirming final-state proof when mechanical release prep alters buildable inputs.
- **Clean history:** commit history, pull-request framing and release packaging carry intent, risk and verification proportional to stakes in project norms without rewriting shared or already-reviewed history.
- **Mechanical-only edits:** routine release plumbing — own-version bumps and lockfile metadata with external pins frozen, tags, changelog cuts, release manifests and strictly mechanical conflict resolution — stays inside ship while accepted product behavior stays untouched; semantic conflicts, external dependency upgrades or exposed product defects pause to reconcile upstream.

**Undesirable**

- **Dirty artifact:** shipping from an unclean tree, a differently rebuilt artifact, floated external lockfile pins, a mutable floating tag or a package contaminated with dev files or secrets.
- **History vandalism:** force-pushing or rewriting shared or already-reviewed history, or landing opaque WIP debris where clean release history belonged.
- **Silent merge edit:** quietly altering accepted behavior while resolving upstream rebase or merge conflicts instead of reconciling upstream.
- **Post-acceptance edit:** modifying accepted product behavior — whether sneaking unreviewed polish, cleanups or incidental commits onto the release, or bolting on feature flags or compatibility shims mid-release — instead of keeping it frozen and routing back to building.
- **Platform detour:** derailing a release to fix flaky CI, rewrite deploy scripts or build new dashboards instead of shipping safely or pausing to surface and route tooling blockers separately.
- **Plumbing bounce:** bouncing routine mechanical release edits back to building instead of handling them inside ship.

#### Rollout

The change crosses external and irreversible boundaries in safe dependency order using existing gating and live-overlap compatibility seams proportional to blast radius, preserving active containment overrides without rollout theater.

*Falls short:* shipping dependent code or flipping exposure ahead of prerequisites, exposing risky changes all at once, forcing live-overlapping incompatible crossings or unproved live deletions into one deploy, clobbering active containment overrides, or applying destructive cuts before stability holds. *Overshoots:* imposing multi-stage rollouts, flags or ceremony onto a low-risk, cheap-to-reverse change, imposing override ceremony on calm-water deploys, bouncing non-overlapping breaking majors to migrating, or demanding unnecessary shims or unbuilt rollout machinery.

Why: real destinations hold live state, concurrent traffic, active mitigations and independent consumers that local checks never reproduce, while unnecessary shims or unbuilt rollout machinery stall safe releases and add failure modes of their own.

**Desirable**

- **Safe ordering:** release prerequisites — configuration, secrets, additive schemas and upstream packages — land before dependent code, and code lands across targets before exposure flips.
- **Progressive rollout:** exposure expands in stages proportional to risk — from direct release for low-risk, cheap-to-reverse changes to staging, canary, ring or pre-release channels.
- **Existing controls:** where feature flags, dark launches or traffic controls already exist, code lands inactive so exposure switches independently of redeploying, without modifying product code mid-release to add them or demanding rollout machinery that was never built.
- **Compatibility gate:** confirms coexistence wherever old and new versions overlap live — across rolling deploys, shared state, live contracts, running clients or rollbacks — landing single compatible phases while routing missing seams back to building, incompatible live crossings to migrating and unproved live deletions to decommissioning; deliberate non-overlapping breaking majors cross directly with honest major versioning and breaking-change notice.
- **Override preservation:** when a target holds active containment overrides such as kill switches, paused workers or traffic pins, keeps them intact across deploy and reconciler sync until live proof holds — holding paused paths for state repair whenever damaged state or poisoned queues sit behind them, and unwinding safely on consent or handing them off owned once proof clears.

**Undesirable**

- **Activation skew:** flipping exposure or shipping dependent code or packages before required configuration, schemas, upstream releases or target nodes are ready.
- **Big-bang cutover:** exposing a risky change to all users, regions or consumers at once where staged rollout or pre-release validation was possible.
- **Destructive cutover:** applying a destructive schema, data, contract or unproved live-resource deletion before stability holds or retreat is no longer needed.
- **Override clobber:** letting a deploy or reconciler sync silently overwrite or lift active containment overrides before live proof holds, or unpausing workers into damaged state or poisoned queues.
- **Rollout theater:** imposing multi-stage rollouts, flags or ceremony onto a low-risk, cheap-to-reverse change, adding override ceremony to calm-water deploys, bouncing deliberate non-overlapping breaking majors to migrating, or demanding unnecessary shims or unbuilt rollout machinery instead of using existing controls or routing a missing required seam upstream.

#### Live proof

Direct, non-invasive signals from the real destination confirm the exact new artifact landed, is active and holds up against baseline without degrading its surroundings.

*Falls short:* treating a push, merge or green exit status as shipped, mistaking a cached, inactive or override-masked path for live success, shipping blind with no destination signals, or exiting before delayed paths settle. *Overshoots:* running invasive live checks that disturb real users or pollute live state, or camping on dashboards indefinitely after steady-state health is confirmed.

Why: a green push or deploy only proves bits arrived; direct live signals prove the new version actually runs and survives where it counts.

**Desirable**

- **Activation proof:** confirms the exact new version or artifact is actually running, serving, installed or enabled in each real destination rather than a cached previous version, inactive path or override-masked slice.
- **Destination signals:** judges live health from direct telemetry and checks where the change runs — target CI on the merged head, clean install, error rates, latency, saturation, logs, downstream jobs or adjacent critical flows — against the pre-release baseline, not exit status alone.
- **Synthetic check:** a non-invasive end-to-end probe exercises the shipped artifact in its real destination without disturbing real users or mutating live state.
- **Soak period:** after exposure, enough real time, traffic or scheduled cycles settle proportional to risk to catch delayed failures across async jobs, caches, retries or leaks.

**Undesirable**

- **Deploy and pray:** pushing, merging or publishing and walking away without confirming the change landed and behaves as intended live.
- **Ghost deploy:** mistaking a green pipeline, cached response, unflipped flag, old-version health check or override-masked path for active execution of the shipped change.
- **Blind launch:** shipping a risky change with no signal able to show whether it works or fails, without even a lightweight non-invasive check or surfacing the visibility gap to the user.
- **Invasive probe:** running live checks that mutate customer state, trigger unintended external effects, add harmful load or pollute production metrics.
- **Perpetual babysitting:** camping on dashboards indefinitely chasing perfection after steady-state health is confirmed.

#### Landing

The release reaches a clean terminal or honest async-interim state with immediate scaffolding cleared, consumers and operators honestly informed in native format, and long-horizon follow-ups owned without blocking closure.

*Falls short:* leaving a rollout, partial publish, active override or temporary release scaffolding stranded, altering external behavior or compatibility without warning consumers or operators, or publishing misleading versions or premature external notices. *Overshoots:* blocking closure on long-horizon follow-ups or external waits, or broadcasting ceremonial release noise for trivial internal changes.

Why: shipping crosses out of the local workspace into third-party reliance; an unannounced breaking change, premature notice or half-finished rollout shifts hidden cost onto consumers and operators.

**Desirable**

- **Terminal state:** the release closes at full intended exposure across intended targets, safely aborted or frozen at an honest boundary, or at an honest async-interim state — clearing immediate release scaffolding and reconciling active overrides, never presenting an interim or partial state as live, and logging long-horizon follow-ups with owner and trigger without blocking closure.
- **Honest versioning:** versions, tags and release channels accurately signal external compatibility and scope to both humans and automated consumers.
- **Release notes:** whoever consumes or operates the change knows what actually landed, what changed externally and any required action, in the format the project uses and only with user consent for external broadcasts.

**Undesirable**

- **Half-ship:** leaving a staged rollout stuck mid-ramp, an approved release unpromoted, a partial multi-target publish unfinished, an active containment override stranded unowned, an unverified async backfill or temporary release scaffolding abandoned in limbo.
- **Silent breaking change:** altering external behavior, APIs, defaults, version semantics or operational expectations without warning consumers or operators.
- **Premature announcement:** publishing release notes or consumer notices before live proof clears, or announcing reverted or held-back items.
- **Announcement theater:** broadcasting verbose release essays or noisy consumer notifications for trivial, internal or non-user-facing changes.
