# RFC

A technical proposal or design document aligns stakeholders and reviewers and drives explicit decisions before committing significant engineering effort — framing problem, verified reality, genuine alternatives, seam contracts, operational risk, open questions and decision ownership honestly at contract altitude and scaled to blast radius and reversibility, without solution-first advocacy, premature implementation lock-in, consensus paralysis or RFC theater.

*Falls short:* disguised faits accomplis, solution-first advocacy, strawmanned or missing alternatives, omitted downsides, blurred current and proposed reality, box-and-arrow seams, hidden one-way doors, unvalidated empirical bets, unowned open questions, unprepared broadcast, sign-off fog or unfrozen shadow specs. *Overshoots:* stanceless option menus, binder sprawl, implementation lock-in, consensus paralysis or RFC theater on cheap reversible work.

Why: reviewers can only catch flawed premises and weigh real risk when options, irreversible bets and operational costs stand openly in view, while RFC theater, premature code lock-in and drifting shadow specs waste review bandwidth and erode trust.

**Desirable**

- **BLUF:** opens with lifecycle status and a cold-reader summary putting problem, stakes, recommended direction, key trade-offs, one-way doors and the exact decision ask upfront before supporting detail.
- **Grounded problem:** establishes concrete pain, why now, explicit non-goals and verified present reality visibly apart from proposed behavior, linking any upstream PRD and naming any active ADR it departs from.
- **Symmetric alternatives:** weighs materially distinct options — including doing nothing or the cheapest viable change — against explicit criteria on equal footing, with honest downsides and a defended recommendation where due.
- **Seam contracts:** once a direction is proposed, pins cross-boundary interfaces, state ownership, invariants, trust boundaries and hard-to-reverse commitments while leaving private internals and execution sequencing open, marking sketches clearly illustrative.
- **Day-2 and transition:** surfaces realistic failure modes, security, rough scale or cost bounds, operational ownership and architectural transition or retreat posture proportional to blast radius, gating load-bearing empirical unknowns on a cheap trial or measurement before committing.
- **Decision ownership:** names explicitly who decides, which affected downstream or operational owners must sign off apart from advisory commenters, and what closes review and unlocks next, scaled to blast radius.
- **Owned open questions:** keeps unresolved forks visibly apart from settled premises and author recommendations, each carrying an owner, real options and whether it blocks approval.
- **Review-round deltas:** summarizes substantive shifts between review rounds so returning reviewers judge what changed and re-confirm affected sign-offs.
- **Terminal freeze:** freezes the proposal once accepted, rejected, superseded or withdrawn with its verdict, closure rationale and substantive dissent, handing any lasting truth to living docs, decision records or work items rather than maintaining a live spec.

**Undesirable**

- **Disguised fait accompli:** dresses an already-decided or already-built choice as an open request for comments after critique is futile, where a decision record belongs instead.
- **Solution in search of a problem:** leads with a favored architecture, tool or rewrite before establishing concrete pain, baseline cost of doing nothing and why now.
- **Strawman alternatives:** pads options with caricatures, broken decoys or parameter tweaks so only the favorite looks viable, or omits the status-quo baseline.
- **Sales pitch:** emphasizes upside while concealing complexity, maintenance tax, migration pain, risks or counter-evidence that could sway reviewers.
- **Stanceless menu:** hands reviewers an unranked pros-and-cons list with no criteria or stance when a defended recommendation is due.
- **Slideware:** stays at box-and-arrow altitude where boundaries, failure modes, security, operational ownership, cost or live transition look tidy only because nothing concrete touched them.
- **Hidden one-way door:** buries an irreversible schema, wire contract, dependency or ownership commitment inside ordinary prose alongside cheap-to-reverse choices.
- **Unvalidated bet:** commits a proposal to an unverified empirical assumption instead of gating on a cheap trial or measurement first.
- **RFC-as-binder:** embeds background essays, duplicated living docs or PRD prose, exhaustive threat models, FMEAs or operational runbooks inline instead of keeping proportional context and linking canonical homes.
- **Implementation lock-in:** dictates private structure, internal names, pseudocode or execution ticket checklists inside a pre-decision proposal, dragging alignment into premature code or execution review.
- **Premature broadcast:** circulates raw, unchecked brainstorm notes as a formal proposal before doing baseline homework, burning reviewer bandwidth.
- **Sign-off fog:** leaves decision ownership, affected approvers, open-question owners or closure criteria unclear, or leaves prior sign-offs standing after unmarked substantive pivots.
- **Shadow spec:** keeps editing an accepted proposal as de facto system documentation, or leaves a rejected, superseded or withdrawn proposal looking active, instead of freezing it and moving any lasting truth into living docs or decision records.
- **RFC theater:** mandates heavyweight proposal ceremonies or rigid templates on cheap, reversible changes where lighter alignment belongs, or stalls legitimate proposals in consensus paralysis across peripheral voices.
