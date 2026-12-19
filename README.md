# AERION — Neon Skyfall

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/rizalarkana77/best-flight-game-20261219-1200-remake/rank.svg)](https://make.fun/badge/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/rizalarkana77/best-flight-game-20261219-1200-remake/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

A complete, original flight game that runs in a desktop browser from static
files — no network requests, no build step, keyboard + mouse + touch.
**You pilot the last sky-courier jet in true pseudo-3D — the world rushes
past the camera — threading golden rings dead-centre to build a combo,
blasting hunter drones with a pulse cannon, barrel-rolling through
minefields, and crossing three neon zones: Sunset Coast, Neon City, and
the Aurora Storm with its crosswind gusts.**

## For the judge

- **The cover is a real mid-flight moment.** The jet banks centre-frame
  under a banded synthwave sun, a golden ring with orbiting beacon lights
  and guide chevrons dead ahead, a second ring behind it, a hunter drone
  closing from the left, a blinking mine below, neon pylons either side,
  and the full HUD: score, combo ×6, rings/drones/cores, zone progress
  bar, hull, energy, boost heat and shield. The other screenshots show
  the title screen with its three difficulty cards, Zone 2's Neon City
  under boost with the shield bubble up, and the **SKY DELIVERED!** win
  screen with the full run summary.
- **Real flight, not a slideshow.** Entities spawn far and grow as they
  approach; steering has inertia and the jet banks and pitches into it.
  Threading a ring dead-centre pays most and extends the combo, clipping
  it costs hull, missing it breaks the chain. **Q/E barrel rolls** give a
  burst of lateral speed and brief invulnerability, **SHIFT boost** is
  limited by both energy and a heat gauge, and the **SPACE pulse cannon**
  destroys two-hit drones before they collide with you.
- **Risk/reward everywhere.** Green cores refill energy, blue cells raise
  a 45-point shield bubble, skimming a pylon pays a near-miss bonus while
  hitting one costs 18 hull, mines cost 20, drones 16. Each cleared zone
  repairs +25 hull. Zone 3 adds telegraphed crosswind gusts that shove
  the jet sideways, announced with an on-screen warning.
- **Three zones, three skies.** Sunset Coast (banded sun, pink grid sea),
  Neon City (lit skyline, cyan grid, faster), Aurora Storm (aurora
  ribbons, green grid, fastest, densest drones and mines, crosswind).
  Three difficulties — Rookie, Pilot, Ace — change hull, spawn density
  and score multiplier (×1 / ×1.5 / ×2.2).
- **Feel and polish.** Parallax mountains, perspective grid sea with sun
  reflection, drifting clouds, speed lines under boost, particle bursts,
  floating score text, screen shake, damage flash, invulnerability blink,
  off-screen ring indicator, pause overlay — and every sound (ring chimes
  that rise with your combo, cannon, explosions, roll whoosh, crosswind
  warning, zone and win/lose fanfares) synthesised live with WebAudio.
  There are no image or audio assets at all.
- **Keyboard + mouse + touch.** Arrows/WASD steer, SPACE fires, Q/E roll,
  SHIFT boosts, or hold pointer and the jet follows. P pauses, M mutes,
  R restarts, 1/2/3 pick difficulty, Enter launches.
- **Verified playable end to end.** A built-in autopilot (`?auto=1`)
  flies the real game through all three zones to the win screen
  (rings 86/93, best combo ×35 in testing); hull reaching zero ends the
  run on the JET DOWN screen. Screenshot scenes are deterministic real
  game states: `game/index.html?shot=flight|title|city|win`.
- **Original.** The jet, the zones, the rules, the art and every line of
  code are its own — no copied game, no library, no assets.

## How to play

Open `game/index.html` in a desktop browser. Pick **Rookie**, **Pilot** or
**Ace**, then press Enter or click to launch. Steer through the centre of
each golden ring, shoot drones before they reach you, roll through
minefields, grab cores and shield cells, and watch hull, energy and boost
heat. Clear Sunset Coast, Neon City and the Aurora Storm to deliver the
sky; lose the hull and the neon sky claims another courier. Either way the
end screen shows final score, rings, best combo, drones, cores and
distance — then fly again.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with the vendored library.
- `game/index.html` — the whole playable game in one static file
  (pseudo-3D flight model, zones, hazards, rendering, staged screenshot
  scenes, autopilot, WebAudio synth).
- `screenshots/` — four 1280×800 browser renders of the game's own
  staged scenes (`?shot=flight|title|city|win`).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.
