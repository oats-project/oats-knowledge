---
type: Decision
title: The aweb design system settles a value by Pepe's decision, then bb's value, then the reference screens'
description: Where the v61 reference screens, bb and the decisions disagree on a value (a size, a colour, a breakpoint, a component), the design system takes Pepe's decision if there is one, else bb's value at the recorded bb commit, else the reference screens'. Differences are listed as design faults or gaps.
about: [system/aweb-app]
kind: decision
tags: [design, design-system, bb, method, aweb-app]
timestamp: 2026-12-02
---

# Decision

Version 2 of `oats.aweb-design` (2 Dec 2026) settles every value in this order:

1. Pepe's decision, where there is one (for example, 18 px page titles; quieter lines).
2. bb's value, read from bb's source at the commit the design system records (rows 28 px,
   one compact breakpoint at 767 px, bb's radii and shadows).
3. The reference screens' value, where bb has none (two-line rows 46 px; an 8 px state dot).

Where the reference screens differ, the difference is listed in `drift-v67.md` as a design
fault (settled by 1 or 2) or a gap (the screens disagreed with themselves and the system
picked one pattern for the person to confirm).

# Why

The brief was a system "named by bb's own components and tokens where bb has one", for a
build that clones bb's UI. The reference screens carried values nobody decided (30 px rows,
breakpoints at 700, 860 and 1180 px); taking them would make the clone fight bb's own
components. Pepe's explicit choices still win, because they are the design.

# Refused

Taking the reference screens as the system wholesale: they disagree with themselves (three
header patterns, three looks of confirm in place, three shapes of an automation row), so two
builders would build different screens from them.

# Evidence and limits

The design system's `components.md` and `drift-v67.md` in oats-project/oats#2156; bb read at
commit 2f766f52. The decision is the design lead's (aweb-ux-soul-lead) under the effort's
brief; Pepe has not reviewed the gaps' picks yet.
