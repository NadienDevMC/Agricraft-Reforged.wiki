# AgriCraft Reforged player wiki

Welcome to the English player guide for **AgriCraft Reforged 1.0.0**, Minecraft **1.21.1**. Find a mod, plan its farm, compare gene bonuses and check the exact support limits for your loader.

Install the AgriCraft build for your loader, its required dependencies, and the source mod for each crop you want to grow. A compatibility pack supplies crop definitions; it does not install the other mod. The supported release uses Minecraft 1.21.1 and Java 21. Starfield Pastoral requires the NeoForge build and the exact supported Starfield version.

## Two kinds of farm

**Converted crops** use AgriCraft crop blocks. This includes the six [built-in crop packs](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Crop-Packs-and-Seed-Conversion). Their original seeds become AgriCraft seeds, their harvest returns the source mod's items, and AgriCraft controls growth, weeds and soil requirements.

**Native Starfield crops** keep Starfield's blocks, seed items, calendar, water, seasons and quality. AgriCraft adds a genome and tools to that planting. Read [Starfield Pastoral](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Starfield-Pastoral) before building this kind of farm: its Gain and Growth rules differ from converted crops.

## Your first converted crop

1. Obtain a supported seed in the source mod's usual way. Install that mod's matching loader version and leave automatic compatibility packs enabled.
2. Place an empty seed analyzer. Sneak-right-click it with the source seed to convert one seed, then analyze the resulting AgriCraft seed. The analyzer interface also accepts supported seeds.
3. Prepare suitable soil and light. Place **single** crop sticks and plant the AgriCraft seed. Use the journal or [JEI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/JEI) / [EMI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/EMI) to check requirements.
4. Let it mature and harvest without breaking the crop. The species determines which stage it returns to. Croptopia resets to stage 0; most other compatible packs reset to stage 4.
5. Keep two mature parents beside empty **double** crop sticks to breed. Inspect offspring and retain the traits you need.

The magnifying glass reveals both alleles. A trowel moves a planting with its genome; a rake removes ordinary weeds. The analyzer and journal help you compare varieties before expanding the farm.

## Everyday tools and items

**Plant clipper.** Clip a mature flower or other plant with clipping products to collect them without harvesting; the crop goes back to its first growth stage after each clip. The clipper works from either hand: a clipper in the offhand clips the plant, while seeds, fertilizer or a rake in the main hand still take priority. A plant with nothing to clip says "There is nothing worth clipping here." and keeps its growth, and an immature plant says it needs to mature first. The Gain stat raises the chance that a clip yields something; see [Genes and Balance](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Genes-and-Balance).

**Seed bag.** A seed bag holds up to 64 AgriCraft seeds by default. In your inventory, right-click seeds onto the bag (or the bag onto seeds) to store them, and right-click an empty slot with the bag to take one stack out. Right-click soil or crop sticks with the bag in your main hand to plant its first seed. Sneak and scroll with the bag in your main hand to change which seed comes first: by overall genetic quality or by the highest value of one stat. The choice is shown in the action bar. Identical seeds share one entry. The bag keeps its contents and sorter reliably.

**Feeding animals.** An AgriCraft seed counts as its vanilla seed for animals: AgriCraft wheat, beetroot, melon, pumpkin and torchflower seeds breed chickens and tame parrots, and other animals that eat or follow seeds (sniffers, pigs, rabbits, foxes, pandas, turtles, camels, striders, hoglins) accept the matching AgriCraft seeds.

**Composting.** AgriCraft seeds go into a composter, by hand or by hopper. Each seed fills a layer with the chance set by `core.seed_compost_value` (default `0.3`; `0` disables composting).

**Recipes.** The recipes for the clipper, both hand rakes, hollow irrigation channels, magnifying glass, seed analyzer, sprinkler and trowel were revised. Hollow channels craft three at a time, and the magnifying glass and trowel fit the 2×2 inventory grid. Look the current recipes up in [JEI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/JEI) or [EMI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/EMI).

## Choose an improvement

Use [Genes and Balance](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Genes-and-Balance) to plan for higher yield, faster growth, wider soil tolerance or more reliable breeding. Good soil still matters; high Growth cannot make an unsuitable location fertile. For a large farm, add [irrigation](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Soil-Irrigation-and-Greenhouses) and select a compatible harvesting machine from the [module index](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Compatibility-Overview).

Some decorative plants have no convertible seed item. Obtain them through the documented mutation recipes instead. Different species do not automatically cross into a third species: a matching recipe must exist.

## Start here

- [Compatibility Overview](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Compatibility-Overview): every compatibility module and its platform/status
- [Genes and Balance](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Genes-and-Balance): ordinary crop genetics, harvest trials, growth and weeds
- [Soil Irrigation and Greenhouses](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Soil-Irrigation-and-Greenhouses): conditions, water supply and enclosures
- [Crops in Water, Lava and Other Fluids](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Fluid-Crops): submerged crop sticks and fluids from other mods
- [Configuration and Troubleshooting](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Configuration-and-Troubleshooting): defaults and practical diagnosis

## Find your crop mod

| Crop system | Gameplay guide | Searchable reference |
|---|---|---|
| Biomes O' Plenty | [Flowers, mushrooms and breeding](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Biomes-O-Plenty) | [11-species catalog](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Biomes-O-Plenty-Catalog) |
| Croptopia | [Food farms and full-cycle growth](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Croptopia) | [58-species catalog](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Croptopia-Catalog) |
| Farmer's Delight | [Vegetables, rice and rich soil](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Farmers-Delight) | [4-species catalog](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Farmers-Delight-Catalog) |
| Immersive Engineering | [Hemp fiber production](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Immersive-Engineering) | [Hemp reference](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Immersive-Engineering-Catalog) |
| Mystical Agriculture | [Resources, tiers and cloning limits](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Mystical-Agriculture) | [136 packaged definitions](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Mystical-Agriculture-Catalog) |
| Pam's HarvestCraft 2 Crops | [Soil variety and mutation paths](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Pams-HarvestCraft-2-Crops) | [97-species catalog](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Pams-HarvestCraft-2-Crops-Catalog) |
| Starfield Pastoral | [Native daily farming and heredity](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Starfield-Pastoral) | [50 native seed types](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Starfield-Crop-Catalog) |

The six conversion packs are included in both AgriCraft builds; each still requires an appropriate source-mod build. **Native Starfield is NeoForge-only and requires 0.6.3fix1.** Its daily Growth and Gain rules differ from converted crops.

## Automate and inspect

Use [Create](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Create), [Industrial Foregoing Plant Gatherer](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Industrial-Foregoing) or [PneumaticCraft drones](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/PneumaticCraft) for documented NeoForge harvesting routes. Their articles explain readiness, output collection and the native Starfield boundaries.

For information, use [JEI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/JEI) / [EMI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/EMI) for ordinary crop planning and [Jade](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Jade), [WTHIT](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/WTHIT) or [The One Probe](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/The-One-Probe) for their supported live inspection views. [Resourceful Config](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Resourceful-Config) and [Mod Menu](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Mod-Menu) explain settings access.

## Check a feature before depending on it

The current [Serene Seasons](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Serene-Seasons) and [Fabric Seasons](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Fabric-Seasons) adapters do not enforce the external crop calendars. [Botania](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/Botania) has no dedicated shipped crop pack and [REI](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/REI) has no dedicated crop plugin in this release. Their status pages explain what is actually available.

Read [About These Guides](https://github.com/NadienDevMC/AgriCraft-Reforged/wiki/About-These-Guides) for sources and verification scope. Server datapacks and settings can change default balances.

## Basis of this guide

Defaults refer to AgriCraft Reforged **1.0.0**, Minecraft **1.21.1**. Modpacks can override data and settings. [Core settings](https://github.com/NadienDevMC/AgriCraft-Reforged/blob/1.21.1/common/src/main/java/com/agricraft/agricraft/api/config/CoreConfig.java) · [Breeding rules](https://github.com/NadienDevMC/AgriCraft-Reforged/blob/1.21.1/common/src/main/java/com/agricraft/agricraft/api/genetic/AgriCrossBreedEngine.java).

[Download the latest release](https://github.com/NadienDevMC/AgriCraft-Reforged/releases/latest) · [Changelog](https://github.com/NadienDevMC/AgriCraft-Reforged/blob/1.21.1/CHANGELOG.md) · [Repository documentation](https://github.com/NadienDevMC/AgriCraft-Reforged/tree/1.21.1/docs) · [Report an issue](https://github.com/NadienDevMC/AgriCraft-Reforged/issues)
