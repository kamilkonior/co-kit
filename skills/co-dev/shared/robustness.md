# Robustness

The system holds up under real-world inputs, untrusted boundaries, concurrency, partial failure and resource limits without armouring against what cannot happen here.

*Falls short:* it works on the happy path, and real use, misuse, partial failure or load breaks it. *Overshoots:* trusted internals are buried in redundant checks, speculative armouring or defences against threats that cannot happen here.

Why: real use is never only the case the author had in mind, and what breaks there falls on whoever relies on it — while speculative defences obscure logic, mask bugs behind fallbacks and add failure modes of their own.

**Desirable**

- **Edge cases:** realistic boundary values, empty, malformed or out-of-order inputs, and failures that can occur here are handled deliberately.
- **Trust boundary:** where trust changes is explicit — untrusted inputs are checked on entry, and data crossing into interpreters or external sinks is parameterised or sanitised.
- **Parse, don't validate:** untrusted input is turned once at the boundary into a structured, valid representation so downstream code relies on it instead of re-checking.
- **Make illegal states unrepresentable:** types, schemas and data structures are shaped so invalid combinations cannot be constructed, eliminating whole classes of runtime checks.
- **Threat modeling:** proportional to exposure and blast radius, who could misuse the system or exhaust its resources and how is thought through.
- **Bounded resources:** time, payloads, expansion, memory, concurrency and retries carry explicit caps with safe defaults so slow peers or abusive callers cannot exhaust the system.
- **Idempotency:** operations that may be retried, redelivered or re-run produce the same result without duplicate side effects.
- **Fail-safe:** security and integrity checks fail closed, and multi-step mutations complete atomically or roll back so partial failure leaves a harmless, consistent state.
- **Graceful degradation:** when a non-critical dependency fails, what does not need it keeps working visibly without bypassing security or integrity invariants.
- **Fail loudly:** broken invariants and errors surface early rather than limping onward with corrupt state, carrying actionable context inside the boundary and sanitised errors across untrusted ones.

**Undesirable**

- **Happy path:** only the main case is handled, and the rest is taken to work.
- **Race condition:** the result depends on timing or interleaving through check-then-act windows, lost updates or unsynchronised shared state.
- **Resource leak:** handles, connections, locks, memory or background work acquired along a path go unreleased on error, timeout or cancellation.
- **Fail open:** when a security, authorisation or integrity check cannot be made, what it guards is let through.
- **Silent failure:** an error is caught and dropped, hidden behind a bogus default, or degraded with no visible signal.
- **Primitive obsession:** domain states, identifiers or constraints travel as raw strings, numbers or booleans, letting invalid values pass and forcing repeated checks.
- **Shotgun parsing:** input checking is mixed with processing logic or repeated inconsistently across layers instead of parsed once at the boundary, leaving partial state on failure.
- **Exception proliferation:** callers are forced to handle a sprawl of fine-grained or unactionable errors.
- **Security theater:** a protection is added that looks safe and stops nothing.
- **Fortress syndrome:** trusted internals carry redundant defensive checks, or speculative armouring guards against out-of-model threats until defensive weight obscures logic and adds failure modes of its own.
