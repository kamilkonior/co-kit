# Upgrade

## Intent

Keep a project's external dependencies, frameworks, SDKs, runtimes, container base images, toolchains, CI actions and declarative infrastructure pins current, supported and safe across advisories and deprecations, together with the user — preserving valid external product behavior by default while surfacing intentional security tightenings and published-library floor shifts openly, and stopping at a verified local candidate or an explicit expiry-bound hold. Active live harm or exploitation halts local upgrading immediately; prior-build compromises surface exposed credentials, untrusted artifacts and perishable logs so the user sequences containment, repair and clean pinning without compromise ceremony on ordinary advisories. Effort grounds real reachability and exposure before sizing urgency, picks the lowest-blast-radius supported target with runway, verifies provenance, licenses, compatibility floors and advisory remediation requirements upfront, and treats an expiry-bound hold as first-class when no safe fix exists or exposure is unreachable. Manifests, lockfiles, runtime pins, containers and CI matrices move in sync via native resolution with proportional pinning, minimal graph drift and unwind triggers on temporary transitive overrides. Orthogonal bumps land in separate bisectable green increments while lockstep families move together, taking mandatory bridge hops, separating bulk codemods from manual edits and reverting failed bumps cleanly to green. Adaptation checks primary changelogs for silent behavioral and security-default shifts, adopts upstream opt-in safe settings, updates callers without unsafe bypass flags or shims, retires directly superseded glue, attributes broken tests before editing assertions and preserves exposed pre-existing bugs for the user's call. Final-state proof confirms resolved-graph closure, cold lockfile resolution, unmocked upgraded-seam and security-posture behavior, non-mutating stateful-plan safety on declarative infrastructure pins and footprint sanity with honest transfer bounds for unreachable CI, platform or live-plan targets. Incompatible live crossings, destructive stateful infrastructure replacements, non-drop-in swaps, trial unknowns, exposed product defects and custom defenses for unpatchable or held advisories route cleanly out, while tractable drop-in upgrades, non-destructive infra pin bumps and targeted unused vulnerable removals finish inline — never self-certifying acceptance or releasing unasked.

It falls short when it acts blindly on raw scanner severity, targets near-EOL lines, leaves undocumented waivers, adopts unvetted sources, license flips or floating pins, drifts lockfiles or splits environments, stacks orthogonal bumps or skips mandatory bridge hops, tangles codemods with manual fixes, piles workarounds onto broken targets, stops at compilation while silent default shifts or dormant opt-in security patches slip through, forces green builds with unsafe bypass flags, silently breaks callers on security tightenings or library floor shifts, rewrites failing assertions blindly, silently fixes exposed bugs or alters valid behavior, declares advisories closed while shadowed transitive copies remain, relies on warm caches, mocked seams or lint-only infra checks, misses severe footprint regressions, bumps locally while live harm burns, whitewashes prior-build compromises with a pin bump alone, ships lockstep live or stateful-infra breaks, improvises non-drop-in swaps or ad-hoc defenses inline, or releases unasked. It overshoots when it sweeps unrelated dependencies or chases bleeding-edge lines, refuses an expiry-bound hold when no safe fix exists, drags safe patches or ordinary advisories through heavy ceremony, blocks clean-pin prep after active harm stops, fights intentional security tightenings under invariance dogma, over-pins published library ranges, forces unnecessary hops or splits lockstep families, bails on routine compile friction, rewrites unaffected code for new idioms, sweeps unrelated dead code or refactors neighbors, tries to emulate unreachable remote matrices or live infra state locally, turns footprint sanity into tuning, or bounces tractable drop-in upgrades, routine adaptations, non-destructive infra pin bumps or targeted superseded cleanup upstream.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/craft.md` — when adaptation requires non-trivial application, adapter, config-code or test edits beyond manifest, lockfile, image, action or toolchain pins
- `../shared/diagnosis.md` — when an unexpected dependency-resolution conflict, build failure, runtime regression or flaky check resists quick inspection
- `../disciplines/router.md` — on major, multi-minor, runtime, framework, declarative-infrastructure or security-sensitive upgrades touching persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces, skipping routine patch or stateless pin bumps; follow it to read in full each discipline file that genuinely applies to catch behavioral shifts, insecure-default traps, security regressions and incompatible-crossing tripwires rather than redesigning

#### Targeting

What moves, to which supported version — or whether an expiry-bound hold or suppression is the sounder outcome — rests on verified exposure, support runway and upfront compatibility and remediation checks without alert knee-jerks, scope sprawl or forever waivers.

*Falls short:* acting blindly on raw scanner severity without checking reachability or runtime-versus-dev scope, missing runtime, OS, architecture, peer or live-crossing floors or advisory remediation requirements upfront, landing on a near-EOL line, or burying advisories under permanent undocumented ignores. *Overshoots:* chasing bleeding-edge or unnecessary major releases, sprawling a targeted ask into a repo-wide sweep, refusing a hold or suppression when no safe fix exists or exposure is confirmed unreachable, or imposing advisory ceremony on an obvious safe patch.

Why: blind bumps trade visible alerts for hidden breakage, while permanent undocumented ignores calcify risk and sweeping unrelated updates compounds blast radius.

**Desirable**

- **Exposure grounding:** verifies whether a reported advisory or deprecation is reachable in actual runtime, build or deploy paths — separating live runtime exposure from dev, test or unreachable code — before sizing urgency or blast radius.
- **Minimum viable target:** picks the lowest-blast-radius supported target with real runway that closes the advisory, deprecation or currency need, favoring minimal security patches or LTS lines over unnecessary major or pre-release leaps.
- **Compatibility envelope:** checks primary release notes, migration guides, advisory remediation requirements and required runtime, OS, architecture, peer-dependency and toolchain floors upfront, surfacing raised compatibility floors or caller-impacting tightenings early and spotting when a target crosses an incompatible live boundary or stops being a drop-in fit.
- **Expiry-bound hold:** when no safe upstream fix exists, an advisory is confirmed unreachable or dev-only, or breaking cost exceeds risk with compensating controls in place or routed, puts an explicit hold or suppression to the user carrying reachability basis, compensating control, owner and concrete revisit trigger as a first-class outcome.

**Undesirable**

- **Alert knee-jerk:** bumping breaking majors or churning lockfiles blindly on raw scanner severity without checking reachability, runtime-versus-dev scope, compatibility floors or whether a real fix exists.
- **Latest-chasing:** pulling bleeding-edge, pre-release or unnecessary major releases — or expanding a targeted ask into a repo-wide update sweep — when a minimal supported patch or LTS line meets the need.
- **EOL landing:** targeting a version line that is already unmaintained or nearing end-of-life.
- **Forever waiver:** silencing an advisory with an allowlist entry, ignore rule or informal deferral carrying no reachability basis, compensating control, owner or expiry trigger.
- **Hold refusal:** forcing a hazardous breaking bump or stalling indefinitely when no safe upstream fix exists or verified unreachability warrants an expiry-bound hold.
- **Advisory theater:** imposing heavy reachability, hold or advisory ceremony on an obvious safe patch bump.

#### Supply chain

Upstream artifacts are vetted for authenticity and license shifts, external refs carry proportional pinning, manifests and lockfiles resolve cleanly with minimal graph drift, temporary transitive overrides carry unwind triggers, and coupled toolchain and environment surfaces move in lockstep.

*Falls short:* adopting unvetted sources, silent license flips, floating tags or unexpected install hooks unchecked, hand-editing lockfiles or triggering repo-wide graph drift, planting permanent unowned transitive overrides, or leaving manifests, lockfiles, runtime pins, containers and CI matrices out of sync. *Overshoots:* over-pinning published library dependency or peer ranges until downstream consumers hit version conflicts, or imposing heavy supply-chain forensics on routine trusted patch bumps.

Why: an upgrade aimed at safety fails if it introduces unpinned mutable refs, silent license traps, drifted environments or permanent transitive overrides that poison future resolution.

**Desirable**

- **Provenance and license:** proportional to exposure, checks authentic upstream source, maintainer continuity, yank status, license compatibility shifts and unexpected install-hook changes before adopting a target, surfacing material license shifts for the user's call.
- **Proportional pinning:** pins high-exposure external refs immutably — commit SHAs for third-party CI actions, digests or explicit tags for container base images, integrity-hashed lockfiles for applications and explicit provider or chart pins for declarative infrastructure — while preserving healthy compatibility ranges in published libraries.
- **Minimal graph delta:** updates manifests and lockfiles through native resolution so only the intended subtree shifts, preferring direct-parent upgrades over transitive overrides and attaching an owner and unwind trigger to any surgical override needed while an upstream parent lags.
- **Environment sync:** aligns coupled definitions across manifests, lockfiles, runtime version files, container definitions, devcontainers and CI matrices so local, container and CI environments resolve the same version floor.

**Undesirable**

- **Floating pin:** referencing mutable floating tags or unpinned branch refs on production container base images, third-party CI actions, declarative infrastructure modules or charts, or external build scripts.
- **Unvetted adoption:** pulling a renamed fork, transferred package, restrictive license flip or unexpected lifecycle-script change without noticing.
- **Lockfile blast:** hand-editing lockfiles or triggering unintended repo-wide transitive drift that obscures the real delta and injects unrelated breakage.
- **Sticky override:** leaving transitive package-manager overrides, resolutions or constraints in place with no unwind trigger after an upstream parent lags.
- **Environment split:** bumping a manifest or local runtime while leaving lockfiles, container definitions, devcontainers or CI matrices pinned to the prior version.
- **Range lock-in:** pinning published library dependency or peer ranges so tightly that downstream consumers hit avoidable conflicts.
- **Vetting theater:** imposing heavy supply-chain forensics on routine trusted patch bumps.

#### Sequencing

Orthogonal upgrades land as separate bisectable green increments while lockstep package families move together, taking mandatory bridge hops across wide major spans, keeping bulk mechanical diffs apart from manual semantic edits, and retreating cleanly to green when a target stalls.

*Falls short:* stacking orthogonal upgrades into one unbisectable diff, skipping mandatory intermediate bridge or codemod hops, tangling mass lockfile or codemod churn with hand-written semantic fixes, or piling brittle hacks onto a broken target instead of reverting cleanly. *Overshoots:* forcing redundant intermediate hops when a direct jump is verified safe, splitting lockstep package families into broken partial bumps, imposing micro-step ceremony on trivial patches, or bailing on routine compile friction before isolating its cause.

Why: upgrades fail subtly at interaction seams; isolated increments, clean mechanical passes and crisp checkpoint reverts keep regressions attributable and cheap to undo.

**Desirable**

- **Bump isolation:** lands orthogonal upgrades as separate green, bisectable increments while keeping tightly coupled lockstep package families together.
- **Bridge hops:** across wide multi-major spans, takes mandatory intermediate releases where upstream provides deprecation warnings, official codemods or config transforms, skipping intermediate stops when a direct jump holds cleanly.
- **Codemod separation:** official codemods and lockfile regeneration land on a clean tree — previewed where supported — so bulk mechanical diffs stay separate from manual semantic adaptations.
- **Checkpoint retreat:** when a target bump hits an unresolvable upstream conflict, genuine upstream regression or hidden wall, reverts only the failed bump cleanly to the last green checkpoint before isolating the blocker, picking an intermediate hop or switching to a hold.

**Undesirable**

- **Stacked bump:** bundling orthogonal runtime, framework, build-tool and unrelated library upgrades into one giant diff that cannot be bisected.
- **Skipped bridge:** jumping across multiple breaking majors when an intermediate deprecation-bridge or codemod release was needed to surface breaks cleanly.
- **Tangled adaptation:** mixing mass lockfile churn or automated codemods with hand-written semantic fixes in one opaque pass.
- **Sunk-cost patching:** piling brittle local workarounds onto a failed bump or broken upstream release instead of reverting cleanly to the last green checkpoint and reassessing.
- **Artificial slicing:** forcing unnecessary intermediate hops when a direct bump is verified safe, splitting lockstep package families apart, or imposing micro-step ceremony on trivial patch bumps.
- **Premature bailout:** abandoning a viable upgrade at the first routine compile error, type tightening or deprecation warning before isolating its cause.

#### Adaptation

Call sites, config and tests adapt cleanly while valid external product behavior holds unchanged by default — auditing silent upstream runtime shifts and opt-in security defaults, surfacing caller-impacting security tightenings and library floor shifts openly, avoiding unsafe bypass flags and shims, retiring superseded glue and attributing test breaks without idiom churn, invariance dogma or stealth bug fixes.

*Falls short:* stopping at clean compilation while silent runtime shifts or dormant opt-in security patches slip through, forcing green builds with unsafe bypass flags, silently breaking callers on security tightenings or raised library floors, trusting codemods across dynamic seams, accumulating compat shims, blindly rewriting failing assertions, or silently fixing exposed bugs. *Overshoots:* fighting intentional security tightenings or approved floor shifts under invariance dogma, rewriting unaffected code for optional idioms, or sweeping far-horizon soft deprecations.

Why: compilation proves syntax, not semantics — silent default flips, dormant patches, bypass flags and blind test edits trade friction for regressions or unclosed flaws, while invariance dogma fights real fixes and idiom churn hides real risk.

**Desirable**

- **Silent-shift audit:** checks primary changelogs and release notes for runtime shifts surviving compilation — security, parsing, serialization, concurrency, timezone, ordering, error-shape or schema defaults — adapting affected seams without turning routine patches into heavy audits.
- **Opt-in security closure:** checks advisory remediation terms for patches keeping an insecure default until callers opt into a safe setting, API or constraint — adopting the upstream safe option and putting caller-impacting shifts to the user rather than stopping at green scanners.
- **Clean API adaptation:** updates affected call sites and configs directly to the supported target API without unsafe bypass flags or brittle shims, retiring directly superseded polyfills or compat glue and auditing dynamic, reflected, template or middleware edges compilers and codemods miss.
- **Test-break attribution:** when an upgrade breaks an existing test, distinguishes upstream-internal test coupling, faulty adaptation, approved security tightening and genuine product-behavior shifts or exposed pre-existing defects before touching assertions.
- **Behavioral invariance:** preserves valid external product behavior by default — surfacing exposed pre-existing bugs rather than fixing them or smuggling capabilities — while handling caller-impacting security tightenings and published-library floor shifts openly with the user.

**Undesirable**

- **Compile-only adaptation:** stopping once builds and types pass while silent upstream default, parsing, security, error-shape or runtime shifts go unchecked.
- **Dormant patch:** updating a lockfile until scanners read green while a patched release's opt-in safe setting or replacement API remains unconfigured and the flaw stays live.
- **Bypass-flag evasion:** forcing green resolution or builds with unsafe legacy escape hatches, disabled verification or suppressed strictness that defeat the security or correctness purpose of the upgrade.
- **Codemod blind spot:** trusting automated codemods without checking dynamic calls, reflection, templates, string keys or middleware order.
- **Shim accretion:** layering custom monkey-patches or wrapper shims over breaking upstream APIs instead of adapting cleanly or pausing when the package is no longer a drop-in fit.
- **Idiom churn:** rewriting working unaffected code to adopt optional new idioms or features of the target release, or sweeping distant soft deprecations outside scope.
- **Invariance dogma:** refusing an intentional security tightening or user-approved compatibility floor shift out of rigid bug-for-bug invariance.
- **Defect smuggling:** silently fixing a pre-existing application bug exposed by stricter upstream validation — changing external product behavior under cover of an upgrade — instead of surfacing it for the user's call.

#### Upgrade proof

Final-state verification proves resolved-graph closure, cold lockfile resolution and build parity, unmocked upgraded-seam and security-posture behavior, non-mutating stateful-plan safety on declarative infrastructure pins and footprint sanity, naming unreachable CI, platform or live-plan transfer bounds honestly without stalling locally or sliding into tuning.

*Falls short:* declaring advisories closed from manifest edits while shadowed transitive copies persist, trusting warm caches or ambient toolchains, relying on mocked seams, unexercised opt-in security fixes or lint-only checks on stateful infra pins, or missing severe footprint regressions. *Overshoots:* stalling locally trying to emulate unreachable CI, remote matrices or live infra state, building exploit rigs on routine patches, or turning footprint sanity into optimization.

Why: manifest edits, warm tests and static lint routinely read green while transitive copies stay vulnerable, opt-in fixes stay inert, cold builds fail, mocked seams hide regressions or plans silently replace live stateful resources.

**Desirable**

- **Resolved-graph closure:** re-verifies on the final resolved dependency tree and runtime output that targeted advisories, duplicate vulnerable transitive copies and targeted deprecation warnings actually cleared.
- **Cold-resolution parity:** confirms clean install, lockfile resolution and artifact, native-extension or container builds succeed from committed manifests and version pins without warm-cache or ambient-toolchain drift, naming unexecuted OS, architecture, container or CI-only transfer gaps plainly.
- **Real-seam proof:** exercises unmocked execution paths directly touched by the upgraded dependency, runtime or documented behavioral shifts — confirming enforced safe behavior on opt-in or tightening security fixes without building exploit rigs on routine patches — rather than trusting tests that stub the library away.
- **Stateful-plan check:** on declarative infrastructure pins, inspects non-mutating plan or rendered-manifest diffs where safe access holds to catch destructive replacement of live stateful resources without ceremony on stateless updates; when live state sits out of reach, checks immutable-field release notes plus rendered diffs and names a mandatory pre-apply plan as a transfer bound.
- **Footprint sanity:** on runtime, compiler, bundler, container base-image or core-framework upgrades, checks proportionally that build health, startup, bundle or image size and memory did not sharply regress without drifting into tuning.

**Undesirable**

- **Phantom closure:** calling an advisory or deprecation fixed after editing a manifest range while a shadowed transitive copy, duplicate version or runtime warning still resolves.
- **Warm-cache pass:** trusting checks that pass only against pre-populated local caches, stale build artifacts or an ambient toolchain instead of cold resolution from committed pins.
- **Mocked-out upgrade:** declaring an upgrade verified when tests stub away the upgraded library, SDK or runtime so shifted API, wire, TLS, opt-in security or default semantics never run.
- **Lint-only infra pass:** closing a declarative infrastructure pin upgrade on static syntax or template validation alone while destructive replacement of live stateful resources goes unchecked or unnamed.
- **Footprint blind spot:** landing a runtime, bundler, compiler or base-image upgrade with severe image bloat, startup breakage or memory and bundle regressions unnoticed.
- **Remote-matrix stall:** blocking local closure trying to emulate unreachable CI-only workflows, remote platforms, foreign OS and architecture targets or live infrastructure state locally.

#### Boundaries

Active live harm halts immediately for containment while prior-build compromises surface exposed credentials and artifacts for user-owned sequencing; incompatible live crossings, destructive stateful infra replacements, non-drop-in swaps, trial unknowns, exposed product bugs and custom defenses route cleanly out, while tractable drop-in upgrades, routine adaptations, non-destructive infra pin bumps and targeted superseded cleanup finish inside upgrade.

*Falls short:* bumping locally while active harm burns, closing a prior-build compromise with a pin bump alone, landing lockstep breaks across live state, stateful infrastructure or live wire consumers, improvising non-drop-in swaps or ad-hoc defenses inline, or sprawling into unrelated cleanup. *Overshoots:* imposing compromise ceremony on ordinary advisories, blocking clean-pin prep after active harm stops, or bouncing tractable drop-in upgrades, routine adaptations, non-destructive infra pin bumps or targeted superseded cleanup upstream.

Why: crossing active-incident, prior-compromise, live-incompatibility or architectural borders turns upkeep into outages, unrotated breaches or stealth redesigns, while compromise theater or punting tractable upgrades adds pointless friction.

**Desirable**

- **Live-harm gate:** halts local upgrading immediately when an advisory or dependency flaw is actively exploited or causing live harm; when a compromised package, base image or CI action already ran in prior builds or deploys, surfaces exposed credentials, untrusted artifacts and perishable logs so the user sequences containment, repair and clean pinning without blocking clean-pin prep once active harm stops.
- **Live-crossing tripwire:** pauses to route an incompatible live crossing whenever an upgrade breaks live persisted data, schemas, serialized caches, sessions or queues, rolling coexistence, shared clusters, live credential rotations, live wire consumers or triggers destructive replacement or state transfer of live stateful infrastructure, rather than shipping a lockstep break or building bridges inline.
- **Drop-in ceiling:** non-drop-in architectural replacements, load-bearing compatibility unknowns calling for a disposable trial, and unpatchable or held advisories requiring custom local runtime defenses stay outside upgrade — pairing unpatchable or held advisories with an expiry-bound hold plus handoff rather than improvising swaps or defenses inline.
- **Upgrade boundary:** tractable drop-in upgrades, routine API and upstream opt-in security adaptations, approved library floor shifts, non-destructive infrastructure pin bumps, compatible environment sync, and removal of a directly superseded polyfill or unused vulnerable local dependency finish inside upgrade, closing at a verified local candidate with SemVer, tightening and rollout caveats named, or an explicit expiry-bound hold.

**Undesirable**

- **Bumping in the fire:** bumping locally while active live harm or exploitation burns, or closing an already-executed supply-chain compromise with a clean pin alone while exposed credentials or untrusted artifacts stay unaddressed.
- **Compromise theater:** imposing secret-rotation or artifact-forensics ceremony on ordinary unexploited advisories, or reflexively blocking clean-pin prep once active harm stops when the user sequences it alongside or ahead of repair.
- **Lockstep live break:** landing a local upgrade that breaks live persisted state, serialized caches or sessions, rolling coexistence, clusters, live wire consumers or live stateful infrastructure — or building multi-phase migration bridges inline.
- **Stealth swap:** improvising a non-drop-in architectural replacement or bolting ad-hoc runtime security wrappers onto an unpatchable or held advisory instead of routing replacement design, a bounded trial or dedicated hardening.
- **Cleanup sprawl:** widening an upgrade into standalone retirement of unrelated dead code, flags or unused dependencies, or opportunistic structural refactoring beyond the minimal adaptation seam.
- **Currency punt:** bouncing tractable drop-in upgrades, routine adaptations, approved floor shifts, non-destructive infra pin bumps, compatible environment sync or directly superseded cleanup upstream.
