---
type: Decision
title: The aweb app's tooltip follows the design artifact's code, and adds six rules the artifact does not have
description: The tooltip of the aweb app takes its place, width, clamp and delays from the frozen design artifact's own code, and the build's design authority added that its content can be hovered, a slow pointer reaches it through the hull of both boxes with no element in the gap, a press hides it, it closes on a resize and on a scroll, the pointer then shows none until it has really moved, and keyboard focus shows it at once.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, tooltip, design-system, accessibility, artifact]
timestamp: 2026-12-05
---

# Status

Decided by the design authority of the first build of the aweb desktop UI on 2026-12-05, where
neither the design system nor the artifact speaks. Built, and confirmed by a design QA at the
landed commit. The person who decides the design has not yet seen the list; the rules are owed to
the design system as a change.

# From the artifact's own code

A page's explanation opens at the title row's left edge plus 4 px; any other tooltip is centred
on its control, 6 px below it, or above when it does not fit, and never nearer than 6 px to a
window edge. At most min(420 px, the window less 16 px) wide; the page's explanation min(460 px,
the window less 16 px). The pointer waits 250 ms on a control and 600 ms on a row or a name.
Keyboard focus shows it at once. Any key and a press hide it.

# Added, each with its reason

1. Its content can be hovered, and Esc closes only the tooltip (WCAG 1.4.13).
2. A slow pointer reaches it: while it shows, the pointer is "on its way" inside the convex hull
   of the control's box and the tooltip's box. This is geometry from pointer positions. No
   element sits in the gap: an invisible strip there took a click meant for the button beside it.
3. It leaves when the pointer is outside that shape, moving or resting.
4. A mouse press on its control hides it until the pointer has left and come back.
5. It closes on a window resize and on a page scroll, and is not placed again: placing it again
   was wrong as soon as the frame changed shape at the breakpoint. A resize or scroll during the
   delay cancels the waiting tooltip.
6. After that the pointer shows no tooltip until it has really moved: a layout change can put a
   control under a resting pointer, and the browser then sends an enter with no movement.

On touch, a tap on a control that only explains opens it and the next closes it; a tap on a
control that acts, acts, and shows none.

# Why it is written down

It took eight design-QA passes to reach this list, one rule at a time. A later builder of a
hover piece (a menu, a popover, a preview) starts from the whole list.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; notes/a-tooltip-is-not-small.md;
   design QA walks 5 to 12 of the foundation piece.
