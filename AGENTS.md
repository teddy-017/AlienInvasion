# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

**Alien Invasion** is a static HTML5 canvas shoot-’em-up (book sample). There is no build step, package manager, backend, database, or automated test suite in the repo.

| File | Role |
|------|------|
| `index.html` | Entry page and canvas |
| `engine.js` | Game loop, input, rendering helpers |
| `game.js` | Gameplay, aliens, levels |
| `base.css` | Layout and UI styles |
| `images/sprites.png` | Sprite sheet |
| `game.manifest` | App Cache manifest (not wired from `index.html` by default) |

## Cursor Cloud specific instructions

### Services

| Service | Required | Notes |
|---------|----------|--------|
| Static HTTP server | Yes | Do not rely on `file://`; serve the repo root over HTTP |
| Browser | Yes | Canvas 2D + keyboard (arrows + Space) |
| Google Fonts (optional) | No | Loaded from CDN in `index.html`; game works without it |

There are **no** lint, test, or build scripts defined in the repository. Reasonable checks for agents:

- `node --check engine.js && node --check game.js` (syntax only)
- `curl` smoke tests against the dev server for `index.html`, `engine.js`, and `images/sprites.png`

### Running locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Use a **tmux** session if the server should stay running in the background (see cloud VM conventions).

**Controls:** Space to start / fire; left/right arrows to move. Touch controls appear on mobile viewports.

### Gotchas

- A 404 for `/css/favicon.ico` in the browser console is expected and harmless.
- `game.manifest` exists but is not referenced on `<html>`; offline App Cache is inactive unless you add `manifest="game.manifest"`.
- No environment variables or secrets are required for local development.
