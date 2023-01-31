# Mekanism

## General

### I:DigitalMinerMaxRadius=64

This allows to change the maxium range for the digital miner
```cfg
# Select range from 1 to 64, we do not recommend going over 32
I:DigitalMinerMaxRadius=32
```

# MekanismGenerators

## generation

### B:EnableWindmillWhitelist=true
This enables or disables the dimension whitelist for windmills
```cfg
B:EnableWindmillWhitelist=true
```

### S:winddimensionids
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