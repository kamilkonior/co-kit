# Modularity

Complexity is absorbed behind clean boundaries rather than spread across the system: each part hides real work behind a narrow, clear interface and keeps changes local, without fragmenting cohesive work into thin wrappers or speculative layers.

*Falls short:* complexity leaks across boundaries: interfaces expose internals, concerns tangle, dependencies cycle or flow toward volatile details, simple changes ripple widely, and callers carry knowledge or knobs they should not need. *Overshoots:* cohesive work is fragmented into thin wrappers, pass-throughs or speculative layers that add indirection without hiding real complexity.

Why: complexity compounds with every change, and every leak or hollow layer taxes everyone who works on the system afterwards.

**Desirable**

- **Deep module:** a module hides substantial complexity behind a narrow, clear interface.
- **Information hiding:** each part encapsulates its design decisions and internal state so nothing outside depends on or mutates them, exposing only what callers genuinely need.
- **Pull complexity downwards:** implementation complexity is absorbed inside the module, with sensible defaults, rather than pushed onto callers as extra steps or configuration knobs.
- **High cohesion, low coupling:** what shares knowledge or changes for the same reason lives together; what changes independently sits behind a narrow boundary.
- **Stable dependencies:** dependencies flow one way — from volatile outer details toward a stable core — without cycles that lock parts together.
- **Different layer, different abstraction:** each layer presents a distinct concept from the one below it rather than forwarding calls under another name.
- **Functional core, imperative shell:** core decision logic is separated from I/O, transport and infrastructure side effects at the edges so rules can be understood and tested without wiring the outside world.
- **Occam's razor:** no more boundaries, layers or moving parts than the problem requires, collapsing needless indirection as readily as carving seams.

**Undesirable**

- **Shallow module:** an interface is nearly as complex as its implementation, adding indirection without hiding real work.
- **Pass-through:** a layer, wrapper or parameter exists only to forward calls or data onward without adding abstraction.
- **Speculative generality:** hooks, generic interfaces or extension layers are added for hypothetical future variation that no current need calls for.
- **Information leakage:** the same design decision or internal knowledge is reflected in multiple places, coupling them silently.
- **Temporal decomposition:** structure follows the order steps run in time rather than the knowledge each part owns, spreading the same internals across every step.
- **Change amplification:** a simple logical change forces edits across many unrelated places.
- **Circular dependency:** parts depend on each other in a cycle so none can be understood, tested or changed independently.
- **Leaky abstraction:** callers must know or work around how an abstraction is implemented in order to use it safely.
- **Complecting:** unrelated concerns are braided together so neither can be understood, tested or changed alone.
- **God object:** one sprawling module or service centralizes unrelated responsibilities and state until every change and caller couples to it.
