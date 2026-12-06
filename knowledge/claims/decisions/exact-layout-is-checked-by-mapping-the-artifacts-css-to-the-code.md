---
type: Decision
title: A built UI is checked against its design artifact by mapping the artifact's CSS to the app's code, rule by rule with the cascade resolved, not by a screenshot walk
description: After pair comparisons and design walks passed and the person still saw spacing differences, he ruled that the layout check maps the artifact's code to the app's code; four readers resolving the artifact's layered cascade per width found 126 differences the pair tool had never mapped.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, design, verification, css, layout, artifact]
timestamp: 2026-12-06
---

# The decision

The person who decides, 6 Dec 2026, after seeing spacing differences in a build whose pair tool said
0 differ and whose frame eight design walks had called aligned: "We need to make sure the design
system and the UI it produces matches the design artifact layout exactly". When the lead started a
design QA to overlay screenshots of every screen: "this should not be QA, since we have the html of
the artifact and the code of the app we can literally map the spacings from the code". With it:
every child of the lead runs on Claude Code with Opus (a check is by a fresh agent, no longer by
another model family).

# How it is done, and what it found

The artifact is one HTML file with its CSS inline. Four readers each took an area (tokens and frame;
rows and buttons; the page; overlays) and gave, for each element and property, the artifact's final
value at each width band, citing the winning rule's line, beside the app's value with its file and
line. The cascade matters: the artifact was written in layers (a first pass, a restyle, later
additions, media and container rules), and later rules override earlier ones. Result at one commit:
126 differences (focus and hover marks, the pointer's shape, font smoothing, layer order, skeleton
insets, a missing request line that shifted eight pages by 74 px, column sides at narrow widths),
against all theme tokens matching.

Two of the predecessor's rulings were corrected by it: a filter line drawn at rest that a ruling said
was absent, and column sides kept at 12 px where the artifact's later rule draws 28 px and nothing is
broken. The rule that stays: what the artifact draws wins unless what it draws is broken (content out
of its box, clipped, over something, out of reach); then the rule written for that width wins.

# How to apply

Map code to code first; keep the pair tool to hold each fix (every fixed difference gets a pair or a
test that fails on the old code); measure the window size the product opens at (the desktop opened at
1280 px, which the pair tool never measured). A screenshot overlay is for computed effects the code
does not show plainly (a flex item squeezed by a long list).
