---
type: Lesson
title: A parser that falls back to a default is not a validator; refuse an invalid value and default only a missing one
description: In the aweb desktop build a lead told a developer to swap a strict check for a lenient parser at the shell's boundary, and an unknown role became the default role (admin); the rule that came out is one strict parser per boundary that refuses a present invalid value whole, and defaults only what is absent.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, validation, boundary, security-review, bridge]
timestamp: 2026-12-05
---

# What was observed

The desktop shell of the aweb app takes a small choice across its bridge (which mock case, role
and piece state to show). On the page side a lenient parser read the same choice from an address
and filled in defaults. The lead told the developer to use that one parser on both sides. In the
shell it then took `role: "root"` and answered with the default role, admin. The app's offline
check caught it before any reviewer. A later security read found the same shape in two more
places: a stored record with extra fields was kept and written back, and the object the shell's
getter returned was one its own setter refused.

# The rule

- At a boundary (a bridge, a stored file, an address), one strict parser: exactly the known
  fields, each from its closed list. Anything else refuses the whole value.
- A missing option takes its default. A present option with a value outside its list is a
  refusal, never the default. "Unknown never reads as allowed."
- What crosses a boundary has one type, in and out: what a getter returns, its setter accepts.
- A refused stored record is dropped and not written back. A refused address draws one fixed
  line and echoes nothing of the address.
- Convenience fields of one side (here two browser-only options) stay on that side.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; the data piece of the aweb desktop
   build: its gate at the hand-over and its scoped security read.
