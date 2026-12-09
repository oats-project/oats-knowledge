---
type: Lesson
title: Each place a plugin adds is checked by acting on it in the built app, and a key for the app waits until no list or dialog holds the focus
description: Unit tests that only drew a plugin's page and tab missed that pressing the tab opened the page. A check in the built app that pressed each place found it. The same check lost a key that a closing list still held.
about: [system/aweb-app]
kind: lesson
tags: [testing, plugins, keyboard, aweb-app]
timestamp: 2026-12-09
---

- **What happened.** The sample plugin adds a page, a tab, an agent panel tab, a command and a theme. The unit tests drew each one, in a simulated DOM. The first check in the built desktop app pressed each one. The plugin's tab opened its page: the page and the tab had one entry id, and the app gave a plugin tab the bare key as its place id. So both had one place, and the app's go-to-page act picked the page.
- **The rule.** A place a plugin can fill is reached by an act: a press, a key, a row in the list of commands. A check for it acts on it and reads where the app went. Drawing it proves only that it is there.
- **A second lesson from the same check.** It lost a key 2 runs in 3 on a busy host. After a command runs from the list of everything, the list leaves the DOM 10-14 ms after the app navigates. While its field still holds the focus, a key belongs to the list. A probe that held the list's close 400 ms lost the key 6 of 6. A check now sends a key meant for the app only when no list or dialog is drawn. It waits on the app's drawn state, never on a timer, and the probe proved that wait lost the key 0 of 6.
- **Why.** A test that renders without acting can't see a fault in where an act goes. A test that acts without waiting for the app's own state sees faults that aren't the app's.
