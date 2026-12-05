---
type: Lesson
title: Write who may do each act before a mock implements acts
description: Security reads of a mock data source kept failing on authorization (who may be an agent's owner, answer a question, retire a tree, run a team's automation) because the contracts named the acts but not who may do them; a table of who may do each act made the target finite, and the rules it holds are product rules to send with the contracts.
about: [system/aweb-app, workstream/coordination]
kind: lesson
tags: [contracts, authorization, mock, security-review, aweb-app]
timestamp: 2026-12-05
---

# What was observed

The read contracts of the aweb app said what each read gives to whom. The acts were listed by
name only, because the serving side had asked for reads. The mock that simulates those acts then
held an authorization model nobody had written, and each fresh security reviewer found another
hole in it: an owner that "could not be checked" could be claimed; anyone who saw a question
could answer it; a retire took agents that had been swapped in after the summary was shown; a
change that adds a person matched a display name.

# What to write first, even as a proposal

- For each act, who may do it, in the words "sees" (a list gives it to the caller) and "is a
  member of".
- A destructive confirmation binds to the exact set it showed: the act carries an opaque mark of
  that set and refuses when it changed.
- Seeing a question is not the right to answer it; being sent a request is not the authority to
  approve it.
- "Not known" and "could not check" never grant what "none" grants.
- A name in a reference is not a grant; an id never depends on a name.
- A change that adds a person names a verified person by id, or goes through an invitation.

These are product rules. Mark them proposed and send them with the contracts: the two sides and
the person decide them, not the mock.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05;
   notes/write-who-may-do-each-act-before-the-mock.md. Four security reads of the data piece of
   the aweb desktop build, 2026-12-04 and 2026-12-05.
