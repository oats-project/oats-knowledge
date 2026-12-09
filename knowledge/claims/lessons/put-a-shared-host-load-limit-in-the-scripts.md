---
type: Lesson
title: Put a shared host's load limit in the repository's scripts
description: A worker limit that protects a shared build host belongs in the package scripts; a rule each agent must remember to pass is broken by the next one that forgets.
about: [system/aweb-app]
kind: lesson
tags: [load, build-host, testing, process]
timestamp: 2026-12-09
---

On a host shared by several agents, the rule "run unit and hostile tests with
`--maxWorkers=2`" lived in briefs and in the lead's messages. Each developer had to
remember to type the flag. Over three pieces, developers ran the suites without it, the
host's load passed 8, and one developer was replaced after repeated slips.

When the flag went into the package scripts (`"test": "vitest run --project unit
--maxWorkers=2"`), every `pnpm test` kept the limit, a fresh developer needed no warning,
and a reviewer could see the limit in the diff.

How to apply: when a limit protects a shared resource, first ask whether the repository
can enforce it, and put it there. Keep in the brief only what the repository can't hold,
such as reading the load before a run starts.
