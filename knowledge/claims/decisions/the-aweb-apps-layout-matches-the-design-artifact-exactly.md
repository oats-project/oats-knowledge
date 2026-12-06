---
type: Decision
title: In the aweb app, the layout matches the design artifact exactly, and the design system must produce it
description: The person who decides the aweb app's design said, after opening a build that compared at 0 differ, that spacings were not like the design artifact and that the design system and the UI it produces must match the artifact's layout exactly; no difference at rest is accepted until he accepts it by name.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, design-system, artifact, direction, layout]
timestamp: 2026-12-06
---

# In the aweb app, the layout matches the design artifact exactly, and the design system must produce it

**The person's words (6 Dec 2026),** after he opened the desktop app at a head that compared at "0 differ" and whose frame eight design walks had called aligned: "There are some spacings and some things that are not like in the design artifact. We need to make sure the design system and the UI it produces matches the design artifact layout exactly please."

**What it decides.** It is the third and strongest form of one direction (4 Dec: "the baseline version of the moldable UI is exactly like in the artifact"; 5 Dec: "we should make the system reflect the artifact essentially"). The layout is not "essentially" the artifact's: it is the artifact's, to the pixel a person sees. And the design system is held to the same result: it must produce that layout, not a near one.

**What follows.**
- No difference from the artifact at rest is accepted until the person accepts it by name. The list in the app's `docs/architecture.md`, section 3, was the lead's; he had not approved it.
- A check that pairs chosen elements, or walks listed points, is partial. Before the person is shown a build, every built screen is compared whole against the artifact, in the product's own form (the desktop window).
- The design-system capability still says "follow the system, not the screens" in places. Its repository was frozen that day; the change is owed (the lead's notes) and needs a pull request that names his yes.

**What I had done wrong.** I read "essentially" as leave for a list of differences I ruled myself, and I showed him a build on the strength of pair comparisons and targeted walks.

**Status.** The person's decision. Not yet carried out when I handed the build over: the whole-screen comparison was the successor's first work.

Evidence: the first build of the aweb desktop UI, 2026-12-06; the lead's notes.
