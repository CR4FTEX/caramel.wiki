# C-007: More buttons per craft

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Every crafted button gives **20** instead of 1, from the same single block.

## At a glance

| | Base game | With Caramel |
|---|---|---|
| 13 wooden buttons | 1 plank makes 1 | 1 plank makes **20** |
| Stone button | 1 stone makes 1 | 1 stone makes **20** |
| Polished blackstone button | 1 polished blackstone makes 1 | 1 polished blackstone makes **20** |
| Wooden button as fuel | 100 ticks | **15** ticks |

## What changes

### Crafting
- 15 shapeless recipes: the 13 wooden buttons (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, poplar, bamboo, crimson, warped), the stone button and the polished blackstone button.
- Each keeps the base game's recipe group, category and recipe book unlock. Cobblestone and smooth stone are still refused for the stone button.

### Fuel
At 20 per plank, one plank's 300 ticks would have become 2,000. A wooden button now burns **15 ticks** (1/20 of a plank), so crafting never adds fuel. Blast furnaces and smokers halve it (7). The bowl, which shares the same base-game burn time, keeps its 100 ticks. Stone and polished blackstone buttons do not burn, and neither do crimson and warped.

A side effect: a furnace now needs **14** wooden buttons to smelt one item (the base game needed 2), and a blast furnace needs 15.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): every new stone family that has a button follows this recipe (1 Smooth Stone makes 20 Smooth Stone Buttons). Buttons are smelted as 1/20 of a block, and a [Chisel](C-009-The-Chisel) changes a button only while you sneak.

## Testing
An automated game test checks all 15 recipes (195 grids) against the base game's data. The owner playtested 8 checks, all as intended.

See also: [Changes at a glance](Changes-at-a-Glance), [Fuel, compost and trades](Fuel-Compost-and-Trades).
