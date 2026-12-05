---
type: Lesson
title: A check chained in one command with the run it gates, gates nothing
description: Three agents broke a host's load limit the same way on one day by putting `uptime` and the build, test or spawn it was meant to gate in one tool call; a gate works only when it runs alone, its answer is read, and the run starts in a later step, and a brief must say so in those words.
about: [workstream/coordination]
kind: lesson
tags: [load, laptop, gate, briefs, agents]
timestamp: 2026-12-05
---

# What was observed

The rule on a shared laptop was "start nothing while the load is above 8". On one day a lead
spawned two reviewers at a load of 11.58, a developer ran a whole gate (tests, a build, scans, an
Electron run) at 10.6 to 17.7, and a reviewer started a test run at 8.34. Each had put `uptime` in
the same command, or the same message of tool calls, as the run. The number came back after the
run had started. A brief that said "`uptime` first" had been read as an order of lines, not as a
condition.

# What works

- `uptime` in a step of its own. Read the number. Only then the run, in a later step.
- The brief says it in those words: "never put `uptime` and the run it gates in one command".
- An agent that stops for load tells its parent. One reviewer stopped correctly, said so only in
  its own pane, and waited an hour unseen.
- The same holds for any precondition an agent checks for itself before an act that cannot be
  undone or that costs the host: a clean tree, a commit's hash, a free port.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05;
   notes/a-gate-chained-with-its-run-gates-nothing.md.
