---
type: Lesson
title: Specify a shared UI piece whole, from the reference's own code, before anyone builds it
description: The tooltip of the aweb app's frame took six build and design-QA passes because it was changed one symptom at a time; the reference prototype's own code held its place, width, clamp and delays, accessibility added rules that fight the reference unless designed together, and the loop closed only when the piece was rebuilt from that code with every rule stated at once.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, design-qa, tooltip, accessibility, review-loop]
timestamp: 2026-12-05
---

# What was observed

Each pass fixed what the last QA saw and broke something beside it: a tooltip that stayed when
the pointer rested outside it; then one that could not be hovered (WCAG 1.4.13); then one a slow
pointer could not reach across a 6 px gap; then an invisible strip in the gap that took a click
meant for the button beside it; a diagonal path that left a corridor only as wide as the control;
and all along it sat in another place than the reference's and was cut at 390 px.

# What the first brief should have held

- The reference's own rules, read from its code: where it sits (a page's explanation at the
  title's left edge; any other control centred, 6 px below, or above when it does not fit), the
  width limit, the clamp to the window, the delays (250 ms on a control, 600 ms on a row).
- Accessibility: the content can be hovered; Esc dismisses it; it never takes the focus.
- A slow pointer must reach it, and nothing invisible may sit in the gap: "on its way" is
  geometry (the convex hull of the control's box and the tooltip's box), not an element.
- It leaves when the pointer is outside that shape, moving or resting; a press hides it.
- Touch: a tap on a control that only explains opens it; a tap on a control that acts, acts.

# Also learned about the QA loop

- After a whole walk, the next QA walks the findings and what their fixes touch, not the whole
  system; its brief lists what the design authority decided, so it does not report it.
- A developer who shows that the lead's rule fails its own test (the corridor's shape) is right
  to deviate and say so first.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; notes/a-tooltip-is-not-small.md. Design
   QA walks 5 to 9 of the foundation piece of the aweb desktop build.
