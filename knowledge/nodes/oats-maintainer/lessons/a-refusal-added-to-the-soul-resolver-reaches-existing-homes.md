---
type: Lesson
title: A refusal added to the soul resolver reaches every existing home that resolves its soul
description: A new error thrown while resolving a soul is not confined to spawn and preview; a home's start resolves its soul too, so a composition rule that must leave existing homes unchanged belongs where a soul is composed or checked. List every caller of the resolver before a verdict.
about: [workstream/oats-direction, system/oats-kernel]
tags: [review, kernel, resolver, compatibility, lesson]
timestamp: 2026-12-07
---
# Lesson

The resolver is shared by operations that compose a soul and by operations that only read
an existing home's soul. One of the second kind runs when a home on a session provider
starts. A refusal thrown in the resolver turns "this soul cannot be composed now" into
"this home cannot start".

# What happened

A change moved the work briefing into the core capability and refused a core without it.
The refusal was thrown while resolving. After a kernel-only upgrade, an existing sandboxed
home could no longer start, although nothing about it had changed. The maintainer's read of
the whole diff missed it; the serving side's framework review found it by reading every
caller. The same class came back in the next change on the same code, as a duplicate-skill
error.

# What to do

- In a read of any change that adds an error to the resolver, list every caller and say what
  each does on a throw, before the verdict.
- Put a composition rule in the check that composing and preparing a soul ask, and let
  resolving only omit, warn and record.
- Ask for a test that starts a home an earlier kernel left behind.

Evidence: OKF proposal from oats-maintainer/release-maintainer, 2026-12-07; notes/resolver-refusals-reach-existing-homes.md.
