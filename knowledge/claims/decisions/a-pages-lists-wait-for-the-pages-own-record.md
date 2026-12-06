---
type: Decision
title: In the aweb app, a page's lists wait for the page's own record, and no head shape is stored
description: On an aweb page whose head depends on a record's text (an automation, a machine), nothing is drawn under the head's skeleton until the record is there, so nothing drawn moves at any width; remembering each head's shape as line counts per record was refused.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, loading, skeleton, nothing-jumps, stored-state]
timestamp: 2026-12-06
---

# The decision

On a page whose head depends on a record, the lists under the head wait for the record.
The page draws the head's skeleton alone. When the record is there, it draws the whole
head, and the lists take their remembered room or their rows in their final place from the
first frame.

A list read that fails while the record still comes shows its error line and "Retry" at
once: a failure is never hidden behind another read. That one line may move once when the
record arrives. Nothing else may.

# Why

The head's height depends on the record's text and on the window's width. A skeleton of
the lists under a head of unknown height moves when the record arrives; a review round
measured 184 px on one page and 29 px on another. The rule of the app is that nothing a
person reads or aims at moves by itself.

# What was refused

- **Remembering each head's shape as line counts per record.** It is exact only at the
  same width and with the same font. It adds stored state per record, with its bounds and
  its checks. What it buys shows only when a second visit is slow enough to draw a
  skeleton at all.
- **One skeleton line per head part, with the lists drawn under it.** It moves whenever a
  text wraps.

# Scope

The frame's sidebar and dock keep their remembered shape: their height does not depend on
text. A slow load of such a page shows less: a head's skeleton, then everything.

# Status

Taken by the build's design lead; on the list of gaps settled for the person, who may
overrule.

Evidence: the automations piece of the aweb desktop build, code round 24, 2026-12-06; the
lead's notes.
