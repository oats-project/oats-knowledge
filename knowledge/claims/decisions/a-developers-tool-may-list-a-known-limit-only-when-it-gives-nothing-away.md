---
type: Decision
title: A developer's tool may list a known limit only when the fault gives nothing away; anything that lets other bytes be served or run is fixed in code
description: The maintainer's ruling that closed an open-ended series of security reads of the aweb desktop build's own tools; a robustness fault is listed as a known limit, with what it needs and what it cannot reach, only if it gives a page, the network or a secret nothing, and the read is then closed to named findings.
about: [system/aweb-app, workstream/coordination]
kind: decision
tags: [aweb-app, security-review, tools, known-limits, review-loop]
timestamp: 2026-12-05
---

# Status

Ruled by the product's maintainer on 2026-12-05, for the tools of the first build of the aweb
desktop UI (a comparison tool that runs the design's HTML in hidden Electron windows, an offline
check, their supervisor). It ended a series in which each fresh security read of those tools
found one more layer of "what if the disk fails or the input is huge".

# The decision

1. The next read is closed. It answers two questions: are the named findings closed, and does a
   fix give a page, the network or a file outside the repository something it did not have.
2. **Never a limit:** anything whose effect is that other bytes get served or run. The
   comparison tool's record of pinned hashes is its whole guarantee, so a fault that lets the
   record be replaced is fixed in code, with a test, and the closed read confirms it.
3. **A limit** is one line in the architecture document that names the limit, what it needs (a
   fault, or another writer on the developer's own machine) and what it cannot reach (a page,
   the network, a secret, the packaged app). A limit without that line, or with an untrue one,
   is a finding.
4. A fix that costs more than a line and fits rule 3 may be listed in place of fixed; the call
   for the green light says so.
5. High or critical, or anything that reaches the packaged app, moves the head as always.

# What happened next

The closed read found every code item holding and failed on one thing: the limit's line claimed
more than was true (a write runs with the rights of the developer who runs the tool, so "it
reaches only what the other writer could already write" is false in a shared checkout). The
wording was fixed, a second closed read passed, and the piece landed. A limit's line is read as
strictly as code.

A later proposal of a "limit" (a mode that silently did nothing for an input outside a closed
list) was ruled a defect, to refuse in code: a tool that reports success without doing what was
asked is not a limit.

# Citations

1. Evidence: OKF proposal from aweb-ux-expert, 2026-12-05;
   notes/a-tools-known-limit-versus-a-finding.md.
