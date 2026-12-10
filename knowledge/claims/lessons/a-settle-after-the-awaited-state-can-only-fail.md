---
type: Lesson
title: A fixed settle after the awaited state checks that nothing moves; it can only make a test fail
description: A short fixed wait in a UI test is sound when it comes after the test has waited for the app's state and is followed by the same check again; it looks for a late move and never stands in for the state.
about: [system/aweb-app]
kind: lesson
tags: [testing, flaky-tests, focus, review]
timestamp: 2026-12-10
---

A timed wait that stands in for the app's state is refused: it hides a race, or a check
passes on nothing when the state comes late.

A different shape is sound:

1. Wait for the app's state (for example, "the focus is on the open row").
2. Wait a short fixed time (100 ms).
3. Check the same state again.

Step 1 fails the test if the state never comes. Steps 2 and 3 can only add a failure: they
catch a focus that moves away later, such as a second landing in a later frame or an
observer that takes the focus back. A slow host can't make the test pass on nothing.

**The limit.** It sees only a move inside its window. A move after it goes unseen. So it
guards against a known late act. It doesn't prove that nothing ever moves. When the late
act is an event the app schedules (a frame, a promise), wait for that event instead.

**How to apply.** When you review a fixed wait in a test, look at what comes before it. An
awaited state, then the wait, then the same check again: keep it. The wait first, and the
check reading the state for the first time: that is the refused kind.
