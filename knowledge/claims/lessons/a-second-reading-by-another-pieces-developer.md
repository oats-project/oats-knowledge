---
type: Lesson
title: A command that reuses another piece's command needs a second reading by that piece's developer, and a check of its act and condition against the artifact's own entry
description: A list line reused the conversation's wide button's command, so one press could send an apply request; four review rounds missed it, the developer who built the button saw it at once. Two entries in the artifact are two commands in the app.
about: [system/aweb-app]
kind: lesson
tags: [review, commands, aweb-app]
timestamp: 2026-12-08
---

- **What happened.** A piece added the list line "Answer the requests" by reusing the command behind the conversation's wide button. In the artifact they are two entries. The list line only opens "Requests that wait" and has no key. The wide button can send "Apply: ..." to the aweb agent. The reuse made one press of the list line send an apply request. Its condition was wrong too, and the walks computed their expectation with the same wrong rule, so they agreed with the bug. Four review rounds and three delta reviews passed it. A second reading by the developer of the piece that built the button found it.
- **The rule.** When a piece adds or reuses a command, compare its act and its condition with the artifact's own entry, line by line. When it touches another piece's commands, ask that piece's developer for a second reading before the release call. A walk that computes its expectation with the app's own rule proves nothing about that rule.

**Observed:** 2026-12-08, the aweb desktop build, piece 8a's second reading
