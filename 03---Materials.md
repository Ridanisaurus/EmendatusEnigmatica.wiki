# Materials:
**Note:** EE does not come with any pre-configured materials, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\material` config folder inside the main config folder.
- Create a .json file inside this folder for each material you wish to add to the game.
- Below, you will find a more detailed break down each Material Data object and explain what is necessary and what isn't.
- All related Data Generation will be done by the mod the next time you run your game. However, while EE is capable of creating a tint-based textures for your material types, you can provide your own textures through a Resource Pack should you like to have a more refined looking textures.
- I've created a set of textures for all Vanilla and most Modded materials to be used if needed, and it can be accessed [HERE].
- Should you require any additional information, please visit our Discord. 


***

# Material Core Data:
- `"id"` [Required]: Used for all registry naming conventions, and should be a unique identifier for each material.

- `"source"` [Required]: Identifies whether the material added is `vanilla`, `modded`, or `alloy` which affects recipes, and other data generation.

- `"localizedName"` [Required]: Needed for the generation of the lang (en_us) entries of the materials.

- `"processedType"` [Required]: A list object which contains a list of strings of any supported types (i.e. `storage_block`, `ingot`, `gear` ..etc.). For a complete list of supported Processed Types, please [CLICK HERE].

# Material Properties Data:
- `"oreBlockType"`: If the material is not an Alloy, this field should be defined to determine whether the material is `metal` or `gem` based.

- `"harvestLevel"`: Determines the harvest level requirement of the appropriate tool. Only Vanilla tiers are accepted, and they are the following: 

```0: Wood/Gold```
```1: Stone```
```2: Iron```
```3: Diamond```
```4: Netherite```