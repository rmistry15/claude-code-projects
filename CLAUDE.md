# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

A collection of self-contained browser projects — each is a single `.html` file with all CSS and JavaScript inline. No build system, no dependencies to install, no bundler. Open any file directly in a browser to run it.

## Running projects

```bash
open tictactoe.html
open sonic.html
open didsbury-food.html
```

## Git workflow

**This is a hard requirement:** commit and push to GitHub after every meaningful piece of work — new files, feature additions, bug fixes, visual changes. Never leave work uncommitted. The user relies on GitHub history to revert if something breaks.

Remote: `https://github.com/rmistry15/claude-code-projects` (branch `main`)

```bash
git add <file>
git commit -m "short imperative summary of what changed and why"
git push
```

Commit message rules:
- Imperative mood, lowercase: `fix sonic jump feel`, not `Fixed jump` or `Fixes jump`
- One line for small changes; add a blank line + bullets for larger ones
- Never vague: `update file` or `fix bug` are not acceptable

When to commit:
- After creating a new project file
- After any visible change to an existing project (layout, logic, styling)
- After fixing a bug
- Before and after a large refactor
- If multiple files change in one task, commit them together with a message that covers all changes

## Project architecture

### sonic.html — 2D Sonic platformer

Pure HTML5 Canvas game loop (`requestAnimationFrame`). Key constants at the top (`GRAVITY`, `JUMP_V`, `SPEED`, `LEVEL_W`) control feel — tweak these first when adjusting physics. Architecture:

- **`update()`** → reads `keys{}`, calls `resolveCollisions()`, moves camera, checks ring collection
- **`resolveCollisions()`** → AABB, X-axis resolved before Y-axis (prevents corner-sticking)
- **`draw()`** → layered: background → ground → platforms → rings → `drawSonic()` → HUD
- **`drawSonic()`** → all canvas shapes; uses a local `draw(fillColor, pathFn)` helper that fills + strokes black outline in one call. `sonic.frameTimer` drives the leg-swing animation.
- Camera: `cameraX` lerps toward `sonic.x - W*0.33` each frame; all draw calls offset by `-cameraX`

### didsbury-food.html — Didsbury restaurant map

Leaflet.js map (loaded from CDN) over OpenStreetMap tiles with a dark CSS filter on `.leaflet-tile-pane`. Architecture:

- **`restaurants[]`** — hardcoded array of real Didsbury places; each has `lat/lng, cuisine, rating, price, description, address`
- **`COLOURS{}`** / **`EMOJI{}`** — maps cuisine string → marker colour / emoji
- **`buildMarkers()`** — creates Leaflet `divIcon` markers and attaches click → `openPanel()`
- **`applyFilters()`** — single function called by all three filter controls; adds/removes layers from the map
- **`openPanel(r, marker)`** — populates the slide-in panel DOM, adds pulse-ring animation, calls `playFahhh()`
- **`playFahhh()`** — Web Audio API synthesis of the Taileons "FAHHH!" vocal: noise burst (F fricative) + sawtooth through formant bandpass filters (750 Hz F1, 1200 Hz F2) + sub-bass sine

### tictactoe.html — Tic Tac Toe

Minimal vanilla JS. `board[]` array of 9, `current` player, `WINS` constant holds all 8 winning index triples. No game loop — purely event-driven via cell click listeners.
