---
type: Lesson
title: Give the reviewers of a mock data source a bar, or the review loop does not converge
description: Fresh adversarial review rounds on a mock source's simulated acts kept finding new edge cases for five rounds; the loop converged only once the lead said which findings are worth fixing in a stand-in and which are listed as known gaps.
about: [system/aweb-app, workstream/coordination]
kind: lesson
tags: [review-loop, mock, coordination, convergence, aweb-app]
timestamp: 2026-12-04
---

# What was observed

A developer built a mock data source that answers every read of an app and simulates every act
in memory. Each fresh reviewer probed further than the last (two acts in one instant,
combinations no screen offers). After four rounds and a fifth, the findings were still new and
still real, and none touched a contract.

# The bar that worked

Put it in the developer's brief and in every reviewer's brief from the start. A finding is fixed
only when:

1. a read breaks its contract: a shape, a scope, a count that differs between two reads;
2. a person who clicks through the designed cases would see something false or stuck on a
   designed screen;
3. it is a security threat in the data: hostile text not carried as text, a secret, a real name;
4. a test passes for the wrong reason.

Everything else is one line in the hand-over's known gaps. The round after the bar came back
"approve with nits".

# Also learned

- A fix to a finding above the bar gets a read of that fix only, not another whole round.
- Check the model family of every round: three rounds of a later loop ran on the author's own
  family and had to be redone, because a check is by another family than the author's.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04; notes/a-mock-needs-a-review-bar.md.
   The review rounds of the mock data piece of the aweb desktop build, 2026-12-04.
