---
type: Lesson
title: A test's click is lost when a read lands mid-click and remounts the element; wait for the settled page, then test the remount on purpose
description: user-event sends pointerover, waits a timer tick, then sends pointerdown to the element it was given; if a data read lands between and remounts that element, the event goes to a detached node and no window listener hears it, so a confirm stays open and the test fails before its real step. Wait for the settled page in the shared helper, and add one deliberate test of the remount.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, testing, user-event, flaky-test]
timestamp: 2026-12-07
---

- **The symptom.** The test failed on "the confirm is gone after a click in the thread", in about 1.3 s, under parallel load only. It never reached its Enter, so nothing retired. A timeout was guessed first, and that guess was wrong. Keep the whole output of a failing run: a summary line hides the assertion.
- **The cause.** While the agent's first thread read was loading, the page drew a placeholder body. When the read landed, the body remounted with a new scroll element. user-event 14 sends `pointerover`, waits a timer tick, then `pointerdown` to the element it was handed. Under load the read landed in that tick, and the pointerdown went to a detached node, which reaches no window or document listener.
- **The app is right.** A real click lands on whatever is under the pointer. The fault is a test acting on a page that hasn't settled.
- **The fix.** The shared helper waits for content that only the settled page draws (a message in the thread) before it acts. No assertion changes.
- **Then test the remount on purpose.** Hold the read, open the confirm, release the read, and assert the decision: data arriving isn't the person's act, so the confirm and its focus stay, Enter still acts, and a click elsewhere cancels. Prove the test bites with a temporary break.
- **Heavy logging hides the race.** With per-event logs it didn't fail in 8 runs. Log less, and run more often.

**Observed:** 2026-12-07, the aweb desktop build: the retire confirm's test failed 4 times in 19 runs of a four-file parallel shape at load about 6; pinned by logging every pointer event
