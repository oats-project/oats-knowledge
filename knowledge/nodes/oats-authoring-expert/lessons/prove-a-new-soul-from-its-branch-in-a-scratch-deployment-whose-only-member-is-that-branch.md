---
type: Lesson
title: Prove a new soul from its branch in a scratch deployment whose workspace and only member is a local bare copy of that branch
description: Members resolve at the remote default branch's observed head and --preview runs no provider hooks, so a soul on an unmerged branch is proven by real spawns in a scratch deployment whose oats-workspace.yaml and oats-membership.yaml point at a file:// bare repo of the branch.
about: [system/oats-authoring]
tags: [soul, authoring, proof, spawn, scratch-deployment, workspace]
timestamp: 2026-12-02
---

# Lesson

A soul on an unmerged branch can't be spawned in an ordinary deployment: member discovery
reads the remote's observed default-branch head, not a local checkout. `oats spawn --preview`
resolves the declaration but runs no provider hooks, so it proves nothing about identities,
knowledge or launch.

To spawn it for real before merge:

1. Push the branch into a local bare repository in a scratch directory.
2. Make that repository's default branch the work branch plus one commit that rewrites
   `oats-workspace.yaml` (members: only `file://<scratch>/repos/<repo>.git`) and
   `oats-membership.yaml` (workspace: the same ref). Member and workspace refs accept
   `file://` and absolute paths.
3. Give the scratch `oats-local.yaml` the host's real messaging and knowledge settings, so
   spawned homes get identities and read the knowledge base.
4. `oats sync`, then spawn with a task file. After each new commit, push the branch and
   rebase the rewrite commit onto it.

# Why

The proof a soul PR needs is a fresh instance doing the work the soul exists for: real
spawn hooks, real messaging, its own children. Only a deployment that resolves the branch
gives that.

# Limits

The scratch deployment shares the host: the messaging team, the tmux server, credentials of
CLIs the soul uses. Name instances so they can't collide with live ones, tell them who stands
in for their person, and retire them after.

# Evidence

oats-project/oats#2156 (2 Dec 2026): two new souls and one changed soul spawned this way;
every provider hook passed, including an okf.json version 2 subjects declaration; one
instance spawned two children of its own and reported by mail.
