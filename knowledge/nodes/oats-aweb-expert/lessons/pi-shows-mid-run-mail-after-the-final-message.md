---
type: Lesson
title: On pi, mail that arrives during a run is shown after the run's final message, so it is late, and lost when that run ends the session
description: The aweb pi extension queues mid-run mail as a pi follow-up and acknowledges it at once; pi presents follow-ups only when the agent would stop. The mail is read on the server for the rest of the run, and never handled if the run is interrupted or its last act stops the session. A history scan that shows such mail as read is seeing the queue, not a loss.
about: [system/oats-aweb]
kind: lesson
tags: [aweb, pi, delivery, follow-up, mail-loss, retirement]
timestamp: 2026-12-05
---

# The claim

With `@awebai/pi` 0.4.0 on pi 1.3.0, mail for a pi agent takes one of two paths:

- **Agent idle:** the extension starts a turn with the mail. Measured: within a second.
- **Run active:** the extension sends it with `deliverAs: "followUp"`. Its hand-over resolves when
  `pi.sendMessage` returns, and the shared channel core then writes its delivery mark and
  acknowledges the mail. pi reads the follow-up queue only when the agent would stop, so the mail
  is appended milliseconds after the run's final assistant message.

So `read_at` precedes the model seeing the mail by the rest of the run. Outcomes:

- **Late**, in the normal case. One build lead's session: 110 delivery marks, every one presented,
  15 of them late by 9 to 250 seconds.
- **Lost when the run is interrupted.** pi's `AgentSession.clearQueue()` empties the agent's
  queues and returns only the user's own queued text; queued extension messages are dropped. It
  runs on Esc, on an extension's abort, on the dequeue key and on tree navigation. This is the
  loss reported upstream as aweb#68.
- **Lost when the run's last act ends the session.** In a rehearsal, a reply was acknowledged
  while a pi agent was inside one long tool call. It was presented three milliseconds after the
  agent's final message, which reported that no mail had been shown. The agent had already
  scheduled its own retirement and was stopped seconds later.
- **Held until the next run** when a run ends in a provider error: the loop returns without
  reading the follow-up queue. Read in source, not reproduced.

# What to do

- A pi agent that finds mail in `aw mail inbox --show-all` during a run, already read and never
  presented, has found the queue. Handle it once by id; the presentation at the end of the run is
  a duplicate.
- Before any act that ends the session (retire, stop) and after any interrupted turn, compare the
  delivery marks (`<identity home>/channel-delivered-ids.json`, kept 24 hours) or the mail
  history with the ids already handled.
- A sender reads `read_at` as "handed to the harness", never as seen.

# Recheck

The published 0.5.1 source still queues mid-run mail as a follow-up. A release that acknowledges
when pi emits the message, or that delivers mail as a steer, supersedes this lesson.

# Related

- [aw's non-acking mail read is mail threads plus mail show](/claims/lessons/aw-non-acking-mail-read-is-threads-and-show.md): the reads to use for the comparison, since `aw mail inbox` acknowledges what it shows.

# Citations

1. awebai/aweb at `df2f356b`, `pi-extension/src/wake.ts` (`deliveryOptionsForAwakening`, the wake dispatcher), read 2026-12-05; the installed 0.4.0 bundle behaves the same.
2. pi 1.3.0 as installed: `core/agent-session.js` (`sendCustomMessage`, `clearQueue`), the interactive mode's callers of it, and pi-agent-core's `agent-loop.js`, read 2026-12-05.
3. Evidence: three pi sessions and their delivery marks, 2026-12-05.
