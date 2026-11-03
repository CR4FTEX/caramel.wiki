# C-001: Cheaper stairs, and stairs back into blocks

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing, Work Blocks |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Stairs cost less. **3** blocks make **4** stairs instead of 6, in a recipe that fits the inventory's 2x2 grid. A new recipe turns **4 stairs back into the 3 blocks** they cost, so crafting too many wastes nothing. The stonecutter no longer makes stairs: crafting is now the only way.

## At a glance

| | Base game | With Caramel |
|---|---|---|
| Craft stairs | 6 blocks in a staircase make 4 | **3 blocks** in a 2x2 L make 4 |
| Recycle stairs | not possible | 4 stairs in a 2x2 square make **3 blocks** |
| Stonecutter | 1 block makes 1 stairs | **removed** |
| Wooden stairs as fuel | 300 ticks | **225** ticks |
| Wool stairs as fuel | 100 ticks | **75** ticks |

## What changes

### Crafting
- Every stairs of every block family (97 in Minecraft 26.3, wool stairs in all 16 colours included) is crafted from 3 of its base block and gives 4.
- The L shape works in all 4 rotations, in the inventory's 2x2 grid or the crafting table's 3x3 grid.
- The old 3x3 staircase (6 blocks) gives nothing any more.

### Recycling
- 4 stairs of the same kind in a 2x2 square give back **3** of the family's base block, the same 3 they cost.
- Four families accept more than one block, and keep doing so:
  - quartz stairs: quartz block, chiseled quartz block, quartz pillar (recycling gives a quartz block)
  - purpur stairs: purpur block, purpur pillar (recycling gives a purpur block)
  - sandstone and red sandstone stairs: plain, chiseled and cut (recycling gives plain sandstone or red sandstone)

### The stonecutter
All 103 stonecutter recipes that make stairs are removed, copper stairs included. Crafting gives 4 stairs for 3 blocks, which made the stonecutter's 1 block for 1 stairs the worse deal. (Removing a recipe also removes its recipe book unlock, which the game requires.)

### Recipe book
One button per stairs: the 48 stairs that had no recipe group in the base game now use their own id as the group, so both L shapes show as one entry.

### Fuel
Wooden and wool stairs burn as long as a plank or a wool block, so crafting 4 from 3 would have added a third more fuel. They now burn 3/4 as long (225 and 75 ticks), so crafting stairs never adds fuel. Blast furnaces and smokers halve those. Only the base game's stairs are changed; another mod's stairs keep their own recipes and fuel.

## Left alone
- Recipes that dye wool stairs (16) and wax copper stairs with honeycomb (4).
- Nothing in the base game used 3 of one item in an L, or 4 stairs in a square, so no recipe clashes.

## No duplication
Crafting and recycling trade 3 blocks for 4 stairs both ways. A balance audit of C-001 to C-008 found no route that multiplies blocks.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): the new Smooth Stone, Polished Stone and Stone Tile stairs follow this recipe. Stairs can be smelted (a stair counts as 3/4 of a block) and the [Chisel](C-009-The-Chisel) changes stairs along with their block.

## Testing
An automated game test checks all 97 stairs against the base game's own data (every rotation and placement, recycling, mixed stairs, the stonecutter, recipe groups and fuel). The owner playtested 12 checks with no issues.

See also: [Changes at a glance](Changes-at-a-Glance), [Fuel, compost and trades](Fuel-Compost-and-Trades), [Removed and replaced recipes](Removed-and-Replaced-Recipes).
