---
type: Lesson
title: "The Antigravity CLI (agy) reports no dialog through its hooks, so only its screen tells a dialog or a draft"
description: "agy 1.5.26 fires no hook when a dialog opens and none at all when one is refused, preselects Yes on its permission and trust dialogs, and a PreToolUse hook that prints {} denies the call; a hold for agy has to read the pane's screen, and the screen is versioned evidence."
about: [system/oats-kernel, workstream/provider-integration]
kind: lesson
tags: [antigravity, agy, harness, hooks, dialogs, screen-reading]
timestamp: 2026-12-08
---

# What was observed

A probe of `agy` 1.5.26 (macOS, a made-up home with canary hooks in `<home>/.agents/hooks.json`):

- Hook events are SessionStart (with the first prompt), PreInvocation, PostInvocation, PreToolUse, PostToolUse and Stop. **None fires when a dialog opens**, and a refused dialog fires nothing at all: no PostToolUse, PostInvocation or Stop.
- The permission dialog preselects "1. Yes, run command" and the per-directory trust question preselects "Yes, I trust this folder", so one Enter approves either.
- A workspace `PreToolUse` hook that prints `{}` **denies** the tool call ("tool call denied by pre-tool hook"); empty output lets it through. Do not install a no-op hook that prints an empty object.
- `agy` reads the start directory's `AGENTS.md` and `.agents/skills` itself (with no Git repository it does not walk up). It has no switch for another configuration directory: every home shares the user's sign-in, settings with their `trustedWorkspaces` list, history and self-updating binary.
- The screen does tell the states apart: a dialog (`↑/↓ Navigate`, "Requesting permission for:", "Do you trust the contents of this project?"); a draft (`> text` on the input line, the `? for shortcuts` hint gone); a turn (footer `esc to cancel`); idle (empty input line and `? for shortcuts`). A line typed mid-turn is queued and runs as the next prompt.
- The trust question names the directory as tmux gave it (symlinks kept), and the Linux x64 build paints the same question as macOS.

# Why it matters

A claim-based hold (the mechanism Claude Code's hooks feed) cannot cover this harness. A hold has to read the pane's visible screen, matched exactly against recorded shapes, and fail closed on anything else, because the screens are evidence of one `agy` version and the binary updates itself.
