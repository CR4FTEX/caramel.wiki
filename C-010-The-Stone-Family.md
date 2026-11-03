# C-010: The Stone family, the first consistent block set

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Blocks and Items, Recipes, Crafting and Smithing, Work Blocks, Tools |
| **Source** | Caramel's own idea |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

C-010 is the first part of the owner's **Block Sets** idea: every family of blocks gets a consistent set, recipes that pay off and recycle back, and streamlined names. It covers the pure stone blocks, **Stone first**, and adds **22 new blocks** and a new Stone Brick item, renames **9** blocks, reworks the crafting chain from Stone to Stone Tiles, and extends the [Chisel](C-009-The-Chisel) to every piece of a set. Later families follow, one at a time.

## The Stone set

| Block | Stairs | Slab | Wall | Button | Pressure plate | Notes |
|---|---|---|---|---|---|---|
| **Stone** | yes | yes | **new** | yes | yes | |
| **Cobbled Stone** (was Cobblestone) | yes | yes | yes | **new** | **new** | |
| **Cobbled Mossy Stone** (was Mossy Cobblestone) | yes | yes | yes | **new** | **new** | |
| **Smooth Stone** | **new** | yes | **new** | **new** | **new** | new texture |
| **Polished Stone** (**new**, in the old Smooth Stone look) | **new** | **new** | **new** | **new** | **new** | |
| **Stone Bricks** | yes | yes | yes | | | |
| **Mossy Stone Bricks** | yes | yes | yes | | | |
| **Stone Tiles** (**new**) | **new** | **new** | **new** | | | also a **Stone Tile Fence** |
| Cracked Stone Bricks, Chiseled Stone Bricks | | | | | | existing |
| **Cracked Stone Tiles** (**new**) | | | | | | |
| **Chiseled Stone Pillar** (**new**) | | | | | | turns with how you place it, like a quartz pillar |

Also new: the **Stone Brick** item. The 22 new blocks are the set's new pieces, Polished Stone and its pieces, Stone Tiles and its pieces, Cracked Stone Tiles and the pillar.

New pieces are made as the game makes the same piece of any family: they take the hardness, blast resistance and sound of the closest game block, and C-001 to C-008's recipes (more per craft, recycling).

## Renamed blocks

Only the **English names** change. The blocks keep their ids, so nothing turns to air in a world opened without Caramel, and structures need no swap.

| Base game | Now |
|---|---|
| Cobblestone, Cobblestone Stairs, Slab and Wall | Cobbled Stone and its Stairs, Slab and Wall |
| Mossy Cobblestone, and its Stairs, Slab and Wall | Cobbled Mossy Stone and its Stairs, Slab and Wall |
| Infested Cobblestone | Infested Cobbled Stone |

That is 9 names. Other languages keep the game's names. In the creative inventory and recipe book, typing "cobblestone" now finds nothing: the search matches ids only after a colon, so use ":cobblestone" (or "minecraft:cobblestone").

## Smooth Stone and Polished Stone

Smooth Stone keeps its name and id and gets a **new texture**, used on its slab, stairs, wall, button and pressure plate. The **new Polished Stone** wears the old Smooth Stone textures, the slab's lined side and double slab included. Smooth Stone still smelts from Stone and is used by the blast furnace and the armor stand, as before.

Two effects: every Smooth Stone shows the new texture, in existing worlds too, while Caramel is installed; and since Smooth Stone's models now use Caramel's texture, a resource pack that retextures `minecraft:block/smooth_stone` changes Polished Stone instead.

## Drops

Stone and every block of its set (stairs, slab, wall, button, pressure plate) drop their **Cobbled Stone** counterpart, as Stone drops Cobblestone today. Silk Touch drops the block itself.

## Crafting

Each step is 4 blocks in a 2x2 square for 4:

| Craft | Result |
|---|---|
| 4 Stone | 4 **Polished Stone** |
| 4 Polished Stone | 4 **Stone Bricks** (replaces the old 4 Stone recipe) |
| 4 Stone Bricks | 4 **Stone Tiles** |
| 4 Stone Brick items | 1 Stone Bricks |
| 4 Stone Tiles and 2 Stone Brick items | 24 **Stone Tile Fences** |

Pieces follow the rules from earlier ideas: stairs 3 for 4, slabs 2 for 4, walls 12 per 6, 16 plates and 20 buttons per craft (Smooth Stone: 2 slabs make 16 plates, 1 block makes 20 buttons).

## The stonecutter

- Each Stone block cuts into the blocks after it in the Chisel's chain, with their slabs and walls, as the game does for deepslate: Stone cuts into Polished Stone, Stone Bricks, Chiseled Stone Bricks, the pillar and Stone Tiles; Polished Stone from Stone Bricks on; Stone Bricks into the pillar and Stone Tiles; Stone Tiles into its slab and wall.
- Cobbled Stone, Cobbled Mossy Stone and Smooth Stone cut only into their own slabs and walls. Cracked blocks stay the Chisel's alone.
- **Stone Brick items** come from the stonecutter, from Stone Bricks (4), its stairs (3), its slab (2) and its wall (2). 4 items make exactly 1 block, so nothing gains. Mossy, cracked and chiseled bricks, the pillar and the tiles give none. Unlike the base game's Brick, they do not make decorated pots.

## Smelting

Cobbled Stone and **Cobbled Mossy Stone** smelt into Stone, and Stone smelts into Smooth Stone. The rule covers **every piece**: a Cobbled Stone Pressure Plate smelts into a Stone Pressure Plate, a Stone Button into a Smooth Stone Button, and so on (15 recipes). Time and experience follow what the piece is worth, of the block's 200 ticks and 0.1 experience:

| Piece | Worth | Smelting time |
|---|---|---|
| Block | 1 | 200 ticks |
| Stairs | 3/4 | 150 ticks |
| Slab, wall | 1/2 | 100 ticks |
| Pressure plate | 1/16 | 13 ticks |
| Button | 1/20 | 10 ticks |

Smelting a block's worth of pieces costs the same as smelting the block (plates cost 8 ticks more, since 12.5 is rounded up). Only the furnace smelts them, as the base game's stone recipes have no blast furnace version.

## The Chisel on a set

The [Chisel](C-009-The-Chisel)'s stone order is now: **Smooth Stone** (way in) → **Polished Stone** → **Stone Bricks** → **Cracked Stone Bricks** → **Chiseled Stone Bricks** → **Chiseled Stone Pillar** → **Stone Tiles** → **Cracked Stone Tiles** → back to Polished Stone. Deepslate's cycle follows the same order, and the other cycles have no tiles.

- **Pieces.** Stairs, slabs, walls, buttons and pressure plates follow their block's place in the order, keep their shape, direction and waterlogging, and skip blocks that lack that piece. A Polished Stone Wall becomes a Stone Brick Wall, and Polished Stone Stairs become Stone Brick Stairs, then Stone Tile Stairs, skipping Cracked and Chiseled, which have no stairs. The same rule applies to deepslate, blackstone, tuff, sulfur, cinnabar and bamboo. A piece with no other in its line stays as it is.
- **Smooth Stone's pieces** go one way into Polished Stone's.
- **Scraping moss.** On Cobbled Mossy Stone and Mossy Stone Bricks, and all their pieces.
- **Pressed pieces.** A pressed button or a plate with something on it is not changed until it releases.
- **Buttons** change only while you sneak.

## Things to know
- **Structures.** For now the new blocks come only from crafting, the stonecutter and the Chisel. Structures use the base game's blocks; a later step adds them.
- **Cracked stone bricks** can no longer be smelted (see C-009), only chiseled.
- **Fabric tags.** The Stone Tile Fence is in the game's own fence tags but not Fabric's `c:fences`, since compatibility with other mods is not a priority yet.
- **Rain and lightning.** The four new full blocks (Polished Stone, Stone Tiles, Cracked Stone Tiles and the Chiseled Stone Pillar) stop rain, snow and lightning like the game's other full stone blocks.
- **Later families.** End Stone, Red Netherrack, fences for every Tiles set and a Chiseled Pillar for every family are later steps, with their questions.

## Art
Made by Caramel's commissioned artist: the new Smooth Stone texture, Stone Tiles, Cracked Stone Tiles, the Chiseled Stone Pillar's sides and top, and the Stone Brick item. The Stone Wall, the cobbled buttons and plates use the base game's textures, and Polished Stone's set uses the base game's Smooth Stone textures. See [Art rules](Art-Rules).

## Testing
Automated game tests check names, every new block's properties against its closest vanilla block, tags, creative tab places, drops with and without Silk Touch, every recipe and its grid, smelting, the stonecutter, models and assets, and every Chisel cycle and piece rule, step by step. The owner playtested three rounds (2026-10-25, 10-31 and 11-01) and marked it Done. Their feedback led to Smooth Stone's own button and plate, piece smelting, the Chisel on pieces and moss scraping.

See also: [Changes at a glance](Changes-at-a-Glance), [Fuel, compost, trades and smelting](Fuel-Compost-and-Trades), [Removed and replaced recipes](Removed-and-Replaced-Recipes).
