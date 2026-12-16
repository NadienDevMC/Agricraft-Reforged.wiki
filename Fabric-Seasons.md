# Fabric Seasons: current integration status

**The Fabric Seasons adapter in AgriCraft (through 1.0.0) is an unrestricted placeholder.** Its initializer is called on Fabric, but it reports `ANY`; it does not read the external calendar to enforce the authored crop season tags.

## Planning a farm

Do not assume a converted crop with a summer tag becomes unusable in winter through this adapter. Use its actual AgriCraft soil, light and weed requirements to plan production. Fabric Seasons may independently affect its own supported blocks; this page makes no blanket claim about every native plant in the modpack.

The current module adds no seasonal yield multiplier, custom calendar or documented seasonal mutation bonus. The AgriCraft greenhouse season-bypass setting does not become a new Fabric Seasons progression unlock just because these tags exist.

## Other calendars

[Serene Seasons](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Serene-Seasons) has a similar inactive/unrestricted AgriCraft integration on NeoForge. [Starfield Pastoral](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Starfield-Pastoral) uses a separate native seasonal system and is NeoForge-only; this Fabric placeholder does not provide that native support.

If a server supplies its own season provider, datapacks or scripts, use its server-specific rules rather than treating the release defaults as universal. See [Crop Packs and Seed Conversion](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Crop-Packs-and-Seed-Conversion) and [Configuration and Troubleshooting](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Configuration-and-Troubleshooting).

## Basis of this guide

Defaults refer to AgriCraft Reforged **1.0.0**, Minecraft **1.21.1**. Modpacks can override data and settings. [Fabric season adapter](https://github.com/NadienDevMC/AgriCraft-Reforged/blob/1.21.1/fabric/src/main/java/com/agricraft/agricraft/common/plugin/FabricSeasonPlugin.java).
