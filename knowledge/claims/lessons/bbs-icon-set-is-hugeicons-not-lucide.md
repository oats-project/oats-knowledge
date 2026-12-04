---
type: Lesson
title: bb's icon set is Hugeicons, not Lucide
description: The aweb design system says both "Lucide icons only" and "the icon set bb uses"; at bb 2f766f52 bb draws Hugeicons, so the aweb app draws Lucide through its own Icon component, does not take bb's icon files, and its icon lint names that component, not bb's set.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, design-system, icons, bb, lucide]
timestamp: 2026-12-04
---

# What was observed

`packages/shared-ui/src/components/ui/icon.tsx` of get-bb/bb at `2f766f52` imports
`@hugeicons/react` and `@hugeicons/core-free-icons`. The aweb design system's rule 12 and its
decision "every icon is Lucide's" assume bb draws Lucide; its `components.md` and `checks.md`
say "the icon set bb uses".

# What follows

- The person's decision (Lucide) wins over bb's value. The app uses `lucide-react` behind one
  `Icon` component, and its lint says "icons only through `Icon`".
- The wording in the design system is a fault to fix: drop "the icon set bb uses".

# Citations

1. get-bb/bb at `2f766f523f448b2e2167a5cf8370448e1ab93406`, read 2026-12-04.
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04; notes/bb-icons-are-hugeicons.md.
