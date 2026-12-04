---
type: Lesson
title: bb's app plugins run in the page with full trust
description: At bb 2f766f52 a plugin's app bundle is imported into the app's own page; it has the DOM, the network, the storage and the desktop bridge, and there is no permission list, signature, script rule in the content policy, or review; bb's slot API takes React components, so isolation would need another contract, not a wrapper.
about: [system/aweb-app]
kind: lesson
tags: [bb, plugin, security, isolation, aweb-app]
timestamp: 2026-12-04
---

# What was observed

In get-bb/bb at `2f766f52` (bb-app 0.51.0), read only:

- The app loads a plugin's bundle with a dynamic import of a same-origin address
  (`apps/app/src/lib/plugin-frontend.ts:1150`). No frame, worker or sandbox attribute is in the
  path.
- bb's own authoring guide says a content script is "full-trust, same-origin page code — not a
  security sandbox"; `docs/configuration.md` says plugins are full-trust code in the server.
- No permission or capability list in the manifest, no signature or integrity check (the hash in
  the address is a cache key), no script rule in the content policy, no review of marketplace
  plugins.
- The desktop preload exposes its bridge to the page, and a plugin shares that page.

# What follows

- A host whose threat model forbids an added page from reaching a secret or the bridge cannot
  reuse bb's plugin SDK: its slots take React components and hooks, which need the host realm.
- Reusable as ideas: the host's own screens register through the registry that plugins use; an
  error boundary for each slot; commands with default keys a person can change; a plugin's
  default key that clashes stays unbound.

# Citations

1. get-bb/bb at `2f766f523f448b2e2167a5cf8370448e1ab93406`, read 2026-12-04:
   `apps/app/src/lib/plugin-frontend.ts`, `packages/plugin-sdk/src/app-contract.ts`,
   `plugins/bb-guide/skills/bb-plugin-authoring/references/frontend-core-slots.md`,
   `docs/configuration.md`, `apps/desktop/src/preload.ts`. Nothing was run.
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04; notes/bb-plugins-are-full-trust.md.
