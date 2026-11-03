# Art rules

The full guide is [docs/TEXTURES.md](https://github.com/CR4FTEX/caramel/blob/main/docs/TEXTURES.md). The short version:

- **No AI-generated art, ever, placeholders included.** Caramel never generates or ships AI-generated assets: textures, models, animations, sounds and icons.
- **All art must be original.** Never copy, rip or trace textures, models, sounds, fonts or logos from Minecraft, its spin-offs (Dungeons, Legends, Earth, Story Mode), or any other game or mod. Recreating a concept in new, original art is fine; looking at the original to understand the concept is fine; reusing its pixels, geometry, letters or audio is not.
- **Where art comes from.** Every custom asset is made by one of Caramel's artists (the owner and contributors), commissioned from a third-party artist, or bought from a third-party artist. Bought or commissioned art ships only when its license, or the artist's written agreement, lets it ship under CC BY-NC-SA 4.0 like all other Caramel art. Many marketplace licenses do not allow that, so check before buying.
- **License.** Art (textures, models, animations, sounds, the icon and their editable source files, kept in `art-source/`) is CC BY-NC-SA 4.0. You keep your copyright. Entity model and animation code lives in its own package, `io.github.cr4ftex.caramel.client.model`, and is covered by the art license, not MIT.
- **Missing art.** Until art exists, the game's missing-texture checkerboard stands in. Nobody but a person makes placeholder art.
- **Style.** Vanilla style by default (16x16 pixels for items and blocks), drawn with your own pixels.
- **Not official.** Caramel is a fan project. It does not use Mojang's logo, fonts or textures, and uses "Minecraft" only as a descriptor.

## Submitting art

Through a pull request, or without git through a GitHub issue (attach one `.zip` with all files, including editable sources) or the GitHub website. The step-by-step instructions are in the art guide.

## Who made the art so far

- The Chisel textures (7), and the Stone family's textures (Smooth Stone, Stone Tiles, Cracked Stone Tiles, the Chiseled Stone Pillar) and Stone Brick item, were commissioned by the owner from a third-party artist and are released under the art license. The artist, **Lorenzo N.** ([l_n_dr on Fiverr](https://www.fiverr.com/l_n_dr)), has agreed to the credit and to the release under CC BY-NC-SA 4.0, and is also credited in the repository's README.

## Art and sound the current features still need

- **The Chisel's stone carving sound.** It plays the anvil's sound, pitched up and quieter, as a placeholder. The owner will commission a fitting sound. A commissioned sound ships only when its license, or the artist's written agreement, allows CC BY-NC-SA 4.0. Files go in `src/main/resources/assets/caramel/sounds/`.
- **The mod icon** (`assets/caramel/icon.png`). The mod list shows the default icon for now.
- A project banner or logo, which must be original. It cannot imitate Minecraft's logo.

Adding a texture or sound needs no code change when it uses the existing file name.
