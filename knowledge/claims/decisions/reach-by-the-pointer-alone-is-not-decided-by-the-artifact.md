---
type: Decision
title: In the aweb app, reach by the pointer alone is not decided by the design artifact
description: Where the design artifact filters a page's list by typed letters and draws no filter field, the aweb app keeps the artifact's look at rest and gives the pointer a way in through the existing command in the list of everything; "built to the artifact" does not answer a finding that an act cannot be reached by the pointer alone.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, design-system, artifact, pointer-reach, commands]
timestamp: 2026-12-06
---

# The decision

The person's direction makes the design artifact decide what the aweb app shows: its
words, icons, keys, widths and states. It leaves to the design system what a prototype
does not carry. Reach of every act by the keyboard alone and by the pointer alone is on
that list. Such an addition never changes what the artifact shows at rest.

So where the artifact filters a page's list by typed letters and draws no filter field,
the app:

- draws no field at rest, as the artifact;
- offers the existing command "Go to the filter of the page" in the list of everything on
  that page; run there, it opens the page's filter line empty and puts the focus in it, so
  a touch keyboard opens;
- closes that line on Esc or when it is left empty, and the page is as at rest again.

Until the command reaches a page, the act is on the app's list of acts that wait for a
pointer, with its reason, held by a test. The last piece's test requires that list empty.

# Why

A prototype walked with a keyboard never shows that a person with a touch screen cannot
filter. The artifact has no pointer path either, so comparing against it finds nothing.

# What was refused

- Disputing the finding as "built to the artifact".
- A second command for the same act: one act, one command.
- A filter field drawn at rest: it would change what the artifact shows.

# Status

Taken by the build's design lead under the person's direction of 2026-12-05, and listed
for the person among the differences from the artifact. The slash key then works on those
pages too, where the artifact's does nothing.

Evidence: the automations piece of the aweb desktop build, code round 18, 2026-12-06; the
lead's notes.
