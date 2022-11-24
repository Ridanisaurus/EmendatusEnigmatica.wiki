If you would like Emendatus Enigmatica to completely replace the Vanilla Ores, and give me more control over some of its values, the below templates can be used with minor modifications to suit your needs;

## Materials:

### Coal
```
{
  "id": "coal",
  "source": "vanilla",
  "localizedName": "Coal",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "gem",
    "harvestLevel": 0,
    "isBurnable": true,
    "burnTime": 1600
  },
  "oreDrop": {
    "drop": "minecraft:coal",
    "min": 1,
    "max": 1
  }
}
```

### Copper
```
{
  "id": "copper",
  "source": "vanilla",
  "localizedName": "Copper",
  "disableDefaultOre": true,
  "processedTypes": [
	"ore",
	"dust",
	"plate",
	"gear",
	"rod"
  ],
  "properties": {
	"materialType": "metal",
	"harvestLevel": 1
  },
  "oreDrop": {
	"drop": "minecraft:raw_copper",
	"min": 2,
	"max": 5
  }
}
```

### Iron
```
{
  "id": "iron",
  "source": "vanilla",
  "localizedName": "Iron",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "metal",
    "harvestLevel": 1
  },
  "oreDrop": {
    "drop": "minecraft:raw_iron",
    "min": 1,
    "max": 1
  }
}
```

### Gold
```
{
  "id": "gold",
  "source": "vanilla",
  "localizedName": "Gold",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "metal",
    "harvestLevel": 2
  },
  "oreDrop": {
    "drop": "minecraft:raw_gold",
    "min": 1,
    "max": 1
  }
}
```

### Lapis Lazuli
```
{
  "id": "lapis",
  "source": "vanilla",
  "localizedName": "Lapis Lazuli",
  "disableDefaultOre": true,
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

### Redstone
```
{
  "id": "redstone",
  "source": "vanilla",
  "localizedName": "Redstone",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "gem",
    "harvestLevel": 2,
    "hasParticles": true
  },
  "oreDrop": {
    "drop": "minecraft:redstone",
    "min": 4,
    "max": 5
  },
  "colors": {
    "particlesColor": "ff0000"
  }
}
```

### Diamond
```
{
  "id": "diamond",
  "source": "vanilla",
  "localizedName": "Diamond",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "gem",
    "harvestLevel": 2
  },
  "oreDrop": {
    "drop": "minecraft:diamond",
    "min": 1,
    "max": 1
  }
}
```

### Emerald
```
{
  "id": "emerald",
  "source": "vanilla",
  "localizedName": "Emerald",
  "disableDefaultOre": true,
  "processedTypes": [
    "ore",
    "dust",
    "plate",
    "gear",
    "rod"
  ],
  "properties": {
    "materialType": "gem",
    "harvestLevel": 2
  },
  "oreDrop": {
    "drop": "minecraft:emerald",
    "min": 1,
    "max": 1
  }
}
```

### Nether Quartz
```
{
  "id": "quartz",
  "source": "vanilla",
  "localizedName": "Nether Quartz",
  "disableDefaultOre": true,
  "processedTypes": [
	"ore",
	"dust",
	"plate",
	"gear",
	"rod"
  ],
  "properties": {
	"materialType": "gem",
	"harvestLevel": 0
  },
  "oreDrop": {
	"drop": "minecraft:quartz",
	"min": 1,
	"max": 1
  }
}
```

***

## Strata

### Stone
```
{
  "id": "minecraft_stone",
  "baseTexture": "minecraft:block/stone",
  "suffix": "stone",
  "fillerType": "minecraft:stone",
  "localizedName": "Stone"
}
```

### Deepslate
```
{
  "id": "minecraft_deepslate",
  "baseTexture": "minecraft:block/deepslate",
  "suffix": "deepslate",
  "fillerType": "minecraft:deepslate",
  "localizedName": "Deepslate"
}
```

### Netherrack
```
{
  "id": "minecraft_netherrack",
  "baseTexture": "minecraft:block/netherrack",
  "suffix": "netherrack",
  "fillerType": "minecraft:netherrack",
  "localizedName": "Netherrack"
}
```

***

## Deposits

### Coal
```

```