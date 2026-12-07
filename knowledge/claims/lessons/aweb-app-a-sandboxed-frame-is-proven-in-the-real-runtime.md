---
type: Lesson
title: A sandboxed frame that draws untrusted HTML is proven in the real browser, not in jsdom, and the check must attach to the frame's own process
description: jsdom applies no sandbox and no CSP, so a renderer drawn in a frame is checked in the built Electron app; a srcdoc frame with sandbox="" draws under the page's frame-src 'none'; Chromium puts it out of process, so the check auto-attaches to its target to see its requests, logs and DOM, and proves it can fail.
about: [system/aweb-app]
kind: lesson
tags: [aweb-app, electron, sandbox, csp, testing, security]
timestamp: 2026-12-07
---

- **jsdom proves nothing about a frame's safety.** It applies no `sandbox` and no CSP. A unit test can only show the attributes and the document's text. The proof runs in the built app (Electron, the verified binary).
- **`frame-src 'none'` doesn't block a `srcdoc` frame.** A srcdoc document is not fetched, so frame-src doesn't apply. A sandboxed srcdoc frame draws, and inherits the page's policy too.
- **The frame is its own process.** Chromium puts a sandboxed frame out of process. Its requests, console and Log lines go to its own target, not the page's session. The check sets `Target.setAutoAttach` (flatten, waitForDebuggerOnStart) before the frame opens, and again on each frame session for nested frames. On each session it enables Network and Log. It forwards the session id with every event.
- **A session guard hides requests from the net log.** A request that `webRequest.onBeforeRequest` cancels never reaches the net log. Count requests on the frame's session.
- **DevTools evaluates in any frame, sandbox or not.** `Runtime.evaluate` in the frame's session runs, so it proves nothing about script. Prove "no script" by putting a `<script>` into the frame and requiring that it didn't run, and that the sandbox logged its "allow-scripts is not set" line exactly once.
- **Inert parsing still raises the page's policy reports.** A `DOMParser` document uses the window that made it: its `<style>` and `<base href>` raise that window's CSP reports, though nothing loads or runs. Count them exactly, by a probe parse in the same run.
- **Read the frame's DOM with `pierce: true`.** Walk shadow roots and template content, and fail on any nested frame element or `srcdoc` attribute.
- **Prove the check can fail.** In a scratch copy, break the sanitizer (keep an `<img src>`) and see the run fail. Don't commit that.

Relates to: the aweb UI threat model's threat 2 (its CI check says "assert nothing runs"; a frame needs this runtime proof).

**Observed:** 2026-12-07, piece 3 of the aweb desktop build: the long-form renderer's security read (M1) and two delta reads (D1-D3, E2-E3, F3-F4)
