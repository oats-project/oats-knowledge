---
type: Decision
title: The aweb app takes bb's generic UI into a new small app, not bb's whole app on a mock server
description: "A clone of bb's UI" is built as a new app that copies bb's shared components, theme, generic shell pieces and key handling at one pinned commit, each file under a bb/ directory with a ledger line; routing, data, the thread, the composer, markdown and the plugin system are aweb's own.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, bb, clone, architecture, ledger]
timestamp: 2026-12-04
---

# Status

Decided by the build lead at the start of the first build of the aweb desktop UI, on the words
of the person who decides: bb's flexible UI and "none of all their other primitives and
functionality". Built so in piece 0 of that build.

# The decision

- Taken from get-bb/bb at one pinned commit: the generic files of `packages/shared-ui`, the
  theme file, the generic shell pieces of `apps/app` (sidebar, palette shell, secondary panel
  layout, toasts, responsive overlay), the keybinding parser, and the window files of the
  Electron shell. Only the named components and what they import, not whole directories.
- Each copied file sits under a `bb/` directory at bb's own relative path, edited as little as
  possible, with one ledger line (bb's path, ours, what changed). A check fails when a file
  under `bb/` is not in the ledger. This keeps a later re-sync with bb possible.
- Not taken: bb's server, daemon, command line, SDK, plugin SDK, domain packages, bundled
  plugins, its thread, composer and terminal code, its command provider, its query hooks, its
  build generators and its toolchain.

# Why

At bb `2f766f52` (bb-app 0.51.0), `apps/app` has no single seam between UI and product: 548 of
its 1,075 non-test source files import bb's domain, contract or plugin SDK; data comes from three
module-level singletons; boot needs bb's server, its WebSocket and its plugin list. Keeping the
whole app means a mock that speaks bb's contract (projects, bb's threads, hosts, providers):
bb's product with other data in it, and about 450,000 lines to hold to the app's threat model.

# Rejected

Keeping `apps/app` whole and swapping the server for a mock, as bb's own `apps/demo-server` does.

# Cost accepted

Copied files drift from bb. bb's thread and composer are not reused as code: the design system's
"bb's as they are" holds for their look, not for their code.

# Citations

1. Read-only survey of get-bb/bb at `2f766f523f448b2e2167a5cf8370448e1ab93406`, 2026-12-04
   (import counts by `rg -l` over `apps/app/src`). Nothing of bb was run.
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04; notes/the-cut-from-bb.md.
