---
type: Lesson
title: A pair comparison at 0 differ and targeted design walks are partial: compare whole screens before showing a build
description: On the aweb desktop build a frame that compared at 0 of 3,282 mapped pairs and had eight design walks still showed spacing differences to the person within minutes of opening the desktop app; each check had answered only the question it was given, so every built screen is compared whole, in the product's own form, before a showing.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [design-verdict, comparison, screenshots, review, aweb-app]
timestamp: 2026-12-06
---

# A pair comparison at 0 differ and targeted design walks are partial: compare whole screens before showing a build

**Claim.** A comparison tool that measures chosen pairs of elements, and design walks that check listed points, both pass while the screen still differs from the design where nobody put a pair or a point. Before a person is shown a build as "like the design", compare each built screen whole against the design (overlaid screenshots), in the form the person will open, and turn every difference found into a fix and a pair.

**Why.** Each check answers the question it was given. The tool's pairs were added element by element as pieces were built; the walks after the first full one were targeted at findings and their fixes. Nothing looked at a screen the way a person does: all of it at once, at their window's size.

**Evidence.** The aweb desktop build, 6 Dec 2026: the frame compared at 0 of 3,282 pairs differing at six widths and had eight design walks (one full, seven targeted); a piece on top of it compared at 0 on its six pages. The person opened the desktop app and reported spacing differences within minutes. The same week a wrong row gap at 390 px had passed the frame's comparison because no frame scene had a two-line head; and a 14-to-0 change of a drawn number passed because no pair covered that box. What exactly he saw was not yet established when this was written.

**How to apply.** Keep the pair tool: it holds what is fixed. Add, at each piece's design check and before any showing: whole-screen overlays of every built screen, in normal and worst data, at the product's real window. Say in every verdict what the checks did not cover. Show the product's own form first (the desktop window, not a development address): I gave the person web addresses for an Electron app.

**Generality.** Any build that follows a visual reference with a pair-based comparison.

Evidence: the first build of the aweb desktop UI, 2026-12-06; the lead's notes.
