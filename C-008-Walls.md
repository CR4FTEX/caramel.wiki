# C-008: More walls per craft

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing, Work Blocks |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Every crafted wall gives **12** instead of 6, and the stonecutter now gives **2 walls per block** instead of 1, so the two work blocks give the same per block.

## At a glance

| | Base game | With Caramel |
|---|---|---|
| Craft a wall (32 families) | 6 blocks in 2 rows of 3 make 6 | 6 blocks make **12** |
| Stonecutter wall (57 recipes) | 1 block makes 1 | 1 block makes **2** |

## What changes

### Crafting
- 32 families, such as cobblestone, andesite, tuff, diorite, sulfur, cinnabar, bricks and the deepslate, nether and prismarine walls. The shape is unchanged: 6 blocks in 2 rows of 3.
- Each recipe keeps the base game's category and recipe book unlock.

### The stonecutter
- 57 stonecutter recipes make walls: 32 cut a wall from its own block, and 25 from another block (stone into a stone brick wall, deepslate into a deepslate tile wall).
- All 57 give 2. At 12 walls for 6 blocks, crafting gives 2 per block too, so the stonecutter matches crafting, as it already does for [slabs](C-002-Slabs).

### Fuel
Walls do not burn, before or after.

## Balance audit
After this idea the owner asked for an audit of C-001 to C-008. Four auditors and a skeptic per issue checked for any work block giving far more than another, and for loops in items, fuel, compost and emeralds. None multiplies anything. The crafting table and the stonecutter give the same per block for stairs' sources, slabs and walls. The one gap is the base game's own copper (4 cut copper per block on the stonecutter, 1 by crafting). The only gain left is sticks not made from planks, in fences and fence gates.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): the new Stone, Smooth Stone, Polished Stone and Stone Tile walls follow this recipe, and a Stone Brick wall cuts into 2 Stone Brick items. The [Chisel](C-009-The-Chisel) changes walls along with their block.

## Testing
An automated game test checks all 32 crafting and 57 stonecutter recipes against the base game's data. The owner playtested 9 checks, all as intended.

See also: [Changes at a glance](Changes-at-a-Glance).
