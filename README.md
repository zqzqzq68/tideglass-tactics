# tideglass-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zqzqzq68/tideglass-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zqzqzq68/tideglass-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Tideglass Tactics** — a complete turn-based tactics game in one static page. Five lantern-wardens hold a drowning coast against the drowned host across three missions, ending with the Tide Tyrant on its rock shelf.

## The game

- **Grid tactics**: 11×8 maps, Dijkstra movement over terrain costs (forest and rock cost 2, deep water is impassable), blue move ranges, red attack rings with damage previews and KILL calls, dotted path previews.
- **Five hero classes**, each with a signature ability on a 3-round cooldown: Lantern Warden (Shield Slam stun), Gull Archer (Piercing Volley through a line), Tidecaller (Breakwater 3×3 wave), Reef Scout (Shadowstep + bonus damage), Mender (Kindle heal and cleanse).
- **Terrain matters**: pine copse cover (−2 damage taken), rock-shelf high ground (+2 dealt), lantern shrines that heal, animated deep water.
- **Combat depth**: 2 action points per hero per turn, attack ranges (archers cannot shoot point-blank), counterattacks at half strength, 12% criticals, stuns, floating damage numbers, screen shake, particles, WebAudio sound.
- **Enemy AI**: every foe scores every reachable tile by expected damage, kill bonus and target weakness, prefers cover and high ground, keeps ranged units at distance, and the boss slams every hero within 2 tiles. The turn-order strip shows initiative by speed.
- **Three missions** with objectives, a battle log, victory/defeat/campaign screens with battle statistics, full keyboard play (arrows + Enter, Tab cycles heroes, E ends the turn, Q ability, W wait, R restart), and screen-reader status announcements.

## Run it

Open `game/index.html` in a desktop browser — no build, no network, no dependencies. Or serve it:

```sh
npx serve game
```

Build the make.fun dossier the way the grader does (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game staged through its own `?shot=start|play|ability|end&seed=1` states (see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
