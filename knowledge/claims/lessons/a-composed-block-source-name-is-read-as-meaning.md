---
type: Lesson
title: A composed block's source name is read as meaning by the Desktop and the upgrade filter, so keep it and add provenance beside it
description: Renaming the kernel's composed-block sources to capability:<id>:… would break released readers - the Desktop treats every capability:<suffix> source as a capability it can open and the upgrade filter drops closing blocks it doesn't know - so an identifier with a structured prefix is a contract on its prefix; keep the old names and add provenance as a new optional field.
about: [system/oats-kernel, system/oats-desktop]
kind: lesson
tags: [kernel, desktop, composition, contract, identifiers, upgrade]
timestamp: 2026-12-07
---

# What happened

The first drafts of the core-briefings design (2026-12-07) proposed renaming `kernel:instance-boundary` and `work-mode:<mode>` to `capability:<id>:instance-boundary` and `capability:<id>:work-mode:<mode>` once the core carries them. The contract's other side found two released readers that give the prefix meaning: the Desktop offers every `capability:<suffix>` source as a capability to open (it would offer one that does not exist), and the kernel's upgrade filter keeps only the closing blocks it knows, so it would drop renamed ones. The design kept the names as compatibility identifiers and added the contributing capability as optional provenance on new homes; homes composed before keep provenance absent.

# Lesson

Before renaming an identifier that appears in a JSON answer or a composed file, search its readers for prefix parsing, not only for exact matches. A string with a structured prefix is a contract on its prefix too. Add new meaning as a new optional field beside it.

Relates to: `nodes/oats-kernel-expert/lessons/kernel-composed-text-is-executable-surface.md`.
