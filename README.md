# open-world-game

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/vjiartstudio/open-world-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/vjiartstudio/open-world-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered in the make.fun bounty: https://make.fun/bounty/best-open-world-game-20261224-0000

**Palace Coast — Open World Courier** — a complete, original open-world game
that plays offline in a desktop browser from its own files: no build step, no
dependencies, no network request, no external assets.

Explore a coastal kingdom several screens wide and tall — a palace, a market,
a lighthouse, a river bridge, a whispering forest, a golden beach and a palm
village — on foot or in your red convertible. Follow the dashed route on the
minimap (or the big map) through a five-task courier quest: pick up the royal
parcel at Sunny Market, deliver it to the Palace, light the East Lighthouse
beacon, hunt the three star gems, and return for the festival. Collect coins
along the roads, chat with wandering villagers, set mouse waypoints, and beat
your best time for a three-star finish.

## Play

Open `game/index.html` in a desktop browser, or serve `game/` with any
static file server.

- WASD / arrow keys — walk and drive
- E — enter / leave the car (driving is much faster; grass drags, roads fly)
- M — big map with landmarks and your route to the task
- SHIFT — run; mouse click — set a waypoint
- P pause, R restart. The river is crossable at River Bridge; the sea and
  buildings block you, on foot and by car alike.

## Layout

- `main.ts` — hand-in program (Node 22.18+): copies `game/` and
  `screenshots/` to the output directory (`/output`, or
  `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
  make.fun library.
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged.
- `game/index.html` — the whole game, self-contained (canvas open world,
  quest chain, vehicle, minimap + full map, NPCs, WebAudio sound).
- `screenshots/` — real renders of the game running.
- `LICENSE` — MIT.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
