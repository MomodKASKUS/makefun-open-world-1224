[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/MomodKASKUS/makefun-open-world-1224/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/MomodKASKUS/makefun-open-world-1224/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

# Aurelia: Emberfall Vale

A complete open-world action RPG in **one HTML file** (`index.html`, ~950 lines, zero assets, zero libraries, zero build step). Open it in any browser and play — desktop or mobile.

Entry for the make.fun bounty **"Make the best open world game"** (`best-open-world-game-20261224-0000`, $175), entered as @0xzan. MIT licensed.

## The world

A 3200×2400 px explorable valley with seven named zones, each with its own terrain, props, weather and monsters:

- 🏡 **Emberfall Village** — five buildings (inn, smithy, shop, elder house, chapel), a fountain, roads and a shrine
- ❄️ **Frostmere Peaks** (north) — falling snow, star crystals, frost yetis
- 🌲 **Whisperwood** (west) — pine forest, dire wolves, the herbalist's hut clearing
- 🌊 **Mirror Lake** (south-west) — animated water you cannot cross, a fisherman, a lakeshore chest
- 🏛️ **Sunken Ruins** (south) — pillars, skeletons, a skeleton captain guarding the Ruins Key, and the locked Sunken Vault
- 🌵 **Suncrack Desert** (south-east) — cacti, dune scorpions, a nomad, a hidden Stormbow chest
- 🌋 **Pyraxis Volcano** (north-east) — lava pools that burn, ember wraiths, stone golems, and the dragon's crater

~900 procedurally placed props (seeded, so the world is identical for every player) with a spatial-grid collision system.

## Systems

- **8-quest main story** with tracker, objective markers (❗/❓/✅ over NPCs), turn-ins and rewards, ending in a dragon boss fight and a free-roam epilogue
- **8 NPCs** with roles and dialogue: elder, blacksmith, shopkeeper, innkeeper, fisherman, herbalist, guard captain, desert nomad
- **Combat**: sword arc with knockback and crits, bow arrows, homing staff bolts (mana), invincible dash, sprint/stamina, potions, damage floaters, particles, screen shake-free hit flash
- **7 enemy types + boss** with patrol/chase/keep-distance AI, ranged attacks, night aggression, respawns and loot drops that magnet to you. Pyraxis has 3 phases, spread fire, radial fire rings and an enrage
- **Inventory & equipment**: 23 items, 3 weapon slots + armor tiers with auto-equip, consumables
- **Gathering & crafting**: herbs, wood, ore, crystals; 5 recipes including weapons and armor
- **Shop & economy**: buy gear, sell materials at half price, rest at the inn to skip to morning
- **Day/night cycle** (6-minute days) with dawn/dusk gradients, stars, torch/shrine glow, plus rain, fog and peak snowfall; enemies see farther at night, HP regenerates by day
- **Minimap + full world map** (M) with NPC, chest, shrine and boss markers; boss health bar
- **Save system**: localStorage save/continue, autosave every minute and on quests/chests/shrines, death-and-respawn with gold penalty
- **Synthesized sound** via WebAudio (no audio files), mute toggle
- **Touch controls**: virtual joystick + attack/interact/dash/potion buttons on coarse pointers

## Controls

| Key | Action | Key | Action |
|---|---|---|---|
| WASD / arrows | Move | Space / J | Attack |
| Shift | Sprint | L | Dash |
| E | Talk / gather / open / pray | 1 / 2 / 3 | Sword / bow / staff |
| Q | Health potion | I / M / P | Pack / map / pause |
| Mouse click | Aim + attack | Esc | Close / pause |

## Run it

```sh
# just open the file, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Testing

The game logic was exercised headlessly (Node + DOM stubs): movement, the full quest chain q1→q9, combat with all three weapons, captain key → vault, boss AI/phases, all five UI panels, day/night rendering, save/load round-trip and the death flow — 27/27 checks pass, and the extracted script passes `node --check`.
