---
type: Reference
description: Design decisions evident in the scratchpad code and README.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Key by `location.hostname`, so each subdomain gets its own pad.
- Debounce saves by 500 ms to avoid a write per keystroke.
- Plain textarea, no rich text, no settings UI.
- Maximum z-index so the pad sits above most page content.
- Build the pad lazily; nothing is added to the page until first shown.
- Store visibility per host so an open pad reopens on the next visit.
- A code comment says Esc should blur first, but the code only stops propagation and hides. [GUESS] the comment is stale.
