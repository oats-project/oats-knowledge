---
type: Lesson
title: Traps when a probe measures a built screen with a real pointer
description: What the developers and design QAs of the aweb desktop build learned about probing hover and position in Chromium and Electron; a layout change sends an enter with no movement, a title-bar inset lands after the first frame, a round control's hit area is its circle, and "nothing moves" needs a sample on every frame.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, design-qa, probes, chromium, electron, layout]
timestamp: 2026-12-05
---

# What was observed

- A layout change (a resize, a scroll) that moves a control under a resting pointer makes
  Chromium send an enter with no pointer movement. A hover rule that must hold after a resize or
  scroll counts the pointer's position, not events.
- In the desktop app the macOS title-bar inset arrives after the first frame and moves the
  sidebar on every start. A probe that compares positions across a start compares only frames
  after it has settled, until the window's state is given to the page before it draws.
- A fully rounded control's hit area is its circle: a probe hovers its centre, never a corner of
  its box.
- "Nothing moves when the data comes" needs a sample on every animation frame from the first
  frame to the settled state. A before-and-after pair of numbers passed while the screen jumped,
  and a test without layout (jsdom) passed with a 20 px jump built in.
- A slow pointer is its own case: a path one pixel at a time with 150 ms between steps found
  faults that a jump from control to target never showed.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05;
   notes/probing-a-built-screen-three-traps.md; design walks 6 to 12 of the foundation piece and
   its developer's hand-back.
