---
type: Lesson
title: A refusal placed in a shared resolver reaches every caller, including an existing home's start
description: Composition refusals added inside resolveSoul also reached a session-provider home's start through its sandbox lookup, so a kernel-only upgrade would stop existing homes; a spec for a refusal says where it must not fire, and its verification lists every caller of the function it lands in.
about: [system/oats-kernel, workstream/coordination]
kind: lesson
tags: [kernel, resolution, refusals, sandbox, verification, specs]
timestamp: 2026-12-07
---

# What happened

In awebai/aweb#414 the briefing and layer refusals were thrown inside `resolveSoul`, which spawn, preview and the doctor share, but which `homeSandboxSource` also calls when it starts or restarts a session-provider home. Three author review rounds, the lead's verification and the maintainer's first read passed it, because every acceptance test probed only the operations the spec named; the contract's other side found it. The fix moved the refusals into a composition check that only composing and validating operations ask, with regressions for an existing provider home's restart. The same class came back once in the aweb.core probe (a duplicate-skill refusal from resolution) and was caught by the same test.

# Lesson

For any new refusal, the spec states where it must not fire ("starting, restarting or reading an existing home never meets it") and pins a regression for that side. The verifier lists every caller of the function the refusal lands in, not only the paths the spec names.
