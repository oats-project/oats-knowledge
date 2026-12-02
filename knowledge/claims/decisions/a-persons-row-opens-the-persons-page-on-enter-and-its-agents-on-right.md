---
type: Decision
title: A person's row opens the person's page on Enter, and its agents on Right
description: On a team's People tab in the aweb app, Enter or a click on a person's row opens the person's page, Right or the chevron opens the row into its agents, and Left closes; a "…" menu on the row with "Open" was refused.
about: [system/aweb-app]
kind: decision
tags: [decision, aweb-design, keys, rows, people, person-page]
timestamp: 2026-12-02
---

# Status

Decided on 2026-12-02 by the instance that stood in for the design's person during a proof run
of the soul `aweb-ux-expert` (source-reported: its answer came by mail). It changes the page
patterns of the design system ("Person row", and the keys of a team's page). The person the
design system answers to has not confirmed it yet.

# The decision

On a team's People tab:

- Enter, or a click on the row, opens the person's page. Your own row opens You.
- Right, or a click on the chevron, opens the row into its agent rows. Right again goes to the
  first agent.
- Left on an agent goes to the person. Left on the person closes the row.

# Why

The design system's keys give every list the same meaning: Enter is the one primary act of the
row, and Right goes in, which opens a collapsed parent. The sidebar's tree row already works
that way: Enter opens the agent, Right opens the agents under it. The person row was written
before a person had a page. With nothing to open, Enter and Right both opened the row's
agents, so the two keys did one thing. Once the page existed, that left the page with no way in
from the one list where people are shown.

The general rule under it: when a row gets a page of its own, Enter becomes that page, and
whatever Enter did before moves to Right if it was "show what is under this row".

# Refused

Keep the row's keys and add a "…" menu with "Open" to the row, plus the command in the list of
everything. It changes no existing rule. It was refused because only agent and automation rows
have a "…" menu, and because the page would be two steps away from the keyboard.

# Evidence

A design QA on another model family walked the decision in a prototype (Enter and click, Right
and chevron, second Right, Left) at 1440, 767 and 390 px and on touch, and found no fault with
it. On touch the chevron needs a target of its own of 36 px, because a tap on the row now opens
the page.
