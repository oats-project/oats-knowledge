---
type: Lesson
title: Before ruling from a prototype's code, read the key's whole handler by the thing's own state name
description: On the aweb desktop build a design lead ruled "a sheet owns the keys" from one block of the design artifact's code and applied it to a second thing that looks the same and is handled elsewhere; the wrong rule cost nine code rounds and three design walks, and the same mistake recurred once in small when a clause lived in the code of the thing beside it.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [design-verdict, prototype-as-spec, ruling, review-loop, aweb-app]
timestamp: 2026-12-06
---

# What was observed

The build follows a design artifact whose code is the spec for keys and focus. The artifact
has two panels at the right that look alike: a plain sheet, and the aweb agent's
conversation. Its key handling for each is separate code under separate state names. The
plain sheet owns Esc and the reading keys at every width. The conversation is a region
beside the page on a wide window (the keys go where the cursor is) and a cover on a narrow
one.

The lead ruled "a sheet owns the keys at every width" from the plain sheet's block. The
build had one component for both, and its only sheet a person could open was the
conversation. A design QA then reported "reading keys leave an open sheet" on the
conversation, and the lead upheld it. Two walks later a QA found that a page's tab key did
nothing beside the open conversation: the page's keys had been taken from the person.

After the correction the same mistake recurred in small. The developer read the
conversation's own regions and concluded that Esc beside the conversation belongs to the
page alone. The clause that closes the open conversation sits in the page row's own Esc
branch, not in the conversation's code. The lead accepted the summary without reading that
branch; the next QA saw it as a "nuance" and did not call it a finding.

# The lesson

- A ruling taken from one block of a prototype's code holds only for the state that block
  tests. Find every state name the prototype uses for the thing, and read each path.
- A thing's behaviour can live in the code of what is beside it. For a key, read the
  handler from top to bottom, not only the thing's own block.
- When the app has one component where the prototype has two states, the ruling names
  both and says which it is for.
- A design QA's brief names the prototype's state, not the app's component, and tells the
  QA to read the handler first. A QA that compares behaviour only at the points the brief
  lists will confirm a wrong rule.
- Treat a QA's "nuance" as a finding until the code says otherwise.

# Cost

Code rounds 12 to 20 of the piece and design walks 6 to 8 came from this one ruling. Each
late finding was real and small: the focus after a navigation, Esc's order, a second
opening of the same thing. None was found by the round before it, because each reviewer
checked the rule as written.

Evidence: the fidelity piece of the aweb desktop build, 2026-12-06; the lead's notes.
