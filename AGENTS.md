# per-site-scratchpad

A userscript that adds one plain textarea per hostname. Notes persist across
page loads through userscript manager storage (`GM_getValue` / `GM_setValue`).
The pad opens from the userscript manager menu (`Toggle scratchpad`) and closes
with `Esc`.

This repo is a child of the userscripts collection
(`chirag127/userscripts`, folder `scripts/per-site-scratchpad`). Its own remote
is `chirag127/per-site-scratchpad-userscript`, default branch `main`.

## Layout

- `per-site-scratchpad.user.js` - the whole script (metadata block and code).
- `README.md` - install link, behavior, storage keys, limitations.
- `okf/` - knowledge bundle (OKF v0.3). Start at `okf/index.md`.
- `LICENSE` - MIT.

## Commands

There is no package manifest, build step, test suite or CI in this repo.

Syntax check (the only automated check):

```sh
node --check per-site-scratchpad.user.js
```

Healthy output: nothing printed, exit code 0.

Run: open the raw install URL in Tampermonkey, Violentmonkey or ScriptCat,
then open any page and use the menu entry `Toggle scratchpad`:
<https://raw.githubusercontent.com/chirag127/per-site-scratchpad-userscript/main/per-site-scratchpad.user.js>

Collection-level checks (metadata validation, catalog build) run from the
parent repo with `pnpm run validate`, `pnpm test`, `pnpm run lint` and
`pnpm run build`.

## Constraints

- Keep the script one plain JavaScript file with no dependencies.
- Bump `@version` in the metadata block on every behavior change, because
  managers auto-update from `@updateURL`.
- Keep storage keys stable: `scratchpad:<hostname>` and
  `scratchpad-open:<hostname>`. Renaming them loses users' notes.
- Open the pad only on explicit user action (menu command) or when the user
  left it open on that host. Add no floating launcher or unsolicited UI.
- Keep it free: no paid service or API key.
- Commit and push here first, then update the gitlink in the parent
  collection repo.
- Behavior is checked by hand in a browser; say so when reporting.

## Knowledge

See `okf/index.md` for architecture, commands and design decisions.
