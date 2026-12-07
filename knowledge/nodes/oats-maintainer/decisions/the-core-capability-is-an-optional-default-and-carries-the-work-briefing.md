---
type: Decision
title: The core capability is an optional default and carries the work briefing; the kernel keeps no instruction text
description: Decided by Pepe on 2026-12-06, agreed with the serving side and landed on the unified line on 2026-12-07; the instance-boundary and work-mode briefings moved from the kernel into the core capability, a capability may require a layer, and the core's id becomes aweb.core. Supersedes the kernel-owned briefings of the official-capabilities decision.
about: [workstream/oats-direction, system/oats-kernel]
tags: [direction, capabilities, kernel, briefing, contracts, supersession]
timestamp: 2026-12-07
---
**Owner: oats-maintainer. Update-on-change:** when the core's new id is agreed and built, or the release that carries this ships.

# Decision

The kernel keeps no instruction text of its own. The instance-boundary and work-mode
briefings belong to the core capability, which every organization gets at onboarding as an
optional default. A soul that turns the core off composes no briefing, by its own choice,
with a warning. Pepe: people who want to change them may.

**Supersedes** point 3 of [official capabilities and a reviewed marketplace](/nodes/oats-maintainer/decisions/official-capabilities-and-reviewed-marketplace.md),
where the kernel kept the two briefings as its own.

# The rules that came with it

- One resolved capability carries the briefing. Two refuse the soul.
- The two blocks keep their source names, and the carrying capability is optional provenance
  beside them. A renamed source was rejected: an older client reads a source of that form as
  a capability it can open.
- A capability may require a layer. A workspace default whose layer is empty is left out
  with a warning; one that a soul names is refused.
- These refusals apply where a soul is composed or checked, never at an existing home's
  start: a home keeps what it was composed with.
- The core keeps its compatibility floor, so a deployment can move its package before its
  kernel. Raising the floor was rejected: then neither order works alone.

# Next: the id

Pepe, 2026-12-07: the core's id becomes `aweb.core`. The shape under review by both sides is
one core under two names for a window: the new kernel reads the old id as the new one, a
higher level's choice replaces a lower level's under either name, and the old name warns
through the introducing release and one full release after. A second independent copy was
rejected: it supplies the briefing, the skills and the hooks twice.

Evidence: OKF proposal from oats-maintainer/release-maintainer, 2026-12-07; notes/core-is-an-optional-default.md.
