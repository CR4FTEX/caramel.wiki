# Contributing

Help with both code and art is welcome. The full guide is [CONTRIBUTING.md](https://github.com/CR4FTEX/caramel/blob/main/CONTRIBUTING.md); this page is the short version.

## Where can I help?

| You are | Start here |
|---|---|
| A player with feedback or a bug | Open a **Bug report** issue. Include what you did and the Caramel and Minecraft versions. |
| Someone with an idea | Open an **Idea / feature** issue. It is a suggestion until the owner takes it on. See "How ideas work" below, and the [rough ideas already on the owner's mind](Quick-Pitches-and-Broad-Ideas). |
| An artist (textures, models, sounds) | Read the [Art rules](Art-Rules) and the [art guide](https://github.com/CR4FTEX/caramel/blob/main/docs/TEXTURES.md). You need no git, Java or IDE: submit through an **Art / texture** issue or the GitHub website. Art the game still needs is listed on the Art rules page. |
| A coder | Pick up an idea whose status is **Planned**, comment on its issue first, then follow "Sending changes" below. See [Building and testing](Building-and-Testing). |
| A tester | The owner playtests every feature before it is Done. Testing a build and reporting what you find is welcome. |

## How ideas work

The owner (CR4FTEX) pitches ideas one at a time, or takes on an idea a contributor suggested. Every idea is logged in [`docs/DESIGN.md`](https://github.com/CR4FTEX/caramel/blob/main/docs/DESIGN.md) with a status before any code is written:

| Status | Meaning |
|---|---|
| Pitched | Recorded, not yet agreed on for implementation |
| Planned | Design questions answered, ready to build |
| In progress | Being implemented |
| Done | Implemented, builds, and playtested by the owner |
| Dropped | Not going ahead, with the reason |

Only the owner marks an idea Done, after playtesting it. Open design questions go to the owner and the answers are recorded in the idea's entry. The core rule is to not steer too far from the game's core identity and gameplay loop. Vanilla first: scope changes to the base game's content.

## Sending changes

1. Fork the repository, and branch off `main` (`feature/...`, `fix/...`, `art/...`).
2. Run `./gradlew build` before you push. It runs the game tests.
3. Open a pull request into `main` and fill in the template. The **build** workflow must pass.
4. The owner reviews, playtests and merges.

## Code rules in short

- Java package `io.github.cr4ftex.caramel`; tabs for indentation.
- Generate JSON (recipes, models, loot tables, tags, translations) with datagen providers; never hand-edit `src/main/generated/`.
- Prefer Fabric API events and registries and data-driven JSON over mixins. A mixin is a last resort.
- Common code never references client classes.
- Read the expected values for tests from the base game's data pack, never from Caramel's own output.

## Licenses

Code is MIT. Art is CC BY-NC-SA 4.0. You keep your copyright and license your contribution under the same terms by submitting it. See [Art rules](Art-Rules).
