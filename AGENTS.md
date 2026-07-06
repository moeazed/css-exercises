# AGENTS.md

## Cursor Cloud specific instructions

This repository is The Odin Project's **CSS Exercises**: a collection of standalone, static HTML/CSS (plus a little vanilla JS in `animation/`) exercises. There is **no `package.json`, no build step, no test suite, and no framework**. Each exercise lives in its own folder with an `index.html`, `style.css`, an optional `script.js`, a `README.md`, a desired-outcome image, and a `solution/` directory.

### Running / developing
- There are no dependencies to install. The "app" is just the static files.
- Serve the repo root with any static file server and open an exercise in a browser, e.g.:
  - `python3 -m http.server 8000` (from the repo root), then visit `http://localhost:8000/<category>/<exercise>/index.html` (e.g. `http://localhost:8000/flex/01-flex-center/index.html`).
- Dev loop: edit an exercise's `index.html` / `style.css`, then reload the page. There is no hot reload, so use a hard reload (Ctrl+Shift+R) to bypass the browser CSS cache after edits.

### Linting
- `.eslintrc.js` (extends `standard`) exists for the small amount of JS, but ESLint is **not** declared/installed (no `package.json`). Do not assume a lint command exists; there is no configured install for it in this repo.

### Notes
- Do not open PRs against the upstream repo with exercise solutions (see `README.md`) — solutions are intentionally kept separate under each exercise's `solution/` folder.
