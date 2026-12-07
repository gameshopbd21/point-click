[![make.fun bounty](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/gameshopbd21/point-click/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/gameshopbd21/point-click/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)

Entered in the [best point and click game](https://make.fun/bounty/best-point-and-click-game-20261206-2000) bounty on [make.fun](https://make.fun).

# The Clockmaker's Cat 🐱🕰️

An original point-and-click adventure in a single HTML file — no libraries, no
network, every scene painted in code.

The Great Clock has stopped at **11:41**, nineteen minutes before the Midnight
Festival. Master Tobin is asleep. That leaves Mira, his apprentice — and Pip,
the workshop cat, who knows more than he says.

## How to play

Open `game/index.html` in desktop Chrome (it plays fully offline), or serve the
folder with any static server.

- **Click** to walk; click a glowing hotspot and Mira walks over and uses it.
- **Verbs** — Look / Talk / Take / Use — then click a thing.
- **Inventory** — click an item to select it, then click where to use it.
  Right-click an item to examine it; Esc cancels.
- **Keyboard** — arrows/WASD walk, Tab cycles hotspots, Enter interacts,
  1–4 choose verbs, 1–3 answer dialogue, H help, M mute.

## The adventure

Three hand-painted scenes — the clockmaker's **workshop**, the moonlit
**garden** of Saint Cogs, and the **observatory tower** — with dialogue
choices, a clue notebook, synthesized sound (bells included), autosave with
Continue, and a complete puzzle chain:

open the clock → find the missing gear → move the cat → unlock the garden →
oil the saint → bribe the bees with a moonflower → recover the lens and the
winding crank → fit gear and crank → ring the order of the sky:
**sun, moon, star**.

## Entry layout

- `game/index.html` — the whole game (canvas, WebAudio, localStorage save).
- `screenshots/` — real renders of the game; the first is the cover.
- `main.ts` — copies `game/` + `screenshots/` to `/output` (or
  `MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the kit's library, copied unchanged.

## License

MIT — see [LICENSE](LICENSE).
