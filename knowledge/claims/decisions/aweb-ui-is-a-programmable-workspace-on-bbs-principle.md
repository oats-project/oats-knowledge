---
type: Decision
title: The aweb UI is a programmable workspace on bb's principle of flexible UI, shaped by the person, the organization and a capability
description: The person who decides set the aweb app's UI to keep bb's way of making a flexible UI in principle (one slot registry that the app's own screens and plugins both fill), on aweb's runtime and primitives; later an organization ships plugins every member gets on switching to it, and a capability ships UI; the build keeps its artifact-exact app and takes bb's slot system into it.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, ui, plugins, bb, moldable-ui, direction]
timestamp: 2026-12-06
---

# The decision

The person who decides, 6 Dec 2026, in the build lead's session: "I want our UI to maintain exactly
this: 'a programmable workspace for coding agents', which users, teams and agents shape around their
own tools ... we just want to copy their way of making flexible UI". Refined: "not exactly the way
they do it, the way they do it in principle, but in our framework eventually aweb orgs will be able
to ship plugins that all their humans that are members of the org get in their UI when they switch
to the org in the UI ... And capabilities will also be able to ship UI customisations and additions,
so we need to bear this in mind while implementing. We are not going to be doing this yet, but as a
second step".

So:
- bb's principle is the aweb UI's: every place the UI can grow is a slot in one registry, and the
  app's own pages, tabs, panel tabs and commands go through it as core entries, as bb's do under
  `bb--core`. There is no private path for the app.
- Three sources of additions: the person's own, the organization's (every member gets them when
  they switch to it; switching applies the new organization's), a capability's. The organization
  and capability sources are a second step; the first build is shaped for them.
- What bb does to run agents (projects, hosts, providers, its thread domain) is not taken.

# How the build carries it out

Asked to re-build on this, the person left the approach to the build lead ("whatever you think is
best to end up with their flexible UI system but stripping it of the things we dont need and adding
the things we need"). Chosen: keep the existing app (bb's components and theme, a frame drawn to the
artifact, a mock data layer) and copy bb's slot store, plugin runtime and SDK shape into it, cut to
aweb's slots (page, tab, agent panel tab, home section, row metadata, row action, command, overlay,
content script, theme); bb's own-domain slots (composer, diff, file openers, browser toolbar, thread
rail) stripped.

Rejected: re-cloning bb's whole app shell and stripping its domain (about half of its 1,075 UI files
import that domain, and its shell is not the artifact's: a rail, a resizable 320 px sidebar, a 50%
panel, one breakpoint), and a fresh repository from bb's UI kit (throws away an artifact-exact
frame).

Also his: the web app is aweb's own (bb's is not copied); the mobile app is the laptop app on a
phone, and may be React Native. Open for him: whether plugins run on mobile (a React DOM plugin
does not run in React Native as is).
