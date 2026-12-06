---
type: Decision
title: In the aweb app, an agent conversation is aweb mail threads; needs-you is a thread, or the harness's prompt on the terminal; a decision offers up to five options
description: The person who decides set, on 6 Dec 2026, the aweb app's thread model - mail threads between the person and the agent, thread surfaces only for agents that resolve the capability aweb.threads, needs-you from a thread or (for permissions) the harness's own prompt on the terminal, no agent-set waiting claim and no board, and three message kinds (a decision with up to five numbered options, an FYI, long-form HTML drawn in a sandboxed frame).
about: [system/aweb-app, system/aweb]
kind: decision
tags: [aweb-app, threads, needs-you, aweb.threads, design, contracts]
timestamp: 2026-12-06
---

# The decision

Given by the person who decides on 6 Dec 2026, partly to the release maintainer and partly to the build lead, while the build's contracts moved to follow the serving side:

- **Transport.** "Behind the designed conversation, the transport is aweb mail threads between the person's id and the agent. The agent replies in the thread it was asked in and starts a new thread for an unrelated matter; the design does not change." The composer sends as the person; reading never acks as the agent.
- **A capability.** Thread messaging is a capability of its own, `aweb.threads` (core is `aweb.core`), a default at onboarding. The app draws thread surfaces only for an agent whose resolution holds it; otherwise the terminal only.
- **Needs-you has two sources only:** a thread that needs the person, and the harness's own detection (a permission prompt, a question dialog) shown on the terminal. No agent-set waiting claim and no board. `aweb.threads` steers questions into threads; permission prompts stay on the terminal, because the harness raises them and no instruction avoids them, so the terminal path is the normal path for a permission. His words on it: "if the thread based capability is done well the needs you will always come from a thread ... I like the terminal thing as fallback".
- **Three kinds of message**, all in the agent's voice: a decision (context, then numbered options picked by number; "lets allow up to 5", refusing the lead's nine), a short FYI, and long form in minimal HTML.
- **Long form** is one row in the thread that opens the sheet; the HTML is untrusted agent content, drawn in a frame with no script, no outside loads and no access to the app or the desktop bridge, with loading, failed and too-large states.

# How to apply

A screen or a contract row for agent conversations follows this model: a per-agent `aweb.threads` flag, needs-you per thread rolled up per agent, a kind per message with options as data, the pick sent back as the person's reply. More than five options is drawn as an FYI (the lead's proposal, not his word). The design artifact's "board" panel tab was unreachable code, so no drawn screen lost by dropping the board.
