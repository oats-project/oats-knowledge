---
type: Lesson
title: A capability id alias must make the two ids one entry in precedence, not a mapping applied per declaration
description: Mapping an old capability id to a new one only where a declaration's source provides the new id leaves two names in a name-keyed composition, so mixed sources load two cores and opt-outs work one way only; treat both ids as one entry, the higher level winning with its own source and id, and off under either removing either.
about: [system/oats-kernel]
kind: lesson
tags: [kernel, capabilities, alias, precedence, rename, composition]
timestamp: 2026-12-07
---

# What happened

The aweb.core probe mapped `oats.core` to `aweb.core` per declaration, only when that declaration's selected source provided `aweb.core`. A workspace default from the dual-manifest package plus a soul's `oats.core` from a member with only `oats.core` left both names; composition keys by name, so both cores resolved and soul resolution failed on a duplicate skill, a failure that also reached an existing sandboxed home's start. And `aweb.core: off` did not remove an unmapped `oats.core` default. A first fix, refusing the surviving pair across levels, was wrong too: it made ordinary precedence an error.

# Lesson

When an alias joins two ids, define precedence and opt-out on the joined entry: a declaration of either id replaces the inherited one of either id, keeping its own source and id; `off` under either id removes either; only both ids at one level is a conflict. Test both directions of mixed sources and both opt-outs.
