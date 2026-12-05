---
type: Decision
title: The aweb design system is to reflect the design artifact; the system fills only what the artifact does not show
description: The person who decides the aweb design settled on 2026-12-05 that the design system is to be made to reflect the frozen design artifact, so the artifact also decides words, icons, keys and their names, widths and states, and the design system is read only for what a prototype does not carry; this reverses the split that an earlier proposal recorded.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, design-system, artifact, fidelity, what-wins, direction]
timestamp: 2026-12-05
---

# Status

A direction decision of the person who decides the design, in his words on 2026-12-05: "we
should make the system reflect the artifact essentially". It answers the question the build lead
had left open with him on 2026-12-04, after his first word ("the baseline version of the moldable
UI is exactly like in the artifact").

It reverses one part of an earlier proposal from the same build (the claim that the design system
keeps the words, the icons, the keys and focus, the states and the compact forms). That part was
the build lead's reading while the question was open, and it was wrong.

# The decision

- The design system is to say what the artifact (version 68) shows. Where the two differ, the
  system is the one that changes.
- Until the design system takes that change, a build reads the artifact first.
- So the artifact decides, beyond the look and the sample content: its words; its icons (its own
  drawings, not another set's drawing of the same picture); its keys and the names it shows for
  them ("Ctrl K" on every platform; it takes Ctrl or the command key); the widths at which it
  changes shape (1180 px and 860 px, and 767 px with a coarse pointer) and what it draws below
  them; which states a piece has.

# "Essentially": what stays the design system's (the build lead's reading, told to the person)

Only what a prototype does not carry, and always in the artifact's look:

- a state the prototype never reaches: a piece that is loading or failed where the prototype's
  data is always there, a count that could not be read, an incomplete list;
- every act reached by the keyboard alone and by the pointer alone; a focus that can be seen; a
  tooltip that can be reached; outside text that stays text; a link that asks before it opens.

These add to the artifact. They never change what it shows at rest.

# What it cost, and why it is written down

The first piece of the build (the frame) had landed built to the other rule: Lucide's drawing of
six icons, a Mac's key names, one breakpoint with bb's compact forms. A whole piece was added to
the plan to rework it before the pages were built on it. A later builder or design QA who reads
the design system before it is changed would repeat that. A design QA's brief names the artifact
as the reference with no "known drift" left out for icons, words, keys or widths.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05;
   notes/baseline-exactly-like-the-artifact.md.
2. The app repository's `design/README.md`, "What wins", and `docs/plan.md`, piece `fidelity`.
