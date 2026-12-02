# Rustic Fantasy — Fish Only

An unofficial FishOnMC replacement resource pack with 128px fish textures for normal play and an experimental 512px edition for high-detail testing. It replaces fish artwork only; rods, reels, bait, armor, menus, and other items remain with the packs that provide them.

![Normal textures for 23 Nile River catches in the experimental 512px edition](previews/nile-2026-09-05-512.png)

The preview sheet uses the actual fish texture files from the pack. It is not an in-game screenshot.

## Download and install

The current release is the prerelease [3.1.0 Nile preview](https://github.com/finalpantasy/fishonmc-rustic-fantasy-128/releases/tag/v3.1.0-nile-preview). It provides a 128px ZIP, recommended for play, and a much larger experimental 512px ZIP. Enable only one resolution at a time.

1. Download one edition from the release.
2. Put its ZIP in the selected Minecraft instance's resourcepacks folder.
3. Enable Rustic Fantasy — Fish Only in Minecraft's Resource Packs screen.
4. For single-player testing, place it above locally installed FishOnMC packs.
5. Reload resources or restart Minecraft.

Replace older ZIPs with the edition you want to use. The pack follows FishOnMC's normal item-model routing and replaces matching fish textures; other paths continue to resolve from FishOnMC's server pack or other enabled packs.

## FishOnMC multiplayer

Minecraft pins the server pack above local packs. To put only this fish pack above the server pack, use ServerPackOverlay 1.0 with Fabric and Minecraft 1.21.11. The current pack includes its marker for that mod.

Do not use broad server-pack-priority tools with this setup. They can put unrelated local packs over FishOnMC's HUD and other server-provided assets. See [RIGHTS.md](RIGHTS.md) for the exact compatibility and provenance notes.

## Contents, rights, and credits

The pack includes 3,701 fish textures for 370 identifiers across ten variant folders, plus two small model-route repairs for missing Fabled Common Remora and Meanmouth Bass paths in the compatible official-pack snapshot.

The artwork is licensed under the terms in [LICENSE.md](LICENSE.md). Compatibility, artwork provenance, and trademark notes are in [RIGHTS.md](RIGHTS.md). FishOnMC, Minecraft, Mojang, Microsoft, and their respective content remain the property of their owners. This unofficial pack does not include official server packs or their original texture files.

The maintainer directed the style, selected and corrected generated art, and tested the textures in Minecraft. Image-generation and coding tools assisted with artwork production and validation.
