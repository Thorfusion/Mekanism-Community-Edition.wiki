This list only shows the configuration added in the community edition, and this is an incomplete list.

# Mekanism

## client

### DoMultiblockSparkle
```cfg
B:DoMultiblockSparkle=true
```
### MultiblockSparkleIntesity
```cfg
I:MultiblockSparkleIntesity=6
```

## General

### DigitalMinerMaxRadius

This allows to change the maxium range for the digital miner
```cfg
# Select range from 1 to 64, we do not recommend going over 32
I:DigitalMinerMaxRadius=32
```

### EnableDiamondCompat
Allows oredict'ed diamonds to be used in the enrichment chamber, like synthetic diamonds.
```cfg
B:EnableDiamondCompat=true
```

### EnablePoorOresCompat
Allows poor ores from railcraft to be used in the purification chamber and gives one clump ie one ingot.
```cfg
B:EnablePoorOresCompat=true
```

### EnableQuartzCompat
Allows quartz dust to be enriched into quartz
Also allows quartz ore to be enriched into quartz dust
```cfg
B:EnableQuartzCompat=true
```

### EnableSiliconCompat
When a mod that adds silicon (galacticraft, enderio and projectred) is detected, recipe for control circuit is changed from using iron to silicon in the metalurgic infuser
```cfg
B:EnableSiliconCompat=true
```

### enableBoPProgression
when true and biome's o plenty is installed atomic alloy is made by using ender instead of obsidian
```cfg
B:enableBoPProgression=true
```

### EnableSingleUseCardboxes
This allows to force single use on cardboxes or not
```cfg
B:EnableSingleUseCardboxes=true
```

### IC2SinkTier
Sets the tier for mekanism machines to use when using industrialcraft energy
```cfg
# Tier level for machines, we recommend setting it to tier 2 for ic2 classic
I:IC2SinkTier=4
```

### IC2SourceTier
Sets the tier for mekanism generators to use when using industrialcraft energy
```cfg
# Tier level for generators, we recommend setting it to tier 2 for ic2 classic
I:IC2SourceTier=4
```

### OreDictOsmium
Adds the oredict (osmium) to osmium
```cfg
B:OreDictOsmium=true
```

### OreDictPlatinum
Adds the oredict (platinum) to osmium
```cfg
B:OreDictPlatinum=false
```

### UpdateNotificationsv2
Thorfusion update notification server
```cfg
B:UpdateNotificationsv2=false
```

### MethaneBurnTime
```cfg
I:MethaneBurnTime=
```

# MekanismGenerators

## generation

### BiogasDuration
```cfg
D:BioGeneration=
```

### EthanolDuration
```cfg
I:EthanolDuration=
```

### EthanolMultiplier
```cfg
D:EthanolMultiplier=
```

### EnableWindmillWhitelist
This enables or disables the dimension whitelist for windmills
```cfg
B:EnableWindmillWhitelist=true
```

### winddimensionids
If you want to whitelist the dimension 0, -14, -20 and 34 you can do

```cfg
    # List of dimension id to be whitelisted [default: [0]]
    S:winddimensionids <
        0
        -14
        -20
        34
     >
```

# MekanismRecipes
This allows the option to disable certain recipes in mekanism

# MEK:CE config file system change
In MEK:CE 9.10.18, the config file system was changed, see below where configs moved.
    + config/mekanism/BoxBlacklist.txt has been renamed into config/mekanism/MekanismCardboardBoxBlacklist.txt
    + config/Mekanism.cfg has been split up into four config files that will now be under the mekanism folder
        + Catogory recipes and generationrecipes has been moved to config/mekanism/MekanismRecipes.cfg
        + Catogory generation has been moved to config/mekanism/MekanismGenerators.cfg
        + Catogory tools has been moved to config/mekanism/MekanismTools.cfg
        + The remaning catogories has been moved to config/mekanism/Mekanism.cfg