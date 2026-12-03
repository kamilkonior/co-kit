# Coherence

The work forms one consistent whole — agreeing with itself and belonging in the system's living conventions and architecture — without forcing uniformity where cases differ or reshaping surroundings unasked.

*Falls short:* a patchwork whose parts contradict each other or fight the living system, leaving coupled or replaced surfaces behind. *Overshoots:* distinct cases are forced into one mould, deprecated legacy habits are copied blindly, or working surroundings are reshaped for uniformity where the work did not call for it.

Why: what does not fit is paid for by everyone who works on it afterwards, while forced uniformity and unsolicited sweeps couple unrelated parts and add gratuitous risk.

**Desirable**

- **Change propagation:** a change is carried through every surface it affects — callers, contracts, checks, configuration, living docs and active artefacts.
- **Superseding:** where the work conflicts with an earlier decision, contract or rule, that prior commitment is put up for change or explicitly transitioned rather than worked around.
- **Least astonishment:** what is new reads and behaves as the system's living conventions lead one to expect, rather than introducing a foreign dialect or imitating deprecated legacy seams.
- **Conceptual integrity:** the work's own parts and the surrounding system reflect one consistent set of ideas, doing similar things similarly and genuinely different things differently.
- **DRY:** each authoritative rule, contract or piece of system logic lives in one canonical place rather than diverging copies, distinct from incidental repetition kept local for clarity.
- **Rule of three:** shared abstractions wait until genuine shared knowledge proves itself, tolerating local duplication over premature coupling.

**Undesirable**

- **Internal contradiction:** parts or layers within the work disagree on contracts, defaults, invariants or behaviour, telling conflicting stories.
- **Bolt-on:** a change is added on, and what it affects is left as it was.
- **Kludge:** the new work is bent around something that should have changed with it.
- **Reinventing the wheel:** a new mechanism or utility is built for something the project already provides.
- **Lava flow:** what the new work replaced is still there.
- **Two worlds:** a competing live way of doing the same thing stands alongside the old without retiring it or agreeing on a bounded transition.
- **Cowboy coding:** the work ignores the project's living conventions, architecture or instructions in favour of an idiosyncratic approach.
- **Wrong abstraction:** shared structure is forced onto cases that differ, accumulating flags and special cases where separate paths would be simpler.
- **Foolish consistency:** rigid uniformity is forced where differing contexts warrant divergence, deprecated legacy habits are copied blindly, or untouched working surroundings are reshaped purely for uniformity.
