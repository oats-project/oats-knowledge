---
type: Decision
title: Before typing into a harness that raises no claims, the kernel asks only "is a dialog open?" and "is a person typing?", never the screen's layout
description: An input or wake to an agy home refuses only on a dialog's words anywhere or a draft in the input box, found by its structure (the lowest `>` box between two full-width rules); panels, status fields, footer and harness version are no condition, and a screen with no input box refuses.
about: [system/oats-kernel, workstream/provider-integration]
kind: decision
tags: [antigravity, agy, session-input, wake, screen, fail-closed]
timestamp: 2026-12-09
---

# The decision

For a harness whose dialogs fire no hook (agy, the Antigravity CLI), the screen is the only evidence
before a keystroke. The check asks two questions only:

- **Does a dialog ask for an option?** Its words anywhere on the screen refuse: agy preselects Yes, so
  an Enter approves a command.
- **Is a person typing?** The input box, found by its structure (the lowest run of rows between two
  rules as wide as the screen's widest rule, whose first row is `>`), holding anything but its
  mode's hint refuses: a line typed there is joined to the person's draft.

Anything else is typed. A screen with no input box at all (an overlay, a sign-in frame) refuses,
because an Enter there could pick something nobody saw; a held wake goes in once the box is back.

# Why

OATS 0.70.10 read agy's screen as a layout recorded from one version (last two text rows = input
and footer; a status row of one to three fields). agy updated itself from 1.5.26 to 1.5.27 and drew
a background-tasks panel under the input box and two more status fields; every wake and input to
every agy home was refused for a day. The protection people need lives in the two questions; the
layout only made delivery depend on the version. The person who owns the product said so directly:
don't check the version, check whether the user is typing or the harness is asking for options.

# Rejected

- **Recording each new version's layout beside the old one:** fixes today's screen and breaks at the
  next panel the harness adds.
- **Telling a draft from the mode hint by ANSI attributes (the hint is dim):** more fragile than the
  hint list plus the hint's form (`<Name> mode: … (shift+tab to cycle)`).
- **Any `>` row between two rules:** a sent message in agy's conversation has the same shape under a
  shorter (60-column) rule; with the box off the screen it was read as the box (found by a fresh
  reviewer). Requiring both rules to span the widest rule tells them apart above 60 columns; below,
  the error is a `draft`, which refuses.

# Residual risk, accepted

A dialog the harness draws without any known word, below an empty input box, is typed onto. The
trust question (whose Enter trusts a directory) stays an exact match of recorded words.

# Evidence

oats-project/oats#2163 (agy 1.5.27 captures beside 1.5.26's, both read right; two review rounds).
