# Sky Tram Conductor

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/akuraposo/bot-card2-v1b/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/akuraposo/bot-card2-v1b/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A deck-building card duel above the clouds, built for the
[make.fun "best card game" bounty](https://make.fun/bounty/best-card-game-20261218-0000).

Drive the tram **Aurora** through 10 stops against **Inspector Vex**. Spend
STEAM to play station, passenger and conductor cards; chain the same colour
for a ×2 / ×3 combo; deliver passengers for score; draft a stronger deck
every 3 stops. Shred Vex's timetable to 0 — or deliver 30+ passengers —
before your hull gives out.

## Play

Open `game/index.html` in a desktop browser. It is a single self-contained
file: no build step, no network, works offline. Mouse or keys `1`–`5` play
cards, `Space` ends the turn, `R` restarts.

## Hand in

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed. Original idea, art (inline SVG/CSS), sounds (WebAudio) and names.
