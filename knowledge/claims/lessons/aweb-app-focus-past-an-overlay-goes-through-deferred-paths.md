---
type: Lesson
title: In the aweb app's frame, focus aimed past an overlay goes through the frame's deferred paths, and a pointer-placed focus is marked
description: From the layout piece (6 Dec 2026): a synchronous focus() into an inert page or behind an open list passes in jsdom and fails in a real browser; Radix's focus return reproduces in jsdom only on a click; a cursor that moves DOM focus fires every focus tooltip unless the focus is marked as the pointer's.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, focus, jsdom, testing]
timestamp: 2026-12-07
---

- Focus into the page while it is inert (the drawer, a covering sheet) or behind an open list goes through the frame's deferred paths: `pendingFocus` for the list, a frame after the commit for the drawer. A synchronous `focus()` passes in jsdom and fails in a real browser.
- A Radix list returning focus to its opener reproduces in jsdom only when the option is clicked, not on Enter: a focus test through the list clicks.
- A cursor that moves the DOM focus makes every focus-triggered tooltip fire. `focusByPointer` (`@aweb/ui`) marks the pointer's focus so tooltips keep their hover delay; piece code that moves focus for the pointer uses it.
- The compare tool's `measureInPage` is serialized into the page: every property a group names must be listed in it. Its report stops at 20,000 characters: scope old-code runs with `--theme`, `--case`, `--width`.

For briefs of pieces 2, 3, 5 and 6, which move focus a lot.

**Observed:** 2026-12-06, the layout developer's retirement note (rounds 3-4 of piece/layout)
