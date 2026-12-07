---
type: Decision
title: The core capability carries the work briefings; the kernel composes no instruction text of its own
description: The instance-boundary and work-mode briefings move from the kernel into oats.core through a manifest field workBriefing, with the old block sources kept as compatibility identifiers, the core's compatibility floor unchanged, and a generic requiresLayers field for capabilities that need a filled layer slot; a soul that turns the core off gets no briefing.
about: [system/oats-kernel]
kind: decision
tags: [kernel, capabilities, work-modes, briefings, manifest, contract, requires-layers]
timestamp: 2026-12-07
---

# Decision

Agreed by both contract sides on 2026-12-07 (design record `framework/docs/design/2026-12-07-core-briefings-and-threads.md`, r5, sections 1 and 2, on awebai/aweb), built in awebai/aweb#414.

- The six briefing files (`instance-boundary`, `work-<mode>`) are content of `oats.core`, named by the manifest field `workBriefing: { boundary, modes: { attached, checkout, directory, workspace, worktree } }`, every mode required. The kernel composes the briefing of the one resolved capability that declares it, after every inject.
- A soul that turns the core off composes no briefing and gets the warning `no-work-briefing`; another capability may carry one instead. Two carriers are refused (`E_WORK_BRIEFING_CONFLICT`). A kernel that meets a core without `workBriefing` refuses with `E_CORE_BRIEFING_MISSING`, naming the framework pin to set.
- The block sources stay `kernel:instance-boundary` and `work-mode:<mode>`; a new home records `"capability": "<id>"` beside the block's `file` as optional provenance.
- `oats.core` keeps its `compatibility.oats` floor (option A): an older kernel ignores the unknown field and composes its own byte-identical copy, so the package can move before the kernel.
- `requiresLayers` (`knowledge`, `messaging`, `tasks`): a capability the soul names with that slot empty is refused (`E_CAPABILITY_LAYER_MISSING`); a workspace default is left out of that soul with the warning `threads-default-omitted`. A capability that declares it must not admit a kernel older than the first one that enforces it.

# Why

The person who owns the project decided on 6 December that the core is an optional default even though it teaches the briefings: an organisation that wants other rules may change them. This retires the 2026-07-17 rule that work-mode briefings are kernel-owned and not overridable (in `nodes/oats-kernel-expert/decisions/home-work-authority.md`), and point 3 of `nodes/oats-maintainer/decisions/official-capabilities-and-reviewed-marketplace.md` (the kernel keeps only those two briefings). The rest of the home/work authority decision stands.

# Rejected

- Renaming the block sources to `capability:<id>:…`: released readers parse that prefix (see the lesson on composed block source names).
- Raising the core's floor to the new kernel (option B): neither upgrade order works alone, so the kernel and the framework pin would have to move in one step on every host.
- A required spawn hook that checks for messaging instead of `requiresLayers`: the hook environment does not name other capabilities' layers, and it fails at spawn, never at preview.

# Evidence

A real spawn with the last published kernel (0.70.8) composed a byte-identical `AGENTS.md` with the old and the new core, while the schema published with that kernel rejects the new manifest (`additionalProperties: false`): runtime acceptance and schema acceptance are separate results, and option A rests on the first.
