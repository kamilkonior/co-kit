# Interaction

Human-operated surfaces stay legible, truthful under async change and disruption, forgiving of slips, accessible, resilient across layouts and target locales, responsive, respectful of agency, and accountable in automation.

## Information architecture

Views organize around human tasks with legible affordances, addressable state where sharing or reload matters, and native navigation across history and overlays.

**Desirable**

- Task-shaped navigation
- Addressable view state
- Links vs. actions
- Actionable empty states

**Undesirable**

- Schema-mirror UI
- Deep-link amnesia
- History trap
- Modal stack labyrinth
- URL-state overload
- Forced wizard flow

## Async feedback

Views stay truthful across loading, refreshing, partial, stale, and failed states with ordered updates, scoped recovery, and cancelable long runs.

**Desirable**

- Discriminated view states
- Scoped error isolation
- Cancelable long operations

**Undesirable**

- Boolean state soup
- Stale-response clobber
- Optimistic lie
- Failure masked as empty
- Opaque dead-end error
- Auto-dismissing error toast
- Loading flicker

## Continuity

In-progress work and session context survive navigation, disconnects, re-auth, deploys, and concurrent tabs, leaving host terminals restored on normal or abrupt exit.

**Desirable**

- Dirty-state protection
- Draft preservation

**Undesirable**

- Disconnect work loss
- Re-auth ambush
- Stale-bundle crash
- Multi-tab drift
- Corrupted terminal exit
- Offline-first overbuild

## Data entry

Controls accept realistic paste, autofill, and IME input with timely field-bound validation and duplicate-submit guards.

**Desirable**

- Forgiving input parsing

**Undesirable**

- Double-submit hazard
- Premature error scolding
- Mystery disabled button
- IME composition break
- Input-mask straitjacket

## Reversibility

Routine slips favor cheap reversal or undo, while destructive or wide-blast actions expose clear scope and deliberate friction.

**Desirable**

- Undo over confirmation
- Consequence-named confirmation

**Undesirable**

- Hair-trigger destruction
- Bulk-scope ambiguity
- Confirmation fatigue
- Undo-engine overbuild

## Accessibility

Core workflows operate across platform-appropriate keyboard, pointer, touch, assistive, and terminal modalities with native semantics, deterministic focus, contrast and non-color cues, honored preferences, and real-modality checks.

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
- Insufficient contrast
- Cramped touch targets
- Virtualization accessibility break
- ARIA soup
- Live-region flood
- Automated-scan complacency

## Layout

Layouts absorb real data extremes, fluid viewports, zoom, mobile keyboards, and terminal limits without clipping meaning.

**Desirable**

- Intrinsic fluid layout

**Undesirable**

- Lorem-ipsum fragility
- Blind ellipsis truncation
- Viewport or keyboard occlusion
- TUI geometry or palette breakage
- Breakpoint sprawl

## Localization

Text, scripts, directions, numbers, and civil dates render faithfully across graphemes, timezones, and target locales.

**Desirable**

- Locale-native formatting
- Grapheme-safe text handling

**Undesirable**

- String-concatenation i18n
- RTL and bidi breakage
- Civil-date timezone shift
- Premature i18n scaffolding

## Client performance

Surfaces load lean, paint with stable geometry, and keep input responsive and client resources bounded under realistic data, devices, and networks.

**Desirable**

- Deferred non-critical loading
- Bounded rendered views

**Undesirable**

- Render-blocking waterfall
- Hydration mismatch or gap
- Bundle and asset bloat
- Main-thread jank
- Layout shift
- Layout thrashing
- Re-render cascade
- Long-session client leak
- Fast-device illusion
- Premature memoization
- Premature virtualization

## User agency

Surfaces expose limits and commitments upfront, request permissions in context, keep choices and exits symmetric, and respect platform controls and user focus.

**Desirable**

- Just-in-time permissions

**Undesirable**

- Roach-motel flow
- Hidden commitment or drip pricing
- Context-free permission prompt
- Hostile control hijacking
- Unsolicited interruption

## Automation UX

Automated actions and inferred outputs stay attributable, distinct from verified facts, inspectable before commit, and open to direct human takeover.

**Desirable**

- Review-before-commit
- Clear provenance cues
- Manual override

**Undesirable**

- Opaque automation
- Inferred-as-fact
- Approval-prompt fatigue
