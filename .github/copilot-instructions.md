# GitHub Copilot Instructions — Master Dungeon Architect 🧭

## Purpose
Short, actionable guidance so an AI coding agent can be immediately productive in this repo.

## Quick start (run & iterate) ✅
- This is a single-file, static app: open `index.html` in a browser or run a local server, e.g. `python3 -m http.server 8000` and browse to `http://localhost:8000/`.
- Use the browser DevTools console to exercise functions directly: call `generateDungeon()` or create a `new DungeonGenerator(width, height, density)` and call `.generate()`.

## Where the work happens 🔧
- Primary file: `index.html` — contains UI, constants, and the entire generation logic.
- Design doc / roadmap: `AGENTS.md` (explains goals like "No Floating Rooms", density target, and suggested improvements like A* pathfinding).

## Key names & patterns (search/modify these) 🔍
- `class DungeonGenerator` — core generator: methods `.generate()`, `.grow()`, `.tryBuildFeature()`, `.canFitRoom()`, `.addRoom()`.
- Cell constants: `CELL = { WALL: 0, FLOOR: 1, DOOR: 2, CORRIDOR: 3 }` — used everywhere for map state.
- Visuals: `drawMap(dg)` and `populateRoomKey(dg, level)` handle rendering and room metadata.

## Concrete examples for targeted changes 💡
- Change corridor length distribution: edit `len = Math.floor(Math.random() * 5) + 3` inside `tryBuildFeature()`.
- Adjust starting room size: `startW = 6, startH = 6` in `generate()`.
- Allow "secret doors": narrow the 1-tile buffer in `canFitRoom()` — it currently checks a perimeter `for (ry = y-1; ry <= y+h+1; ry++) ...`.
- Add A* connectivity fix: add a post-generation pass (after `dg.generate()`) that finds disconnected areas and carves connectors; see `AGENTS.md` roadmap item #3.

## Debugging & testing tips 🐞
- Use the console to inspect `dg` returned from `generateDungeon()` by modifying `generateDungeon()` to `window.dg = dg;` temporarily.
- To visualize intermediate state, call `drawMap(dg)` after changes.
- There are no automated tests in repo; keep changes small, and validate by manual browser runs.

## Conventions & constraints ⚠️
- Vanilla ES6, no bundler or build steps—keep code readable and standalone inside `index.html` or add new modules and update `index.html` to load them.
- UI state & controls are DOM-driven (IDs: `generateBtn`, `dungeonSize`, `partyLevel`, `density`), so keep those IDs stable when refactoring.

## Good first PR ideas (explicit & scoped) ✨
- Implement an A* post-pass that connects the two furthest rooms when density goal isn't met.
- Add a `features.js` module and move `DATA` constants there (small refactor; ensure `index.html` includes it).
- Add telemetry or debug overlay that prints density, attempts, and room count after generation.

---

If any sections are unclear or you'd like more examples (e.g., a small unit-test harness or a starter A* implementation), tell me which part to expand and I will iterate. 👩‍💻
