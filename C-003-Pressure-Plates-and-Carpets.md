# C-003: Pressure plates and carpets from slabs

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

[C-002](C-002-Slabs) removed the pressure plate and carpet recipes. C-003 gives them new ones: **2 slabs** side by side make **16** pressure plates or **16** carpets. The recipe fits the inventory's 2x2 grid, and shepherds now sell carpets 20 at a time.

## At a glance

| Item | Base game | With Caramel |
|---|---|---|
| 13 wooden pressure plates, stone, polished blackstone | 2 blocks make 1 | **2 slabs** of the family make **16** |
| Light weighted pressure plate | 2 gold ingots make 1 | 2 gold ingots make **16** |
| Heavy weighted pressure plate | 2 iron ingots make 1 | 2 iron ingots make **16** |
| 16 wool carpets | 2 wool make 3 | **2 wool slabs** of the colour make **16** |
| Moss carpet, pale moss carpet | 2 blocks make 3 | 2 blocks make **32** |
| Shepherd carpet trades (16) | 1 emerald for 4 | 1 emerald for **20** |
| Wooden pressure plate as fuel | 300 ticks | **18** ticks |
| Wool carpet as fuel | 67 ticks | **6** ticks |
| Moss carpet in a composter | 30% | **4%** |

## What changes

### Crafting
- 15 families have a pressure plate and a slab: the 13 wooden ones, stone and polished blackstone. Two of that family's slabs side by side make 16 plates.
- The 16 wool colours: 2 wool slabs of a colour side by side make 16 carpets of that colour.
- Moss and pale moss have no slabs, so their carpets keep a 2-block recipe and now give 32 (the same 16 per block as the others).
- The two weighted plates keep their gold or iron ingot recipe and give 16.
- Each recipe keeps its base-game recipe id, group and recipe book unlock. The recipe book shows a plate or carpet once you have held the base-game ingredient (planks, stone, wool, the ingot, the moss block), not the slab.
- Detector rails, which need a stone pressure plate, can be crafted from new materials again.

### Shepherds
Each of the 16 carpet trades at shepherd level 2 gives **20 carpets for 1 emerald** instead of 4, keeping the rest of vanilla's trade (16 uses, 5 experience). A shepherd draws 2 of its 37 level-2 trades, as before. A villager keeps the offers it already has, so only trades drawn after the change give 20.

### Fuel
Crafting 16 from one plank or wool would have turned small amounts of material into a lot of fuel, so the items burn much less: a wooden pressure plate **18 ticks** (1/16 of a plank, rounded down) and a wool carpet **6 ticks**. Crimson and warped plates do not burn, as before. Blast furnaces and smokers halve both. This applies to the item however you got it, so a village plate burns 18 ticks too.

### Compost
At 32 carpets from 2 blocks, one moss block would otherwise compost for about 4.8 layers instead of 0.65. Moss and pale moss carpets now add a layer with a **4%** chance, 1/16 of the block's 65% rounded down. The first item into an empty composter still always adds one layer.

## Things to know
- **Dyeing.** Dyeing a carpet stays 1 for 1, so dyeing the wool first is 16 times better. The owner plans to address dyeing wool and items in a future idea.
- Carpets, which dampen vibrations for sculk sensors, now cost 1/16 of a wool, and light weighted plates, which distract piglins, 1/8 of a gold ingot.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): every new stone family that has a plate follows this recipe. Smooth Stone Pressure Plate: 2 Smooth Stone Slabs make 16.

## Testing
An automated game test checks all 35 recipes (grids, moss carpets, groups, unlocks, mixed slabs, the detector rail, fuel, compost and the shepherd trades). The owner playtested 12 checks, all as intended, and confirmed in game that shepherds sell 20 carpets.

See also: [Fuel, compost and trades](Fuel-Compost-and-Trades), [Changes at a glance](Changes-at-a-Glance).
