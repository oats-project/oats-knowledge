---
type: Decision
title: A scheduled wake refused after its text was pasted ends, and is never typed again
description: When the look just before the Enter refuses (held.unsubmitted), the wake's text is already in the harness's input line, so the wake ends (pending false) instead of retrying; callers of `oats session input` treat E_SESSION_PROMPT_OPEN with unsubmitted as delivered to the line, and without it as nothing typed.
about: [system/oats-kernel]
kind: decision
tags: [wake, schedule, session-input, at-most-once, antigravity]
timestamp: 2026-12-09
---

# The decision

A wake must never be typed twice. An input to an agy home looks at the screen twice: before any key,
and once the paste has settled, just before the Enter. A refusal at the first look types nothing, so
the scheduled wake stays pending without expiry and is typed once, at the first tick that finds the
input line empty again (one pending wake stands for every later due minute of its job, so a draft
left for hours costs one late wake, not a pile). A refusal at the second look (a dialog opened or a
person typed while the paste settled) leaves the wake's text in the input line: that run ends the
wake, and its text waits there for the person's Enter.

The same rule for every caller of `oats session input`: E_SESSION_PROMPT_OPEN with
`details.unsubmitted: true` means delivered to the line, don't send again; without it, nothing was
typed, send again later.

# Why

OATS 0.70.10 kept such a wake pending. The next tick found the wake's own text as a draft and held;
once the person sent that line, the next tick typed the wake again: twice. At-most-once was chosen
over at-least-once because the text is already visible to the person who decides.

# Rejected

- **Sending only the Enter on the next tick when the box still holds exactly the wake's text:**
  delivers sooner, but needs memory of which paste is whose; not worth it for a narrow race.

# Evidence

oats-project/oats#2163 (lib/schedule.mjs performWake; test/wake-hold.test.mjs pins one delivery over
later ticks). The aweb host wake broker, which pauses a home on this refusal today, lives in the aw
repository and was asked to keep the item pending instead.
