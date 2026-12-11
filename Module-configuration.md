Use this reference to balance progression, decide which mod owns each ore, and set server chunk-loading policy. These are selected pack-facing settings. [[Modpack guide and module dependencies|Modpack-guide]] · [[Biofuel, heavy water, wind, and fusion settings|Energy-and-resource-configuration]]

## Find the active file

Run the pack once with the intended modules installed to generate its Forge configuration. Distribute the edited files with the pack and server. The Mods menu also exposes configuration screens for Ultimate, Nuclear, and MekaSuit.

| File on a fresh install | What to edit |
| --- | --- |
| `config/mekanism/Mekanism.cfg` | Core generation, machine settings, and usage. On 1.12.2, the `machines` category controls which machine types are enabled. |
| `config/mekanism/MekanismCE.cfg` | CE progression, compatibility, and version-specific settings. |
| `config/mekanism/MekanismGenerators.cfg` | Generator balance. Some 1.7.10 CE generator settings live in `MekanismCE.cfg` instead. |
| `config/mekanism/MekanismRecipes.cfg` | **1.7.10.** `recipes` and `generationrecipes` control individual crafting recipes. |
| `config/mekanism/MekanismTools.cfg` | Tools module settings. |
| `config/mekanism/MekanismUltimate.cfg` | Ultimate Factories, the Dimensional Stabilizer, and nutritional paste. |
| `config/mekanism/MekanismNuclear.cfg` | Nuclear ore generation, fission, radiation, and SPS processing. |
| `config/mekanism/MekanismMekaSuit.cfg` | Tool and armor balance, upgrade behavior, and the Modification Station. |
| `config/DefenseTech.cfg` on 9.10.52, `config/mekanism/DefenseTech.cfg` in upcoming 9.10.53 | **1.7.10 only.** DefenseTech ore generation, chunk loading, effects and client rendering. |

On **1.12.2**, Nuclear and MekaSuit keep using an existing legacy top-level module config if the corresponding file under `config/mekanism/` is absent. Check which file the pack already uses before generating or distributing a second copy.

## Ultimate

### Ultimate Factory progression

An Ultimate Factory has nine parallel processing slots. Crafting the factory and upgrading an Elite Factory with an Ultimate Tier Installer are **separate routes**. If a pack gates the tier behind a quest, check both.

In `MekanismUltimate.cfg`, the two versions use different category and property names. Each cell below is `category.key`.

| What to tune | 1.7.10 | 1.12.2 | Default |
| --- | --- | --- | --- |
| Enable Ultimate Factories | `machines.UltimateFactoryEnabled` | `ultimate.FactoryEnabled` | `true` |
| Allow Elite → Ultimate Tier Installer upgrades | `machines.AllowTierInstallerUpgrade` | `ultimate.AllowTierInstallerUpgrade` | `true` |
| Enable factory crafting recipes | `recipes.EnableUltimateFactoryRecipes` | `ultimate.EnableFactoryRecipes` | `true` |
| Base energy usage multiplier | `usage.UltimateFactoryUsageMultiplier` | `ultimate.FactoryUsageMultiplier` | `1.0` |
| Energy storage in ticks of work per process | `usage.UltimateFactoryEnergyStorageTicks` | `ultimate.FactoryEnergyStorageTicks` | `400` |

### Chunk loading and nutrition

- `machines.AllowDimensionalStabilizerChunkloading=true` permits Dimensional Stabilizers to keep selected chunks loaded. Use `false` for a server-wide ban on **this machine's** chunk loading, including machines already placed. On 1.12.2, Core must also allow chunk loading in `Mekanism.cfg` → `general.AllowChunkloading` (default `true`). `recipes.EnableDimensionalStabilizerRecipe=true` separately controls crafting.
- `usage.DimensionalStabilizerEnergyPerChunk=5000.0` sets the base energy cost in J/t per chunk.
- `nutrition.NutritionalLiquifierEnabled=true` and `nutrition.NutritionalPasteMBPerFood=50` control the machine and the paste yield per food point. This affects progression for the MekaSuit's Nutritional Injection Unit.

## Nuclear

### Choose the ore generator

In `MekanismNuclear.cfg` → `worldgen`, all three ores generate by default. The height column is the **exclusive upper bound for a vein's starting Y**. World-generation changes apply to newly generated terrain.

| Ore | Enable key | Attempts per chunk | Maximum vein size | Starting Y below |
| --- | --- | ---: | ---: | ---: |
| Lead | `EnableLead=true` | `LeadPerChunk=8` | `LeadVeinSize=8` | `LeadMaxHeight=48` |
| Uranium | `EnableUranium=true` | `UraniumPerChunk=8` | `UraniumVeinSize=8` | `UraniumMaxHeight=60` |
| Fluorite | `EnableFluorite=true` | `FluoritePerChunk=6` | `FluoriteVeinSize=12` | `FluoriteMaxHeight=32` |

For a pack that already generates lead, set `B:EnableLead=false` in the `worldgen` category and keep the other two ores if needed. Ore-dictionary inputs can still come from the chosen lead provider. On 1.7.10, `MekanismCE.cfg` → `mekce.EnableOreGen` controls normal **Core** ore generation separately. Core retrogeneration also has its own setting, `Mekanism.cfg` → `general.EnableWorldRegeneration`, which defaults to `false`.

### Fission, radioactive waste, and antimatter

These properties are in `MekanismNuclear.cfg` on both versions. `MeltdownsEnabled` controls reactor failure and `radiation.Enabled` controls the radiation system. For a pack that wants radiation and waste management while preventing reactor explosions, set `fission_reactor.MeltdownsEnabled=false` and leave radiation enabled. An overheated, critically damaged reactor can still be forced offline.

| Category | Key and default | What it changes |
| --- | --- | --- |
| `fission_reactor` | `DefaultBurnRate=0.1`, `BurnPerAssembly=1` | Initial fissile fuel burn rate and the maximum mB/t of burn rate contributed by each assembly. |
| `fission_reactor` | `MeltdownsEnabled=true`, `MeltdownChance=0.001` | Allows meltdowns. The roll requires at least 100% damage and a temperature of at least 1,200 K. At 100% damage the default chance is 0.1% per tick and rises with excess damage. |
| `radiation` | `Enabled=true` | Enables environmental radiation and exposure. |
| `radiation` | `WasteBarrelCapacity=512000`, `WasteBarrelProcessTicks=20`, `WasteBarrelDecayAmount=1` | A barrel holds 512,000 mB. Eligible contents decay by 1 mB per 20 ticks. Set the decay amount to `0` to stop decay. |
| `sps` | `InputPerAntimatter=1000`, `EnergyPerInput=1000000` | The Supercritical Phase Shifter uses 1,000 mB polonium per mB of antimatter and 1,000,000 J per mB of polonium processed. |

## MekaSuit

In `MekanismMekaSuit.cfg`, the `meka_tool` and `mekasuit` categories each have a `baseEnergyCapacity` default of `16000000` J. The `modification_station` starts with `energyCapacity=40000` J and `energyPerTick=400` J/t. Forge stores these large integer properties using the `S:` prefix. Keep the type emitted in the file.

For limits on the **Meka-Tool**, use `meka_tool.extendedMining=true`, `meka_tool.veinMiningMaxBlocks=128`, and `meka_tool.maxTeleportReach=100`. Extended mining is an option on the Vein Mining Unit. The cap controls the number of blocks searched per initial block type. The teleport limit is in blocks. The Atomic Disassembler and Digital Miner have their own behavior.

The optional Generators upgrades use the same defaults under different names.

| Upgrade setting | 1.7.10 · `MekanismMekaSuit.cfg` | 1.12.2 · `MekanismGenerators.cfg` | Default |
| --- | --- | --- | ---: |
| Helmet solar recharging rate | `generators.solarRechargingRate` | `mekasuit.SolarRechargingRate` | `500.0` |
| Leggings geothermal charging rate | `generators.geothermalChargingRate` | `mekasuit.GeothermalChargingRate` | `10.0` |
| Geothermal heat damage reduction ratio | `generators.heatDamageReductionRatio` | `mekasuit.HeatDamageReductionRatio` | `0.8` |

## DefenseTech on 1.7.10

Upcoming 9.10.53 moves an existing top-level `DefenseTech.cfg` into `config/mekanism/` on upgrade. In the dedicated-server rehearsal, all 49 old settings were preserved, including disabled sulfur generation.

Under `general`, `Allow Chunk Loading` defaults to `true` and is independent of the Ultimate Dimensional Stabilizer. `Generate Sulfur Ore` also defaults to `true`. Set it to `false` when another mod supplies sulfur. `Pollutive Nuclear` controls contamination effects, including fallout when Nuclear is installed. The `explosives` category contains the individual content toggles. In 9.10.53, resource packs for the original models can enable the client setting `Use Legacy Models` and restart the client. [[DefenseTech release changes|Changelog-9.10.53-and-9.12.18]]
