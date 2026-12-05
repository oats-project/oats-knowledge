---
type: Lesson
title: A gate of "one fresh review round that finds nothing" over a whole range takes several rounds; plan for it
description: On the foundation piece of the aweb desktop build ten fresh code-review rounds over one range gave three clean ones; each fresh reviewer found different things, some in code no fix had touched, a code reviewer found a tool blocker a passed security read had missed, and every fix after a clean round reopened the gate.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [review-loop, code-review, gate, planning, aweb-app]
timestamp: 2026-12-05
---

# What was observed

The landing rule was: a fresh code reviewer reads the whole range at the head and finds nothing
to fix. Over one range of 20 commits:

- Round 1 found a blocker (a tool could write outside the repository through a linked folder)
  that the security read which had passed at the same commit had not found.
- Round 3 was clean. Then a design QA returned two faults; their fix reopened the range, and
  rounds 4 to 8 each found one or two things: two in the fix, the others in code the fix had not
  touched (a deadline that did not hold over a cleanup, a test that passed with its subject
  removed, a test that measured no layout).
- Round 9 was clean; a wording finding and one more QA fault moved the head; round 10 was clean.

# What follows

- Fresh reviewers are not idempotent: a clean round is one sample. The gate still pays: five of
  the findings were real defects no other check had seen.
- Get every check's findings at one head and fix them in one commit, then run the rounds. A fix
  after a clean round costs the gate again.
- Keep the range small. A piece of 250 files paid for each round in full.
- A reviewer of one kind does not stand in for another: the code reviewer found a security
  fault, the design QA found a fault of behaviour the code rounds had approved.
- Ask each round for the test that fails without the fix; two of the findings were tests that
  did not test.
- A change of words only (a document) can take a round on its delta; say so plainly to whoever
  gates the merge.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; the code rounds, design walks 10 to
   12 and security reads 5 to 7 of the foundation piece of the aweb desktop build.
