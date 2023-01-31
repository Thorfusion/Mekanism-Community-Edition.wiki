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
```cfg
B:EnableDiamondCompat=true
```

### EnablePoorOresCompat
```cfg
B:EnablePoorOresCompat=true
```

### EnableQuartzCompat
```cfg
B:EnableQuartzCompat=true
```

### EnableSiliconCompat
```cfg
B:EnableSiliconCompat=true
```

### enableBoPProgression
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
```cfg
B:OreDictOsmium=true
```

### OreDictPlatinum
```cfg
B:OreDictPlatinum=false
```

### UpdateNotificationsv2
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