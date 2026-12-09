---
type: Lesson
title: Every wait in a test tool has its own limit and a name, and a long-lived renderer is replaced during a run
description: A look-compare run failed only by its whole-run deadline, which named nothing. The cause was one renderer growing with every page load until it went. Bound every wait with a named error, and open a fresh window per width.
about: [system/aweb-app]
kind: lesson
tags: [testing, compare, electron, aweb-app]
timestamp: 2026-12-09
---

- **What happened.** The tool that compares the app with the design artifact had one limit: a 20 minute deadline for the whole run. A run of one page hit it, and the error said only that the deadline passed. A probe found the cause. The app's one window was loaded about 225 times in that run. Its renderer grew to 1.25 GB and then went, and the tool's next wait never ended.
- **The rule.** Every wait in the tool (a script, a load, the fonts, the animations) has its own limit, and failing it names what it waited for and where: the scene, theme, case and width. A renderer that goes ends the run at once with its own named error. A window that the run loads many times is opened afresh at each width.
- **How it was proven.** Each part has a probe that fails the old tool: a killed renderer ends the pending wait and every later one, and a script that never ends stops at its limit.
- **Why.** A whole-run deadline says that a run failed, never why. A wait without its own limit turns any fault into that deadline, and the hunt for the cause starts from nothing.
