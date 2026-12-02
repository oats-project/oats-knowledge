---
type: Lesson
title: A new soul names only knowledge subjects the accepted base already holds; a new subject follows in a second, one-line soul change
description: okf.json version 2 subjects resolve against the accepted base at spawn, and an unknown subject fails the spawn (E_CONFIG unresolved subject); a soul that needs a new subject ships naming an existing one, proposes the new subject at the same time, and names it once accepted.
about: [system/oats-authoring]
tags: [soul, authoring, okf, knowledge, subjects, spawn]
timestamp: 2026-12-02
---

# Lesson

A soul's `okf.json` version 2 lists `subjects`. Spawn resolves each against the knowledge
base's accepted state; a subject that exists only in an open knowledge proposal fails the
spawn with `E_CONFIG unresolved subject`. Version 1 has the same shape: an owned node must
be provisioned in `okf-base.json` and owned by the soul (`E_CONFIG unresolved node`,
`E_OWNER`).

So a soul whose knowledge needs a new subject lands in two steps:

1. The soul PR names an existing, nearby subject, so the soul spawns the day it merges.
2. At the same time, propose the new subject with its seed claims. Once the knowledge
   maintainer accepts it, a one-line soul PR adds it to `subjects`.

# Why

Soul code and knowledge merge through different gates. Naming the new subject in the soul PR
would make the soul unspawnable until a separate reviewer acts, and nobody can see that
until someone tries to spawn it.

# Evidence

The okf provider's config resolution (`subjects` against the accepted base). oats-project/
oats#2156 shipped `aweb-ux-expert` with `subjects: ["system/aweb"]` while
oats-knowledge#497 proposed `system/aweb-app`; a real spawn passed.
