Note: EE does not come with any pre-configured strata, and therefore creation of materials should be completely done by the modpack developer from scratch.

- Locate the `emendatusenigmatica\strata` config folder inside the root config folder.
- Create a *.json file inside this folder for each strata you wish to add to the game.

Below you will find a more detailed break down of the Strata Data object, and a brief explanation of each data field. 
An example of a complete strata file can be found [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Examples).

***

## Strata Core module:

```JSON
"id": ""
```
<sup>* REQUIRED FIELD</sup>
> Used for all registry naming conventions, and should be a unique identifier for each strata.
>
> <sup>example: `"id": "granite"`</sup>

```JSON
"baseTexture": ""
```
<sup>* REQUIRED FIELD</sup>
> A Resource Location string of the strata type's texture. 
>
> <sup>example: `"baseTexture": "minecraft:block/granite"`</sup>

```JSON
"suffix": ""
```
<sup>* REQUIRED FIELD</sup>
> Used for ore registry and data generation of that specific strata.
>
> <sup>example: `"suffix": "granite"`</sup>

```JSON
"fillerType": ""
```
<sup>* REQUIRED FIELD</sup>
> Used to determine a list of Strata for each ore generation feature.
>
> <sup>example: `"fillerType": "minecraft:granite"`</sup>

```JSON
"localizedName": ""
```
<sup>* REQUIRED FIELD</sup>
> Used for the generation of the lang (en_us) entries of the strata-based ores.
>
> <sup>example: `"localizedName": "Granite"`</sup>

```JSON
"harvestTool": ""
```
> Determines the harvest tool requirement for the strata ore block. Only Vanilla tools are accepted, and they are the following: `pickaxe` `axe` `hoe` `shovel`
>
> <sup>example: `"harvestTool": "pickaxe"`</sup>

```JSON
"hardness": 0.0f
```
> Determines the hardness of the strata ore block.
>
> <sup>example: `"hardness": 0.5`</sup>

```JSON
"resistance": 0.0f
```
> Determines the resistance of the strata ore block.
>
> <sup>example: `"resistance": 0.7`</sup>