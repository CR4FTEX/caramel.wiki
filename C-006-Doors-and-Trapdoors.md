# C-006: More doors and trapdoors per craft, iron and copper from blocks

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Every crafted door and trapdoor gives **16**. The iron and copper ones now cost **6 Blocks of Iron or Copper** in the same shapes as their wooden counterparts, instead of ingots.

## At a glance

| Item | Base game | With Caramel |
|---|---|---|
| 13 wooden doors | 6 planks make 3 | 6 planks make **16** (2 columns of 3) |
| 13 wooden trapdoors | 6 planks make 2 | 6 planks make **16** (2 rows of 3) |
| Iron door, copper door | 6 ingots make 3 | **6 blocks** make **16** (2 columns of 3) |
| Iron trapdoor, copper trapdoor | 4 ingots make 1 (2x2) | **6 blocks** make **16** (2 rows of 3) |
| Wooden door as fuel | 200 ticks | **112** ticks |
| Wooden trapdoor as fuel | 300 ticks | **112** ticks |

## What changes

### Crafting
- 30 recipes in all. The wooden ones keep their shape, group and recipe book unlock and give 16.
- The iron door, copper door, iron trapdoor and copper trapdoor use the wooden shapes, with Blocks of Iron or Copper in place of planks.
- Only the plain Block of Copper works. Exposed, weathered, oxidized and waxed copper blocks do not; those doors and trapdoors still come from aging in the world or from honeycomb.
- The old ingot grids give nothing. 6 ingots in 2 rows of 3 are still iron or copper bars, as in the base game.
- The iron and copper recipes still show in the recipe book once you have held an iron or copper ingot, though they now take blocks.

### Waxing
Waxing a copper door or trapdoor (1 door or trapdoor plus 1 honeycomb) stays **1 for 1**. At 16 it would have made 16 doors from one.

### Cost
6 Blocks of Iron are 54 ingots, about 3.4 per door or trapdoor. An iron or copper door cost 2 ingots before and costs more; an iron or copper trapdoor cost 4 and costs a little less.

### Fuel
At 16 per craft, wooden doors and trapdoors would have burned far more than their planks. Each now burns **112 ticks** (6/16 of a plank, rounded down), so crafting never adds fuel. Blast furnaces and smokers halve it (56). The 11 that burn are changed; crimson and warped never burned, and iron and copper ones do not burn.

## Testing
An automated game test checks all 30 recipes against the base game's data, including aged and waxed copper blocks being refused. The owner playtested 10 checks, all as intended.

See also: [Changes at a glance](Changes-at-a-Glance), [Fuel, compost and trades](Fuel-Compost-and-Trades), [Removed and replaced recipes](Removed-and-Replaced-Recipes).
