---
type: Lesson
title: A build's own tools are held to the app's security boundary
description: The first security read of an app's foundation failed on its tools, not on the app: a comparison tool opened a repository HTML file in Electron as a file: document with every file:// request allowed, and an offline check started Electron with a debugger on a loopback port; a tool runs with the person's files and credentials around it, so its brief must carry the boundary from the start.
about: [system/aweb-app]
kind: lesson
tags: [security, tools, electron, review, aweb-app]
timestamp: 2026-12-04
---

# What was observed

A tool was asked for, to prove that a built app looks exactly like its design: it opens the
design's HTML file and the app side by side and prints every difference. The security reviewer
of the piece failed it, with the packaged app itself sound:

- The tool loaded the design as a `file:` document and accepted every `file://` request. A
  changed design file could load any file the person can read.
- Another check drove Electron through an inspector on a loopback TCP port, with the caller's
  environment. Another local user who reaches the port runs code as that person.
- Electron would download itself on first use, outside the reviewed download.
- The dependency check read the installed tree, not the lockfile.

# What a tool's brief must say

- A tool that opens repository HTML serves that one file and its exact fonts on a private
  scheme. No `file:` document, no navigation, windows or downloads, no preload, no bridge.
- No network debugger, loopback included: record inside the main process, or use a pipe.
- A name from a fixed list chooses what a tool loads, never a path.
- One preflight for every Electron launch: the recorded binary, or fail closed.
- Bounded output, with no markup of the file it read.
- A dependency check compares the lockfile with a committed inventory; "the audit was not run"
  means vulnerabilities are unchecked, not zero.

# Citations

1. The security read of piece 0 of the aweb desktop build, 2026-12-04 (a fail).
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04;
   notes/tools-cross-the-security-boundary-too.md.
