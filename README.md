# Sweep the House

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/helloworld-x3/sweep-the-house/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/helloworld-x3/sweep-the-house/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete game of curling in the browser: a top-down sheet with the house,
red stones against blue, a broom that leaves a brush trail on the ice, and
the end, hammer and score always on screen.

## How to play

- **Aim** with the mouse — the dotted line predicts the stone's curling path.
- **Hold and release SPACE** (or the mouse) to set throwing power.
- **A / D** chooses the curl direction; the stone bends more as it slows.
- **Hold SPACE while it slides to sweep**: sweeping cuts friction, so the
  stone runs farther and straighter. Ice spray and a brush trail show it.
- Stones collide with elastic physics — play draws to the button or heavy
  takeouts to clear the house. Short of the hog line, your stone is removed.
- **4 ends, 4 stones each.** Closest stone to the button scores one point
  for every stone closer than the rival's best. The hammer (last stone)
  passes to the team that did not score.
- The rival AI draws to the house and attempts takeouts on your shot stone.

## Run it

Open `game/index.html` in a desktop browser — it plays offline with no
network requests. Or serve it:

```sh
node serve.ts
# then open http://localhost:8080
```

`main.ts` (Node 22) packages `game/` and `screenshots/` into `/output` with
the dossier for make.fun.

---

<sub>Entered on [make.fun](https://make.fun/?ref=75k23xv8&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
