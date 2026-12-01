# Troubleshooting

A user- or integrator-facing troubleshooting guide or error catalogue — such as TROUBLESHOOTING.md, an error-code reference or a symptom-to-fix guide — helps downstream users, integrators or self-hosted operators search an exact failure, isolate its cause via cheap read-only checks, apply a verified safe fix or collect a minimal redacted escalation bundle, grounded in live error sources and supported release lines without paraphrased headings, invented codes, generic platitudes, unsafe hacks, topology leaks, bug-hiding workarounds, FAQ sprawl or troubleshooting theater.

*Falls short:* paraphrased headings, invented errors, generic non-answers, guess-and-try lists, destructive hacks, security-bypass fixes, leaky or dead-end escalations, stale error rot, internal topology bleed or bug-hiding workarounds. *Overshoots:* error-enum dumps, diagnostic labyrinths, support-dossier bloat, premature error erasure, workaround refusal, FAQ dumpster sprawl or troubleshooting theater.

Why: frustrated users paste exact failure strings hoping to self-serve in minutes — paraphrased headings, vague platitudes, unsafe hacks and leaky or dead-end escalations waste time or cause harm, while uncurated error dumps, decision-tree mazes, premature deletion and FAQ sprawl bury answers in upkeep.

**Desirable**

- **Verbatim searchable entry:** anchors entries in exact error strings, machine codes, exit codes, status pairs or clear symptoms from live source — stripping volatile timestamps, line numbers, identifiers or host paths — with version, OS or deployment scope and non-match bounds.
- **Catalogue and symptom shape:** fits layout to how failures surface — stable, linkable error-code entries from live registries or doc sources so runtime errors can link straight to them, alongside symptom-first entries for hangs, silent drops or wrong output — without dumping unreachable internal exceptions or self-explanatory validation errors.
- **Multi-cause isolation:** when one error or symptom masks several causes, ranks causes by likelihood and check cost and puts cheap, read-only discriminating checks — exact command, config check or log cue with what each rules in or out — ahead of fixes, jumping straight to fixes on single-cause faults.
- **Safe verified remediation:** gives the minimal verified fix grounded in live flags, configs and commands — scoped by OS, runtime or version where it matters — paired with a confirmation cue proving recovery; favours non-destructive fixes first, places data-loss warnings and backups ahead of state, cache or database resets, and never advises TLS, auth, signature, firewall or world-writable bypasses, without piling rollback ceremony onto cheap local edits.
- **Redacted escalation bundle:** closes unresolved paths with cheap, read-only commands for the essential packet — versions, minimal reproducer and bounded log slice — with explicit redaction cues keeping tokens, keys, cookies, raw environment dumps and PII out of public issues or support tickets, routing suspected vulnerabilities to private security disclosure without demanding exhaustive dossiers.
- **Versioned error lifecycle:** keeps error strings, flags and fixes aligned to live code with affected and fixed-in tags — retaining entries for still-supported older release lines, pruning retired end-of-life errors cleanly, and keeping anchors or redirects intact where shipped errors link into docs.
- **Consumer-side perimeter:** writes strictly from what the target user, integrator or self-hosted operator can observe and control, keeping private vendor services, internal topology, private dashboards, internal channels and unshipped flags out of external guides without sanitising real diagnostics into fog.
- **Candid workaround bridge:** documents recurring live failures and verified workarounds today — marking known defects with tracking or fixed-in pointers — while flagging fixable bugs, hostile defaults and cryptic error messages for upstream fixes rather than hiding them in prose or refusing interim coverage.
- **Scoped guide footprint:** scales from a compact README section — or recommending clearer inline errors upstream — on modest tools to a standalone TROUBLESHOOTING.md or error catalogue once warranted — linking READMEs, API references, upgrade guides, contributor guides, security policies, postmortems and 3 AM runbooks rather than absorbing FAQ sprawl or internal ops, editing surgically to preserve field caveats.

**Undesirable**

- **Paraphrased heading:** rewrites verbatim errors or drops machine and exit codes into vague titles such as "Authentication issues", or omits version, platform or non-match bounds.
- **Invented error:** fabricates error codes, strings, exit codes, flags or fixes from memory instead of checking live definitions, handlers or runtime output.
- **Generic non-answer:** offers empty platitudes — "check your config", "verify your network", "check permissions" or "restart" — with no concrete signal, command or confirmation cue.
- **Guess-and-try list:** lists unranked competing fixes for a multi-cause symptom without read-only discriminating checks to isolate which cause applies.
- **Destructive hack:** jumps to wiping data directories, dropping databases or nuking caches ahead of narrower fixes or without upfront data-loss warnings, backups and recovery paths.
- **Security-bypass fix:** advises disabling TLS verification, auth, signatures or firewalls, or setting world-writable permissions instead of fixing the underlying fault.
- **Leaky or dead-end escalation:** asks for raw environment dumps, full configs or unredacted traces that leak secrets or PII into public issues or support tickets, or ends at a bare "open an issue" or "contact support" dead end with no bundle spec.
- **Stale error rot:** leaves renamed, removed or fixed errors, obsolete flags and broken workarounds looking current, or breaks anchors emitted by shipped errors.
- **Internal topology bleed:** leaks vendor services, internal queues or databases, private dashboards, internal channels or unshipped flags into external guides.
- **Bug-hiding workaround:** papers over fixable bugs, broken defaults or cryptic errors with permanent prose without flagging the upstream fix, or disguises workarounds as intended usage.
- **Error-enum dump:** mirrors every internal exception, self-explanatory validation error, unreachable assertion or volatile stack trace into public docs instead of curating real user failures.
- **Diagnostic labyrinth:** turns single-cause faults into decision-tree mazes or debugging tutorials.
- **Support-dossier bloat:** demands exhaustive log archives, heap dumps or heavyweight dossiers where versions, minimal reproducer and a bounded redacted log slice suffice.
- **Premature error erasure:** deletes entries for errors still emitted by supported older release lines before end of life, blinding users searching shipped strings.
- **Workaround refusal:** refuses to document a recurring live failure or safe interim workaround today because the bug or error message should be fixed in code.
- **FAQ dumpster:** turns the guide into a catch-all for how-tos, quickstarts, API tables, upgrade diffs, contributor setup, incident timelines or 3 AM runbooks instead of linking canonical homes.
- **Troubleshooting theater:** mints a standalone TROUBLESHOOTING.md or error portal where a compact README section or an upstream error-message fix suffices, pads cheap local edits with production rollback ceremony, or clobbers field caveats under boilerplate.
