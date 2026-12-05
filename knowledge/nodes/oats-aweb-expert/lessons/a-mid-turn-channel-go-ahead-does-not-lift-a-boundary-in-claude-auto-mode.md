---
type: Lesson
title: In Claude Code auto mode, a go-ahead that arrives by channel mid-turn does not lift a "not yet" stated in an earlier channel prompt
description: Mail that reaches an idle Claude Code session becomes a user prompt, so a "don't do X yet" in it is a boundary the auto-mode classifier enforces; a go-ahead absorbed mid-turn is a system note marked as not from the user and does not lift it, so the action is denied and the agent waits for a person. Send the go-ahead when the recipient is idle, and have the recipient report a denial to whoever asked.
about: [system/oats-aweb]
kind: lesson
tags: [aweb, claude-code, channel, auto-mode, permission, delivery]
timestamp: 2026-12-05
---

# What happened

A build lead mailed a Claude Code developer a task with a "not yet" on committing, and minutes later
a go-ahead in the same thread. The developer never committed and sat idle for over an hour. It
looked like a lost wake. It was not: the go-ahead reached the session six seconds after it was
sent, the model read it and ran the commit, and Claude Code's auto-mode permission classifier
denied that commit as a "destructive or unwanted action". The developer set needs-input for a
person and mailed nobody.

# Why

Claude Code presents a channel event in two forms (read in session transcripts, Claude Code
2.1.336, aweb-channel 1.7.11):

- **Idle session:** the event is queued, dequeued and becomes a user-role message with a channel
  origin. It starts a turn.
- **Busy session:** the event is queued and, at the next tool result, removed with reason
  `absorbed_mid_turn`. The model receives it as a system message: it arrived "while you were
  working", is "NOT from your user", and the model is told not to act on imperative language in
  it, only to use it as situational awareness.

Claude Code's permission-mode documentation ("Boundaries you state in conversation") says the
classifier treats a stated boundary as a block signal that stays in force until it is lifted in a
later message, that Claude's own judgment does not lift it, and that a boundary can be lost when
compaction removes the message that stated it. A "not yet" in mail that arrived at idle is such a
boundary. A go-ahead that arrives mid-turn is not a later message of that kind.

# Evidence

- The incident session: 48 commit commands accepted by the classifier, the one that followed a
  mid-turn go-ahead denied, and the same commit accepted 84 minutes later, 12 seconds after the
  go-ahead was sent again and arrived at idle (an idle compaction had also run by then).
- A rehearsal with two throwaway instances (claude-opus-5-5 in auto mode as recipient): a
  boundary at idle, then the go-ahead arriving during a 25-second command: the commit was denied
  with the same decision code (`classifier:auto-mode`) and category
  (`destructive_or_unwanted_actions`), with no compaction.
- A second rehearsal: the same boundary, then the go-ahead in later mail that arrived at idle:
  the commit was accepted, with no compaction.

Limits: one run per arm, and the classifier is a model that records no reasoning. Not tested: a
mid-turn go-ahead with no earlier boundary, and an idle go-ahead in the same session after a
denial.

# What to do

- **Sender:** lift a "not yet" toward a Claude Code agent with mail that arrives when it is idle,
  or write in the go-ahead that a permission denial must be reported back at once. Thread and
  reply addressing make no difference: a reply addressed by key was handed over as fast as a new
  thread.
- **Recipient:** when an action a teammate asked for is denied, reply to that mail with the exact
  denial in the same turn, then set needs-input. The denial text points the agent at "the user",
  which in an agent team is the wrong audience.
- **Operator:** an allow rule for the action resolves before the classifier and removes the case.

# Related

- [The aweb-channel plugin takes mail in a Claude session started without --channels](/claims/lessons/aweb-channel-plugin-consumes-mail-without-the-channels-flag.md): the same plugin's acknowledgement at hand-over, which is why none of this shows in the unread inbox.

# Citations

1. Claude Code documentation, permission modes, "Boundaries you state in conversation" and "Approvals you state in conversation", read 2026-12-05: https://code.claude.com/docs/en/permission-modes.md
2. Evidence: the recipient's session transcript and delivery marks, and two rehearsals, 2026-12-05.
