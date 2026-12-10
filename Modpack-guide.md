Mekanism Community Edition supports Forge packs on **Minecraft 1.7.10** and **1.12.2**. Core provides processing, factories, storage, and transport. CE also backports machines and equipment, expands ore-dictionary support, and fixes server performance problems and item duplication bugs.

**Version scope.** The published `9.10.52` (1.7.10) and `9.12.17` (1.12.2) tags predate the upcoming parity changes. The development builds can report those same CE version numbers. Check the source or changelog of the jar you distribute before relying on an upcoming setting. [1.7.10 tagged source](https://github.com/Thorfusion/Mekanism-Community-Edition/tree/9.10.52) · [1.12.2 tagged source](https://github.com/Thorfusion/Mekanism-Community-Edition/tree/9.12.17)

## What CE changes for a pack

- **Progression.** Ultimate lets an Elite Factory grow from seven processing slots to nine, Nuclear adds a route from fission waste to advanced materials, and MekaSuit turns those materials into equipment upgrades. Check the crafting and tier-installer routes before gating an upgrade in quests.
- **Resources and power.** CE adds ore-dictionary processing for more modded inputs and a fermentation route for biofuel. These can change the first available source of clumps, substrate, or Ethylene in a pack. [[Energy and resource configuration|Energy-and-resource-configuration]]
- **Servers.** CE includes fixes for duplication bugs involving Personal Chests and Chemical Washers, and reduces tick work in factories and cable networks. On 1.7.10 it also includes rendering compatibility for Angelica and both classic and GTNH CodeChicken libraries.

## Choose the modules

Install **one** matching set for the pack's Minecraft version. Use the combined `ALL` jar, or install Core and individual add-ons. Put the same CE module set and versions on the server and clients. On 1.7.10, include ForgeMultipart and its matching CodeChicken libraries. Individual modules are available through CurseForge and Modrinth. GitHub Releases also carries the combined jar. [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/mekanism-ce/files/all) · [Modrinth versions](https://modrinth.com/mod/mekanism-community-edition/versions) · [GitHub Releases](https://github.com/Thorfusion/Mekanism-Community-Edition/releases) · [[Maven downloads|API]]

| Add-on | What it brings to a pack | Required CE modules |
| --- | --- | --- |
| Generators | Power generation, turbines, and fusion reactors | Core |
| Tools | Material-based armor and tools | Core |
| Ultimate | Nine-slot Ultimate Factories, pigment processing, Dimensional Stabilizer, and nutritional paste | Core |
| Nuclear | Fission reactors, radioactive waste processing, and antimatter production | Core, Generators, Ultimate |
| MekaSuit | Modular armor, the Meka-Tool, and a Modification Station | Core and Ultimate on 1.12.2 and upcoming 1.7.10 builds. The published 1.7.10 `9.10.52` tag also requires Generators and Tools. |
| DefenseTech | Adds its own equipment and gameplay options on **1.7.10 only** | Core |

### Loading the suit and crafting its upgrades

A pack can load MekaSuit and still lack ingredients for particular upgrades. Check these before writing quests or hiding another mod's recipes.

| Upgrade | Survival dependency |
| --- | --- |
| Radiation Shielding | A lead block registered as `blockLead`. |
| Jetpack and Charge Distribution | Polonium pellets (`pelletPolonium`). |
| Gravitational Modulating | Antimatter pellets (`pelletAntimatter`). |
| Elytra | Both pellet types. On 1.7.10 it also needs Et Futurum Requiem with Elytra support enabled. |
| Dosimeter and Geiger | Nuclear supplies the radiation system and enables the recipes. |
| Solar Recharging and Geothermal Generator | Generators supplies these upgrades for the helmet and leggings. |
| Frost Walker | Uses vanilla Frost Walker on 1.12.2. Upcoming 1.7.10 builds enable the same recipe when Et Futurum Requiem has `B:frostWalker=true` in `config/etfuturum/enchantspotions.cfg`. Install one or two units in MekaSuit Boots for Frost Walker I or II. CE uses the enchantment ID chosen in that file. |

Packs installing Et Futurum Requiem 2.6.2 also need UniMixins with its GTNH Mixins module enabled. [Et Futurum Requiem dependency notes](https://github.com/Roadhog360/Et-Futurum-Requiem/releases/tag/2.6.1)

Et Futurum Requiem 2.6.2 checks for movement on both the X and Z axes before forming another patch of ice. Walking exactly north, south, east, or west can leave a gap with either MekaSuit Boots or ordinary enchanted boots. [Et Futurum Requiem 2.6.2 implementation](https://github.com/Roadhog360/Et-Futurum-Requiem/blob/2.6.2/src/main/java/ganymedes01/etfuturum/ModEnchantments.java#L35-L65)

Nuclear supplies lead and the two pellet types. Other mods or pack scripts can supply the matching ore-dictionary ingredients. With just Core, Ultimate, and MekaSuit in the upcoming builds, **23 of 31** registered upgrades were craftable on 1.7.10 and **24 of 31** on 1.12.2. With Generators and Nuclear added, the counts rose to **31 of 33** and **33 of 33**. With Generators and Nuclear on upcoming 1.7.10 builds, enabling either Elytra or Frost Walker in Et Futurum brings the count to **32 of 33**. Enabling both makes all **33 of 33** upgrades craftable.

## Upgrading an existing pack

| Pack or world | What to check in the upcoming builds |
| --- | --- |
| A 1.12.2 pack using Bio Fuel items, liquid ethanol, or the direct substrate recipe | Set `ReworkedBiofuel=false` to keep the legacy chain. The new default uses yeast and gases. Check generator inputs and substrate quests together. |
| A pack using filtered Electric Pumps | Set `AccurateHeavyWater=false` to keep the pump route. New configs default to heavy-water capture in the Electrolytic Separator. A saved `false` in a 1.7.10 config remains effective. |
| A 1.12.2 pack with wind farms outside the Overworld | Add each permitted dimension to `Winddimensionids` or turn off the new whitelist. The existing blacklist still applies. |
| A 1.12.2 pack balanced around water-cooled fusion | Set `FusionReactorSteamTransferEfficiency=0.1` to retain the previous output. The incoming default is `0.0025`. |
| A pack supplying its own lead, uranium, or fluorite | Use Nuclear's three world-generation toggles. For example, disable only Nuclear's lead ore if a different mod should generate the pack's lead. |

Generate a fresh config with the exact module set, then compare it with the pack's existing files. Keep the version-specific key names and Forge list types when copying settings. Check the resulting recipes in NEI on 1.7.10 or JEI on 1.12.2. [[Energy and resource configuration|Energy-and-resource-configuration]] · [[Module configuration|Module-configuration]]

For a 1.7.10 dedicated server distributing the Meka-Tool or the Inhalation Purification Unit, the upcoming build also fixes crashes while vein mining ore or filtering poison. It restores the default Left Ctrl Boost binding when ForgeMultipart shares that key.

## Automation and computer scripts

- **Logistical Sorter.** Single Item sends one item per operation, including when the item filter has a batch size configured.
- **Formulaic Assemblicator.** With an encoded formula installed, Stock Control reserves two automated input slots for each occurrence of an ingredient. A recipe using three planks can therefore reserve six supply slots for matching planks. Single Item and Stock Control are per-machine settings and default off. Both come to 1.7.10 in the parity update.
- **Dynamic Tank.** The upcoming builds expose `getAmount()`, `getLiquidType()`, `getCapacity()`, and `getCapacityInMillibuckets()` through a casing or valve. Existing 1.12.2 scripts can keep using `getCapacity()` for structure volume in blocks. For a formed 3 × 3 × 3 tank it returns `27`. The millibucket query returns `1728000` for that empty or fluid-filled tank, or `432000000` when it holds an Ultimate chemical. An unformed tank reports zero capacity.
