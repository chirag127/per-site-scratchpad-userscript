---
type: Architecture
description: Structure and runtime flow of per-site-scratchpad.user.js.
tags: [userscript, architecture, gm-storage]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `per-site-scratchpad.user.js`, wrapped in an IIFE in strict mode.

- Metadata: matches `*://*/*`, runs at `document-idle`, grants `GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`.
- Keys: `scratchpad:<hostname>` holds text. `scratchpad-open:<hostname>` holds visibility.
- `build()` creates one fixed textarea lazily (bottom-right, 320x200, resizable, z-index 2147483647) and appends it to `document.body`.
- Input is saved with a 500 ms debounce through `GM_setValue`.
- `Escape` in the pad stops propagation and calls `hide()`.
- `show()` and `hide()` set display and store the open flag.
- Menu command `Toggle scratchpad` calls `toggle()`.
- On load, the pad opens if the open flag for the host is true.
