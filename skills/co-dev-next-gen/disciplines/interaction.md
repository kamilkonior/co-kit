# Interaction

Human-operated interactive surfaces stay legible, truthful about local and async state, forgiving of real human input, accessible across modalities and locales, resilient to interruptions, and respectful of user agency — proportionate to stakes and audience reach without prescribing visual taste.

## Mental model and navigation

Views mirror human tasks with clear affordances and spatial orientation, keeping navigable context truthful across refresh, deep links, history, and overlays with clear exits from empty or blocked screens — without overloading URLs or trapping repeat work in wizards.

**Desirable**

- Task-shaped navigation
- Bookmarkable view state
- Predictable history
- Actionable empty states

**Undesirable**

- Schema-mirror UI
- History trap
- Deep-link amnesia
- Modal stack labyrinth
- Dead-end screen
- Mystery-meat affordance
- URL-state overload
- Forced wizardization

## State and async feedback

Displayed views reflect one coherent truth across panels and tabs through loading, empty, partial, stale, error, and in-flight transitions — preventing stale responses from overwriting newer state, reserving optimistic updates for reversible low-stakes writes with honest rollback, and protecting active focus, reading position, and edits during refreshes or live updates without flicker or client-store bloat.

**Desirable**

- Discriminated view states
- Request superseding
- Bounded optimistic UI
- Non-destructive refresh

**Undesirable**

- Boolean state soup
- Stale-response clobber
- Phantom save
- Blind optimism
- Background-refetch clobber
- Cross-panel contradiction
- Stuck pending state
- Spinner flash
- Multi-tab drift
- Live-update churn
- Client-store sprawl

## Input and reversibility

Forms and controls accept realistic human input across paste, autofill, and composition without silent coercion, validate respectfully with feedback bound to offending controls, prevent duplicate submissions and accidental work loss, and favor undo on reversible actions while reserving consequence-named confirmation for irreversible or bulk scope — without confirmation fatigue or rigid masks.

**Desirable**

- Undo over confirmation
- Consequence-named confirmation
- Forgiving input parsing
- Dirty-state protection

**Undesirable**

- Double-submit hazard
- Premature error scolding
- Mystery disabled button
- Unbound error banner
- Input-wipe on error
- Rigid input hostility
- IME composition break
- Silent input coercion
- Hair-trigger destruction
- Bulk-scope ambiguity
- Confirmation fatigue
- Input-mask straitjacket

## Accessibility and modality

Controls build on native platform semantics with keyboard, pointer, touch, and assistive-technology equivalence — preserving logical focus lifecycle, non-color signaling, user motion, contrast, and text-scale preferences, and intact semantics under rendering optimizations without reinvented widgets, ARIA bloat, or announcement spam.

**Desirable**

- Native semantics first
- Managed focus lifecycle
- Modality equivalence
- Honored user preferences

**Undesirable**

- Div-soup controls
- Invisible focus
- Focus loss or trap
- Visual-DOM order skew
- Hover- or drag-only gate
- Color-only signaling
- Placeholder-as-label
- Virtualization a11y break
- Cramped touch targets
- Bespoke widget syndrome
- ARIA soup
- Scanner-only theater
- Live-region flood

## Failure and session continuity

Runtime faults isolate to the smallest affected surface with plain-language recovery paths, while disconnects, expired sessions, and deploy-driven reloads preserve user work, long-running or streaming tasks allow clean cancellation or resumption, and interactive terminals restore clean state on exit — without offline-first overbuild or misleading progress chrome.

**Desirable**

- Panel-scoped error isolation
- Resumable long operations

**Undesirable**

- Full-app crash blast
- Opaque dead-end error
- Disconnect amnesia
- Re-auth ambush
- Uncancellable long wait
- Mid-edit forced reload
- Corrupted terminal exit
- Auto-dismissing error toast
- Offline-first overbuild
- Progress theater

## Content, viewport, and locale

Layouts survive real content extremes, fluid viewports, mobile keyboards, terminal resizes and palettes, and locale-native formatting, timezones, and reading direction — without blind truncation, breakpoint sprawl, or premature translation pipelines.

**Desirable**

- Intrinsic fluid layout
- Logical directional flow
- Locale-native formatting

**Undesirable**

- Lorem-ipsum fragility
- Blind ellipsis truncation
- Viewport or keyboard occlusion
- TUI geometry or palette breakage
- String-concatenation i18n
- Hardcoded locale format
- Ambiguous bare timestamp
- Premature i18n scaffolding
- Breakpoint sprawl

## Agency, consent, and control

Interfaces surface real capability limits upfront without mistaking hidden controls for enforcement, keep consent and exit flows symmetric, earn every interruption, and keep automated actions reviewable and human-overridable with inferred outputs clearly distinguished — without consent-wall bloat or provenance clutter.

**Desirable**

- Symmetric choice and exit
- Upfront capability affordance
- Review-before-commit
- Clear provenance cues

**Undesirable**

- Roach-motel flow
- Asymmetric consent UI
- Late permission ambush
- UI-only guard illusion
- Opaque automation
- Inferred-as-fact
- Unsolicited interruption
- Consent-wall bloat
- Disclaimer clutter
