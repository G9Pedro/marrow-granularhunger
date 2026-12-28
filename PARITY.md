# Parity with Granular Hunger

Upstream: [Tetro48/FabricMod-GranularHunger](https://github.com/Tetro48/FabricMod-GranularHunger),
version 0.8, commit `7d5db95136258a9d2aa58425193338be5885bf48`, built for Minecraft 1.21.1.

## Features

| Upstream | Here |
|---|---|
| 60 food points, food counts three times | Same |
| BTW and vanilla-like mode, healing ratios, passive drain | Same settings and numbers |
| Starving on every difficulty | Same |
| No eating with the hunger effect, burp | Same |
| Cake: four points, edible when full | Same for plain cake. Candle cakes are Minecraft's |
| No sprinting at 18 points or less | Same |
| Attributes `max_hunger` and `hunger_cost` | Missing. Marrow mods cannot add attributes |
| `hunger_pips` item component for other mods | Missing |
| Hunger bar with fat outline, preview of held food, shake | Drawn by the mod. The bar shakes for a few ticks after strain, not for a length that follows its amount |
| Fill preview of held food | Main hand |
| `/granular_hunger config` | The mod settings screen |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Food of players is stored in their data | Kept in the mod's own save file | Minecraft caps food at 20 when a world closes |
| Food given by commands and effects goes through the same code | What a command or effect does is kept as Minecraft did it | Marrow does not report it |

## Cost

Once a tick for each player, on the server. The bar is drawn each frame.
