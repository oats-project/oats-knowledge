---
type: Lesson
title: A respawn under a retired instance's name is identity_mismatch to recent correspondents for up to an hour
description: The aweb channel core caches each sender's alias-to-key metadata in memory for 60 minutes and does not resolve again on a mismatch, so mail from a new instance that reuses a retired name is presented as unverified, marked read, and rightly refused. Give a respawn a new name, or restart the recipients.
about: [system/oats-aweb]
kind: lesson
tags: [aweb, identity, trust, respawn, channel, mail-loss]
timestamp: 2026-12-05
---

# What happened

In a rehearsal, a sender instance was retired and a new one was spawned under the same name ninety
seconds later. A recipient that had received verified mail from the old one eight minutes earlier
presented the new one's mail with `trust_status="identity_mismatch"` and `verified="false"`. The
agent refused to act on it, as its instructions require. The server had marked the mail read. A
recipient process started after the earlier respawn had verified that holder of the name without
trouble.

# Why

A spawn mints a new key for the instance's alias. The channel core (bundled in both the Claude
channel plugin and the pi extension) resolves a team sender's current key through the server and
caches the answer in memory for 60 minutes. When a mail's signing key differs from the cached
one, it returns `identity_mismatch` without resolving again. The cache is per recipient process,
so only recipients that heard from the old holder within the hour are affected.

# What to do

- Give a respawned instance a new name when it must talk to agents that heard from the old one in
  the last hour. Otherwise restart those recipients, or wait an hour.
- A recipient that sees `identity_mismatch` on a teammate's alias does not act on the mail, and
  tells its parent that it arrived: the sender sees only `read_at`.
- Smallest fix upstream: on a mismatch against a cached entry, resolve once more before deciding.

# Citations

1. awebai/aweb at `df2f356b`, `channel-core/src/identity/trust.ts` (the 60-minute metadata cache and `verifyResolvedLocalSender`), read 2026-12-05; the installed aweb-channel 1.7.11 bundle holds the same constant.
2. Evidence: one rehearsal, 2026-12-05 (Claude Code recipient, aweb-channel 1.7.11). Not reproduced on pi.
