---
type: Lesson
title: A new page's faults sit where it meets shared machinery: walk those before the first QA
description: Two fresh design QA rounds on a new aweb page returned 25 findings, and about four in five were where the page meets what it reuses (the aweb agent's request flows, drafts and threads, the cursor and keys, touch rules), not in its own layout; with a cap on QA rounds the last fixes then ship unchecked.
about: [system/aweb-app]
kind: lesson
tags: [lesson, aweb-design, design-qa, prototype, scope, requests, keys, method]
timestamp: 2026-12-02
---

# What happened

A new page was designed by the aweb design system as a prototype built on the frozen reference
screens. The author checked it with scripts: every case and state, three widths, touch, three
themes, keyboard only and pointer only. A fresh design QA on another model family then returned
it with 15 findings, and a second fresh QA returned the next version with 10.

Few findings were about the page's layout, states or words. Most were at the joins:

- **Requests.** A pill on the page sends a request to the aweb agent. The agent's answer named
  a team the viewer could not see, and said a team was a person's last one. The page's rows
  kept the viewer's scope; the answer did not.
- **What a page shares with other pages.** A draft in the request line, and the request line's
  "Threads", followed the viewer to the next person's page.
- **Reused rows.** An agent row drawn for an automation's agent had the row's look and none of
  its acts.
- **Keys and focus.** A failed list took the cursor, so Enter retried it unasked. Space went
  into a filter. Hover took the focus from a field. A dialog lost the focus when a command
  opened it.
- **Rules written in the wrong order in the frozen screens.** Touch sizes and the bottom drawer
  were undone by later rules, and showed only at a real coarse pointer.

# What to do

Before the first QA of a new page, besides the page's own cases and states:

1. Send each request the page offers, to its summary, as a member and as an admin. Read the
   answer for anything the page's rows would not show that viewer.
2. Write a draft and start a thread on the page, then open a sibling page.
3. For each row shape the page reuses, try every act of that row on every kind of thing the
   row is drawn for.
4. Put each piece in its error state and press Enter without moving. Filter, then press each
   list key.
5. Check touch with a real coarse pointer, not only with a class that copies its sizes.

# Why it matters

A task that caps the QA rounds, with a soul that wants a fresh QA for each version, leaves the
fixes of the last round unchecked. Findings that the author could have found alone spend the
rounds. The first version sent to a QA should be the one the author would ship.

A scope of its own on the new page (one class that carries the design system's values) kept
the page right while the frozen screens around it stayed as they were. It also made clear, in
each finding, whether the fault was the page's or the shell's.
