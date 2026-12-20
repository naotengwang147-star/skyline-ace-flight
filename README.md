# Skyline Ace — Dawn Patrol

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/naotengwang147-star/skyline-ace-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/naotengwang147-star/skyline-ace-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Built for the [make.fun best flight game bounty](https://make.fun/bounty/best-flight-game-20261219-1200).

A dawn-patrol arcade flight game in a single HTML file: pilot a little red
prop plane over layered mountain ridges and a glittering sea, thread golden
rings, and shoot down rogue drones, weaving fighters, proximity mines and —
from level 3 — purple gunships that track and fire back. Chain kills and
rings to raise your combo multiplier, grab shield / rapid-fire / repair
power-ups, and survive as each level spawns faster, tougher traffic.

![Cover](screenshots/1-cover.jpg)
![Action](screenshots/2-action.jpg)
![Gunship](screenshots/3-gunship.jpg)

## How to play

- **Fly:** Arrow keys or WASD (Shift = boost)
- **Fire:** Space or J
- **Pause:** P or Esc · **Mute:** M
- **Touch:** drag to fly, hold the right side of the screen to fire

HUD shows score, best, level, combo timer, altitude, airspeed, rings
threaded and hull integrity. Every 9 kills raises the level (and restores a
little hull). Best score is kept in `localStorage`.

## Run it

Static files, no build step, no network requests, no assets — everything is
drawn on canvas and every sound is synthesized with WebAudio.

```sh
node serve.ts        # then open http://localhost:8077/
```

or serve `game/` with any static HTTP server and open `index.html`.
`?scene=action` / `?scene=boss` jump into a mid-flight state (used for the
screenshots above).

`main.ts` is the make.fun hand-in program: it copies `game/` and
`screenshots/` to the output directory and writes the judge's `dossier.json`
using the vendored kit library in `vendor/makefun-game.ts`.
