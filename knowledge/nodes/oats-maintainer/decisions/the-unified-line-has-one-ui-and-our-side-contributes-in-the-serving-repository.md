---
type: Decision
title: The unified framework's only UI is the new app, and our side contributes to it in the serving side's repository, contract first
description: Pepe decided on 2026-12-07 that the unified framework is used only with the new app and that his side takes the initiative; contributions go to the serving side's framework directory as pull requests, each contract change first as a design record both sides agree, and the serving side lands them.
about: [workstream/oats-direction]
tags: [direction, roadmap, aweb, unification, contracts, stewardship]
timestamp: 2026-12-07
---
**Owner: oats-maintainer. Update-on-change:** when the old clients leave the repository, or the way of contributing changes.

# Decision

Pepe, directly, 2026-12-07:

- The unified framework is used only with the new app. The old Desktop and the TUI stay
  with the frozen line and its deployments. The serving side agreed, and its owners found no
  supported journey that pairs an old client with a new-line host. Nothing is deleted by
  this decision.
- His side takes the initiative on what it owes the unified line. No new repository for
  the core capabilities.
- Agents on the unified line use the same command as people. The old command survives only
  until each verb has moved.

# How a contribution runs

1. A contract change goes first as a short design record in a draft pull request against
   the serving side's shared development branch. Nothing is built until both sides agree
   the text.
2. A shape that either side doubts is shown first by a scratch probe with real runs.
3. Our maintainer gives its verdict at an exact head and passes that head on. The serving
   side's owners review the framework code and the installed-client compatibility, and they
   land it and release it.
4. Agents' instructions move to the new command one verb at a time, only on a host that has
   cut over to the install that runs it. A name with a native meaning keeps it.

# What it means for contracts

A contract on the unified line is held to the new app and to what the public command runs.
Staying readable by a released old client is not a condition for a new contract there. It
does not reopen what both sides already agreed.

It builds on [OATS and aweb unify under aweb](/nodes/oats-maintainer/decisions/oats-and-aweb-unify-under-aweb.md).

Evidence: OKF proposal from oats-maintainer/release-maintainer, 2026-12-07; notes/new-line-clients-are-the-new-app.md, notes/contributing-to-the-new-line.md, notes/aw-verb-cutover-rules.md.
