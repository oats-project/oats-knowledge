---
type: Decision
title: An aweb UI plugin is code with full trust in the first step; review is the control, and the design says exactly what full trust reaches
description: The person who decides chose bb's model, a plugin as code running with full trust in the app's page, over the earlier data-only design and over a sandboxed frame, because an organization's plugin will be a reviewed commit of its main repository and capabilities are ones the organization trusts; the design must state what that trust reaches, including that a plugin can act as the person.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, plugins, security, full-trust, bb, threat-model]
timestamp: 2026-12-06
---

# The decision

The person who decides, 6 Dec 2026: "Can we not copy the BB plugin is code thing? I think it's quite
neat". Offered four options (each plugin in a sealed frame, recommended by the lead; full trust for
one's own plugins only; full trust for every source; keep data), he chose: "since the org adding a
plugin will be committed to the orgs 'main repo' and listed in aweb-org.yaml, it's fine for it to be
code as it will be reviewed. Same for capabilities essentially, orgs will use capabilities they
trust. So we can do code with full trust as a first step". Later: "we are not doing the listing on
aweb-org yet, but we are designing the plugins around it as full code copying the bb design".

It supersedes the build's earlier design (a plugin is data, not code: a manifest of pages, tabs,
commands and themes drawn by the app). The `aweb-ui-threat-model` skill's threat 5 ("what it can't
reach: keys and tokens, other organizations, the system, the network") no longer holds as written
for plugins and is owed a change on his yes.

# What "full trust" must be stated as

The release maintainer's terms, which the design took: since review is the only control, the design
says exactly what plugin code reaches, so a reader can answer "how can plugin code send data out" from
it alone.
- A plugin acts as the person: it reaches the DOM, so it can press a yes, send a request to the aweb
  agent, answer a question. An SDK rule ("changes go through the aweb agent and a person's yes") is
  not a limit on the code. For a person's own plugin this is accepted; for an organization's plugin
  it is a decision of the second step (a yes confirmed outside the page is the option).
- Re-importing a plugin's module isolates the module, not the page: globals, local storage, timers
  and listeners outlive it. A change of organization reloads the page (a new realm); storage kept
  apart per organization comes before any organization's plugin loads.
- Every outward channel is listed with what holds it (the page policy, the main process's request
  filter, navigation and window guards) and what stays open (the outside-link bridge act carries
  whatever a plugin puts in the address; the clipboard).
- Keys and tokens live only in the main process and the keychain; no bridge act gives one.
- Organization and capability plugins load pinned: only at the reviewed commit that lists them, or
  at a capability's locked version and integrity; never from a branch or an address.
