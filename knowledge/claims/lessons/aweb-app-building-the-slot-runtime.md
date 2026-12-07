---
type: Lesson
title: Building aweb's slot runtime - boundaries per entry and instance, judge routes on the normalized path, gesture activation lingers
description: From piece S (6 Dec 2026): React Router renders every route at one tree position, so an error boundary keyed per plugin is shared across places; route checks must use the normalized relative path; a CDP evaluate with userGesture leaves activation for about 5 s; recursive fs.watch on Linux stats the tree on the main thread.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, plugins, react-router, electron, testing]
timestamp: 2026-12-07
---

- React Router renders every route's element at one tree position: an error boundary keyed per plugin alone is shared across places. Key it per entry and instance, and reset a crashed one when its address changes (review round 4's major).
- The WHATWG URL parser resolves ".." before a scheme handler sees it, but keeps "//plugins", "%2F" and "/.//": judge a route on the normalized relative path, not the raw pathname.
- `fs.watch(..., {recursive: true})` walks the tree with statSync on the main thread on Linux; watch known folders, each alone (plain fs.watch still opens each, following links).
- A CDP `Runtime.evaluate` with `userGesture: true` leaves transient activation for about 5 s: a file picker evaluated after it opens the real chooser and waits. Tests of pickers wait it out.
- `desktop:build` exits 5 with E_LOAD at load 8 or more: the repository's guard, not a build error.
- `git checkout -- <file>` to undo a trial drops other uncommitted edits in that file: keep a copy instead.

For briefs of later pieces (2, 3, 5, 6), which add places, panel tabs and routes.

From piece 4 (automations, 7 Dec 2026): a test cell that holds a race must hold the racing answer behind the same gate; with the mock's 0 ms answers a dropped refresh was invisible until the refreshed page waited too. And since piece S, a row reached on arrival shows its tooltip after the delay: a test asserting "no tooltip" just after a navigation races it.

**Observed:** 2026-12-06, the slots developer's retirement note (piece/slots, merged at e05e81f)
