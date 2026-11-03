# C-004: More fences per craft

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Every crafted fence gives **4 times as many**: 12 wooden fences, or 24 nether brick fences, per craft. The recipe shapes are unchanged.

## At a glance

| Fence | Base game | With Caramel |
|---|---|---|
| 13 wooden fences | 3 | **12** |
| Nether brick fence | 6 | **24** |
| Wooden fence as fuel | 300 ticks | **125** ticks |

## What changes

### Crafting
- The 13 wooden fences (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, poplar, bamboo, crimson, warped) keep their shape (2 rows of plank, stick, plank) and give 12.
- The nether brick fence (4 nether bricks and 2 nether brick items) gives 24, the same 4-times increase.
- Each recipe keeps the base game's recipe group, category and recipe book unlock.
- Fence gates are separate: see [C-005](C-005-Fence-Gates).

### Fuel
A craft of 12 fences would burn 3,600 ticks from wood worth 1,500, so a wooden fence now burns **125 ticks** (5/12 of a plank). Crafting never adds fuel when sticks are counted at their cost in planks. The 11 wooden fences that burn are changed; crimson and warped never burned, and nether brick fences do not burn. Blast furnaces and smokers halve it. One fence no longer smelts an item in a furnace where 2 did.

## Things to know
- Sticks that do not come from planks (from bamboo or leaves) gain a little fuel in fence crafting; this was accepted.
- No other recipe, furnace, stonecutter or villager trade makes or sells fences.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): the new Stone Tile Fence uses the nether brick fence's recipe (4 Stone Tiles and 2 Stone Brick items) and gives 24.

## Testing
An automated game test checks all 14 recipes against the base game's data. The owner playtested 8 checks, all as intended.

See also: [Fuel, compost and trades](Fuel-Compost-and-Trades), [Changes at a glance](Changes-at-a-Glance).
