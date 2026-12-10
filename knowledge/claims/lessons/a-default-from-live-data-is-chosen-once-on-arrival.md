---
type: Lesson
title: A view chosen by default from live data is chosen once, on arrival, and held
description: When a page shows "the newest X" because the address names none, a live read lets new data switch the page under the reader; choose on arrival, hold it until the person navigates, and key the hold on the navigation.
about: [system/aweb-app]
kind: lesson
tags: [ui, review, rule-13, focus, testing]
timestamp: 2026-12-10
---

The aweb app's agent page showed the newest thread when the address named none. It read
that thread live (a "first row, limit 1" query). So a thread that arrived from elsewhere
switched the page under the person reading it. That breaks rule 13: new data never switches
the page, the tab or the row.

The design (the reference screens' openAgent) chooses once, when the agent opens: the thread
that needs you, else the first. It keeps that thread until the person moves.

**Why it was missed.** Every review checked what the page shows on arrival, and that was
right. The fault shows only when data changes after arrival. It came to light when a
developer chased a flaky test and asked in passing whether the page should follow a thread
from elsewhere.

**The fix that held.** Hold the view chosen on arrival. Key the hold on the navigation
(organization, agent and the router's location key), so a new navigation chooses again,
even to the same agent. The person's own act (sending a first message) writes its thread
into the address, so it is never held back.

**How to apply.** In review, for each default that comes from data ("the newest", "the
first", "the one that needs you"), ask: what happens when that data changes while the
person reads? If the answer is "the page changes", it's the fault. A test makes new data
arrive after the page is drawn and checks that the page, the focus and the address stay.
