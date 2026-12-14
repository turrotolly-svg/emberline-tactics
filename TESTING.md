# Self-check results — Emberline Tactics

All checks below were run locally against the shipped files
(Node v24.22.1; game code itself only needs a desktop browser, and
`main.ts` targets Node 22+).

## 1. Syntax

Extracted the inline `<script>` from `game/index.html` and ran
`node --check` on it: **OK, no syntax errors.**

## 2. No network

Grepped `game/index.html` for `http://`, `https://`, `fetch(`,
`XMLHttpRequest`, `WebSocket`, `<link`, `localStorage`: **zero matches.**
The game is a single 55 KiB self-contained file (HTML + CSS + JS, inline
SVG unit/terrain art, WebAudio-synthesized sound) and plays fully offline.

## 3. Headless logic tests (37/37 passed)

Loaded the game script in a Node `vm` (no DOM — the core is DOM-free) and
tested the exposed helpers (`window.__EMBER__`):

- Content: 3 chapters, 10 unit classes (4 player + 6 enemy), 6 upgrades;
  every map is 10×8; every spawn is on a passable tile with no overlaps
  (this caught and fixed three bad spawns during development).
- Pathfinding (Dijkstra): river impassable, bridges crossable, allies may be
  passed but not stopped on, forest costs 2 movement.
- Damage math: ranged into forest = ATK − DEF − forest defence − cover;
  high-ground attacker +2; high ground extends bow range 3→4; archers
  cannot hit adjacent foes; minimum damage 1; shield absorbs before HP;
  healing caps at max HP.
- Forecast & counterattack: exact damage, lethal detection (no counter
  when the defender dies), counterattack at 60% applied correctly.
- AI: plans always land on reachable passable tiles; attacks an adjacent
  foe; the cultist chooses to heal a badly wounded ally over attacking.
- **Full auto-play simulations:** both sides driven by the game's own AI
  (no specials — a handicap for the player side) terminate with a definite
  win/lose in every chapter, fresh and with upgrade carry-over. Balance was
  tuned from these runs: Chapter I is a comfortable win, Chapter II needs
  the first upgrade, Chapter III is a close fight that a player using
  specials and the forecast wins (the unaided AI nearly does).
- Win (all foes cleared) and lose (company fallen) states both reachable.

## 4. Real-browser smoke test (headless Chromium via Playwright)

- All four `?shot=` poses rendered and screenshotted at 1600×900
  (`screenshots/`, 218–386 KiB each, under the 512 KiB cap).
- 1280×720: `scrollWidth/scrollHeight` equal the viewport (no scrolling).
- Scripted play: title → Begin Campaign → chapter intro → select Knight
  (25 movement tiles highlighted) → move (Undo enabled) → Wait → End Turn →
  full animated enemy turn → back to "Turn 2 / Your move".
- **Zero page errors** across all of the above.

## 5. `node main.ts`

Verifies layout, screenshot count (4) and 512 KiB caps, no external
references, no `localStorage`, content counts (3 chapters, 10 classes,
6 upgrades), game size ≤ ~1 MiB, then copies `game/` + `screenshots/` to
`out/` (honoring `MAKEFUN_OUTPUT_DIR`, modes 0644/0755) and writes
`out/dossier.json` via the verbatim official kit in
`vendor/makefun-game.ts` (sha256
`dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`):
**all checks passed, exit code 0.**
