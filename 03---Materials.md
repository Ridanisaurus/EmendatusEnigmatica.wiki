# Materials:
**Note:** EE does not come with any pre-configured materials, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\material` config folder inside the main config folder.
- Create a .json file inside this folder for each material you wish to add to the game.
- Below, you will find a more detailed break down each Material Data object and explain what is necessary and what isn't.
- All related Data Generation will be done by the mod the next time you run your game. However, while EE is capable of creating a tint-based textures for your material types, you can provide your own textures through a Resource Pack should you like to have a more refined looking textures.
- I've created a set of textures for all Vanilla and most Modded materials to be used if needed, and it can be accessed [HERE].
- Should you require any additional information, please visit our Discord. 


***

## Material Core Data [Required]:
- `"id"`: Used for all registry naming conventions, and should be a unique identifier for each material.
- `"source"`: Identifies whether the material added is `vanilla`, `modded`, or `alloy` which affects recipes, and other data generation.
- `"localizedName"`: Needed for the generation of the lang (en_us) entries of the materials.
- `"processedType"`: A list object which contains a list of strings of any supported types (i.e. `storage_block`, `ingot`, `gear` ..etc.). For a complete list of supported Processed Types, please [CLICK HERE].

## Material Properties Data:
- `"oreBlockType"`: If the material is not an Alloy, this field should be defined to determine whether the material is `metal` or `gem` based.
- `"harvestLevel"`: Determines the harvest level requirement of the appropriate tool. Only Vanilla tiers are accepted, and they are the following: `0: Wood/Gold` `1: Stone` `2: Iron` `3: Diamond` `4: Netherite`
- `"hasParticle"`: If set to `true`, the Ore of this material will have a particles, similar to how Redstone is to an extent.
- `"isBurnable"`: If set to `true`, all Processed Types of this material will have a burn time associated with them, marking them as a valid furnace fueld.
- `"burnTime"`: Determines the efficiency of the Material as a burnable fuel. The default should be `1600` which is similar to Vanilla Coal, which can smelt/process 8 items.

## Material Color Data [Hexadecimal value without the #]:
- `"fluidColor"`: Used to tint the Fluid and Fluid Bucket of the Material.
- `"particlesColor"`: Used for the particle color of the Material Ores if `hasParticle` is set to true.
- `"highlightColor", "baseColor", "shadeColor"`: Used to tint textures if no actual texture is provided through a Resource Pack.

## Material Compat Data:
While EE comes with compat integration for many mod recipes, some recipes require additional information such as the secondary outputs of Thermal and Create. The below fields are used to determine these values.
### Create [Crushing]:
Crushing recipe is generated when the Material contains `Ore and Crushed Ore` processed types.
- `"firstOutputCount"`: Determines the count of the item created for the 1st output.
- `"secondOutputCount"`: Determines the count of the item created for the 2nd output.
- `"secondOutputChance"`: Determines the chance of the item created for the 2nd output.
### Create [Splashing]:
Splashing recipe is generated when the Material contains `Crushed Ore and Nugget` processed types.
- `"secondOutput"`: Determines the item created for the 2nd output.
- `"secondOutputCount"`: Determines the count of the item created for the 2nd output.
- `"secondOutputChance"`: Determines the chance of the item created for the 2nd output.
### Thermal [Pulvering]:
Pulverizer recipe is generated when the Material contains `Ingot and Dust` `Gem and Dust` `Ore and Dust` `Ore and Gem` processed types.
- `"firstOutputCount"`: Determines the count of the item created for the 1st output.
- `"firstOutputChance"`: Determines the chance of the item created for the 1st output.
- `"secondOutput"`: Determines the item created for the 2nd output.
- `"secondOutputCount"`: Determines the count of the item created for the 2nd output.
- `"secondOutputChance"`: Determines the chance of the item created for the 2nd output.
### Thermal [Induction Smelting]:
Splashing recipe is generated when the Material contains an `Dust and Ingot` `Ore and Ingot` `Ore and Gem` processed types. It also supports the creation of Alloy recipes based on the input of items in this section.
- `"firstOutputCount"`: Determines the count of the item created for the 1st output.
- `"firstOutputChance"`: Determines the chance of the item created for the 1st output.
- `"secondOutput"`: Determines the item created for the 2nd output.
- `"secondOutputCount"`: Determines the count of the item created for the 2nd output.
- `"secondOutputChance"`: Determines the chance of the item created for the 2nd output.

- `"firstInput"`: Determines the item used for the 1st input for an Alloy.
- `"firstInputCount"`: Determines the count of the item used for the 1st input for an Alloy.
- `"secondInput"`: Determines the item used for the 2nd input for an Alloy.
- `"secondInputCount"`: Determines the count of the item used for the 2nd input for an Alloy.
- `"thirdInput"`: Determines the item used for the 3rd input for an Alloy.
- `"thirdInputCount"`: Determines the count of the item used for the 3rd input for an Alloy.

## List of Mod Compat:
**Note:** If a mod you want is missing, you can either request it on Github, or create your own recipe through other means like KubeJS.
- Ars Nouveau: Crushing Spell Recipes.
- Blood Magic: Gravels, and Fragments.
- Create: Crushed Ores and Recipes.
- Mekanism: Slurries, Dirty Dusts, Crystals, Shards, and Clumps.
- Occultism: Spirit Crushing Recipes.
- Thermal: Recipes.

## List of Processed Types:
- `storage_block`
- `ingot`
- `gem`
- `ore`
- `raw`
- `nugget`
- `dust`
- `plate`
- `gear`
- `rod`
- `fluid`
- `slurry`
- `crystal`
- `shard`
- `clump`
- `dirty_dust`
- `fragment`
- `gravel`
- `crushed_ore`
