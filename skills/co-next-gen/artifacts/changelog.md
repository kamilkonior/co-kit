# Changelog

Changelogs, release notes, and changesets give consumers and operators a truthful, scannable, historically faithful record of observable versioned or batched changes that supports fast, safe upgrade decisions through repository-native conventions.

## Relevance

Changelogs and authored entries earn their keep on consumer- or operator-observable deltas — translating work into self-standing, net-compressed outcomes in the affected surface's vocabulary, leaving unobservable internal churn unlogged.

**Desirable**

- Consumer-surface framing
- Net-delta compression
- Symptom-led fix entry

**Undesirable**

- Commit-log dump
- Internal-churn noise
- Intra-release whipsaw
- Opaque dependency bump
- PR-coupled fragment
- Ceremonial empty entry

## Accuracy

Claims, package scopes, and version bumps anchor to the shipped diff from the last published baseline — catching implicit default, behavioral, runtime-floor, and dependency shifts, separating intended breaks from regressions, and matching the repository's versioning contract.

**Desirable**

- Published-baseline diff
- Implicit-shift check

**Undesirable**

- Commit-message faith
- Unlisted breaking shift
- Version-bump mismatch
- Phantom release claim
- Monorepo cascade miss
- Normalized accidental break
- Breaking-label inflation

## Actionability

Breaking changes, security fixes, deprecations, and upgrade prerequisites stand out unmistakably within the repository's format — naming affected surfaces, before-and-after cues, and migration paths or dedicated guides, with only agreed removal horizons.

**Desirable**

- Before-and-after cue
- Actionable deprecation

**Undesirable**

- Buried hazard
- Actionless breaking note
- Hidden upgrade cliff
- Orphaned deprecation
- Inline migration playbook
- Invented removal horizon

## Disclosure

Internal, customer, embargoed, exploit, and unconsented details stay inside the audience boundary, while security fixes carry urgent defender signal — impact class, affected scope, fixed target, and advisory links where issued.

**Desirable**

- Defender-actionable notice
- Audience-bounded redaction

**Undesirable**

- Stealth security fix
- Missing affected scope
- Weaponized release note
- Premature embargo breach
- Internal-reference leak
- Security-banner theater

## Chronology

Unshipped work stays staged until release while published history remains lineage-truthful and never silently rewritten — rolling prereleases into cumulative stable deltas, isolating maintenance lines, and annotating recalls or late errata explicitly.

**Desirable**

- Unshipped staging
- Cumulative prerelease rollup

**Undesirable**

- Premature release stamp
- Stale staging residue
- Prerelease-fragmented stable
- Backport-line bleed
- Published-version rewrite
- Retroactive history reformat

## Publication

Entries flow through the repository's canonical pipeline and machine-parsed conventions — curating upstream inputs before generation and projecting consistent facts across changelogs, release pages, and package notes at surface-fit altitude.

**Desirable**

- Upstream-curated pipeline
- Single-source projection

**Undesirable**

- Raw-generator surrender
- Pipeline-bypass edit
- Parser-breaking drift
- Stale compare anchor
- Release-channel divergence
