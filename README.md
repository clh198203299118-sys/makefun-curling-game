# 冰壶 · 嘉州冰面 (Curling on the Ice)

A complete, original curling game that plays **offline in a desktop browser**
from its own static files. No network requests, no assets, no build step.

## Play

Open `game/index.html` in Chrome (or any desktop browser), or serve it:

```sh
node serve.ts         # Node 22.18+, then http://localhost:8321/
```

`node main.ts` is the make.fun hand-in program: it copies `game/` and
`screenshots/` to `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` with the vendored library in `vendor/makefun-game.ts`.

## How it plays

- Top-down sheet with the house, hog line and hack; red (you) vs yellow (AI).
- 4 ends, 4 stones per team per end, hammer alternates to the end loser.
- Aim with the angle/power sliders, arrow keys, or drag on the ice and
  release to throw. Choose left/right spin — the stone curls as it slows.
- A dotted guide previews the curving path before you throw.
- **Sweeping**: move the mouse fast (or hold Space) while your stone slides
  to melt a water film — less friction, less curl, brush trail on the ice.
- Real stone-on-stone collisions: takeouts, guards and draws all work.
- Scoring: only the team closest to the button scores, one point per stone
  closer than the opponent's best.
- The AI draws to the button, guards when ahead, and attempts takeouts.
- End, hammer and score are shown both in the side panel and on the sheet.
- Tiny WebAudio blips for release and stone contact; no audio files.

## Structure

- `game/index.html` — the whole game (HTML/CSS/JS, single file)
- `main.ts` — make.fun hand-in program (copies game/ + screenshots/, writes dossier.json)
- `serve.ts` — optional Node 22 static server for local testing
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `screenshots/` — renders of the game (`?demo=1/2/3` scenes)
- `LICENSE` — MIT

Demo scenes for screenshots: `game/index.html?demo=1` (house battle),
`?demo=2` (mid-slide sweeping with brush trail), `?demo=3` (aiming).

## make.fun

Entered in [make.fun's best curling game bounty](https://make.fun/c/best-curling-game-20261228-2125).

![bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/clh198203299118-sys/makefun-curling-game/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/clh198203299118-sys/makefun-curling-game/reward.svg)
