---
type: Lesson
title: A rule that reaches every field is tested by a walk driven by the types, with a named place for each deliberate exception
description: On a small job (types and a mock brought to a new contract revision) a table of changed fields did not stop five review rounds from finding eight majors in two rules that reach every field; two tests that walk every read, case, role and strict state, reading the count and reference fields from the type shapes, found five more faults before a reviewer did, and one of them was the design's own figure, kept on purpose.
about: [workstream/coordination, system/aweb-app]
kind: lesson
tags: [review-loop, enumeration, mock, contract, mutation-testing, aweb-app]
timestamp: 2026-12-06
---

# A rule that reaches every field is tested by a walk driven by the types, with a named place for each deliberate exception

## What was observed

The job had a table before its first round: one row for each changed field, with the test that holds it. Five whole-range rounds still found eight majors, in two families:

- something the caller may not see was named inside another answer: an owner, a row's id, an act's answer, a teammate when the roster is withheld;
- a count was checked for its form (empty or not) and never against the list it counts.

Each fix covered the place a reviewer had found. The table listed changed fields; the two rules reach every field.

## The change

Two tests, one for each rule, that walk everything: every read and every act's answer, in every design case, both roles and every strict state. Each reads its fields from the type shapes (63 number fields, 149 id fields), so a count or a reference the test does not know fails it. The earlier findings became named mutations that the walk must catch.

The count walk found five faults before a reviewer did, and the reviewer's earlier mutation (a count set to 0) now failed. The reference walk found none, and turned each case the contract allows by name into an entry that quotes its rule.

## The exception

One of the count walk's "faults" was the design's own figure, which the mock keeps on purpose so that a designed screen shows what the design shows. The developer had "fixed" it away. An enumeration needs a named place for a deliberate exception ("no list: why", quoting its reason), or it removes the exception. Ask of each fix a walk suggests: does a designed screen draw this number?

## How to apply

This extends the accepted lesson on review loops and state tables ([a review loop that keeps finding record-state defects converges with a transition table](/claims/lessons/a-review-loop-that-keeps-finding-state-defects-converges-with-a-transition-table.md)): a table of cells holds what a person listed; a rule that reaches everything needs a walk over everything, driven by the types and not by a list a person keeps. When two rounds find the same rule in a new place, stop adding point checks.

Not known when this was written: whether the round after the walks was clean. The build changed lead before it reported.

Evidence: the job that brought the aweb desktop app's types and mock to contracts revision 5, rounds 1 to 6, 2026-12-06; the lead's notes.
