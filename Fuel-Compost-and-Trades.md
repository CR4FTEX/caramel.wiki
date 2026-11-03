# Fuel, compost, trades and smelting

When a recipe gives more per craft, the item would suddenly be worth more as fuel or compost than the materials it was made from. Caramel lowers those values to match the cost, so crafting never adds fuel or compost. They apply to the item however you got it. Blast furnaces and smokers halve every burn time below.

## Furnace fuel

| Item | Base game (ticks) | With Caramel (ticks) | Why | Idea |
|---|---|---|---|---|
| Wooden stairs (12 that burned) | 300 | 225 | 3/4 of a plank | [C-001](C-001-Stairs) |
| Wool stairs (16) | 100 | 75 | 3/4 of a wool block | [C-001](C-001-Stairs) |
| Wooden pressure plates (11 that burn) | 300 | 18 | 1/16 of a plank, rounded down | [C-003](C-003-Pressure-Plates-and-Carpets) |
| Wool carpets (16) | 67 | 6 | 1/16 of a wool, rounded down | [C-003](C-003-Pressure-Plates-and-Carpets) |
| Wooden fences (11 that burn) | 300 | 125 | 5/12 of a plank | [C-004](C-004-Fences) |
| Wooden doors (11 that burn) | 200 | 112 | 6/16 of a plank, rounded down | [C-006](C-006-Doors-and-Trapdoors) |
| Wooden trapdoors (11 that burn) | 300 | 112 | 6/16 of a plank, rounded down | [C-006](C-006-Doors-and-Trapdoors) |
| Wooden buttons (11 that burn) | 100 | 15 | 1/20 of a plank | [C-007](C-007-Buttons) |

Unchanged: slabs (they burn the same per block as before), fence gates (they already cost exactly a plank each), walls, and the bowl. Crimson and warped never burned. Chisels are not fuel. Another mod's wooden or wool items keep their own recipes and fuel.

## Compost

| Item | Base game | With Caramel | Idea |
|---|---|---|---|
| Moss carpet, pale moss carpet | 30% chance of a layer | 4% | [C-003](C-003-Pressure-Plates-and-Carpets) |

The first item into an empty composter still always adds a layer.

## Villager trades

| Trade | Base game | With Caramel | Idea |
|---|---|---|---|
| Shepherd, level 2, carpets (16 colours) | 1 emerald for 4 carpets | 1 emerald for **20** carpets | [C-003](C-003-Pressure-Plates-and-Carpets) |

A villager keeps the offers it already has, so only trades drawn after the change give 20. A shepherd draws 2 of its 37 level-2 trades.

## Smelting (the Stone family)

Added by [C-010](C-010-The-Stone-Family). Furnace only (the base game's stone recipes have no blast furnace version).

| Smelts | Into |
|---|---|
| Cobbled Stone (the base game's Cobblestone) | Stone, as in the base game |
| Cobbled Mossy Stone | Stone |
| Stone | Smooth Stone (as in the base game) |
| Each stairs, slab, wall, button and pressure plate of those three | the same piece of the next set (15 recipes) |

Time and experience follow what each piece is worth, out of a block's 200 ticks and 0.1 experience:

| Piece | Worth | Ticks |
|---|---|---|
| Block | 1 | 200 |
| Stairs | 3/4 | 150 |
| Slab, wall | 1/2 | 100 |
| Pressure plate | 1/16 | 13 |
| Button | 1/20 | 10 |

Smelting a block's worth of pieces never beats smelting the block (plates round up, 8 ticks more for 16). Cracked blocks, in contrast, are no longer smelted at all: see [C-009](C-009-The-Chisel).
