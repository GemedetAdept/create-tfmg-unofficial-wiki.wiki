# World and Ore Generation

This page lists the ores and world features (such as oil) and their respective spawning properties according to the mod's [worldgen](https://github.com/DrMango14/Create-The_Factory_Must_Grow/tree/1.21.1/src/generated/resources/data/tfmg/worldgen) settings. Keep in mind that the size of veins differs based on overlapping vein placement as well as the lack of stone to place the ore in due to cave and aquifer generation.

## Lead Ore

0.00% chance to discard on air exposure, up to 23 blocks per vein, 5 veins per chunk. Spawns uniformly between y-level 80 and -15, inclusive.
### Configured Feature Settings
```json
    "discard_chance_on_air_exposure": 0.0,
    "size": 12,
```
### Placed Feature Settings
```json
    {
      "type": "minecraft:count",
      "count": 5
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "max_inclusive": {
          "absolute": 80
        },
        "min_inclusive": {
          "absolute": -15
        }
      }
    },
```

## Lithium Ore

0.00% chance to discard on air exposure, up to 10 blocks per vein, 3 veins per chunk. Spawns uniformly between y-level -5 and -63, inclusive.
### Configured Feature Settings
```json
    "discard_chance_on_air_exposure": 0.0,
    "size": 7,
```
### Placed Feature Settings
```json
    {
      "type": "minecraft:count",
      "count": 3
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "max_inclusive": {
          "absolute": -5
        },
        "min_inclusive": {
          "absolute": -63
        }
      }
    },
```

## Nickel Ore

0.00% chance to discard on air exposure, up to 16 blocks per vein, 5 veins per chunk. Spawns uniformly between y-level 20 and -63, inclusive.
### Configured Feature Settings
```json
    "discard_chance_on_air_exposure": 0.0,
    "size": 10,
```
### Placed Feature Settings
```json
    {
      "type": "minecraft:count",
      "count": 5
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "max_inclusive": {
          "absolute": 20
        },
        "min_inclusive": {
          "absolute": -63
        }
      }
    },
```