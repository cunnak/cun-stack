---
name: ui-ux-governance
description: "Use when designing, changing, or reviewing user-facing interfaces or interaction flows, including API changes that alter visible states or recovery. Backend-only work without user-facing effects stays on its existing route."
---

# UI/UX Governance

Apply experience rules when changing user-facing surfaces or visible states. Keep design approval, implementation, and verification with the current task owner.

**Core principle:** Under an equivalent user goal and accepted requirements, prefer lower total user effort (understanding, decisions, operations, waiting, and recovery; click count alone is insufficient) while preserving accessibility, informed control, and necessary safeguards.

## Default path

1. Identify the affected user task and actual user-facing delta. Preserve the primary workflow. Internal backend changes without visible interface, displayed-state, or recovery impact do not apply.
2. Read the smallest existing requirement, `DESIGN.md`, or component evidence. Reuse accepted patterns and surface only decision-changing gaps.
3. Apply only the rules affected by this change (e.g., a label fix checks meaning, `aria-label`, and layout fit, not a full redesign).
4. Express observable acceptance criteria in the task or plan and compare alternatives by total user effort, including error recovery.
5. Verify against real rendered/interactive evidence (`de-slop` + `prove-it` / browser check) and state any uncovered state honestly.

## Conditional references

Read only the matched section when needed:

- [Experience rules](references/experience-rules.md):
  - `User effort and task structure` (flow alternatives, defaults, repeated input, removing steps/safeguards)
  - `Visual hierarchy and consistency` (layout, typography, components, design tokens, real-content fit)
  - `Interaction states and recovery` (forms, async actions, errors, cancellation, retries)
  - `Inclusive use and device conditions` (accessibility, input modes, responsive behavior)
  - `Waiting and performance experience` (perceived latency, loading, animation, layout stability)
- [Verification](references/verification.md):
  - `Select evidence by claim`, `Compare user effort`, and `Missing evidence and delivery`

## Interaction boundary checklist (quick gate)

Before shipping any interactive surface (composer, form, toolbar, async panel), verify:
1. **Input size floor**: Mobile/web text inputs use `>= 16px` font-size; desktop body stays legible (`>= 12px`).
2. **No hover-only critical actions**: Delete (`×`), retry, and primary row actions stay discoverable and tappable without hover.
3. **Async & in-flight states**: Loading, uploading, generating, and failed states are explicit, with clear cancel/retry behavior.
4. **Preserve user flow**: Mid-generation follow-up input queues or interrupts cleanly instead of hard-refusing; avoid intrusive mid-typing autocomplete.
5. **Large input & drop ergonomics**: Long pasted text collapses cleanly or caps height with internal scroll; file drop targets cover the whole surface.
6. **Progressive disclosure**: Keep high-frequency actions visible and fold low-frequency parameters/export options into collapsible menus; align keyboard shortcuts with menu actions.
7. **State-mutually-exclusive controls**: Merge mutually exclusive buttons (e.g., empty → voice, typed → send, running → stop) instead of disabled button walls.
8. **Clear responsibility boundaries**: Workspace status lives in the content stream or status bar; do not overload input boxes with decorative indicators.
9. **Visual & cursor coupling**: Nested border-radius follows outer − padding; semantic cursors (`pointer`, `ew-resize`, `grab`, `text`, `not-allowed`) match affordance.
10. **Non-negotiable accessibility**: Keep visible keyboard focus rings, `aria-label` + tooltip for icon-only controls, and comfortable hit targets.
