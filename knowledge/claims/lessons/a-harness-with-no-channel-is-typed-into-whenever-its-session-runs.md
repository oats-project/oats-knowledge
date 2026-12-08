---
type: Lesson
title: "A harness that gets mail through the host wake broker is typed into whenever its session runs, unless inspect reads a state or a claim holds it"
description: "The aweb broker gates only on `oats session inspect`'s state, and a tmux home inspects only unknown, shell or stopped; so for a harness with no native channel (codex, agy) mail and chat are typed mid-turn and over an open dialog, and until a screen-reading state ships, a hand-set permission or question claim is the only hold."
about: [workstream/provider-integration, system/oats-aweb, system/oats-kernel]
kind: lesson
tags: [wake-broker, delivery, session-inspect, claims, antigravity, codex]
timestamp: 2026-12-08
---

# How the broker decides

The host wake broker (aweb channel-core's terminal handler) asks `oats session inspect --home <home> --json` before each paste. It defers mail on `working`, refuses every kind on `blocked`, `shell`, `stopped` and `not-launched` (the delivery stays pending and is retried), and delivers on `unknown`. A chat is delivered on `working` too. It types through `oats session input`, which refuses only over a live `permission` claim.

A tmux home's inspect state is only `unknown`, `shell` or `stopped`. So for every harness the broker serves (no native channel: codex, the Antigravity CLI), mail and chat alike are typed whenever the session runs, mid-turn included, and over a dialog or a person's draft. A scheduled wake behaves the same: it holds only on a live `permission` or `question` claim.

# What follows

- For a harness whose hooks report no dialogs, nothing holds delivery today except a claim set by hand: `oats instance waiting set --producer <id> --reason permission|question --home <home>` (permission refuses every input, the broker's included; question holds a scheduled wake), cleared with `waiting clear` or by the session's next start.
- Protecting such a harness belongs in the kernel's inspect state or input refusal (screen-read), which the broker already honours; it needs no change on aweb's side.
- Say the consequence plainly in the docs when a release ships without it: a typed message can answer a dialog with its preselected option, or join a draft and submit it.
