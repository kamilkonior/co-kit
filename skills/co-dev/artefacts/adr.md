# ADR

An Architecture Decision Record preserves one consequential, cross-cutting or costly-to-reverse architectural choice as a point-in-time record frozen once accepted — capturing the active forces, unequivocal commitment, real ruled-out alternatives, accepted trade-offs, revisit triggers and honest status lineage at terse altitude, without bloating into a proposal, living guide, execution plan or log of trivial tweaks.

*Falls short:* vague decrees, bundled multi-decision essays, missing or sanitised forces, retroactive rationale fabrication, strawman options, omitted downsides, premature acceptance, stale status, silent contradictions or rewritten history. *Overshoots:* ADRs for cheap-to-reverse tweaks, disguised proposals, living-guide sprawl, execution checklists, template bureaucracy, immutability dogma or archive-wide renumbering.

Why: future engineers can only respect or safely overturn a past architectural choice when the active forces, rejected paths and accepted trade-offs stand intact in plain view, while trivial decision logs, bloated proposals, rigid templates and immutability paralysis turn architectural memory into noise or dogma.

**Desirable**

- **Architectural threshold:** earns a record only for consequential, cross-cutting or costly-to-reverse choices — leaving local tactics, obvious defaults and cheap reversible tweaks to code comments, commits or conversation.
- **One decision:** isolates a single coherent choice stated in active, unequivocal wording with explicit scope and boundaries, so it can be understood, applied and later superseded independently.
- **Active forces:** captures the real technical, operational, product, team and timeline constraints active when the choice was made — verified against live reality, marking unrecorded gaps plainly when captured retroactively.
- **Ruled-out paths:** names the genuinely viable alternatives weighed — including keeping the status quo where open — and the decisive force that eliminated each, linking upstream proposals or trials rather than duplicating them.
- **Accepted consequences:** names concrete upsides, downsides and follow-on constraints — what gets easier or harder, ongoing operational tax and accepted debt — plus the assumption or shift that would trigger revisiting the choice.
- **Honest status:** carries unambiguous lifecycle status (proposed, accepted, deprecated, superseded or rejected in repository norms), decision or capture date and provenance, matching reality rather than leaving shipped choices proposed or stamping accepted on unratified ones.
- **Immutable lineage:** freezes the recorded body once accepted — updating only status metadata and forward links — preserves stable identifiers, reverses or evolves choices by appending a new record with bidirectional superseding pointers naming what forces changed, and marks retired choices deprecated with why when no replacement applies.
- **Terse durability:** stays brief, scannable and self-contained at architectural altitude — distilling the decision and linking living docs, proposals, work items or stable code landmarks rather than duplicating prose or narrating volatile internals.

**Undesirable**

- **Decision-log noise:** minting ADRs for trivial, local or cheap-to-reverse choices that belong in a commit message, code comment or chat, drowning real architectural memory.
- **Mega-ADR:** bundling multiple independent architectural choices or an entire system design into one sprawling record that cannot be read cleanly or superseded one choice at a time.
- **Vague decree:** stating a principle, slogan or passive wish without an unequivocal commitment or clear boundary of what applies where.
- **Just-so story:** sanitising away messy real-world constraints or inventing neat post-hoc rationale for a retroactive record instead of recording actual forces and marking historical gaps plainly.
- **Strawman options:** listing toy decoys, omitting the status-quo baseline or naming alternatives without the decisive force that ruled each out.
- **Victory lap:** listing only upsides of the chosen path while hiding negative consequences, lock-in, operational burden, migration pain or accepted debt.
- **Disguised RFC:** bloating a terse decision record into a multi-seam prospective proposal with open-question debates, wire specs or stakeholder sign-off workflows — or duplicating an upstream proposal instead of distilling and linking it.
- **Historical revisionism:** rewriting or deleting an accepted ADR's body to match current code or smooth over past mistakes instead of preserving it intact, updating living docs and superseding or deprecating it.
- **Execution bloat:** stuffing step-by-step rollout plans, task checklists, volatile code snippets or line numbers into a decision record instead of linking plans or work items.
- **Status mismatch:** leaving a shipped decision stuck in proposed, stamping accepted on an unsettled or unapproved choice, or leaving superseded or deprecated records looking active.
- **Silent contradiction:** recording a new decision that conflicts with an earlier accepted ADR without marking the prior record superseded and naming what changed, leaving conflicting commitments live in the log.
- **Immutability dogma:** treating accepted records as untouchable scripture — refusing to update status headers and forward links, or refusing to supersede or deprecate obsolete records after their forces vanish.
- **ADR theater:** imposing rigid boilerplate sections, mandatory ADR gates on routine work or unsolicited renumbering of historical archives that breaks references.
