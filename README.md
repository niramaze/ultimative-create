# Ultimative Create

**Create Aeronautics, Loconautics and (almost) every compatible Create addon on Modrinth – in one pack.**

Minecraft 1.21.1 · NeoForge 21.1.268 · 1165 mods (1.17 GB download)

## What is inside?
- **Create** 6.0.10, **Create Aeronautics** + **Sable** physics, **Create: Loconautics**
- Steam 'n' Rails, The Factory Must Grow, Create Big Cannons, Create Propulsion: Simulated, Copycats+, Create: Connected, Railways Navigator and well over a thousand more addons for machines, trains, airships, decoration, food, logistics and compatibility.
- **Performance mods:** ModernFix, FerriteCore, Ksyxis, Structure Layout Optimizer, ImmediatelyFast, Entity Culling, Cull Leaves, ModelFix, Dynamic FPS, BadOptimizations, Clumps, AI Improvements, Async Locator and Packet Fixer. Sodium/Embeddium cannot be used because Sable does not support them.

## How the mod list was made
Modrinth was searched automatically for NeoForge 1.21.1 projects that build on Create, Sable or Aeronautics (some may have been missed). The metadata of each mod was then checked for required versions, optional versions and declared incompatibilities, and the pack was test-started as a dedicated server. Mods were left out if they:
- are for another Minecraft/Create version or are Forge-only,
- are duplicates/forks of a mod that is already included,
- only add compatibility for big non-Create mods (e.g. Mekanism, TerraFirmaCraft, Twilight Forest),
- break normal gameplay (e.g. disable all Create machines, remove collisions), are VR-only, or were made for one specific other modpack,
- are incompatible with Sable (e.g. Sodium – Sable does not work with it),
- crashed the test server or conflicted with a more popular addon (same code patched twice, same save data, etc.). Where possible, another version of the mod was tried first.

Valkyrien Skies and its addons are **not** included – this pack uses Sable physics instead.

## Requirements
- **Plenty of RAM:** the dedicated test server needed 11 GB, so plan for about 11–12 GB allocated to the game and a strong PC.
- Start time: on a weak test laptop (no graphics card, 15 GB RAM) the dedicated server needed about 10–15 minutes until it was ready; on a gaming PC (Ryzen 5 9600X, 30 GB RAM) it took about 5 minutes.
- Recommended settings for smooth play: render distance 8–10 chunks, particles "Decreased", 10–12 GB RAM allocated.
- **Dedicated servers:** set `max-tick-time=-1` in `server.properties`. Right after start, the server builds all creative tabs in one go, which can take longer than the 60-second watchdog limit on slower hardware. Singleplayer is not affected.
- Tested as a dedicated server (starts, creates a world and keeps running). The client side was checked via mod metadata only – FPS were not measured, please report problems.

## Credits
The copyright of each mod stays with its author, and each mod keeps its own license. All mods are downloaded directly from Modrinth – nothing is re-uploaded. Please support the original mod creators!

Pack assembled by **niramaze** – https://modrinth.com/user/niramaze

**Download:** [Modrinth](https://modrinth.com/modpack/ultimative-create) or the `.mrpack` file under [Releases](https://github.com/niramaze/ultimative-create/releases). Full mod list: [Modliste.md](Modliste.md).

## License
The pack itself (selection, configuration, description) is licensed under **CC BY 4.0**: you may use, change and build on it, **as long as you credit "niramaze" with a link to https://modrinth.com/user/niramaze**. The included mods keep their own licenses.
