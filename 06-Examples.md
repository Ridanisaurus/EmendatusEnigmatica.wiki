# Examples:

## Materials:
A couple of examples of material files for a Modded Metal, a Vanilla Gem, and an Alloy.

### Example 1: Aluminum [Modded Metal]
```
{
  "id": "aluminum",
  "source": "modded",
  "localizedName": "Aluminum",
  "processedTypes": [
    "ore",
    "storage_block",
    "ingot",
    "nugget",
    "raw",
    "dust",
    "plate",
    "gear",
    "rod",
    "fluid",
    "slurry",
    "crystal",
    "shard",
    "clump",
    "dirty_dust",
    "fragment",
    "gravel",
    "crushed_ore"
  ],
  "properties": {
    "materialType": "metal",
    "harvestLevel": 2
  },
  "colors": {
    "fluidColor": "c5dbed",
    "materialColor": "c5dbed"
  },
  "compat": {
    "create": {
      "crushing": {
        "firstOutputCount": 10,
        "secondOutputCount": 15,
        "secondOutputChance": 0.35
      },
      "splashing": {
        "secondOutput": "minecraft:apple",
        "secondOutputCount": 15,
        "secondOutputChance": 0.35
      }
    },
    "thermal": {
      "pulverizer": {
        "firstOutputCount": 10,
        "firstOutputChance": 0.6,
        "secondOutput": "minecraft:apple",
        "secondOutputCount": 1,
        "secondOutputChance": 0.20
      },
      "induction": {
        "firstOutputCount": 1,
        "firstOutputChance": 0.5,
        "secondOutput": "minecraft:gold_ingot",
        "secondOutputCount": 1,
        "secondOutputChance": 0.15
      }
    }
  }
}
```

### Example 2: Lapis Lazuli [Vanilla Gem]
```
{
  "id": "lapis",
  "source": "vanilla",
  "localizedName": "Lapis Lazuli",
  "removeDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "gem",
    "harvestLevel": 1
  },
  "oreDrop": {
    "drop": "minecraft:lapis_lazuli",
    "min": 4,
    "max": 9
  }
}
```

### Example 3: Brass [Alloy]
```
{
  "id": "brass",
  "source": "modded",
  "localizedName": "Brass",
  "processedTypes": [
    "storage_block",
    "ingot",
    "nugget",
    "dust",
    "plate",
    "gear",
    "rod",
    "fluid"
  ],
  "properties": {
  "materialType": "alloy",
  "harvestLevel": 2
},
  "colors": {
    "fluidColor": "b5a642",
    "materialColor": "b5a642"
  },
  "compat": {
    "thermal": {
      "induction": {
        "firstInput": "minecraft:iron_ingot",
        "firstInputCount": 3,
        "secondInput": "minecraft:apple",
        "secondInputCount": 5,
        "thirdInput": "minecraft:gold_nugget",
        "thirdInputCount": 2,
        "firstOutputCount": 10
      }
    }
  }
}
```

***

## Strata:
A couple of examples of strata files for a Modded, and a Vanilla type.