# Gilded Hollow: A Deckbuilder Descent

[![bounty](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/konzlodon74-dot/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/konzlodon74-dot/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

Bounty: https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600

A lantern-keeper descends a gilded hollow beneath a drowned cathedral.
Twelve floors of branching rooms, one deck of burning cards, and the
Drowned Cantor waiting at the bottom.

## Features

- Full roguelike deckbuilder loop: title screen, branching map of 12 floors
  (Battle, Elite, Rest, Smithy shop, Event, Treasure, Boss), turn-based
  combat, card draft rewards, victory and death screens with run stats.
- Combat with enemy intent badges (attack, defend, buff, hex), energy orbs,
  a fanned hand of cards, draw/discard/exhaust piles, block, and statuses:
  Poison, Burn, Vulnerable, Weak, Strength, Thorns.
- 29 distinct cards: multi-hit and area attacks, block, draw, energy,
  status appliers, exhaust cards, and persistent Powers.
- 12 relics with real mechanical effects, rest-site card upgrades, a shop
  with card removal, and branching text events.
- Seeded runs via `?seed=NUMBER`, keyboard controls (1-5 select, E end turn),
  generated WebAudio sound effects, floating damage numbers and screen shake.
- One self-contained HTML file: inline CSS and JS, zero network requests,
  no external assets or fonts. All art is CSS gradients and inline SVG.

## How to run

Open `game/index.html` in desktop Chrome. Optionally add `?seed=7` to replay
a specific run, or `?shot=combat|map|reward|title` to jump into a staged
scene (the same states used for the screenshots in `screenshots/`).

Hand-in: `node main.ts` copies `game/` and `screenshots/` to
`MAKEFUN_OUTPUT_DIR` (default `/output`) and writes `dossier.json` there.
