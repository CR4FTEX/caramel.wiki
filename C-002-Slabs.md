# C-002: Cheaper slabs, and slabs back into blocks

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Recipes, Crafting and Smithing |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

Slabs cost less: **2** blocks in a row make **4** slabs, instead of 3 blocks making 6. The recipe fits the inventory's 2x2 grid. **2 stacked slabs** turn back into **1 block**. To make room for this, the recipes that used the same shapes (pressure plates, carpets, chiseled blocks) were removed or replaced.

## At a glance

| | Base game | With Caramel |
|---|---|---|
| Craft slabs | 3 blocks in a row make 6 | **2 blocks** in a row make 4 |
| Recycle slabs | not possible | 2 stacked slabs make **1 block** |
| 2 stacked slabs | chiseled block (20 recipes), purpur pillar, bamboo mosaic | recycle into the base block |
| Fuel | slabs burn as before | unchanged |

## What changes

### Crafting
- Every slab of every block family (100 recipes in Minecraft 26.3, wool slabs in all 16 colours included) uses 2 of its base block in a row and gives 4. Each block still gives 2 slabs, so nothing can be duplicated and fuel does not change.
- Four families accept more than one block, and keep doing so: quartz slab (quartz block, chiseled quartz block, quartz pillar), purpur slab (purpur block, purpur pillar), and sandstone and red sandstone slabs (plain and chiseled).

### Recycling
2 identical slabs stacked in the crafting grid make 1 of the family's base block. Where a slab family has alternatives, recycling gives the plain block.

### Recipes this takes over
The new shapes were already used by other recipes. These are replaced or removed:
- **2 blocks in a row** made 15 pressure plates and 16 carpets. All 17 pressure plate recipes (the two weighted plates included) and the 16 wool carpet recipes were removed here, and [C-003](C-003-Pressure-Plates-and-Carpets) gives them new ones. Moss and pale moss carpets were not touched.
- **2 stacked slabs** made 20 chiseled blocks (stone bricks, sandstone, red sandstone, quartz, nether bricks, polished blackstone, deepslate, tuff, tuff bricks, resin bricks, cinnabar, sulfur and the 8 chiseled coppers), the purpur pillar and bamboo mosaic. Those recipes are removed so slabs can recycle. The stonecutter still makes every chiseled block and the purpur pillar, and the waxed chiseled coppers still come from honeycomb.
- **Bamboo mosaic** lost its only recipe, so it, its slab and its stairs could not be made until the [Chisel](C-009-The-Chisel) (C-009) brought them back.

The full list is on [Removed and replaced recipes](Removed-and-Replaced-Recipes).

## Left alone
The stonecutter's 108 slab recipes stay (it also gives 2 slabs per block).

## Things to know
- Between C-002 and C-003, no pressure plate could be crafted. Only a few exist in the world (village, ancient city, desert pyramid and ruined portal chests), and detector rails need one.

## Updated by later ideas
- [C-003](C-003-Pressure-Plates-and-Carpets) gives pressure plates and carpets new recipes from slabs, which also makes detector rails craftable again.
- [C-008](C-008-Walls): the stonecutter gives walls at the same 2-per-block rate that slabs have.
- [C-009](C-009-The-Chisel): bamboo mosaic returns through the Chisel.
- [C-010](C-010-The-Stone-Family): the new stone slabs follow this recipe and are smelted and chiseled with their block.

## Testing
An automated game test checks all 100 slabs against the base game's data. The owner playtested 12 checks, all as intended.

See also: [Changes at a glance](Changes-at-a-Glance), [Removed and replaced recipes](Removed-and-Replaced-Recipes).
