# Security

An external vulnerability disclosure artefact — spanning standing policies such as SECURITY.md or RFC 9116 security.txt and concrete advisories such as GHSA, CVE or security bulletins — sets a safe private intake contract for reporters and gives defenders exact exposure bounds, calibrated impact and actionable upgrade or mitigation paths, scaled to exposure without zero-day leaks, policy fabrication, stealth fixes, advisory inflation, version-table rot or disclosure theater.

*Falls short:* public zero-day leaks, broken or expired intake channels, rotting version tables, fabricated policy terms, hand-wavy ranges, stealth fixes, unactionable advisories, weaponised exploit dumps, unconsented attribution or frozen wrong advisories. *Overshoots:* advisory inflation, over-broad ranges, disclosure theater on modest projects, security-by-obscurity fog, embargo hoarding or advisory-as-postmortem sprawl.

Why: researchers report privately only when channels work and terms are honest, and defenders patch urgently only when affected ranges, impact and actions stand in plain view — while leaks, stealth fixes, fabricated promises, noisy advisories and disclosure theater arm attackers, erode trust or blind ecosystems.

**Desirable**

- **Private intake channel:** offers a verified confidential path — forge private vulnerability reporting, dedicated security address or encrypted intake — steering reports off public issues and PRs; verifies live links, unexpired PGP keys and RFC 9116 security.txt contact, canonical and bounded expiry fields, aligning security.txt and SECURITY.md at canonical repo, org-wide or web homes without drifting copies.
- **Supported-version truth:** grounds supported branches, release lines and end-of-life cutoffs in live branches, tags and maintenance reality — favouring durable version-line rules over hand-enumerated patch tables that rot each release, and marking unmaintained or end-of-life repos candidly.
- **Scope and honest terms:** separates in-scope security boundaries from excluded classes — non-security bugs, end-of-life lines, unsupported setups, third-party services or out-of-model claims — aligned to the threat model, stating response cadence, embargo norms, CVE handling, safe harbour or bounties only when owner-approved rather than inventing SLAs, legal promises or programmes from templates.
- **Affected-range precision:** pins package coordinates, ecosystems, vulnerable intervals, backports and fixed tags — verified against fix diffs, git ancestry and releases — plus vulnerable configs or platforms so defenders and scanners across GHSA, CVE or OSV neither miss exposed versions nor flood safe consumers.
- **Calibrated severity and bar:** earns an advisory or CVE only for genuine in-model flaws rather than non-security bugs, unreachable scanner noise or dev-only churn, while refusing to hide real fixes as routine patches — stating concrete consequence, attacker capability, preconditions and calibrated severity.
- **Actionable defender path:** leads with the patched version and breaking caveats alongside verified workarounds, mitigations or exposure checks where upgrading is blocked — stating when none exists — and discloses unpatched, won't-fix or end-of-life exposures candidly so operators can isolate or migrate.
- **Embargo and release sync:** keeps unpatched flaws private across issues, branches, PRs, commits, changelogs and drafts — staging fixes privately, confirming patched artefacts are live ahead of or synced with publication, interrupting and accelerating guidance on active exploitation or public leaks rather than hoarding embargoes behind CVE bureaucracy, and giving clear root-cause detail without weaponised exploit recipes during patch windows.
- **Reporter credit consent:** credits discoverers under their chosen name, handle or affiliation only with explicit consent, honouring anonymity and excluding private addresses, correspondence and unconsented personal details.
- **Post-publication stewardship:** keeps published advisories durable and linkable via dated errata, range expansions, bypass addenda, late CVE links or retractions rather than silent rewrites or abandoned mistakes.
- **Proportional footprint:** scales from a concise README block or org-wide default on modest tools or internal repos to standalone policies and advisories where exposure warrants, linking changelogs, upgrade guides and public postmortems instead of embedding threat models, 3 AM runbooks, full release notes or incident transcripts.

**Undesirable**

- **Public zero-day leak:** exposes an unpatched flaw in public issues, PRs, branches, commits, release notes, advisories or drafts before patched artefacts are live and embargo lifts, or names unpatched sister surfaces early.
- **Broken intake channel:** points reporters at public trackers, dead addresses, bounced forms, expired PGP keys or security.txt files with lapsed expiry dates.
- **Version-table rot:** hand-enumerates patch versions in SECURITY.md or leaves supported-version tables contradicting live branches, releases or archived status.
- **Policy fabrication:** invents unapproved safe-harbour clauses, SLAs, embargo windows, bounties or compliance claims from templates instead of confirming owner posture.
- **Hand-wavy affected range:** writes vague prose like "older versions" or unverified bounds that miss backports, omit ecosystem coordinates or break CVE, GHSA and OSV matching.
- **Stealth security fix:** hides a real vulnerability patch as a routine refactor or bug fix with no advisory or notice, blinding operators and scanners.
- **Unactionable advisory:** states an abstract flaw without patched versions, breaking caveats, exposure checks or verified workarounds, or omits candid notice for unpatched, won't-fix or end-of-life flaws.
- **Exploit weaponisation:** publishes ready-to-fire exploit payloads or zero-day recipes during patch windows where root cause, impact and mitigation suffice, or exposes internal security topology or customer data.
- **Unconsented attribution:** publishes a reporter's name, handle, affiliation, email or raw report without consent, overrides anonymity or drops agreed credit.
- **Frozen wrong advisory:** leaves an advisory with wrong ranges, a bypassed fix, a missing CVE link or a false claim — or rewrites it silently without dated errata or retraction.
- **Advisory inflation:** mints CVEs or high-severity advisories for non-security bugs, unreachable scanner hits, dev-only dependencies, out-of-model claims or trivia, or inflates low-impact flaws.
- **Over-broad range:** marks safe versions, unaffected platforms or untouched packages vulnerable from lazy bounding, flooding unaffected consumers with false scanner alarms.
- **Disclosure theater:** cargo-cults enterprise manuals, triage matrices, PGP ceremonies, security.txt plumbing or standalone SECURITY.md files onto modest tools or internal repos where a README block or org-wide default fits.
- **Security-by-obscurity fog:** strips root cause, affected surfaces, preconditions or honest impact from a post-patch advisory until defenders cannot judge risk or verify fixes, or hoards an embargo past active exploitation or public leaks waiting on CVE bureaucracy.
- **Advisory-as-postmortem:** dumps internal timelines, local-rationality narratives, threat-model attack trees, 3 AM runbooks or full release notes into a policy or advisory instead of linking canonical homes.
