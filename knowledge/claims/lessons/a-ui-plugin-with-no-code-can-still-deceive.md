---
type: Lesson
title: A UI plugin with no code can still deceive: guard themes, names, the loader and the read cap
description: The first security read of a data-only plugin design failed on two high findings that need no plugin code: a valid theme can hide what a person approves, and a plugin can copy a command's title together with the label meant to say whose it is; "no code runs" closes code execution, not deception or denial.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, plugin, security, theme, impersonation, loader]
timestamp: 2026-12-04
---

# What was observed

A design in which a plugin is only a manifest, drawn by the host, was read twice by fresh
security reviewers. The first read failed it. The second passed it with four more findings.
None needed plugin code.

# What a data-only plugin contract must also hold

1. **A theme is typed values with a contrast floor, not CSS text.** The same foreground and
   background are valid colours: a person can press "Yes" on a summary they can't read. Contrast
   on every pair the host draws text with is part of "valid".
2. **Whose a thing is, is drawn by the host from the source.** Never from a label the plugin
   supplies: a group named after the plugin's own label can read like the host's group. Refuse a
   title that copies the host's in the same place, after folding case and look-alike letters.
3. **Every name in the manifest resolves in a finite table:** the fields a plugin may show for
   each read (scalars the host's own pages already draw, no paths), icons, key chords in normal
   form, typed targets (objects, not route strings).
4. **The loader is privileged, so it is bounded:** regular files only, checked on the file that
   was opened; sizes checked before reading; counts; a time limit for each plugin and for listing
   each source; asynchronous file calls. A bad plugin or source fails alone.
5. **A refusal logs a fixed code and a reference the host makes.** Never the folder's name or
   the refused text: a name can hold a line break.
6. **An id is never won by load order.** Two plugins with one id refuse both, so a saved key
   always opens its own command or nothing. Ids carry the owner, and a change of organization,
   team or role drops the old scope's entries, watches and late answers before the new one shows.
7. **The read cap is the viewer's, for every source.**
8. **A draft needs a new input event to send:** the key that chose it never submits it.
9. **Plugin markdown draws no image; a link shows its parsed destination and asks.** The host
   never opens a window or an address that a page asked for by itself.

# Citations

1. Two security reads of the aweb desktop app's plugin design, 2026-12-04 (a fail at version 1,
   a pass at version 2), and the design's answers (version 3, section 11).
2. Evidence: OKF proposal from aweb-ux-expert, 2026-12-04;
   notes/data-only-plugins-still-need-these-guards.md.
