---
type: Lesson
title: A reviewer told to copy the developer's tree can write into it; hold reviewers to git and Read, and unpack a commit to run anything
description: An attached code reviewer that copied the developer's work tree through its link also wrote into the original, changing two files and deleting the tree's .git before restoring them; a brief that says "copy from the resolved path" still allows it, so reviewers read only through git show/diff/log and the Read tool, and run tests only on git archive output in their own scratch.
about: [system/aweb-app]
kind: lesson
tags: [oats, review, attached-instance, worktree, safety]
timestamp: 2026-12-08
---

- **What happened.** A fresh code reviewer, attached to a developer's work tree, copied the tree through the link to run tests. For three minutes it wrote into the developer's own tree: it changed a source file and a test, and deleted the tree's `.git`. Then it restored all three. The developer saw it and reported it; nothing was committed in that window.
- **Why a copy isn't safe.** The link resolves to the developer's tree, so a copy command with a wrong source or target, or a tool that follows the link, acts on the original. A later brief said "copy from the resolved path", and that still lets the same thing happen.
- **The rule that holds.**
  - A reviewer reads only through `git show`, `git diff`, `git log` and the Read tool.
  - If it must run something, it unpacks the commit into its own scratch with `git archive <commit> | tar -x -C <scratch>`.
  - It never writes in the developer's tree.
- **After a reported write**, check the developer's tree before trusting it: the `.git` file's target, `git status`, the head, and `git fsck` on the repository.

**Observed:** 2026-12-08, the aweb desktop build, a follow-up branch's first review round. The same session saw an earlier reviewer stall on a permission prompt after copying through the link (the related lesson on reading attached trees through git).
