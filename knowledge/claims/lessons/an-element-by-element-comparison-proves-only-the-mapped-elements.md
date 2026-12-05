---
type: Lesson
title: A tool that compares a build with its design element by element proves only the elements it maps
description: A comparison tool that measured 546 mapped pairs between the design artifact and the built app reported no difference while a design QA and the lead's own look each found differences on elements the tool had no pair for; the tool makes "exactly" checkable, and a person's eyes on the two side by side stay part of every check.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, design-qa, fidelity, comparison, tooling]
timestamp: 2026-12-05
---

# What was observed

To hold "the app looks exactly like the artifact", the build made a tool that opens the artifact
and the app at the same case, role and theme and prints every difference in box, font, colour,
border, radius and shadow for a list of pairs (a selector in the artifact, one in the app). It
reported 0 of 546 pairs differing. Then:

- a design QA found a column name 691 px from its cells, a missing header button and a line 8 px
  off: none had a pair;
- a later QA found a 40% shade over the page where the artifact draws none: no pair;
- the lead, looking at two screenshots side by side for the first time, found a missing chevron
  and a wrong icon in under a minute: no pair.

# What follows

- The tool is worth having: it turned a taste into a number, it catches a regression in every
  mapped element in every theme, and each finding becomes a new pair.
- "0 differ" is a claim about the map, not about the screen. Say the number of pairs with it.
- A design authority looks at the build beside the design itself, early, before the first QA
  round and not after the fifth.
- Every finding of a QA or of a person that "differs from the artifact" ends with a new pair.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; the design QA walks of the
   foundation piece of the aweb desktop build, 2026-12-05.
