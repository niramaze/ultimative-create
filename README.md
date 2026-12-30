# Ultimative Create

**Create Aeronautics, Loconautics and (almost) every compatible Create addon on Modrinth – in one pack.**

Minecraft 1.21.1 · NeoForge 21.1.268 · 1133 mods (1.16 GB download)

## What is inside?
- **Create** 6.0.10, **Create Aeronautics** + **Sable** physics, **Create: Loconautics**
- Steam 'n' Rails, The Factory Must Grow, Create Big Cannons, Create Propulsion: Simulated, Copycats+, Create: Connected, Railways Navigator and well over a thousand more addons for machines, trains, airships, decoration, food, logistics and compatibility.
- **JourneyMap** as minimap and world map.
- **Performance mods:** ModernFix, FerriteCore, Ksyxis, Structure Layout Optimizer, ImmediatelyFast, Entity Culling, Cull Leaves, ModelFix, Dynamic FPS, BadOptimizations, Clumps, AI Improvements, Async Locator and Packet Fixer. Sodium/Embeddium cannot be used because Sable does not support them.

## How the mod list was made
Modrinth was searched automatically for NeoForge 1.21.1 projects that build on Create, Sable or Aeronautics (some may have been missed). The metadata of each mod was then checked for required versions, optional versions and declared incompatibilities, the code of the mods was compared automatically for missing or changed functions, and the pack was started and run both as a client and as a dedicated server. Mods were left out if they:
- are for another Minecraft/Create version or are Forge-only,
- are duplicates/forks of a mod that is already included,
- only add compatibility for big non-Create mods (e.g. Mekanism, TerraFirmaCraft, Twilight Forest),
- break normal gameplay (e.g. disable all Create machines, remove collisions), are VR-only, or were made for one specific other modpack,
- are incompatible with Sable (e.g. Sodium – Sable does not work with it),
- crashed the test client or server, or conflicted with a more popular addon (same code patched twice, same save data, etc.). Where possible, another version of the mod was tried first.

Valkyrien Skies and its addons are **not** included – this pack uses Sable physics instead.

## Requirements
- **RAM:** allocate about 12 GB to the game (tested with 12 GB); 32 GB in the PC are recommended. A dedicated server used about 8 GB in a short test without players.
- **Start time** on the test PC (Ryzen 5 9600X, RTX 5060, 30 GB RAM): about 4 minutes until you are in the world, dedicated server about 2.5 minutes. Slower PCs need considerably longer.
- **FPS** on the same PC (1920x1080, render distance 8): about 100-180 FPS after the first two minutes. Standing still in a new world, no large contraptions. In the first minute or two after joining, the game stutters while the world and the rail network are being prepared.
- Recommended settings: render distance 8-10 chunks, particles "Decreased".
- **Dedicated servers:** set `max-tick-time=-1` in `server.properties`. Right after start, the server builds all creative tabs in one go, which can take longer than the 60-second watchdog limit on slower hardware.

## Changed settings
The pack changes three config files, everything else uses the defaults of the mods:
- `fml.toml`: fixes the load order of two mods (otherwise the game sometimes fails to start).
- `tracksta-common.toml`: the converter for old Create Train Utilities blocks is off, because it can block the game for a long time. Only turn it on for old worlds that need it.
- `create-track-map.json`: the built-in web server of Create Track Map (port 3876) is off. Set `enable` to `true` if you want to see your trains in the browser.

## Known limits
- EMI and JEI do not match perfectly; some recipe pages may be incomplete.
- With more than 1100 mods, not every feature could be tried out. Please report problems on GitHub: https://github.com/niramaze/ultimative-create/issues
- Make a backup before you update an existing world from 1.0.0. Blocks and items of removed mods disappear.

## Credits
The copyright of each mod stays with its author, and each mod keeps its own license. All mods are downloaded directly from Modrinth – nothing is re-uploaded. Please support the original mod creators!

Pack assembled by **niramaze** – https://modrinth.com/user/niramaze

**Download:** `.mrpack` file under [Releases](https://github.com/niramaze/ultimative-create/releases). Full mod list: [Modliste.md](Modliste.md). Import the file in the Modrinth App or Prism Launcher.

## License
The pack itself (selection, configuration, description) is licensed under **CC BY 4.0**: you may use, change and build on it, **as long as you credit "niramaze" with a link to https://modrinth.com/user/niramaze**. The included mods keep their own licenses.
