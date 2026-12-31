[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/yuanwei96964/stone-cold-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/yuanwei96964/stone-cold-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

# STONE COLD — Championship Curling

A complete curling game in one static page: 5 ends, 4 stones each, hammer rule,
3 rival skips (Rookie / Club / Champion), called shots (Draw / Takeout / Guard)
for style points, honest arc prediction with a STOP landing ring, sweeping that
bends the line, slow motion in the house, caliper measure at the end of each
end, synthesized sound, and a victory stats card. Zero external dependencies,
plays offline.

Entry for the make.fun bounty "Make the best curling game":
https://make.fun/bounty/best-curling-game-20261228-2125

## Run

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
python3 -m http.server 8080 --directory game
```

Hand in locally (writes `out/` with the dossier):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Controls

Drag to aim and set weight, release to deliver. Hold to sweep (or Space).
Keys 1/2/3 call the shot, R restarts. Mouse and touch both work.

## Layout

- `main.ts` — hands the game in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — the kit's library, copied unchanged.
- `game/index.html` — the whole game, one file, no network requests.
- `screenshots/` — 4 real renders of the game in a browser.
