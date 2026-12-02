---
type: Decision
title: A person's page is two lists of existing rows: teams, then agents grouped by team
description: The proposed page of another person in the aweb app adds no component; it shows the teams you see that the person is in and the agents you see whose owner is the person, grouped by team, and three other shapes were rejected.
about: [system/aweb-app]
kind: decision
tags: [decision, aweb-design, person-page, page-pattern, scope, owner, rejected-alternatives]
timestamp: 2026-12-02
---

# Status

A proposal, not an accepted pattern. It was designed on 2026-12-02 in a proof run of the soul
`aweb-ux-expert`, as a prototype built on the frozen reference screens, and checked by two
design QA rounds. The person the design system answers to has not seen it. The design system
listed the page as "in the product, with no reference screen".

# The shape

The page answers one question: which teams is this person in, and which agents are theirs?

- It is an Organization page: the path "Organization › Teams", the request line, the button for
  what waits. Esc or Left goes to Teams. The system has no People tab; people are listed under
  Teams.
- The page top is the kind "Person", the name with the "Validated" badge beside it, no
  description, and three pills: add to a team, remove from a team, and one question.
- "TEAMS": team rows as on the list of teams, Admins first.
- "AGENTS": one group for each team, the team's name as a link, then agent rows with no owner
  column. The page settles the owner.
- Each of the two lists loads and fails alone.

# What "their agents" means

The agents whose Owner reads this person's name, wherever agents show an owner. That includes
the agent of a team's automation that the team chose them for: a person who follows "Owner:
Tomas" from an agent expects to find that agent on Tomas's page. It leaves out an agent whose
owner could not be checked: listing it would say it is theirs, and nothing has checked that.

# What you see

What your teams give you, as everywhere in the app. A member sees the teams they share with the
person, and Admins. An admin sees every team of the person. Both see only the agents of their
own teams. So the kind line can read "Person · Not in your teams", as a team's reads "Team ·
You aren't a member": it says why the list of agents is empty without saying that anything is
hidden.

The same scope must hold in what the aweb agent answers from this page. A request sent from a
person's page must not name a team the viewer can't see, and must not say that a team is the
person's last one. Both QA rounds found a leak there, not in the rows.

# Rejected

- **A team row that opens into the person's agents** (one list in place of two). It mirrors the
  person row of a team's page, but it changes the team row, whose Enter and Right open the team.
- **A flat list of agents, as on You.** The agent row has no team column, so the list would not
  say which team an agent is in.
- **Sections for the person's machines and automations.** The product spec says a person shows
  their teams and their agents. An automation shows through its agent.
- **A fact about the person on each team row** ("3 agents"). The groups under AGENTS already say
  it, and a team row then looks different here from everywhere else.

# Why this way

The design system asks a new screen to reuse a pattern before it adds one, and asks that two
agents who follow it draw the same screen. Every piece here is an existing pattern, so the
page is the one most likely to be drawn twice the same.
