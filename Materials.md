EE does not come with any pre-configured materials. Therefore creation of any materials will need to be done entirely by the modpack developer.

To create a new material:
- Locate the `emendatusenigmatica\material` config folder inside the root config folder.
- Create a *.json file inside this folder for each material you wish to add to the game.

The file you have just created represents a Material Data Object.
Below you will find a more detailed break down of a Material Data Object showing what is required for each material and giving a brief explanation of each module and data field. All Data Generation will be done by the mod the next time you run your game.  
An example of a complete material file can be found [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Examples).

**Note:** The mod is capable of using the material color data in this file to create tint-based textures for your materials, however should you prefer a more artistic option you can provide your own textures through a custom Resource Pack. More information on how to setup your own EE Resource Pack and a set of available textures and texture templates are available [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Resources).  If no texture is provided via a resource pack the mod will automatically generate textures the next time the game is run.

***

# Material JSON file content:

## Material Core module:
 
`"id": "string"` - _[* Required]_

> Used for all registry naming conventions, note: this must be a unique identifier for each material.
>
> <sup>example: `"id": "iridium"`</sup>

`"source": "string"` - _[* Required]_

> Identifies whether the material added is `vanilla`, or `modded`. This field affects recipes, and other data generation.
>
> <sup>example: `"source": "modded"`</sup>

`"localizedName": "string"` - _[* Required]_

> Used for the generation of the lang (en_us) entries of the material.
> This is the name you will see in game and in JEI
>
> <sup>example: `"localizedName": "Iridium"`</sup>

`"processedTypes": [ "string" ]` - _[* Required]_

> A list object which contains a list of strings of supported types. A complete list of supported Processed Types can be found [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials#list-of-currently-available-processed-types).
>
> <sup>example: `"processedTypes": ["storage_block", "ingot", "ore", "gear"]`</sup>

`"disableDefaultOre": boolean`

> This field only affects `"source": "vanilla"` materials, and if set to `true`, it will disable the ore generation of these materials.
>
> <sup>example: `"disableDefaultOre": false`</sup>

`"properties": { json object }`

> This json object houses the [Material Properties module](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials#material-properties-module).
>

`"oreDrop": { json object }`

> This json object houses the [Material Ore Drop module](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials#material-ore-drop-module).
>

`"colors": { json object }`

> This json object houses the [Material Color module](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials#material-color-module).
>

`"compat": { json object }`

> This json object houses the [Material Compat module](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials#material-compat-module).
>

## Material Properties module:

`"materialType": "string"` - _[* Required]_

> Identifies whether the material is `metal`, `gem`, or `alloy` based.
>
> <sup>example: `"materialType": "metal"`</sup>

`"harvestLevel": integer`

> Determines the harvest level requirement of the appropriate tool. Only Vanilla tiers are accepted, and they are the following: `0: Wood/Gold` `1: Stone` `2: Iron` `3: Diamond` `4: Netherite`
>
> <sup>example: `"harvestLevel": 3`</sup>

`"hasParticles": boolean`

> If set to `true`, the Ore block of this material will have particles. You can set your particles color in the Material Color module.
>
> <sup>example: `"hasParticles": true`</sup>

`"isBurnable": boolean`

> If set to `true`, all Processed Types of this material will have a burn time associated with them, marking them as a valid furnace fuel.
>
> <sup>example: `"isBurnable": true`</sup>

`"burnTime": integer`

> Determines the efficiency of the Material as a burnable fuel. The default should be `1600` which is similar to Vanilla Coal, and can smelt 8 items.
>
> <sup>example: `"burnTime": 3600`</sup>

`"blockRecipeType": integer`

> If the material has both `gem` and `storage_block` as processed types, this field can be used to determine whether the block recipe is 9x or 4x gems per block.
>
> <sup>example: `"blockRecipeType": 4`</sup>

## Material Ore Drop module:
_[Required if the Material Type is set to `gem`, and has `ore` as a Processed Type]_

`"drop": "string"`

> If the material has no `gem` as a processed type, but it is a `gem` material type, this field can be used to determine the dropped item.
>
> <sup>example: `"drop": "minecraft:lapis_lazuli"`</sup>

`"min": integer`

> Determines the minimum number of drops when mining the ore.
>
> <sup>example: `"min": 4`</sup>

`"max": integer`

> Determines the maximum number of drops when mining the ore.
>
> <sup>example: `"max": 9`</sup>

## Material Color module:
_[All colors should be Hexadecimal value without #]_

`"fluidColor": "string"`

> Used to tint the Fluid and Fluid Bucket of the Material.
>
> <sup>example: `"fluidColor": "0099ff"`</sup>

`"particlesColor": "string"`

> Used for the particles color of the Material Ores if `hasParticles` is set to `true`.
>
> <sup>example: `"particlesColor": "c5dbed"`</sup>

`"materialColor": "string"`

> Used to tint textures if no actual texture is provided through a Resource Pack.
>
> **DISCLAIMER:** This feature is still in-development, and there is a chance for the hue to shift to something outside of the input's color range. Changing the color value a little couple shift it back into range.
>
> <sup>example: `"materialColor": "b5a642"`</sup>

## Material Compat module:
While EE comes with compat integration for many mod recipes, some recipes require additional information such as the secondary outputs of Thermal and Create. The below fields are used to determine these values.
The first step is to setup the mod compat, and recipe type objects as the following `"create": { "crushing": { ... }, "splashing": { ... } }` for Create, or `"thermal": { "induction": { ... } }` for thermal.

Based on the mod/recipe type selected, the rest of the fields can be populated with the information below;
### Create _[Crushing]_:
Crushing recipe is generated when the Material contains `ore` and `crushed_ore` processed types.

`"firstOutputCount": integer`

> Determines the count of the item created for the 1st output.
>
> <sup>example: `"firstOutputCount": 2`</sup>

`"secondOutputCount": integer`

> Determines the count of the item created for the 2nd output.
>
> <sup>example: `"secondOutputCount": 4`</sup>

`"secondOutputChance": float`

> Determines the chance of the item created for the 2nd output.
>
> <sup>example: `"secondOutputCount": 0.25`</sup>

### Create _[Splashing]_:
Splashing recipe is generated when the Material contains `crushed_ore` and `nugget` processed types.

`"secondOutput": "string"`

> Determines the item created for the 2nd output.
>
> <sup>example: `"secondOutput": "minecraft:apple"`</sup>

`"secondOutputCount": integer`

> Determines the count of the item created for the 2nd output.
>
> <sup>example: `"secondOutputCount": 3`</sup>

`"secondOutputChance": float`

> Determines the chance of the item created for the 2nd output.
>
> <sup>example: `"secondOutputChance": 0.35`</sup>

### Thermal _[Pulvering]_:
Pulverizer recipe is generated when the Material contains `ingot` and `dust`, `gem` and `dust`, `ore` and `dust`, or `ore` and `gem` processed types.

`"firstOutputCount": integer`

> Determines the count of the item created for the 1st output.
>
> <sup>example: `"firstOutputCount": 2`</sup>

`"firstOutputChance": float`

> Determines the chance of the item created for the 1st output.
>
> <sup>example: `"firstOutputChance": 0.3`</sup>

`"secondOutput": "string"`

> Determines the item created for the 2nd output.
>
> <sup>example: `"secondOutput": "minecraft:ghast_tear"`</sup>

`"secondOutputCount": integer`

> Determines the count of the item created for the 2nd output.
>
> <sup>example: `"secondOutputCount": 6`</sup>

`"secondOutputChance": float`

> Determines the chance of the item created for the 2nd output.
>
> <sup>example: `"secondOutputChance": 0.45`</sup>

### Thermal _[Induction Smelting]_:
Induction Smelter recipe is generated when the Material contains an `dust` and `ingot`, `ore` and `ingot`, `ore` and `gem` processed types.

`"firstOutputCount": integer`

> Determines the count of the item created for the 1st output.
>
> <sup>example: `"firstOutputCount": 4`</sup>

`"firstOutputChance": float`

> Determines the chance of the item created for the 1st output.
>
> <sup>example: `"firstOutputChance": 0.27`</sup>

`"secondOutput": "string"`

> Determines the item created for the 2nd output.
>
> <sup>example: `"secondOutput": "minecraft:ender_pearl"`</sup>

`"secondOutputCount": integer`

> Determines the count of the item created for the 2nd output.
>
> <sup>example: `"secondOutputCount": 5`</sup>

`"secondOutputChance": float`

> Determines the chance of the item created for the 2nd output.
>
> <sup>example: `"secondOutputChance": 0.32`</sup>

The creation of Alloy induction recipes is also supported, and it is based on the input of items in this section, and if the `materialType` is set to `alloy`.

`"firstInput": "string"`

> Determines the item used for the 1st input for an Alloy.
>
> <sup>example: `"firstInput": "minecraft:gold_ingot"`</sup>

`"firstInputCount": integer`

> Determines the count of the item used for the 1st input for an Alloy.
>
> <sup>example: `"firstInputCount": 1`</sup>

`"secondInput": "string"`

> Determines the item used for the 2nd input for an Alloy.
>
> <sup>example: `"secondInput": "minecraft:iron_nugget"`</sup>

`"secondInputCount": integer`

> Determines the count of the item used for the 2nd input for an Alloy.
>
> <sup>example: `"secondInputCount": 5`</sup>

`"thirdInput": "string"`

> Determines the item used for the 3rd input for an Alloy.
>
> <sup>example: `"thirdInput": "emendatusenigmatica:iridium_ingot"`</sup>

`"thirdInputCount": integer`

> Determines the count of the item used for the 3rd input for an Alloy.
>
> <sup>example: `"thirdInputCount": 2`</sup>

## List of currently available Mod Compat:
**Note:** If a mod you want is missing, you can either request it on [Github](https://github.com/Ridanisaurus/EmendatusEnigmatica/issues), or create your own recipe through other means like [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) for example.
- Ars Nouveau: Crushing Spell recipes.
- Blood Magic: Ore 2x/3x recipes.
- Create: Crushing and Washing recipes.
- Mekanism: Ore 2x/3x/4x/5x recipes.
- Occultism: Spirit Crushing recipes.
- Thermal: Pulverizer and Induction Smelter recipes.

## List of currently available Processed Types:
General: `storage_block`
`ingot`
`gem`
`ore`
`raw`
`nugget`
`dust`
`plate`
`gear`
`rod`
`fluid`

Mekanism: `slurry`
`crystal`
`shard`
`clump`
`dirty_dust`

Blood Magic: `fragment`
`gravel`

Create: `crushed_ore`