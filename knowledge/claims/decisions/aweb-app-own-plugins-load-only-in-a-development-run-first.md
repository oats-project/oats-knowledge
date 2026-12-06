---
type: Decision
title: In the first aweb app build a person's own plugins load only in a development run; accepting one becomes a designed change, not a dialog
description: After two security reads failed on it, the build lead cut a person's own (`yours`) plugins from the packaged app, because a yes in a native dialog on a folder any local process can write is not an informed yes; the release maintainer accepted the cut, and built-in plugins meet the build's goal.
about: [system/aweb-app]
kind: decision
tags: [aweb-app, plugins, security, full-trust, scope]
timestamp: 2026-12-06
---

# The decision

The aweb app's plugins are code with full trust (the person's decision). The first design let a person's own plugins load from a folder of the app's data folder. A security read found that any process of the person's user, the person's own agents included and an agent can be led by text in a message, could write that folder and so act as the person. A native accept dialog with a keyed list of accepted hashes was added; the next read failed it too: the dialog's words come from the folder's writer, the person has nothing to compare a hash with, a yes asked often is given by habit, and on Linux and Windows the keychain gives the list to any process of the user.

So the build lead cut the source from the packaged app: it loads only built-in plugins (reviewed with the app), and a person's own plugins load only in an unpackaged development run from a folder named for that run, with the risk said at start. Before a packaged app loads one, accepting a plugin is designed as a change like every change (a request, a summary in the app's fixed words of what full trust gives, files and hash, the yes given in a surface plugin code can't reach), and Electron fuses and the hardened runtime are set. The maintainer accepted the cut as visible to the person as product.

# How to apply

Don't bring back a native accept dialog as the control for full-trust code from a writable folder; each fix of it opened the next finding. Also learned in those reads: re-importing a module isolates the module, not the page (a change of organization reloads the page from the main process); DNS hints, preconnect and WebRTC are outside a page's content policy; a refusing proxy needs a port the app holds and `<-loopback>`.
