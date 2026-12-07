---
type: Decision
title: The core capability's id is aweb.core; the package ships an oats.core copy for a window, and the kernel treats the two ids as one core
description: Both contract sides accepted (2026-12-07, after a scratch probe) that the core becomes aweb.core with one source shipped under two manifests for a window (oats.core with its old floor for old kernels, aweb.core with the alias kernel as its floor), the new kernel reading oats.core as aweb.core per selected source, both ids one entry in precedence, existing homes untouched.
about: [system/oats-kernel]
kind: decision
tags: [kernel, capabilities, core, rename, alias, compatibility, contract]
timestamp: 2026-12-07
---

# Decision

Design record `framework/docs/design/2026-12-07-aweb-core-id.md` (r7) on awebai/aweb, shape II, accepted by both sides as the implementation's basis after a scratch probe; implemented in awebai/aweb#417.

- One source of the core's files, shipped as `aweb.core` (`compatibility.oats` from the first kernel with the alias, including its release candidates) and, for a window, as `oats.core` (the old floor). A validate check refuses any difference but the id, the description and the floor.
- The new kernel reads `oats.core` as `aweb.core` per declaration, only when the source actually selected for that declaration provides `aweb.core`; another source advertising it never redirects it. It warns `capability-renamed`.
- The two ids are one entry in precedence: a declaration of either id replaces the inherited core of either id, keeping its own source and id; `off` under either removes either; both ids in one file is `E_CAPABILITY_ALIAS_CONFLICT`, refused only where a soul is composed or validated.
- Existing homes keep their recorded `oats.core` module, paths, hooks, metadata and the waiting producer `oats.core`; `instance upgrade` composes from recorded modules and moves them within `oats.core`.
- The window: valid through the introducing release and one complete following release; removal no earlier than the release after, on migration evidence and both owners' decision (one side's yes was still owed at the time).

# Rejected

- One manifest `aweb.core` with a kernel alias only: an old kernel with the new package finds no `oats.core`, so the package can no longer move before the kernel.
- A copy without a kernel alias: two live ids, and opt-outs by the old id stop applying silently.
- Refusing a cross-level pair of the two ids: turns ordinary precedence into an error (see the alias lesson).

# Scope kept out

The agents' `oats` verbs and `OATS_*` names (they move into `aw` verb by verb), the waiting producer name, the old Desktop, the TUI and their shared readers (frozen line), real versions and the catalog pin (the release lane's).
