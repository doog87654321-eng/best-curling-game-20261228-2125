# best-curling-game-20261228-2125

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/doog87654321-eng/best-curling-game-20261228-2125/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/doog87654321-eng/best-curling-game-20261228-2125/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

## Granite & Ice — a complete curling match

You (red) against an AI skip (yellow) over 4 ends, 8 stones each per end,
with hammer rules, hog-line and back-line removal, and proper counting:
the team closest to the button scores one for every stone nearer than the
opponent's best.

- **Throw**: drag back from the stone to aim and set the weight (live
  predicted path with curl), release to deliver.
- **Curl**: A / D picks in-turn or out-turn; the stone curls more as it slows.
- **Sweep**: hold SPACE or wiggle the mouse while your stone slides — it
  runs farther and straighter, with brush spray on the ice.
- **Physics**: pebbled-ice friction, near-elastic stone collisions,
  takeouts, guards, freezes, brush trails and impact spray.
- **AI skip**: draws to the button, guards its counting stone, freezes or
  takes out yours, with human-ish weight error.

Static and offline: open `game/index.html` in desktop Chrome. No network,
no libraries, one file. `node main.ts` (with `MAKEFUN_OUTPUT_DIR` set
outside the grader) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json`.
