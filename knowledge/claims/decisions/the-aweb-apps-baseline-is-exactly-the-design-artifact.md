---
type: Decision
title: The aweb app's baseline is exactly the design artifact; the design system keeps words, icons, keys, focus, states and the compact forms
description: The person who decides the design said the built app's baseline must be exactly like the frozen design artifact, which reverses the design system's "follow the system, not the screens" for the look; every token, size, order and structure follows the artifact, the mock cases carry the artifact's own sample content, and the design system still decides words, icons, keys and focus, the states of a piece, and the compact and touch forms.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, design-system, artifact, fidelity, what-wins]
timestamp: 2026-12-05
---

# Status

The direction is the person's own word, given on 2026-12-04 during the first build of the aweb
desktop UI: "the baseline version of the moldable UI is exactly like in the artifact". The split
below (what the artifact decides, what the design system keeps) is the build lead's reading of
it. A question on that split was put to the person and was still open when this was written; the
build went on by this reading.

# The decision

- **The look is the artifact's, exactly.** Every theme token's value, every size, space, radius
  and shadow, the fonts, the order and the structure of each page. Where the design system or bb
  has another value, the artifact wins. The design system's list of drift between the reference
  screens and the system ("follow the system, not the screens") is reversed for the look.
- **The sample content is the artifact's**, case by case, so a person can compare the app with
  the artifact. Only a real company's name in it was replaced. The design system's worst-case
  data set lives in a separate case built on top of the artifact's Worst.
- **The design system keeps:** the words, the icons (Lucide, each chosen to match the artifact's
  own drawing), the keys and the focus rules, the four states of each piece, one breakpoint with
  bb's compact forms and touch sizes, confirm in place, and what the person decided after the
  artifact was drawn.
- Where the artifact disagrees with itself, or its behaviour is a fault, the build lead decides
  and lists the difference for the person.

# Why it is written down

The design system says the system wins over the reference screens. A builder or a design QA who
reads only the system builds 28 px rows where the artifact has 30, bb's shadows and radii, and
another sidebar order. The first build started that way and was turned round. A design QA's brief
must name the artifact as the baseline and the system's drift list as known drift.

# Known differences kept on purpose

Key names on a Mac; a tooltip whose content can be hovered and that a slow pointer can reach
(WCAG 1.4.13); a dash for the unknown state where the artifact draws a square by a slip; skeletons
that reserve their room so nothing jumps.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; notes/baseline-exactly-like-the-artifact.md.
2. The app repository's `design/README.md`, "What wins".
