---
type: Decision
title: An aweb UI plugin is data, not code
description: A plugin of the aweb app is one manifest that declares pages, tabs, panel tabs, commands and themes out of closed sets; the app checks it and draws it with its own components, the source and owner are the app's labels, reads are capped at the viewer's own view for every source, and plugin code, if it ever comes, runs only in a sandboxed frame.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, plugin, security, moldable-ui, contract]
timestamp: 2026-12-04
---

# Status

Agreed for the build by the product's maintainer on 2026-12-04, after two security reads of the
design (a fail, then a pass). Not built yet. `api: 1` of the manifest is provisional: it becomes
a contract only when someone outside the app's repository relies on it. Where an organization's
and a capability's plugins live, when they apply and who says yes are not decided.

# The decision

- A plugin is a folder with one manifest. Five slots: a page, a tab on a page that has tabs, a
  tab in an agent's side panel, a command, a theme. Three views: a list, a line of facts, a text.
  Three command effects: go to a place, draft a request to the aweb agent, open a sheet. A
  plugin's command never acts on an agent or on the organization.
- The app's own screens are entries of the same registry that a plugin's entries join.
- The source (built in, the person's own, later an organization's or a capability's) and the
  owner are labels the app assigns. The plugin can't claim them. Ids carry both.
- Reads are named, made by the app, and capped at what the viewer sees, for every source: an
  admin's yes to an organization's plugin gives no member a wider view.
- The table of reads a plugin may use is taken from the data layer's contracts, never a second
  list of shapes.

# Why

- The app's threat model forbids an added page from reaching a secret or the desktop bridge.
  bb's plugins run in the page with full trust
  ([lesson](/claims/lessons/bbs-app-plugins-run-in-the-page-with-full-trust.md)).
- The design's own "page the user added" is already declarative: a list in the columns the page
  asked for.
- A plugin that draws its own markup would not follow the design system.
- An organization's plugin reaches every member's desktop: the smallest surface is no code.

# Rejected

bb's way (a script imported into the page). A sandboxed frame in the first version: most of the
risk, none of the need.

# Related

- [A plugin with no code can still deceive](/claims/lessons/a-ui-plugin-with-no-code-can-still-deceive.md):
  the guards the security reads added.

# Citations

1. The design and its two security reads, in the aweb desktop app's repository
   (`docs/plugins.md`, version 3), 2026-12-04.
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04; notes/plugin-is-data-not-code.md.
