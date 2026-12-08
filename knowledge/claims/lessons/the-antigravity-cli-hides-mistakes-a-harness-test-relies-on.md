---
type: Lesson
title: The Antigravity CLI hides four things a harness test or launch relies on
description: agy 1.5.26 runs an unknown --model id on the account's default model without a word, raises no permission dialog in auto mode (even for work outside its folder), echoes every line it is sent so text quoting a dialog reads as one, and quits on C-c; a test or a launch that assumes otherwise passes or fails for the wrong reason.
about: [system/oats-kernel, workstream/provider-integration]
kind: lesson
tags: [antigravity, agy, harness, launch, dialog, testing]
timestamp: 2026-12-08
---

# What was observed

While building and rehearsing the `antigravity` harness (OATS 0.70.9 and
0.70.10) against `agy` 1.5.26:

- **An unknown model id is not refused.** `agy --model <id>` with an id the
  account doesn't offer starts normally on the account's default model. A
  spawn with a misspelt model looks healthy and runs a different model. Check
  the id against `agy models` before relying on it.
- **Auto mode raises no dialog.** Asked to create a directory outside its
  workspace, `agy` in auto mode ran the command with no permission dialog. A
  test that needs a live dialog has to run in default mode, which is a setting
  in `agy`'s own settings file, shared by every home of that user on the
  machine: changing it changes the person's own sessions too.
- **It echoes what it is sent.** Every line typed into the pane stays on the
  screen as the session's history. A screen reader that looks for a dialog's
  words therefore also matches a message that quotes them, and holds the home
  until that text scrolls off (OATS 0.70.10 treats this as fail-closed).
- **C-c quits the session**, where a person might expect it to cancel a turn.
  A test or a probe that sends C-c to stop a turn ends the agent.

# Why it matters

Each of these makes a check report the wrong thing: a model check passes on
the wrong model, a dialog test never sees its dialog, a hold looks stuck, and
a cleanup kills the agent. Probe for them before resting a result on them.

# Evidence

Live probes and rehearsals with `agy` 1.5.26 on macOS and Linux, 2026-12-08;
the part B screen tests in the oats repository (`test/antigravity-screen-holds.test.mjs`).
Refines the lesson that the Antigravity CLI reports no dialog through its hooks
(open proposal oats-knowledge#517).
