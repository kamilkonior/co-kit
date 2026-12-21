# Robustness

The system holds up under real-world inputs, untrusted boundaries, unexpected failures, and resource limits — parsing once at the boundary, failing closed on integrity and loudly on broken invariants — without burying trusted internals in redundant checks or armoring against impossible failures.

## Desirable

- Edge cases
- Trust boundary
- Parse, don't validate
- Make illegal states unrepresentable
- Bounded resources
- Fail-safe
- Graceful degradation
- Fail loudly

## Undesirable

- Happy path
- Resource leak
- Fail open
- Silent failure
- Primitive obsession
- Shotgun parsing
- Exception proliferation
- Fortress syndrome
