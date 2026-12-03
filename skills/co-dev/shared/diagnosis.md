# Diagnosis

A failure is isolated and its cause is proved from direct evidence before it is answered — stopping at the actionable fault boundary, or at a targeted probe when available evidence cannot settle it cheaply.

*Falls short:* fixes are guessed, symptoms or flakes are masked, or downstream cascades and coincidences stand in for a proved cause. *Overshoots:* investigation digs past the actionable fault boundary, over-minimises a reproducer after the mechanism is clear, or stalls chasing an airtight local reproducer when existing traces or a targeted probe suffice.

Why: answering a symptom or a guess leaves the real fault alive to return in another shape, while digging past the actionable boundary or chasing unreachable reproductions stalls action once enough is known to act or instrument.

**Desirable**

- **First failure:** investigation traces past cascading downstream errors, timeouts and wrapper messages to the earliest failing signal in the timeline.
- **Minimal reproduction:** where reproducible, the failure is triggered reliably in the cheapest case that still isolates it, without polishing past what reveals the cause.
- **Root cause analysis:** a failure is traced to the underlying defect or broken invariant, not stopped at the crash site, error message or proximate cause.
- **Bisect:** the search space — commits, pipeline stages, test order, config or inputs — is cut in half at each step rather than searched linearly.
- **Differential diagnosis:** the failing case is contrasted against the closest working case (host, version, input or environment) to isolate what actually differs.
- **Crucial experiment:** a check is chosen to distinguish between competing explanations rather than only confirm the favoured one.
- **One change at a time:** one variable or explanation is tested at a time, so that what moved the needle is known.
- **Actionable boundary:** investigation identifies which seam or layer owns the fault and stops once the cause is proved cleanly enough to act on or hand off.

**Undesirable**

- **Shotgun debugging:** changes or retries are tried at random hoping the failure disappears.
- **Band-aid:** the error or flake is silenced or patched at the symptom while its underlying cause stays alive.
- **Cascade chasing:** debugging secondary downstream exceptions, retries or wrapped messages instead of the earliest break that triggered them.
- **Post hoc fallacy:** blaming a recent change or nearby event by timing alone without proving the causal link.
- **Red herring:** declaring a nearby oddity or unrelated bug the cause without proving reachability and mechanism for this failure.
- **Premature diagnosis:** locking onto the first plausible explanation before competing mechanisms are ruled out or contradicting symptoms are accounted for.
- **Observer effect:** the act of inspecting, logging or stepping hides, shifts or distorts the failure.
- **Repro fixation:** insisting on an airtight local reproducer for a transient, flaky or environment-bound failure when existing traces already narrow the cause or point to a targeted probe.
- **Infinite regress:** investigation digs layers past the actionable fault boundary after the cause is already clear enough to act on.
