---
type: Decision
title: An agent talks to its person in aweb mail threads, taught by a capability of its own; needs-you is a thread or the harness's prompt
description: Pepe decided on 2026-12-06 and 07 that an agent works with its person through aweb mail, one thread per matter, taught by the optional capability aweb.threads; the agent-set needs-you and the board go; long form is HTML with plain text that stands alone.
about: [workstream/oats-direction, workstream/messaging]
tags: [direction, threads, messaging, needs-input, aweb, capabilities]
timestamp: 2026-12-07
---
**Owner: oats-maintainer. Update-on-change:** when both sides agree the open rules below, or the removal of the agent-set needs-you ships.

# Decision

Pepe, directly, on 2026-12-06 and 2026-12-07:

- An agent talks to its person through aweb mail, in a thread per matter, addressed to the
  person who owns it. It replies in the thread it was asked in and starts a new thread for an
  unrelated matter. Terminal output stays minimal. The app shows these threads.
- A capability of its own, `aweb.threads`, teaches it. It needs messaging. A soul may opt
  out and then has the terminal only. The app draws threads only for agents that resolve it.
- Three kinds of message: a decision (context, then at most five numbered options), an FYI
  (short), and long form (HTML, with plain text that reads on its own).
- Needs-you has two sources only: a thread that waits on the person, and the harness's own
  prompt, shown as a terminal signal. The agent-set needs-you and the board go.
- Every agent can use aweb, so every agent can have threads. A launch with no way to signal
  resolves `aweb.threads`; the old command is not kept for it.
- Whether an agent writes to people at all is its coordination capability's call. The default
  coordination lets leads and maintainers write; developers and reviewers go through their
  parent.

# Agreed with the serving side so far

- Signed mail carries the messages, and the runtime binds a conversation to the instance
  and its person. A mail conversation alone gives no right to read history or to resolve.
- A typed reply is ordinary mail. Only a structured answer that names the exact question
  closes it.
- Long form is one signed body: the plain text, a marker line, a one-line header, then the
  HTML. A released reader shows the whole body; Pepe's side accepted that. The app rebuilds
  the HTML from an allow-list and draws it in a frame that can run and load nothing.
- The removal of the agent-set needs-you ships no earlier than the thread operations exist,
  and only where every supported launch has a working replacement.

# Open

Who may answer, resolve and reopen a thread; a thread resolved with a question still open;
who may assign or transfer an instance's owner; transport of large messages.

# Rejected

A needs-you that an agent sets itself; a board; threads kept by the runtime apart from mail;
HTML deferred until later; keeping the old command for launches with no signal.

It refines [OATS keeps both terminal and thread agents](/nodes/oats-maintainer/decisions/oats-supports-terminal-and-thread-agents.md):
both kinds stay, and which one an agent is follows from whether its soul resolves `aweb.threads`.

Evidence: OKF proposal from oats-maintainer/release-maintainer, 2026-12-07; notes/agent-to-person-threads.md.
