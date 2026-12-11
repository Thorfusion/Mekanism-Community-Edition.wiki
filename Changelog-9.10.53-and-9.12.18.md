These are the **upcoming** Mekanism Community Edition builds for Minecraft 1.7.10 and 1.12.2. Each section starts from the previous published tag. For the longer history of the fork, see [[What Mekanism Community Edition adds|What-Mekanism-Community-Edition-adds]].

## Minecraft 1.7.10 · 9.10.53

Changes since **9.10.52**. Core, Generators, Tools, Ultimate, Nuclear, MekaSuit and DefenseTech are set to **beta**. [Source comparison](https://github.com/Thorfusion/Mekanism-Community-Edition/compare/9.10.52...928ad3bd6a)

### Machines, resources and automation

- The existing yeast-based biofuel cycle stays on by default. Pack authors can now select the legacy Bio Fuel, substrate and generator recipes with `ReworkedBiofuel=false`. The Crusher also accepts baked and poisonous potatoes, cactus, and registered beetroot crops and seeds. [#270](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/270)
- Immersive Deuterium defaults on for new configs. A Filter Upgrade in the Electrolytic Separator collects heavy water during normal electrolysis. An existing `AccurateHeavyWater=false` keeps the filtered Electric Pump route.
- The Logistical Sorter gains a Single Item mode. Formulaic Assemblicator Stock Control reserves input slots for the encoded recipe, including repeated ingredients. Dynamic Tank casings and valves expose contents and capacity to connected computers.
- Added bronze nugget crafting and `chestWood` recipe support. The Atomic Disassembler now uses the player's normal Forge harvesting path for adjacent vein-mined blocks, including drops and experience.
- Basic Control Circuits accept ProjectRed's plain silicon even when its ore-dictionary entry is missing. Packs without a silicon input retain the configured metal recipe. [#174](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/174)

### Equipment, interfaces and storage

- MekaSuit requires Core and Ultimate. Tools can be omitted. Adding Generators enables the helmet's Solar Recharging Unit and the leggings' Geothermal Generator Unit.
- MekaSuit Boots support both levels of Frost Walker when Et Futurum Requiem provides the enchantment. Fixed dedicated-server failures in inhalation purification and Meka-Tool vein mining, and fixed Boost when ForgeMultipart shares the binding.
- The Back button on Ultimate and Nuclear machine settings returns to the originating machine. Fission reactor status text also displays correctly.
- Fixed missing cable updates after a chunk reload. Newly saved mixed-tier cables, pipes and tubes retain their stored contents when the network reforms. Filled buckets now appear immediately when draining a Fluid Tank or Dynamic Tank. [#264](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/264) · [#156](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/156)

### DefenseTech

- Added an Ultimate launch platform, control panel and support frame for Antimatter and Red Matter missiles. The platform occupies a 2 × 6 footprint and needs six blocks of clearance. Old missiles can be removed from lower-tier pads and loaded into an Ultimate launcher.
- Fixed launcher connection status, alignment of docked missiles and exhaust direction. EMP effects drain charged Mekanism equipment, bomb carts retain their payload when saved, and the Cruise Launcher has a survival recipe.
- With Nuclear installed, radioactive blasts can leave detectable fallout. Hazmat gear and MekaSuit Radiation Shielding protect against it. Selected DefenseTech recipes now use Nuclear components when available and have Core-only alternatives.
- The existing `config/DefenseTech.cfg` moves to `config/mekanism/DefenseTech.cfg`. Sulfur generation respects `Generate Sulfur Ore`. The client setting `Use Legacy Models` lets resource packs supply textures for the original models.

## Minecraft 1.12.2 · 9.12.18

Changes since **9.12.17**. Core, Generators and Tools are set to **stable**. Ultimate, Nuclear and MekaSuit are set to **beta**. [Source comparison](https://github.com/Thorfusion/Mekanism-Community-Edition/compare/9.12.17...db81035d4c)

- Ported the 1.7.10 yeast-based biofuel cycle and made it the default. A Bio-Generator can finish its existing fuel, then run on BioGas or Ethanol Vapor. Set `ReworkedBiofuel=false` to keep feeding solid Bio Fuel or liquid ethanol and retain the legacy substrate recipe. [#270](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/270)
- Ported Immersive Deuterium. A filtered Electrolytic Separator can collect heavy water during electrolysis. Set `AccurateHeavyWater=false` to keep using filtered Electric Pumps.
- Added a Wind Generator dimension whitelist, initially the Overworld, single-use Cardboard Boxes, and configurable IC2 source and sink tiers. Added ore-dictionary raw metals to processing and raw poor ores to the Purification Chamber.
- Water-cooled fusion reactors use a configurable steam transfer multiplier. The default is `0.0025`. Set `FusionReactorSteamTransferEfficiency=0.1` to retain the previous output.
- Dynamic Tank computers can query capacity with `getCapacityInMillibuckets()`. Existing scripts can still use `getCapacity()` for structure volume in blocks.
- Fixed Formulaic Assemblicator Stock Control for repeated or interchangeable ingredients, Meka-Tool area and vein mining when the remaining charge exactly covers the operation, and compatibility with older configuration packets.
- Fixed cable updates after chunk reload and mixed-tier transmitter storage on new saves. Energy Cube ports now follow world lighting, the core renders correctly behind solid faces, and The One Probe shows cable throughput alongside stored energy. [#264](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/264)
- Fixed Basic Control Circuits with ProjectRed's plain silicon wafer and restored the osmium fallback when no silicon input is available. [#174](https://github.com/Thorfusion/Mekanism-Community-Edition/issues/174)

## Upgrading a pack

- **Both versions.** On the old release, empty heavily filled mixed-tier pressurized tubes into a Gas Tank before the final save. In an isolated Basic/Advanced test network containing 3,327 hydrogen, the first reload restored 2,752 on 1.7.10 and 2,749 on 1.12.2. Reopening on the old releases reproduced both losses. Networks freshly filled on the candidates kept all 3,327 through restart. Water and all energy actually present in the old files were preserved. The old 1.12.2 release rounded down fractional cable energy when saving.
- **1.7.10.** An old DefenseTech configuration retained all 49 settings after moving, including disabled sulfur generation. Both old missile types were recoverable and remained ready in Ultimate launchers after saving and restarting.
- **1.12.2.** In both biofuel modes a generator retained 200 fuel units, 160,000 J and three queued hopper items through restart. Under the reworked default, the three solid items stayed in the hopper and a tank of Ethanol Vapor supplied new fuel. With `B:ReworkedBiofuel=false` in `config/mekanism/MekanismCE.cfg`, the old hopper fed all three items and took the fuel buffer from 200 to 800.

For the exact Forge keys, module dependencies and pack defaults, see [[Energy and resource configuration|Energy-and-resource-configuration]] and the [[modpack guide|Modpack-guide]].
