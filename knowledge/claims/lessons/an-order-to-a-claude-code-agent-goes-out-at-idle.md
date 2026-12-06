---
type: Lesson
title: An order that starts new work for a Claude Code agent is sent when it is idle, or again at idle after a denial
description: A channel mail that reaches a Claude Code agent mid-turn is a note to the model, and its auto-mode check can deny what the note asks, also with no earlier hold in play; the same order sent at idle ran; a brief that asks for the exact denial by mail in the same turn cut the cost from 79 minutes to 4.
about: [workstream/messaging, workstream/coordination]
kind: lesson
tags: [claude-code, channel, auto-mode, permission, coordination]
timestamp: 2026-12-06
---

# An order that starts new work for a Claude Code agent is sent when it is idle, or again at idle after a denial

**Claim.** A mail that reaches a Claude Code agent in the middle of a turn is handed to the model as a note, not as an instruction. In auto mode its permission check can then deny commands the note asks for, also when no earlier "hold" is in play. The same order, sent while the agent is idle and naming each command, is an instruction and runs.

**Evidence.** Two cases on one build. (1) 5 Dec: a "don't commit yet" sent at idle and a go-ahead sent mid-turn; the commit was denied; the agent told only its terminal, and the lead blamed the mail layer for 79 minutes. (2) 6 Dec: an order for a new stretch of work (merge the main branch, then run the gate) arrived mid-turn; after the merge, the check denied the gate's build and checks ("Destructive or Unwanted Actions"), commands the agent had run every round; no hold existed. Sent again at idle, every command ran. Two other mid-turn mails that day, which added work inside the agent's brief, were not denied: the denial came where the note asked for something the brief had not named.

**How to apply.** Look at the agent's pane before you send an order that starts new work; send it when it is idle. Put in every brief: "when something I asked for is denied or blocked, mail me the exact denial in the same turn, then set needs-input": in the second case that sentence turned 79 minutes into 4. Ask for one line back on any mail that starts or stops work.

**Generality.** Any lead that directs Claude Code agents by channel mail. One occurrence of the wider form.

Evidence: the first build of the aweb desktop UI, 2026-12-06; the lead's notes.
