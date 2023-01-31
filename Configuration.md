# Mekanism

## General

### DigitalMinerMaxRadius

This allows to change the maxium range for the digital miner
```cfg
# Select range from 1 to 64, we do not recommend going over 32
I:DigitalMinerMaxRadius=32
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

# MekanismGenerators

## generation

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