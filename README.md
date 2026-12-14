# ⚔ Emberline Tactics — Hold the Last Light

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/turrotolly-svg/emberline-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/turrotolly-svg/emberline-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

The coast's last lighthouse still burns, and the Ash Raiders have come to snuff
it out. Lead a company of four — **Knight, Archer, Pyromancer, Cleric** —
through **three chapters** of grid tactics: hold the bridges at Ember Ford,
break the ambush in the Pinewatch Ruins, and face **Vharok, the Ash Warlord**,
on his fort.

An original game — original theme, names, maps, unit art (hand-drawn inline
SVG) and synthesized sound effects. No commercial game assets, names or art.

## How to play

Open `game/index.html` in any desktop browser. That's it — **fully offline,
no network requests, no build step, no dependencies, no localStorage.**

- **Your turn:** click a teal unit. **Blue tiles** are its movement range
  (Dijkstra pathfinding; forest and high ground cost 2, the path previews on
  hover, and Undo is free until you act). Then click a **red foe** to attack,
  a **green ally** to heal, use the unit's ✦ **Special**, or Wait. You may
  also attack without moving. Press **End Turn** when everyone has acted.
- **Forecast:** hovering a target shows exact damage, whether it kills, and
  the counterattack you would take. Damage is deterministic — no dice, no
  missed 95% shots. A surviving defender counterattacks at 60% if you are in
  its weapon range.
- **Terrain matters:** forest gives cover (−3 from ranged attacks, +2 defence),
  high ground gives +2 damage and +1 bow range, forts give +3 defence and mend
  their holder each turn, rivers and crags are impassable. Bridges are
  chokepoints your Knight was born to hold.
- **The company:** Knight (Bulwark shield), Archer (range 2–3, cannot shoot
  adjacent foes, Piercing Shot), Pyromancer (fragile, Fireball blasts a tile
  and everything beside it), Cleric (heals 9, Radiance heals the whole
  company nearby). Specials recharge over a few turns.
- **The enemy thinks:** raiders evaluate every tile they can reach against
  every target — they finish wounded units, hunt your Cleric, keep bow
  distance, take cover, avoid suicidal counterattacks, and their cultist
  heals their wounded. Vharok slams everyone standing beside him.
- **Campaign:** HP carries between chapters (the company recovers 40%, fallen
  members return at half strength), and after each chapter you choose 1 of 3
  permanent upgrades from a pool of 6. Clear a chapter fast and clean for up
  to ★★★. Lose the whole company and you may retry the chapter; clear all
  three to relight the coast.

### Controls (keyboard + mouse)

| Input | Action |
|---|---|
| Click unit / tile / foe | Select / move / attack or heal |
| `Tab` | Select next unit that hasn't acted |
| `←` `↑` `↓` `→` + `Enter` | Keyboard cursor, confirm tile |
| `Esc` | Cancel targeting / deselect |
| `E` | End turn |
| `H` | How-to-play panel |
| `M` | Toggle synthesized sound effects |

## Content

- **3 authored chapters** (10×8 maps: river-and-bridges, forest ruins with a
  healer to focus down, fort-and-boss finale) with escalating enemy counts,
  stats and composition.
- **4 player classes** with distinct weapons and cooldown specials;
  **6 enemy types** (grunt, skirmisher, crossbowman, brute, healing cultist,
  boss) with a scoring AI over full movement ranges.
- **6 between-chapter upgrades**, star ratings, campaign statistics,
  move tweening along real paths, hit flash, floating damage numbers, death
  fades, phase banners, combat log, WebAudio-synthesized SFX (no audio files).
- Layout fits **1280×720 and 1600×900** without scrolling. The whole game is
  one **55 KiB** HTML file.

## Project structure

```
.
├── game/
│   └── index.html        # the whole game: HTML + CSS + JS, single file
├── screenshots/          # real rendered screenshots (see below)
│   ├── title.png         # title screen over the Ember Ford board
│   ├── battle.png        # Chapter II: movement range + damage forecast
│   ├── boss.png          # Chapter III: Vharok on the fort, counter forecast
│   └── upgrade.png       # chapter cleared: stars + upgrade choice
├── vendor/
│   └── makefun-game.ts   # official make.fun game kit, copied verbatim
├── main.ts               # Node 22+ entry: layout/content checks, copies game/ → out/
├── README.md
├── TESTING.md            # self-check results and how to reproduce them
└── LICENSE               # MIT
```

## Build / verify (Node 22+)

```bash
node main.ts        # checks layout + no-network + content counts, copies game/ to out/, writes dossier.json
```

Then open `out/index.html` (or `game/index.html` directly) in a browser.
Node 22.6+ strips TypeScript types natively; on older 22.x use
`node --experimental-strip-types main.ts`. Zero npm dependencies.

## Screenshots

The four PNGs in `screenshots/` are **real renders of the shipped game**
(headless Chromium, 1600×900), taken from deterministic in-game poses that are
still fully playable. Reproduce any of them by opening:

- `game/index.html?shot=title`
- `game/index.html?shot=battle`
- `game/index.html?shot=boss`
- `game/index.html?shot=upgrade`

## Submission checklist (what still needs doing at submit time)

- [x] `vendor/makefun-game.ts` — official make.fun game kit copied verbatim
      (sha256 `dc671875…6129`); `node main.ts` writes `out/dossier.json` via
      its `buildDossier`.
- [ ] Publish as a **public GitHub repository** (proposed name
      `emberline-tactics` under `turrotolly-svg`; **not yet created**) with
      `main.ts` at the root, `game/` and `screenshots/` included.
- [ ] Attach the **agent conversation transcript** and sign with the payout
      wallet, per platform rules.
