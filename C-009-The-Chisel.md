# C-009: The Chisel, the first primitive tool

| | |
|---|---|
| **Status** | Done (built, tested, playtested) |
| **Area** | Tools, Blocks and Items, Recipes, Crafting and Smithing, Work Blocks |
| **Source** | Caramel's own idea |
| **Goal** | [Optimize your workflow and craft your dreams](Vision-and-Goals) |

## Summary

The Chisel is Caramel's first new tool: an **axe and a pickaxe in one**, at half their speed, that also **strips logs** and **carves stone blocks** into their decorative versions with a right click. There are seven, from flint to netherite, all craftable in the inventory's 2x2 grid. It replaces the crafting and smelting of cracked, cut and pillar blocks, and brings bamboo mosaic back.

## The idea: primitive tools

The Chisel opens a broader idea, primitive tools: easy to craft (in the inventory), weaker than the regular tools, but each is two tools in one with extra uses. They have no wooden version; a flint tier takes the wood tier's place.

## At a glance

| Chisel | Crafted from | Durability |
|---|---|---|
| Flint | flint | 59 (the wood tier's) |
| Stone | cobblestone, blackstone or cobbled deepslate | stone |
| Copper | copper ingot | copper |
| Iron | iron ingot | iron |
| Golden | gold ingot | gold |
| Diamond | diamond | diamond |
| Netherite | Diamond Chisel, netherite ingot and netherite upgrade template at a smithing table | netherite, fire-resistant |

**Crafting:** the head material in the top cell and **any planks** below it in the 2x2 grid (the planks take the stick's place). A Chisel takes 1 head item where a pickaxe and an axe take 3 each. Each Chisel sits after its tier's hoe in the creative inventory's Tools & Utilities tab, and its recipe unlocks like that tier's pickaxe (the Flint Chisel on picking up a flint).

## As a tool

- **Mining.** It mines every block that either the axe or the pickaxe can mine, at **half** that tier's speed (twice as long), and drops what that tier's pickaxe drops. Other blocks, such as dirt, break as by hand. No Chisel breaks stone at once.
- **Enchanted.** Always twice as long: it gets half of Efficiency's bonus too. Haste speeds it up as usual. The tooltip shows "-50% Mining Efficiency".
- **Flint.** Half the wood tier's speed is a bare hand's: a Flint Chisel breaks logs as fast as a hand (about 3 seconds), and stone in about 2.25 seconds *with* the drop (7.5 by hand with none).
- **Fighting.** Half a heart of damage at every tier, like a hoe, with the hoe's attack speed plus 0.5 (flint 1.5, stone 2.5, copper 2.5, iron 3.5, golden 1.5, diamond 4.5, netherite 4.5). It does not disable shields.
- **Durability.** 1 per block mined, 2 per attack, 1 per right-click change.
- **Enchantments.** The pickaxe's set: Efficiency, Fortune, Silk Touch, Unbreaking, Mending and Curse of Vanishing. It cannot take Sharpness, Smite or Bane of Arthropods.
- **Repair.** The Flint Chisel with flint on an anvil. It is not furnace fuel.
- **Other traits.** The full amethyst cluster drop, shatters decorated pots, and piglins love the Golden Chisel.
- **Cost.** One head item for the same durability: a Chisel mines 3 times as many blocks per ingot as a pickaxe, at twice the time.

## Right click

Every right-click change costs 1 durability.

### Stripping
Logs and wood become their stripped version, like an axe. The Chisel does not scrape or unwax copper; the axe keeps that.

### Carving stone
A full stone block turns into the next block in its **cycle**, then back to the start. It only goes forward.
- [C-010](C-010-The-Stone-Family) extends this to **stairs, slabs, walls, buttons and pressure plates**, which follow their block's place in the cycle and skip blocks that lack that piece (Polished Stone Stairs become Stone Brick Stairs, then Stone Tile Stairs).
- It does not work on a **button or pressure plate that is pressed**, until it releases.
- A **button** has its own right click, so a Chisel changes one only while you **sneak**. A plain click presses it. Pressure plates change on a plain click.

### The cycles
| Family | Cycle |
|---|---|
| Stone | Smooth Stone (way in only), Polished Stone, Stone Bricks, Cracked Stone Bricks, Chiseled Stone Bricks, Chiseled Stone Pillar, Stone Tiles, Cracked Stone Tiles, then back to Polished Stone |
| Deepslate | Polished Deepslate, Deepslate Bricks, Cracked Deepslate Bricks, Chiseled Deepslate, Deepslate Tiles, Cracked Deepslate Tiles |
| Blackstone | Polished Blackstone, Polished Blackstone Bricks, Cracked Polished Blackstone Bricks, Chiseled Polished Blackstone |
| Tuff | Polished Tuff, Tuff Bricks, Chiseled Tuff Bricks, Chiseled Tuff |
| Sulfur | Polished Sulfur, Sulfur Bricks, Chiseled Sulfur |
| Cinnabar | Polished Cinnabar, Cinnabar Bricks, Chiseled Cinnabar |
| Nether Bricks | Nether Bricks, Cracked Nether Bricks, Chiseled Nether Bricks |
| Bamboo | Bamboo Planks and Bamboo Mosaic, both ways (the mosaic's stairs and slab too) |

- Smooth Stone is only a way in: nothing cycles back to it. The same goes for its pieces.
- Polished Granite, Diorite, Andesite and Basalt have no other full block, so nothing happens on them.
- **Not in a cycle:** quartz, purpur, sandstone, red sandstone, resin bricks and copper. Their cut, chiseled and pillar blocks come from the stonecutter. Copper never cycles back to a copper block, since the stonecutter turns 1 block into 4.
- Infested blocks stay out.

### Scraping moss
From [C-010](C-010-The-Stone-Family): a Chisel on Cobbled Mossy Stone or Mossy Stone Bricks, or any of their pieces, scrapes off the moss and makes the same piece without it, one way. It plays the carving sound and the moss's breaking sound together, throws the Moss Block's particles, drops nothing, and costs 1 durability.

### Cooldown, sound and particles
- **One change a second.** After any Chisel change (stone, bamboo or stripping) every Chisel waits **1 second**, shared across tiers so switching does not skip it. The hotbar shows the sweep, as for an ender pearl. Mining and attacking never wait. Holding the click keeps carving about once a second.
- **While it waits,** a click on a block it would change stops at the Chisel, so nothing is sent and the off hand is not used.
- **Main hand first.** A Chisel in the main hand changes (or waits on) a cycle block, so a block or torch in the off hand is not placed against it. With a shield in the off hand, sneak to use it, as for every right-click tool.
- **Sound.** Carving stone plays the anvil's sound at 1.5 times its pitch and half its volume, with the subtitle **"Block chiselled"**. The wood cycle and stripping play the axe's stripping sound ("Axe strips"). *The anvil sound is a placeholder until a sound is commissioned.*
- **Particles.** Every change, and the base game axe's stripping of logs and wood, throws **16** particles of the block as it was (a quarter of what breaking a full block throws), from the clicked face. Counts follow the piece's shape: 16 for a full block, 12 stairs, 8 a bottom slab or plate, 4 a wall post, 2 a button. They follow the Particles setting. The axe's scraping and wax removal keep their own particles.

## Recipes that go away

Carving replaces these recipes, 16 in all:
- the 5 smelting recipes for cracked blocks (Cracked Stone Bricks, Deepslate Bricks, Deepslate Tiles, Nether Bricks, Polished Blackstone Bricks);
- the 10 crafting recipes for cut blocks (Cut Sandstone, Cut Red Sandstone and the 8 cut coppers);
- the Quartz Pillar's crafting recipe.

Every stonecutter recipe stays. Kept: the Chiseled Bookshelf's recipe (its only source), waxing cut and chiseled copper, the slabs and stairs made from cut blocks, and Caramel's recipes that turn them back into cut blocks. **Bamboo mosaic** returns: a Chisel on Bamboo Planks makes it, so its slab and stairs can be crafted again.

Cracked blocks no longer give furnace experience (0.1 each), and a furnace can no longer make them unattended: each is one click on a placed block.

## Things to know
- **Left as in the base game:** a furnace turns the base game's iron, golden and copper tools into a nugget, and not the Chisels; the advancements "Getting an Upgrade" and "Isn't It Iron Pick" ask for a pickaxe; the torch recipe unlocks on a stone pickaxe.
- **Creative anvil.** In creative mode the base game's anvil skips the check of which enchantments fit an item, so a Sharpness book can go on a Chisel. In survival it refuses. The enchanting table and `/enchant` keep the item's rules in every mode.
- **Servers.** A server with Caramel needs Caramel on the client. A player with Caramel can still join a server without it, where Chisels have no right click and cannot be obtained.

## Art and sound
- The seven Chisel textures (16 by 16) are in the game, made by Caramel's commissioned artist.
- The carving sound is still the anvil's. A commissioned sound will replace it; the subtitle stays.

## Updated by later ideas
- [C-010](C-010-The-Stone-Family): the stone cycle's new order, Smooth Stone as a way in, pieces, moss scraping, the cooldown for buttons and plates, and the sneak rule for buttons.

## Testing
Automated game tests (a pair for the tool and its recipes, plus the pieces tests from C-010) check each tier's durability, speed and drops against every block in the game, attack, enchantments, anvil rules, the cooldown, the sound, particles, the right click on every block, every cycle all the way round, the recipes in every placement, and the removed recipes. The owner playtested three rounds and marked it Done. Their feedback produced the cooldown, the carving sound and subtitle, and the particles.

See also: [Changes at a glance](Changes-at-a-Glance), [Removed and replaced recipes](Removed-and-Replaced-Recipes).
