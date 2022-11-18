# Strata:
Note: EE does not come with any pre-configured strata, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\strata` config folder inside the root config folder.
- Create a *.json file inside this folder for each strata you wish to add to the game.
- Below you will find a more detailed break down of the Strata Data object, and a brief explanation of each data field.
- An example of a complete strata file can be found here. [ADD EXAMPLES LINK]

***

## Strata Core module:

`"id": "string"` - _[* Required]_

> Used for all registry naming conventions, and should be a unique identifier for each strata. 

`"baseTexture": "string"` - _[* Required]_

> A Resource Location string of the strata type's texture. 

`"suffix": "string"` - _[* Required]_

> Used for ore registry and data generation of that specific strata.

`"fillerType": [ "list of strings" ]` - _[* Required]_

> Used to determine a list of Strata for each ore generation feature.

`"localizedName": "string"` - _[* Required]_

> Used for the generation of the lang (en_us) entries of the strata-based ores.

`"harvestTool": "string"`

> Determines the harvest tool requirement for the strata ore block. Only Vanilla tools are accepted, and they are the following: `pickaxe` `axe` `hoe` `shovel`

`"hardness": integer`

> Determines the hardness of the strata ore block.

`"resistance": integer`

> Determines the resistance of the strata ore block.

***

- `"id"` _[Required]_: Used for all registry naming conventions, and should be a unique identifier for each strata. 
- `"baseTexture"` _[Required]_: A Resource Location string of the strata type's texture.
- `"suffix"` _[Required]_: Used for ore registry and data generation of that specific strata.
- `"fillerType"` _[Required]_: Used to determine a list of Strata for each ore generation feature.
- `"localizedName"` _[Required]_: Used for the generation of the lang (en_us) entries of the material.
- `"harvestTool"`: Determines the harvest tool requirement for the strata ore block. Only Vanilla tools are accepted, and they are the following: `pickaxe` `axe` `hoe` `shovel`
- `"hardness"`: Determines the hardness of the strata ore block.
- `"resistance"` Determines the resistance of the strata ore block.