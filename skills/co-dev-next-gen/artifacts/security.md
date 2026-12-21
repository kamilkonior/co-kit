# Security

External vulnerability disclosure policies and security advisories direct good-faith finders safely to maintainers and give defenders exact exposure bounds, verified remediation, and responsibly coordinated notice — without premature leaks, invented commitments, or advisory noise.

## Intake and policy

Standing disclosure policies (`SECURITY.md`, RFC 9116 `security.txt`) steer finders onto verified confidential channels (including forge private reporting) at the canonical repo or org level, grounding version-support rules, threat-model non-goals, and any SLA, safe-harbor, or bounty pledges in live maintenance reality and explicit owner approval.

**Desirable**

- Verified private intake
- Org-level inheritance
- RFC 9116 hygiene
- Lifecycle support rules
- Threat-model non-goals

**Undesirable**

- Public-issue trap
- Dead intake channel
- Expired security.txt
- Org-policy shadow
- Placeholder residue
- Version-table rot
- Policy fabrication
- Hostile intake friction
- Compliance-brochure sprawl

## Warrant and exposure

Advisories, CVEs, and hosted security bulletins issue in a form matching how the software is distributed — strictly for verified shipped or live trust-boundary flaws (covering self-discovered and bundled dependencies while leaving visible upstream flaws and non-security bugs out or answered via VEX non-impact), anchoring applicable coordinates, branch-wide version bounds or exposure windows, prerequisites, plain operational impact, any root-class CWE or severity score, and any non-impact or exploitation-status claims in direct evidence.

**Desirable**

- Trust-boundary warrant
- Bundled-dep coverage
- Distribution-fit form
- History-verified bounds
- Prerequisite-grounded impact
- Contextualized CVSS
- VEX non-impact

**Undesirable**

- Stealth security fix
- Unflagged bundled dep
- Under-scoped range
- Prerequisite omission
- Euphemistic impact
- Score-prose contradiction
- Generic CWE
- Advisory inflation
- Duplicate downstream CVE
- Over-broad range
- CVSS hype
- Unfounded reassurance

## Remediation and closure

Affected operators receive exact patched versions per supported line — flagging opt-in activation requirements and breaking shifts while linking out rather than absorbing migration guides — alongside verified bounded workarounds (or an honest statement when none hold), harmless fix checks, and required post-patch rotation, revocation, rebuilds, or targeted IoCs whenever prior compromise is plausible.

**Desirable**

- Branch-complete remediation
- Opt-in activation callout
- Bounded workaround
- Post-patch closure
- Safe fix check

**Undesirable**

- Missed backport line
- Upgrade-only myopia
- Silent dormant fix
- Bypassable workaround
- Missing post-patch cleanup
- Migration-guide sprawl
- Scorched-earth panic
- Speculative IoCs

## Embargo and disclosure

Non-public unpatched flaw details stay strictly in private staging until patched artifacts are live and owner-approved embargo lifts — breaking embargo under active exploitation or public leaks to escalate containment and prepare an owner-approved mitigation-first bulletin — releasing defender-grade non-weaponized detail with consented attribution and victim privacy.

**Desirable**

- Private embargo staging
- Fix-before-broadcast sync
- Mitigation-first bulletin
- Defender-grade detail
- Reporter credit consent

**Undesirable**

- Public zero-day leak
- N-day commit gap
- Premature broadcast
- Turnkey exploit cookbook
- Unconsented attribution
- Active-exploit silence
- Embargo stonewalling
- Security-by-obscurity fog

## Lineage and feeds

Published advisories remain anchored to one canonical record kept in sync across downstream feeds, recording material post-release corrections as dated errata and issuing distinct re-alerts whenever an initial fix proves incomplete.

**Desirable**

- Canonical feed parity
- Dated errata
- Incomplete-fix re-alert

**Undesirable**

- Cross-surface drift
- Frozen wrong advisory
- Silent advisory rewrite
- Zombie incomplete fix
