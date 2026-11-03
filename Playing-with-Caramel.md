# Playing with Caramel

## Requirements

- Minecraft: Java Edition **26.3**
- Fabric Loader **0.19.5** or newer
- Fabric API
- Java 25

## Getting the mod

Caramel is in early development and has no release yet. To try it, build the jar yourself (see [Building and testing](Building-and-Testing)), or download the `caramel-jar` artifact from a successful run of the **build** workflow under the repository's Actions tab. The artifact is a `.zip` with two jars: put `caramel-0.1.0+26.3.jar` (not the one ending in `-sources.jar`) in your `mods` folder, next to Fabric API.

## What you will notice first

- Recipes that give far more per craft, and stairs, slabs and walls that recycle back into blocks: see [Changes at a glance](Changes-at-a-Glance).
- The [Chisel](C-009-The-Chisel), a new tool, and a bigger stone family ([C-010](C-010-The-Stone-Family)).
- Renamed blocks: Cobblestone is **Cobbled Stone**, Mossy Cobblestone is **Cobbled Mossy Stone**.

## Existing worlds

- Caramel keeps every block id, so a world made with Caramel still opens without it: only the names and recipes go back to the base game's. Blocks and items Caramel adds (the Chisels, Polished Stone, Stone Tiles and so on) are unknown without the mod and will be lost.
- **Smooth Stone shows a new texture** in existing worlds, structures included, while Caramel is installed.
- Villagers keep the offers they already have, so changed trades (shepherd carpets) appear only on offers drawn after the mod is added.

## Searching in the creative inventory

The search matches ids only after a colon. Typing "cobblestone" finds nothing now that the block is named Cobbled Stone: type "Cobbled", or ":cobblestone" or "minecraft:cobblestone" to match the id.

## Servers

- A server with Caramel needs Caramel on the client too, since Caramel registers items and blocks.
- A player with Caramel can still join a server without it. The recipes and values on this wiki then do not apply, and the Chisels cannot be obtained.

## Resource packs

A resource pack that retextures `minecraft:block/smooth_stone` changes Polished Stone instead, since Smooth Stone's models now use Caramel's texture. Textures Caramel does not replace are the base game's, so packs work as usual.

## Missing textures and sounds

Caramel does not ship art it does not have yet. Anything without a texture shows the game's purple-and-black checkerboard. At the moment every block and item has its texture. The Chisel's stone carving sound is borrowed from the anvil until a sound is commissioned.

## Other mods

Compatibility with other mods is not a priority yet. Caramel changes only the base game's content: for example, another mod's stairs keep their own recipes and fuel values.

## Reporting problems

Open a bug report in the repository's [issues](https://github.com/CR4FTEX/caramel/issues). Ideas and art are welcome there too.
