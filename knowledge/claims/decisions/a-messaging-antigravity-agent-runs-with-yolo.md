---
type: Decision
title: "An unattended Antigravity (agy) agent that takes messages is spawned with --yolo"
description: "agy's auto mode sandboxes commands with no network, so aw messaging fails; its default mode stops at every permission dialog, which a typed message can approve; so a messaging agy agent runs with --yolo, opted in per spawn. Yolo does not skip agy's trust question."
about: [system/oats-kernel, workstream/provider-integration]
kind: decision
tags: [antigravity, agy, yolo, permissions, messaging]
timestamp: 2026-12-08
---

# Decision

Taken with the person who runs the deployment (2026-12-08): an `agy` agent that takes messages is spawned with `--yolo` (`--dangerously-skip-permissions`), opted in per spawn, never by default.

# Why

- **Auto mode** runs commands in agy's own sandbox with the network blocked: `aw mail` and `aw chat` fail, so the agent can't answer or be reached. Rejected.
- **Default mode** stops at every permission dialog until someone answers. With no screen hold, a message the wake broker types in lands on the dialog and its Enter confirms the preselected Yes, approving a command nobody read. Rejected for unattended agents.
- **Yolo** has no permission dialogs at all.

A yolo launch still shows agy's per-directory trust question (observed in a live spawn, agy 1.5.26); the launch-prompt controller answers it the same way as without yolo.
