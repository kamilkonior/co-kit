# Interaction

Human-operated surfaces stay legible, truthful about state, forgiving, accessible, and responsive while respecting user agency.

## Mental model and navigation

Views organize around human tasks with legible affordances, addressable state where sharing or reload matters, and clean exits across history and overlays.

**Desirable**

- Task-shaped navigation
- Addressable view state
- Actionable empty states

**Undesirable**

- Schema-mirror UI
- Deep-link amnesia
- History trap
- Modal stack labyrinth
- URL-state overload
- Forced wizard flow

## State and async feedback

Displayed views derive from clear state owners and stay truthful across loading, empty, partial, stale, and error states, preventing stale overwrites, false success, and disruptive live refreshes.

**Desirable**

- Discriminated view states
- Request superseding
- Bounded optimistic UI

**Undesirable**

- Boolean state soup
- Desynchronized state mirror
- Stale-response clobber
- Optimistic lie
- Failure masked as empty
- Background-refetch clobber
- Multi-tab drift
- Spinner flash
- Client-store sprawl

## Failure and session continuity

Faults isolate to the smallest affected surface with recoverable exits, in-progress work survives disconnects, session expiry, or deploys, and long or terminal runs cancel and exit cleanly.

**Desirable**

- Scoped error isolation
- Cancelable long operations

**Undesirable**

- Full-app crash blast
- Opaque dead-end error
- Auto-dismissing error toast
- Disconnect work loss
- Re-auth ambush
- Stale-bundle crash
- Uncancelable long wait
- Corrupted terminal exit
- Offline-first overbuild

## Input and reversibility

Controls accept realistic input across paste, autofill, and composition, bind validation to offending fields without losing entries or firing duplicates, and keep actions reversible or guarded when destructive.

**Desirable**

- Forgiving input parsing
- Dirty-state protection
- Undo over confirmation
- Consequence-named confirmation

**Undesirable**

- Double-submit hazard
- Premature error scolding
- Mystery disabled button
- Input wipe on error
- IME composition break
- Hair-trigger destruction
- Bulk-scope ambiguity
- Confirmation fatigue
- Input-mask straitjacket

## Accessibility and modality

Surfaces build on native semantics across platform-appropriate keyboard, pointer, touch, and assistive modalities, preserving logical focus, reading order, non-color cues, and user preferences.

**Desirable**

- Native semantics first
- Managed focus lifecycle
- Honored user preferences

**Undesirable**

- Div-soup controls
- Invisible focus
- Focus loss or trap
- Hover- or drag-only gate
- Color-only signaling
- Placeholder-as-label
- Cramped touch targets
- Virtualization accessibility break
- Bespoke widget syndrome
- ARIA soup
- Live-region flood

## Layout, content, and locale

Layouts absorb real content extremes, fluid viewports, mobile keyboards, and terminal resizes while preserving accurate formatting, timezones, and reading direction.

**Desirable**

- Intrinsic fluid layout
- Locale-native formatting

**Undesirable**

- Lorem-ipsum fragility
- Blind ellipsis truncation
- Viewport or keyboard occlusion
- TUI geometry or palette breakage
- String-concatenation i18n
- Civil-date timezone shift
- Ambiguous bare timestamp
- Breakpoint sprawl
- Premature i18n scaffolding

## Client delivery and rendering

Surfaces reach usable readiness quickly and hold steady frame responsiveness and visual stability on realistic devices and networks, bounding initial payloads, main-thread work, and rendered view complexity.

**Desirable**

- Resource prioritization
- Deferred non-critical loading
- Responsive main thread
- Bounded rendered views

**Undesirable**

- Render-blocking waterfall
- Unresponsive hydration
- Bundle and asset bloat
- Main-thread jank
- Layout shift
- Layout thrashing
- Unbounded view tree
- Re-render cascade
- Premature memoization
- Speculative prefetch waste

## Agency, consent, and control

Surfaces expose capability limits upfront without treating UI controls as enforcement, keep choices and exits symmetric, and leave automated or inferred outputs attributable and reviewable.

**Desirable**

- Symmetric choice and exit
- Review-before-commit
- Clear provenance cues

**Undesirable**

- Roach-motel flow
- Late permission ambush
- UI-only guard illusion
- Opaque automation
- Inferred-as-fact
- Unsolicited interruption
- Consent-wall bloat
- Disclaimer clutter
