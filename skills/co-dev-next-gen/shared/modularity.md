# Modularity

Complexity is absorbed behind clean boundaries rather than spread across the system — each part hides real work and sensible defaults behind a narrow interface, keeps dependencies acyclic and flowing toward a stable core, and keeps changes local without fragmenting cohesive work into thin wrappers or speculative layers.

## Desirable

- Deep modules (Ousterhout)
- Information hiding
- Pull complexity downwards
- High cohesion, low coupling
- Stable dependencies
- Different layer, different abstraction
- Functional core, imperative shell
- Occam's razor

## Undesirable

- Shallow modules
- Pass-throughs
- Speculative generality
- Information leakage
- Temporal decomposition
- Change amplification
- Circular dependency
- Leaky abstraction
- Complecting (Hickey)
- God object
