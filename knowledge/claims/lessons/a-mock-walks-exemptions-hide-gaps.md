---
type: Lesson
title: A mock's consistency walk is only as strong as its narrowest exemption and its call list
description: Over twelve review rounds of the aweb app's mock at contracts revision 5, every whole-field exemption of the consistency walks hid a real gap, and a reference walk missed a leak because its call list opened only the caller's own teams.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, mock, testing, review, scoping]
timestamp: 2026-12-06
---

# What was found

The mock answers every read and act as an admin and as a member, in every case. Walks check every count against its list and every id against what the caller's lists give. In rounds 10, 11 and 12 a reviewer each time found a field that a "design" exemption skipped as a whole, with a real gap in it. A leak through a team an admin is not in passed the reference walk until round 12, because the walk opened only the caller's own teams' automations.

# The lesson

- Exempt the exact case, never a whole field.
- A reference walk's call list must span everything each role can open.
- A count's zero rule needs both "the list came in part" and "its total is null", and applies only to counts the contract lets be null.
- A rule about a set must hold for every element whose set contains the flagged one.
Ask for these in a mock piece's brief from the first round.
