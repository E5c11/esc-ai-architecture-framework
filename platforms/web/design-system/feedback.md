---
id: PLAT-WEB-DS-FEEDBACK
type: guide
layer: platforms
platform: [web]
architecture: [web-app, web-content, web-spa]
requires: [PLAT-WEB-DS-COMPONENT, PLAT-WEB-A11Y]
related: [PLAT-WEB-DS-LAYOUT, PLAT-WEB-FORMS, PLAT-MOB-SKELETON]
tags: [design-system, ux, dialogs, confirm, feedback, toast, loading, skeleton, empty-state, error-state, touch-target, motion]
status: active
---

# Design System — Feedback, States and Touch

How the app answers the person using it: what they see while they wait, after they act, when there is nothing to show
and when something fails. Each pattern has one shared component (`PLAT-WEB-DS-COMPONENT-PRIM-01`), so every feature
answers the same way.

## Confirmations use the app's dialog

```rule
id: PLAT-WEB-DS-FEEDBACK-DIALOG-01
statement: The browser's `window.confirm`, `window.alert` and `window.prompt` MUST NOT be used. A confirmation is the shared dialog component: a title that names the action and its object, one sentence on the consequence, the confirming button worded as the action ("Archive class", not "OK") and styled as destructive when it destroys or hides something, Cancel focused first, Escape and the backdrop cancel, focus returns to the control that opened it.
type: hard
scope: behavior
enforced_by: [executor, reviewer, ci]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-DIALOG-01 — use the shared confirm dialog, worded as the action, instead of a browser dialog.
```

Confirm only what is hard to undo. Where undoing is cheap (remove a question from a draft), act at once and offer Undo
in the result message instead of asking first.

## Every action shows its result

```rule
id: PLAT-WEB-DS-FEEDBACK-RESULT-01
statement: Every action that changes data MUST show its outcome where the person is looking: success as a short message or a visible change in place, failure in plain words with what to do next (try again, what to fix). Messages are announced through an `aria-live` region, and a message that matters is not removed on a timer before it can be read. A failure stays inline beside the control that caused it (`role="alert"`), because a fixed toast can be off-screen on desktop; successes may use the shared status region.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-RESULT-01 — show the action's success or failure where the person is looking, and announce it.
```

```rule
id: PLAT-WEB-DS-FEEDBACK-BUSY-01
statement: While an action runs, its control MUST show it is working (busy label or spinner inside the control) and MUST NOT accept a second activation; after a change, everything on the page that shows the changed data is refreshed (counts, badges, lists), not only the part that was acted on.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-BUSY-01 — show the action is running, block double submits, and refresh every place that shows the changed data.
```

## Loading, empty and error states

```rule
id: PLAT-WEB-DS-FEEDBACK-STATES-01
statement: Every region that loads data MUST design its four states inside the page frame: loading (a skeleton shaped like the content for regions that hold lists or cards; a spinner only inside a control or for under half a second), empty (says why there is nothing and offers the next action), error (plain words and a retry or a way back), and loaded. Loading must not shift the layout when the content arrives.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-STATES-01 — give the region its skeleton, empty and error states inside the page frame.
```

The same intent as `PLAT-MOB-SKELETON` and `ARCH-WEB-APP-COMP-STATE-01` (every ViewState rendered); this rule says what each
state looks like.

## Touch and pointer

```rule
id: PLAT-WEB-DS-FEEDBACK-TOUCH-01
statement: Every control MUST have a hit area of at least 44×44 CSS px (padding counts) with at least 8 px between neighbouring targets, and nothing may be reachable only by hover: hover may reveal a shortcut, never the only way to an action.
type: hard
scope: behavior
enforced_by: [executor, reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-TOUCH-01 — make the target at least 44×44 px, space it from its neighbours, and do not hide the action behind hover.
```

The mobile rule is 48 dp (`PLAT-MOB-DS-COMPONENT`, Accessibility); 44 CSS px is WCAG 2.5.5's target size and what phone browsers need for a thumb.

## Motion

```rule
id: PLAT-WEB-DS-FEEDBACK-MOTION-01
statement: Transitions MUST be short (about 200 ms or less for state changes), MUST NOT delay the person, and MUST be removed or reduced under `prefers-reduced-motion: reduce`.
type: soft
scope: behavior
enforced_by: [reviewer]
evidence: exercised
violation_message: Violates PLAT-WEB-DS-FEEDBACK-MOTION-01 — shorten the motion and honour prefers-reduced-motion.
```

## Checklist

- [ ] No `window.confirm`, `alert` or `prompt`; confirmations name the action and are destructive-styled when they destroy.
- [ ] Each action shows success or failure where the person is looking; double submits blocked; related counts refreshed.
- [ ] Loading regions use content-shaped skeletons; empty states offer the next step; errors offer a retry.
- [ ] Targets at least 44×44 px; no hover-only actions; motion honours reduced motion.
