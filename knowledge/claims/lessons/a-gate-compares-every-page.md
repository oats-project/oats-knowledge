---
type: Lesson
title: The gate before a fast-forward compares every page with the artifact, not only the pages a piece touches
description: A piece changed mock data that another page counts; that page's compare was not in its gate, and main held a difference until a later gate ran it. Run all page compares at one commit before each fast-forward.
about: [system/aweb-app]
kind: lesson
tags: [release, compare, aweb-app]
timestamp: 2026-12-08
---

- **What happened.** A piece added mock agents. Another page counts your agents, so its number moved away from the artifact's. The piece's gate ran only the compares of the pages it touched, so main held the difference until a later gate ran that page.
- **The rule.** The gate runs every page compare at one commit, resumable page by page under the load guard. A gate counts only when its runs together cover every page at that commit. A run that differs only some of the time is rerun once after its own load read, and named in the hand-over, never dropped. The scene's timing is then fixed, with no timers on either side.
- **Why.** Pages share data, the frame and components. A list of "touched pages" is a guess.

**Observed:** 2026-12-08 and 2026-12-09, the aweb desktop build; the release maintainer made it the rule
