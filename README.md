# Aurora Rescue — Polar Night Flight

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/bluesgarmin-commits/aurora-rescue-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/bluesgarmin-commits/aurora-rescue-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A complete, original flight game in one self-contained `game/index.html`
(no library, no build step, no network request; a desktop browser loads it
offline, keyboard + mouse + touch).

A research station is stranded in the polar night. You fly a rescue
ski-plane in chase view over a frozen fjord — aurora ribbons, snow-capped
mountains, pine shores and ice spires — with lit instruments: altitude in
m, speed in km/h, heading in degrees, wind in km/h, throttle, fuel and
hull in %.

- 🎯 Fly through glowing beacon rings: +100 pts through the centre,
  +30 pts for a near miss. An arrow points to an off-screen beacon.
- 🧊 Ice spires cost −20% hull; floating fuel drums refill +25% fuel.
  Climbing below 110 km/h stalls the plane and it sinks.
- 🌬️ Crosswind pushes you sideways (shown in km/h); 3 routes with
  6 / 8 / 10 beacons and rising wind.
- 🛬 Finish with a graded landing on the lit ice runway (S / A / B / C by
  centreline offset and touchdown speed); crash or run dry and the
  rescue ends.

Four languages — English / 日本語 / 한국어 / 繁體中文 — default English,
with a hand-holding tutorial on the title card. Every number carries its
unit. Pause with `P`, mute with `M`, steer with arrows / WASD or mouse
drag / touch, throttle with Shift / Ctrl.

## Play locally

Open `game/index.html` in a desktop browser, or serve the folder:

    python3 -m http.server 8000
    # then open http://localhost:8000/game/

Screenshot states: `?shot=title|flight|ring|land` (deterministic seed,
frozen frame, HUD lit — the four renders in `screenshots/`).

## Entry layout (make.fun best-flight-game)

- `game/index.html` — the whole game.
- `screenshots/` — 4 real renders (flight / title / ring / landing).
- `main.ts` + `vendor/makefun-game.ts` — hand-in program from the kit
  (copies `game/` + `screenshots/` to `/output`, writes `dossier.json`).
- `LICENSE` — MIT.
