Note: EE does not come with any pre-configured strata, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\strata` config folder inside the root config folder.
- Create a *.json file inside this folder for each strata you wish to add to the game.
- Below you will find a more detailed break down of the Strata Data object, and a brief explanation of each data field.
- An example of a complete strata file can be found [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Examples).

***

## Strata Core module:

`"id": "string"` - _[* Required]_

> Used for all registry naming conventions, and should be a unique identifier for each strata.
>
> <sup>example: `"id": "granite"`</sup>

`"baseTexture": "string"` - _[* Required]_

> A Resource Location string of the strata type's texture. 
>
> <sup>example: `"baseTexture": "minecraft:block/granite"`</sup>

`"suffix": "string"` - _[* Required]_

> Used for ore registry and data generation of that specific strata.
>
> <sup>example: `"suffix": "granite"`</sup>

`"fillerType": "strings"` - _[* Required]_

> Used to determine a list of Strata for each ore generation feature.
>
> <sup>example: `"fillerType": "minecraft:granite"`</sup>

`"localizedName": "string"` - _[* Required]_

> Used for the generation of the lang (en_us) entries of the strata-based ores.
>
> <sup>example: `"localizedName": "Granite"`</sup>

`"harvestTool": "string"`

> Determines the harvest tool requirement for the strata ore block. Only Vanilla tools are accepted, and they are the following: `pickaxe` `axe` `hoe` `shovel`
>
> <sup>example: `"harvestTool": "pickaxe"`</sup>

`"hardness": float`

> Determines the hardness of the strata ore block.
>
> <sup>example: `"hardness": 0.5`</sup>

`"resistance": float`

> Determines the resistance of the strata ore block.
>
> <sup>example: `"resistance": 0.7`</sup>