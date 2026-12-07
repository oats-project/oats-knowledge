---
type: Decision
title: An in-place confirm in the aweb app answers only the person's next act, and Enter confirms only while the focus is its own
description: A destructive confirm (retire, remove) drawn in place takes Enter only while the focus is inside it (or on the body) and it isn't covered; any other key, a click outside, typing, scrolling it away, a cover, a window blur or a focus moving out cancels it; every plain Enter is consumed while it shows; the act re-checks a live flag, not a copy.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, keyboard, focus, confirm, security]
timestamp: 2026-12-07
---

**The rule.** The reference screens' own rule (v68, the confirm handler): Enter confirms, any other key cancels the confirm and then does its own act, Esc only cancels, typing cancels, a click outside cancels, scrolling it out of view or a panel over it cancels. The build added what the reference screens don't show:
- Enter confirms only while `document.activeElement` is inside the confirm or is the body, and the confirm isn't covered at that moment.
- A window blur and a `focusin` outside the confirm cancel it. A native menu (macOS menu bar) opens a sheet with no key and no pointer event in the page: only the blur or the focus move ends the confirm.
- While the confirm is mounted, every plain Enter is consumed (preventDefault and stopPropagation), even the one that cancels. Otherwise it bubbles to a global binding, or its default action clicks the focused button.
- The act checks a live ref of "asking", not a copy held by a parent frame: a copy passed through an effect is stale for the rest of the event.
- Once a confirm said no, it answers nothing more.

**Why.** A destructive act on a key that the focused control doesn't own is the defect each round found by a new road: a click elsewhere (maintainer return), the native menu (security delta 2), a cover that takes no focus (security delta 3). A rule keyed to "the confirm is showing" fails. A rule keyed to "the person's attention is on the confirm" holds.

**How to apply.** Every in-place confirm uses one hook with these checks. Its tests: click elsewhere, an arrow key, opening another place, a window blur, focus moved out, the native menu's command, a cover over it. Each is followed by Enter, and nothing happens.

Relates to: the aweb design system's rule 14 (focus never lands on a control that sends or acts unless the person put it there).

**Observed:** 2026-12-07, piece 3 of the aweb desktop build: a maintainer return and three security delta reads on the agent page's retire confirm and piece 4's row confirm
