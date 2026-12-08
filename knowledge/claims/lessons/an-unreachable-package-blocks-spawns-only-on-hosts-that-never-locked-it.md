---
type: Lesson
title: "A workspace package whose repository becomes unreachable blocks every spawn on a host that never locked it, and nothing shows on the hosts that did"
description: "A host whose lock already holds the package keeps spawning from its copy; a second host of the same workspace can't sync it, and every soul is refused 'no locked package provides it', with any kernel. Check sync --plan and the account's access to the repository before suspecting the kernel."
about: [workstream/operations]
kind: lesson
tags: [packages, lock, sync, multi-host, access]
timestamp: 2026-12-08
---

# What happened

A workspace declared a package whose GitHub repository answered not-found for the operator's account. The host that had synced it earlier kept spawning from the locked version. The workspace's other host had never locked it: `oats sync --plan` failed reading the remote, and every spawn was refused "<capability>: no locked package provides it", because the capability was a workspace default every soul received. A preview kernel built for an unrelated change was refused the same way, which ruled out the kernel.

# What to do

On a host where every soul is refused for one capability, run `oats sync --plan` first: it names the remote it can't read. Then check the operator's access (`gh repo view`, `git ls-remote`). The remedy is access to the repository or a change to the workspace's package source, the workspace owner's call. The hosts that still spawn don't prove the package is fine: they run a cached version.
