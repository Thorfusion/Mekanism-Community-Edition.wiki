Use the files under `config/mekanism/` for the **Minecraft version you ship**. Forge uses `B:` for a boolean, `I:` for an integer, `D:` for a decimal, and `S:` for a string. Key spelling and capitalization matter. The values below are fresh-config defaults. [[Modpack guide and release scope|Modpack-guide]]

## Biofuel and substrate

**Upcoming parity builds.** In `MekanismCE.cfg`, category `mekce`, `B:ReworkedBiofuel=true` selects the yeast-based cycle on both versions. Set it to `false` for the legacy cycle. Restart the game and dedicated server after changing modes. The published 1.7.10 `9.10.52` already has the yeast chain. The switch and the port of that chain to 1.12.2 are upcoming.

| Stage | Reworked cycle | Legacy cycle |
| --- | --- | --- |
| Crusher | Bread, baked potatoes, and poisonous potatoes give 2 Bio Fuel each. Cactus gives 1. | The same foods give 4 each. Cactus gives 2. |
| Substrate | Oxidize 1 Bio Fuel into 75 mB BioGas. Make 1 Yeast from sugar and 10 units of Fungi infusion (red or brown mushrooms). In the Pressurized Reaction Chamber, 1 Yeast + 200 mB water + 150 mB BioGas gives 1 Substrate and 50 mB Ethanol Vapor. | In the Pressurized Reaction Chamber, 2 Bio Fuel + 10 mB water + 100 mB hydrogen gives 1 Substrate and 100 mB Ethylene. |
| Bio-Generator inputs | Pipe BioGas or Ethanol Vapor into a non-front face, or supply a compatible gas container. | Feed solid Bio Fuel or supply liquid ethanol. |

For a continuous yeast supply, the Chemical Injection Chamber converts 1 Yeast and Molasse into 3 Yeast. For Ethylene in the reworked cycle, condense Ethanol Vapor in a Rotary Condensentrator, then evaporate **5 mB liquid ethanol into 1 mB Liquid Ethylene**. For scripts, BioGas is the Mekanism gas `biomass`. Ethanol Vapor is the gas `bioethanol`. Liquid ethanol uses `bioethanol` in the Forge fluid registry.

A generator can finish stored fuel after a mode change. Update its supply line as well as the recipe scripts. The 1.7.10 Crusher also accepts beetroot and its seeds when another mod registers `cropBeetroot` and `seedBeetroot`.

### Bio-Generator balance

`BioGeneration` lives in `MekanismGenerators.cfg` → `generation` on both versions. The other three settings below live in **1.7.10** `MekanismCE.cfg` → `mekce_generation` or **1.12.2** `MekanismGenerators.cfg` → `generation`.

| Forge property | Effect at the default |
| --- | --- |
| `D:BioGeneration=100.0` | Base production of 100 J/t. |
| `I:BiogasDuration=1` | One extra tick gives 2 generating ticks per mB of BioGas. |
| `I:EthanolDuration=2` | Two extra ticks give 3 generating ticks per mB of Ethanol Vapor. |
| `D:EthanolMultiplier=3.0` | Ethanol Vapor produces 300 J/t at the default base rate. |

## Immersive Deuterium

**Upcoming default on both versions.** In `MekanismCE.cfg` → `mekce`, use the following properties for separator capture.

```cfg
mekce {
    B:AccurateHeavyWater=true
    I:AccurateHeavyWaterGen=5
}
```

Install a **Filter Upgrade in the Electrolytic Separator** and process ordinary water. Each completed operation has a 1-in-5 chance to capture **1 mB heavy water** in addition to the usual outputs. Speed upgrades can complete several operations in one tick. `AccurateHeavyWaterGen` is a positive denominator. Set it to `1` for capture on every operation.

Separate **2 mB heavy water** into **2 mB deuterium and 1 mB oxygen**. Packs using a filtered Electric Pump can keep that collection route with `AccurateHeavyWater=false`. The released 1.7.10 tag defaults this setting to `false`, and existing explicit values are retained. Apply the change on restart.

## Wind dimensions

The whitelist defaults to enabled with only dimension `0` (the Overworld). This is established 1.7.10 behavior and an upcoming default on 1.12.2. A permitted Wind Generator still needs sky access.

To allow the Overworld and a pack dimension with ID `7`, edit the matching block in the generated file.

**1.7.10 · `MekanismCE.cfg`**

```cfg
mekce_generation {
    B:EnableWindmillWhitelist=true
    S:Winddimensionids <
        0
        7
    >
}
```

**1.12.2 · `MekanismGenerators.cfg`**

```cfg
generation {
    B:EnableWindmillWhitelist=true
    I:Winddimensionids <
        0
        7
    >
}
```

Set `EnableWindmillWhitelist=false` to lift the whitelist restriction. On 1.12.2, entries in `generation` → `WindGenerationDimBlacklist` always deny generation. Its default list is empty. When upgrading a pack that already uses the blacklist, review both lists.

## Water-cooled fusion

| Minecraft | File and category | CE steam multiplier |
| --- | --- | --- |
| 1.7.10 | `MekanismCE.cfg` → `mekce_generation` | `D:FusionReactorSteamTransferEfficiency=0.0025` |
| 1.12.2, upcoming | `MekanismGenerators.cfg` → `generation` | `D:FusionReactorSteamTransferEfficiency=0.0025` |

The published 1.12.2 `9.12.17` uses `0.1`. Set the new property to `0.1` to keep that balance, or `0` to disable fusion steam production. At a given available heat, the default coefficient is one-fortieth of the former 1.12.2 coefficient. Actual output also depends on coolant and steam storage. Recheck turbine sizing and power quests when adopting it.

## Ore processing and compatibility recipes

These switches live in `MekanismCE.cfg` → `mekce` on both versions and default to `true`. CE reads Forge ore-dictionary entries when it builds its machine recipes. A pack can opt out of an integration independently.

| Switch | Recipe affected |
| --- | --- |
| `EnablePoorOresCompat` | The Purification Chamber turns a supported poor iron, gold, copper, tin, or lead ore into **one matching clump**. The 1.7.10 release and the upcoming 1.12.2 build accept both `orePoor…` and `rawPoor…` entries where matching ingredients exist. |
| `EnableQuartzCompat` | Adds enrichment recipes for compatible quartz dust and quartz ore. |
| `EnableDiamondCompat` | Lets registered `gemDiamond` items contribute to diamond infusion and compressed diamond production. |
| `EnableSiliconCompat` | With a supported silicon integration active, a Basic Control Circuit uses a registered silicon item and 10 Redstone infusion. Check this recipe if a pack expects the osmium route. |

The 1.7.10 release accepts `raw<Metal>` alongside `ore<Metal>` for supported processing chains. The parity update brings the corresponding raw-ore inputs to 1.12.2. This is how Terralization-style raw ore inputs enter the machines. There is no master `TerralizationCompat` switch for those inputs.

## Other settings that affect packs

- **Cardboard Boxes.** `MekanismCE.cfg` → `mekce` → `EnableSingleUseCardboxes=true` consumes the box when unpacking a block. Set it to `false` for reusable boxes. The spelling `Cardboxes` is part of the key. This option comes to 1.12.2 in the parity update.
- **IndustrialCraft 2.** `IC2SinkTier=4` and `IC2SourceTier=4` in the same category set the tiers used to accept and supply EU. Review these when balancing a pack's IC2 power grid. These CE options also come to 1.12.2 in the parity update.
- **Digital Miner.** The existing maximum radius defaults to `32` on both versions. On 1.7.10, edit `MekanismCE.cfg` → `mekce` → `DigitalMinerMaxRadius`. On 1.12.2, edit `Mekanism.cfg` → `general` → `digitalMinerMaxRadius`.
- **Large 1.7.10 cable networks.** `MekanismCE.cfg` → `mekce` → `disableUniversalCableServerVisualUpdates=true` reduces server work for cable visuals. Power transfer continues and clients render cables as full.
- **1.7.10 Biomes O’ Plenty progression.** `MekanismCE.cfg` → `mekce` → `EnableBoPProgression=true` switches the Atomic Alloy recipe from obsidian infusion to ender infusion when Biomes O’ Plenty is installed.
- **1.12.2 factory sorting.** `MekanismCE.cfg` → `mekce` → `EnableNewSortAlgorithm=true` selects the CE factory sorting algorithm. If a pack depends on older sorting behavior, set this to `false` and check an existing factory after restarting the world.
