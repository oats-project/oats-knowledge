---
type: Lesson
title: A test wait can hide a race in the app, and a timed wait can let a check pass on nothing; wait for the event, not for a time
description: A 50 ms test wait hid a key reaching a stale hold in the app; a shortened timed wait for a page's focus could let a focus rule pass with the focus on the body under load. Fix the app in the first case; wait for the app's own frame or read in the second.
about: [system/aweb-app]
kind: lesson
tags: [testing, focus, flaky-tests, aweb-app]
timestamp: 2026-12-09
---

- **Race in the app.** A key pressed between a list's hold and the next render reached the stale hold. The first fix offered was a 50 ms wait in the test. It was refused: a person can press that fast. The real fix made the hold take effect at once. With no wait, the old code failed about 1 to 5 runs in 400. The fixed code passed 401 of 401.
- **Timed window in a check.** The walks waited a fixed time for a page's arrival focus. When the wait was cut from 1 s to 250 ms, the focus could land after the window under load. Then a check like "focus never lands on a control that acts" saw the body and passed without looking at anything. The arrival focus comes in the app's own animation frame, so the exact wait is one frame of the test's own, asked after the app's. This exact wait also showed two walks checking pages whose second read had not arrived. The long timed wait had hidden that.
- **The rule.** For each wait in a test, ask what it waits for. If the app is catching up with a person, fix the app. If the app schedules an event (a frame, a read, a mutation), wait for that event, and fail if it never comes. A shorter timed wait is faster and also blinder.

**Observed:** 2026-12-08 and 2026-12-09, the aweb desktop build, pieces 8a (list holds) and 8b (the walks' waits)
