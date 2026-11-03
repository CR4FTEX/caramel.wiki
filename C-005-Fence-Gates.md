# C-005: More fence gates per craft

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Every crafted fence gate gives **4** instead of 1. The recipe keeps its shape (2 rows of stick, plank, stick).

## At a glance

| | Base game | With Caramel |
|---|---|---|
| 13 wooden fence gates | 1 | **4** |
| Fence gate as fuel | 300 ticks | 300 ticks (unchanged) |

## What changes

### Crafting
- The 13 wooden fence gates (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, poplar, bamboo, crimson, warped) give 4 per craft. Nether bricks have no fence gate.
- Each recipe keeps the base game's group, category and recipe book unlock.

### Fuel
Unchanged. 4 fence gates take 2 planks and 4 sticks, which cost exactly 4 planks' worth of wood, so each gate already burns as long as a plank (300 ticks). Crafting them adds no fuel.

## Things to know
- A fence gate puts the sticks on the outside and the fence puts them in the middle, so the two recipes never clash.
- Sticks that do not come from planks gain a little fuel in a craft, as with [fences](C-004-Fences).

## Testing
An automated game test checks all 13 recipes against the base game's data. The owner playtested 7 checks, all as intended.

See also: [Changes at a glance](Changes-at-a-Glance), [Fuel, compost and trades](Fuel-Compost-and-Trades).
