---
type: Decision
title: The aweb app is black and white; needs you is ink, and red means only a failure
description: No brand colour and no status hue in the aweb app's default theme: needs you is the darkest mark (solid ink, a bold count), working is a grey, red is for a failure and nothing else. A user's own theme may add colour.
about: [system/aweb-app]
kind: decision
tags: [design, colour, theme, needs-you, aweb-app]
timestamp: 2026-12-02
---

# Decision

Pepe, over the v61 candidate of the aweb app (versions 42 to 67, 29 Nov to 2 Dec 2026): the
palette is bb's own, light and dark, with no brand colour. "Needs you" is ink, the darkest dot
and a bold count; a working agent is a mid grey; red is for a failure only. Lines are quieter
than bb's (border 12% and 15%, hairline 8.5% and 11%, against bb's 14%/19.4% and 14.7%/21%).

# Refused

- A green brand colour (versions 42 to 65): refused on Joan's side's comments, then by Pepe.
- "Needs you" in the theme's status colour (amber in bb): the design skill's version 1 said
  so; version 2 replaces it.
- Red on non-failure acts. The reference screens still draw "Retire" in red in menus: that is
  drift, recorded in the design system's `drift-v67.md`.

# Why

Colour that means state only works if almost nothing else has colour; a brand hue competes
with "needs you", the one thing a person must see on every screen. Ink is the strongest mark
a black-and-white page has.

# Evidence and limits

The v61 design lead's hand-off at version 67 (decisions 36-38), forwarded unchanged by
release-maintainer on 2 Dec 2026; the frozen file's SHA-256 is in the capability's
`reference-screens.md`. Pepe's words are source-reported by the design lead.
