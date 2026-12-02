---
type: Decision
title: In the aweb app a person sees what their teams give them, with no scope switch, and one design serves every case
description: Pages show what the person's teams give them; each thing once, by its owner, with a label that says whose; admins also see every team. No "my teams / organization" switch, no organization-wide page for everyone, no simpler design for a one-team organization.
about: [system/aweb-app]
kind: decision
tags: [design, scope, teams, organization, aweb-app]
timestamp: 2026-12-02
---

# Decision

Pepe, over the v61 candidate (29 Nov to 2 Dec 2026):

- A person sees what their teams give them. There is no switch for scope.
- Each thing is shown once, by its owner, and a label says whose it is ("Soul · Platform").
- An admin also sees every team in the Teams overview, and History of changes.
- One design in every case: an organization with one team shows that it has one team.
- The Organization page has four tabs: Teams (first, Overview then List), Souls,
  Capabilities, Machines.

# Refused

- A scope switch, "my teams / organization" (versions 13 to 25).
- An organization-wide page for everyone.
- A simpler design for one team, one person or one machine.
- Owner icons ("don't make up icons"); a label "Org wide" on each row; one flat list;
  "Platform team" with "team" after a name.
- Tabs People, Changes, Hosting, Organization and Permanent agents; "Set-up" as the page's
  name.

# Why

A person acts within their teams; a switch makes them choose a lens before they can see
anything. Showing each thing once, by its owner, keeps a long organization readable. One
design avoids a second layout that nobody tests until a company grows into it.

# Open

A member can't see a team they are not in, so can't find one to ask to join. This differs
from the spec of record and is the spec keeper's to settle.

# Evidence and limits

The v61 design lead's hand-off at version 67 (decisions 1, 2, 6, 7, 9, 10), forwarded by
release-maintainer on 2 Dec 2026; release-maintainer's own record of 29 Nov.
