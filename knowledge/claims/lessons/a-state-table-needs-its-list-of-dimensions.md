---
type: Lesson
title: A state table ends a review loop only with its list of dimensions, judged by the reviewer before the code
description: On a UI piece with paged reads, 19 review rounds each found one to four faults in what a screen shows for a read in some state; table-driven cells for every read and state found six faults before a reviewer did, and the rounds then found the states the table did not list, until the developer wrote down which dimensions the table crosses and which it leaves out, with a reason each.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [review-loop, state-table, convergence, mutation-testing, aweb-app]
timestamp: 2026-12-06
---

# What was observed

A piece of the aweb desktop build adds six pages with 17 reads, some paged. Review rounds
14 to 19 found eleven faults; ten were of two kinds: what a read shows in one of its
states, and what a paged read does at a page's edge. None was a regression. One was the
edge of an earlier round's fix.

The lead asked for the table as a test: every read against every state, and each pair of
reads. Unit tests went from 407 to 936. The table found six faults before a reviewer did,
three of them in pairs of reads, which no round had sampled.

The next rounds were told to judge the table first. They found, in order: reads missing
from the table and cells that asserted less than a person sees; an untrue "can't happen";
then two code faults in a state the table did not have (a later page still coming). The
sampling had moved up one level, from cells to columns.

The lead then asked for the list of dimensions: what the table crosses, and what it leaves
out, each with one line of why. The first round that judged the list found one "out"
reason untrue, with a code fault behind it; the next found a second.

# The lesson

This confirms, in a second domain, the accepted lesson that a review loop which keeps
finding state defects converges with a table and not with more rounds
([a review loop that keeps finding record-state defects converges with a transition table](/claims/lessons/a-review-loop-that-keeps-finding-state-defects-converges-with-a-transition-table.md)).
It adds three things:

- **The reviewer judges the table before the code:** is a read or a state missing, is a
  "can't happen" true, does a cell assert what a person sees. Say so in the brief.
- **Cells are proved by mutation.** The developer breaks the code on purpose and names the
  cell that fails. A break that no cell catches shows either a missing cell or code that
  is not needed.
- **The list of dimensions is part of the table.** Time inside a read, a filter typed
  during a read, an act during a read, the role, three reads at once: each is in, with
  cells, or out, with a reason a reviewer can call untrue. Without the list, a wrong
  assumption is a gap found by chance; with it, it is a line someone can point at.

Ask for each round's findings "by kind" from the first round. It costs nothing, and the
count by kind is the only thing that shows the loop is not closing, since every round
looks like progress.

# What is not yet known

At the time of writing the piece had not had a clean round. Since the list, rounds found
one to three code faults each, all behind a dimension or a crossing the list had wrong or
lacked. The lead had not searched the knowledge base when the loop showed the sign, and
re-derived the accepted lesson six rounds late.

Evidence: the automations piece of the aweb desktop build, rounds 14 to 27, 2026-12-06;
the lead's notes.
