---
type: Lesson
title: A conversion done in a merge can undo an earlier piece's security fix; check each converted line against that piece's fixes
description: Piece 6 converted piece 5's requests to a new shape after both had their security reads; the conversion dropped the person's id from "Remove a person", undoing piece 5's medium fix M2, and the build lead accepted it without checking; the maintainer caught it.
about: [system/aweb-app]
kind: lesson
tags: [review, security, merge, aweb-app]
timestamp: 2026-12-08
---

- **What happened.** Piece 5's security read found that "Remove a person from a team" could name the wrong team (M2), and the fix named both, each with its id. Piece 6 then changed the request API (ids out of the words, one `about` subject as data) and converted piece 5's requests in its merge. The conversion kept the team as `about` and the person by name only. The build lead had said "if both must carry ids, ask me", and then accepted the result without checking it against M2. Nobody's security read covered the merge commit.
- **The rule.** When a merge converts another piece's code to a new API, list that piece's security fixes and check each converted line against them before the call. A conversion after both security reads gets its own read of those lines, by the lead or by a reviewer.
- **Why it matters.** Each piece's security read is at its own commit. The merge commit belongs to neither, and a fix can disappear between them with every test still green.

**Observed:** 2026-12-08, the aweb desktop build, piece 6's merge of main after piece 5 landed (maintainer RETURN at the merged head)
