# Upgrade

## Intent

Keep a project's external dependencies, frameworks, SDKs, runtimes, container base images, toolchains and CI actions current, supported and safe across security advisories and upstream deprecations, together with the user — holding external product behavior strictly unchanged and stopping at a verified local candidate or an explicit, user-owned, expiry-bound hold or suppression. When an advisory or dependency flaw is actively exploited in live systems, immediate containment comes first; otherwise effort grounds real reachability and runtime-versus-dev exposure before sizing urgency, picks the lowest-blast-radius supported target with real runway, verifies provenance, licenses and compatibility floors upfront, and treats an expiry-bound hold as a first-class outcome when no safe fix exists or exposure is unreachable. Manifests, lockfiles, runtime pins, container definitions and CI matrices move in sync through native resolution with proportional pinning, minimal graph drift and unwind triggers on any temporary transitive override. Orthogonal upgrades land in separate bisectable green increments while lockstep package families move together, taking mandatory deprecation-bridge hops across wide major spans, separating bulk mechanical lockfile and codemod passes from manual semantic adaptations, and reverting failed bumps cleanly to the last green checkpoint. Adaptation checks primary changelogs for silent behavioral and security-default shifts beyond clean compilation, updates callers cleanly without unsafe bypass flags or custom shims, retires directly superseded glue, attributes broken tests before touching assertions, and preserves exposed pre-existing application bugs for the user's call. Final-state proof confirms resolved-graph closure, cold lockfile resolution, unmocked upgraded-seam behavior and proportional footprint sanity with honest transfer bounds for unreachable CI or platform targets. Incompatible live crossings, non-drop-in replacements, load-bearing trial unknowns, exposed product defects and custom runtime defenses for unpatchable advisories route cleanly out, while tractable drop-in upgrades and targeted unused vulnerable dependency removals finish inline — closing at a clean local candidate proven on its final state with rollout caveats named, or an explicit expiry-bound hold, never self-certifying acceptance and never releasing unasked.

It falls short when it acts blindly on raw scanner severity, targets near-EOL lines, leaves undocumented permanent waivers, adopts unvetted sources, license flips or floating pins, drifts lockfiles or splits local, container and CI environments, stacks orthogonal bumps or skips mandatory bridge hops, tangles bulk codemods with manual fixes, piles workarounds onto broken targets, stops at clean compilation while silent upstream default shifts slip through, forces green builds with unsafe legacy bypass flags, blindly rewrites failing test assertions, silently fixes exposed application bugs or alters product behavior, declares advisories closed from manifest edits while shadowed transitive copies remain, relies on warm caches or mocked-out upgraded seams, misses severe footprint regressions, bumps locally while live exploitation burns, ships lockstep breaks across live state or external consumers, improvises non-drop-in replacements or ad-hoc runtime defenses inline, or releases unasked. It overshoots when it sweeps unrelated dependencies or chases bleeding-edge lines on a targeted ask, refuses an expiry-bound hold when no safe fix exists, drags safe patch bumps through advisory or supply-chain ceremony, over-pins published library ranges, forces unnecessary intermediate hops or splits lockstep families, bails on routine compile friction, rewrites unaffected code for optional new idioms, sweeps unrelated dead code or refactors neighbors, tries to emulate unreachable remote CI or platform matrices locally, turns footprint sanity into performance tuning, or bounces tractable drop-in upgrades, routine API adaptations or targeted superseded-glue cleanup upstream.

## Goals

**Required.** These goals hold here as well. Read each file in full:

- `../shared/verification.md`
- `../shared/coherence.md`
- `../shared/candidate.md`

**Conditional.** Read a file in full only when its condition holds:

- `../shared/craft.md` — when adaptation requires non-trivial application, adapter, config-code or test edits beyond manifest, lockfile, image, action or toolchain pins
- `../shared/diagnosis.md` — when an unexpected dependency-resolution conflict, build failure, runtime regression or flaky check resists quick inspection
- `../disciplines/router.md` — when the upgrade shifts runtime semantics, security or protocol defaults, storage or serialization formats, concurrency or lifecycle behavior, or cross-boundary contracts across persistent data or state, cross-boundary contracts, concurrency or distribution, security or privacy, interactive surfaces, scale or cost, operability, or probabilistic, ML or LLM surfaces; follow it to read every matching discipline file in full to catch behavioral shifts, security regressions and incompatible-crossing tripwires rather than redesigning

#### Targeting

What moves, to which supported version — or whether an expiry-bound hold or suppression is the sounder outcome — rests on verified exposure, support runway and upfront compatibility floors without alert knee-jerks, scope sprawl or forever waivers.

*Falls short:* acting blindly on raw scanner severity without checking reachability or runtime-versus-dev scope, missing runtime, OS, architecture, peer or live-crossing floors upfront, landing on a near-EOL line, or burying advisories under permanent undocumented ignores. *Overshoots:* chasing bleeding-edge or unnecessary major releases, sprawling a targeted ask into a repo-wide sweep, refusing a hold or suppression when no safe fix exists or exposure is confirmed unreachable, or imposing advisory ceremony on an obvious safe patch.

Why: blind bumps trade visible alerts for hidden breakage, while permanent undocumented ignores calcify risk and sweeping unrelated updates compounds blast radius.

**Desirable**

- **Exposure grounding:** verifies whether a reported advisory or deprecation is reachable in actual runtime, build or deploy paths — separating live runtime exposure from dev, test or unreachable code — before sizing urgency or blast radius.
- **Minimum viable target:** picks the lowest-blast-radius supported target with real runway that closes the advisory, deprecation or currency need, favoring minimal security patches or LTS lines over unnecessary major or pre-release leaps.
- **Compatibility envelope:** checks primary release notes, migration guides and required runtime, OS, architecture, peer-dependency and toolchain floors upfront, surfacing raised compatibility floors early and spotting when a target crosses an incompatible live boundary or stops being a drop-in fit.
- **Expiry-bound hold:** when no safe upstream fix exists, an advisory is confirmed unreachable or dev-only, or breaking cost exceeds risk with compensating controls in place, puts an explicit hold or suppression to the user carrying reachability basis, compensating control, owner and concrete revisit trigger as a first-class outcome.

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
- **Proportional pinning:** pins high-exposure external refs immutably — commit SHAs for third-party CI actions, digests or explicit tags for container base images, integrity-hashed lockfiles for applications — while preserving healthy compatibility ranges in published libraries.
- **Minimal graph delta:** updates manifests and lockfiles through native resolution so only the intended subtree shifts, preferring direct-parent upgrades over transitive overrides and attaching an owner and unwind trigger to any surgical override needed while an upstream parent lags.
- **Environment sync:** aligns coupled definitions across manifests, lockfiles, runtime version files, container definitions, devcontainers and CI matrices so local, container and CI environments resolve the same version floor.

**Undesirable**

- **Floating pin:** referencing mutable floating tags or unpinned branch refs on production container base images, third-party CI actions or external build scripts.
- **Unvetted adoption:** pulling a renamed fork, transferred package, restrictive license flip or unexpected lifecycle-script change without noticing.
- **Lockfile blast:** hand-editing lockfiles or triggering unintended repo-wide transitive drift that obscures the real delta and injects unrelated breakage.
- **Sticky override:** leaving transitive package-manager overrides, resolutions or constraints in place with no unwind trigger after an upstream parent lags.
- **Environment split:** bumping a manifest or local runtime while leaving lockfiles, container definitions, devcontainers or CI matrices pinned to the prior version.
- **Range lock-in:** pinning published library dependency or peer ranges so tightly that downstream consumers hit avoidable conflicts.
- **Vetting theater:** imposing heavy supply-chain forensics on routine trusted patch bumps.

#### Sequencing

Orthogonal upgrades land as separate bisectable green increments while lockstep package families move together, taking mandatory deprecation-bridge hops across wide major spans, keeping bulk mechanical diffs apart from manual semantic edits, and retreating cleanly to green when a target stalls.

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

Call sites, config and tests adapt cleanly to the target contract while external product behavior holds strictly unchanged — auditing silent upstream runtime shifts, avoiding unsafe bypass flags and shims, retiring directly superseded glue and distinguishing test coupling from behavioral change without idiom churn or stealth bug fixes.

*Falls short:* stopping at clean compilation while silent upstream runtime or security-default shifts slip through, forcing green builds with unsafe legacy bypass flags, trusting codemods across dynamic seams, accumulating custom compat shims, blindly rewriting failing test assertions, or silently fixing exposed application bugs and altering product behavior. *Overshoots:* rewriting unaffected working code for optional new idioms or newly introduced features, or sweeping far-horizon soft deprecations outside scope.

Why: compilation proves syntax, not semantics — silent upstream default flips, bypass flags and blind test edits trade visible friction for production regressions, while idiom churn bloats diffs and hides real risk.

**Desirable**

- **Silent-shift audit:** checks primary changelogs and release notes for runtime shifts that survive compilation — changed security, parsing, serialization, concurrency, timezone, ordering or error-shape defaults — adapting affected seams so external product behavior stays invariant.
- **Clean API adaptation:** updates affected call sites and configs directly to the supported target API without unsafe bypass flags or brittle shims, retiring polyfills or compat glue directly superseded by the upgrade and auditing dynamic, reflected, template or middleware edges that compilers and codemods miss.
- **Test-break attribution:** when an upgrade breaks an existing test, distinguishes upstream-internal test coupling, faulty adaptation and genuine product-behavior shifts or exposed pre-existing defects before touching assertions.
- **Behavioral invariance:** keeps external product behavior strictly unchanged, preserving and surfacing pre-existing application bugs exposed by stricter upstream checks rather than silently fixing them or smuggling in new capabilities.

**Undesirable**

- **Compile-only adaptation:** stopping once builds and types pass while silent upstream default, parsing, security, error-shape or runtime shifts go unchecked.
- **Bypass-flag evasion:** forcing green resolution or builds with unsafe legacy escape hatches, disabled verification or suppressed strictness that defeat the security or correctness purpose of the upgrade.
- **Codemod blind spot:** trusting automated codemods without checking dynamic calls, reflection, templates, string keys or middleware order.
- **Shim accretion:** layering custom monkey-patches or wrapper shims over breaking upstream APIs instead of adapting cleanly or pausing when the package is no longer a drop-in fit.
- **Idiom churn:** rewriting working unaffected code to adopt optional new idioms or features of the target release, or sweeping distant soft deprecations outside scope.
- **Defect smuggling:** silently fixing a pre-existing application bug exposed by stricter upstream validation — changing external product behavior under cover of an upgrade — instead of surfacing it for the user's call.

#### Upgrade proof

Final-state verification proves resolved-graph closure, cold lockfile resolution and build parity, unmocked upgraded-seam behavior and proportional footprint sanity, naming unreachable CI or platform transfer bounds honestly without stalling locally or sliding into optimization.

*Falls short:* declaring advisories or deprecations closed from manifest edits while shadowed transitive copies or warnings persist, trusting warm local caches or ambient toolchains, relying on tests that mock out the upgraded library, or missing severe startup, bundle, image or memory regressions. *Overshoots:* stalling local candidate closure trying to emulate unreachable CI-only actions or remote OS and architecture matrices locally, or turning footprint sanity into an open-ended optimization campaign.

Why: manifest edits and warm local tests routinely read green while transitive copies stay vulnerable, cold builds fail or mocked-out libraries hide broken runtime behavior.

**Desirable**

- **Resolved-graph closure:** re-verifies on the final resolved dependency tree and runtime output that targeted advisories, duplicate vulnerable transitive copies and targeted deprecation warnings actually cleared.
- **Cold-resolution parity:** confirms clean install, lockfile resolution and artifact, native-extension or container builds succeed from committed manifests and version pins without warm-cache or ambient-toolchain drift, naming unexecuted OS, architecture, container or CI-only transfer gaps plainly.
- **Real-seam proof:** exercises unmocked execution paths directly touched by the upgraded dependency, runtime or documented behavioral shifts rather than trusting tests that stub the library away.
- **Footprint sanity:** on runtime, compiler, bundler, container base-image or core-framework upgrades, checks proportionally that build health, startup, bundle or image size and memory did not sharply regress without drifting into tuning.

**Undesirable**

- **Phantom closure:** calling an advisory or deprecation fixed after editing a manifest range while a shadowed transitive copy, duplicate version or runtime warning still resolves.
- **Warm-cache pass:** trusting checks that pass only against pre-populated local caches, stale build artifacts or an ambient toolchain instead of cold resolution from committed pins.
- **Mocked-out upgrade:** declaring an upgrade verified when tests stub away the upgraded library, SDK or runtime so shifted API, wire, TLS or default semantics never run.
- **Footprint blind spot:** landing a runtime, bundler, compiler or base-image upgrade with severe image bloat, startup breakage or memory and bundle regressions unnoticed.
- **Remote-matrix stall:** blocking local closure trying to emulate unreachable CI-only workflows, remote platforms or foreign OS and architecture targets locally.

#### Boundaries

Active live exploitation halts immediately for containment, incompatible live crossings, non-drop-in replacements, load-bearing trial unknowns, exposed application bugs and custom runtime defenses route cleanly out, and tractable drop-in upgrades, routine API adaptations and targeted superseded cleanup finish inside upgrade without bouncing upstream.

*Falls short:* bumping locally while active live exploitation burns, landing lockstep breaks across live persisted state, serialized caches, rolling versions, clusters or external consumers, improvising non-drop-in architectural swaps or ad-hoc custom defenses inline, or sprawling into unrelated dead-code cleanup or opportunistic refactoring. *Overshoots:* bouncing straightforward drop-in swaps, routine breaking-API adaptations, compatible manifest, container and CI sync, or removal of directly superseded polyfills or an unused vulnerable local dependency upstream.

Why: crossing live incompatibility, architectural replacement or active-incident borders silently turns routine upkeep into outages or stealth redesigns, while punting tractable drop-in upgrades adds pointless handoff friction.

**Desirable**

- **Active-exploitation gate:** halts local upgrading immediately for live containment whenever an advisory or dependency flaw is actively exploited or causing active live harm now.
- **Live-crossing tripwire:** pauses to route an incompatible live crossing whenever an upgrade breaks live persisted data, schemas, serialized caches, sessions or queues, rolling coexistence, shared clusters, live credential rotations or external consumers, rather than shipping a lockstep break or building migration bridges inline.
- **Drop-in ceiling:** non-drop-in architectural replacements, load-bearing compatibility unknowns calling for a disposable trial, and unpatchable advisories requiring custom local runtime defenses stay outside upgrade — pairing unpatchable advisories with an expiry-bound hold plus handoff rather than improvising swaps or defenses inline.
- **Upgrade boundary:** tractable drop-in upgrades, routine API adaptations, compatible environment sync, and removal of an unused local dependency or polyfill that directly closes the upgrade target finish inside upgrade, closing at a verified local candidate or an explicit expiry-bound hold.

**Undesirable**

- **Bumping in the fire:** spending time bumping dependencies locally while an advisory is actively exploited or causing active live harm instead of halting for immediate live containment.
- **Lockstep live break:** landing a local dependency, runtime or framework upgrade that breaks live persisted state, serialized caches or sessions, rolling coexistence, clusters or external consumers — or building multi-phase migration bridges inline.
- **Stealth swap:** improvising a non-drop-in architectural replacement or bolting ad-hoc runtime security wrappers onto an unpatchable advisory inside an upgrade instead of routing replacement design, a bounded trial or dedicated runtime hardening.
- **Cleanup sprawl:** widening an upgrade into standalone retirement of unrelated dead code, flags or unused dependencies, or opportunistic structural refactoring beyond the minimal adaptation seam.
- **Currency punt:** bouncing a tractable drop-in upgrade, routine API adaptation, compatible environment sync or directly superseded polyfill or unused vulnerable dependency removal upstream.
