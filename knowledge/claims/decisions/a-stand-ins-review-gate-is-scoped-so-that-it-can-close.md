---
type: Decision
title: A stand-in's security gate is scoped so that it can close; what its reviews find about rules goes to the contract
description: For a mock data source with no backend, account or secret, the maintainer ruled that its security read covers only what a stand-in can hold (outside text stays text, no secret or real name in the data, no network, file, process or evaluated string, no new dependency, bounded reads), that a finding about who may do an act is a row for the contract and does not fail the read, and that the mock's checks of who may act are a model of proposed rules, never a security control.
about: [system/aweb-app, workstream/coordination]
kind: decision
tags: [review-loop, security-review, mock, gate, coordination, aweb-app]
timestamp: 2026-12-05
---

# Status

Decided by the product's maintainer on 2026-12-05 for the mock data piece of the aweb desktop
build, after four security reads of it had each ended in a fail on a new layer of authorization.

# The decision

1. The piece lands on its record. At its merge commit it gets one fresh security read with a
   fixed scope: text the app did not write stays text; no secret, no real id, name, domain or
   token in the data; no network, file, process or evaluated string; no new dependency; a read
   and a watch bounded in what they accept and keep.
2. A finding about who may do an act is not a finding on the piece. The reviewer writes it as a
   row for the contract's pending page, and it does not fail the read. The brief says so.
3. The findings that were answered and not fixed stay written where the real server's builder
   will read them ("conditions before any act is real").
4. One sentence at the top of the mock and in the architecture: its checks of who may act are a
   model of proposed rules, never a security control, and no real act is wired on them.
5. The mock grows no more rules of its own. Where the contract has no rule, it does what the
   design's data shows, and the gap goes to the contract.

# Why

A mock is no enforcement point. Its reviewers were judging who may do each act against rules
nobody had stated, so each fresh read found a new layer. What those reads found is rules, and
rules are decided in the contract by the two sides and the person, not by fixing a stand-in
until a reviewer has nothing left.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05; the maintainer's answer on the data
   piece of the aweb desktop build, 2026-12-05.
