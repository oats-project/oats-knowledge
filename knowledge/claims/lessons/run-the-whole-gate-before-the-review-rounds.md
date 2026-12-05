---
type: Lesson
title: Run the whole gate before the review rounds, and every check of a head at that one head
description: On the data piece of the aweb desktop build four code rounds had approved a head whose full gate had not run, and the gate then caught three defects; and running the code round, the security read and the design QA at one head, with one commit for all their findings, cut the reopened rounds that the first piece had paid for.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [review-loop, gate, planning, aweb-app]
timestamp: 2026-12-05
---

# What was observed

- A developer handed a piece over after its code-review loop had converged, with lint, typecheck,
  the unit tests and the comparison tool run. The lead asked for the rest of the gate (the
  desktop build, the clone, secret and dependency checks, the offline walk of the built app).
  It caught three things four review rounds had not: the shell taking an unknown role as admin,
  a walk that used data the piece had replaced, and a literal address in a test.
- On the piece before, each check ran when the one before it was clean, so a finding of the
  design QA reopened the code rounds five times.
- On this piece the lead started the code round, the security read and the design QA on the
  same commit, held the developer's commit until all three had reported, and had one commit
  answer all of them. The rounds after that each found one thing, not a reopened range.

# What follows

- The hand-over's gate is the whole gate, listed by name in the brief, each run after its own
  load reading. A reviewer's approval is not run evidence, and says so when it ran nothing.
- All checks of a head read that one head. The author commits once, after the last report.
- A check whose fix cannot touch what another check read (a change confined to one package, shown
  by the diff) lets that other verdict carry; say which diff shows it.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; the data piece of the aweb desktop
   build (hand-over, ten code rounds, four security reads, two design walks).
