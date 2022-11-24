**Note:** EE does not come with any pre-configured deposits, and therefore creation of materials should be completely done by the modpack developer from scratch.

- Locate the `emendatusenigmatica\deposit` config folder inside the root config folder.
- Create a *.json file inside this folder for each deposit you wish to add to the game.
- You can create multiple deposits for the same material with different generation options.

Below you will find a more detailed break down of the Deposit Data object, and a brief explanation of each data field. 
An example of a complete strata file can be found [here](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Examples).

***

## Deposit Core module:
```JSON 
"type": ""
```
<sup>* REQUIRED FIELD</sup>
> Determines the type of the deposit. At the moment, there are 3 available deposit types `"emendatusenigmatica:vanilla_deposit"`, `"emendatusenigmatica:sphere_deposit"`, and `"emendatusenigmatica:geode_deposit"`, with more deposits planned for future updates.
>
> <sup>example: `"type": "emendatusenigmatica:geode_deposit"`</sup>

```JSON
"dimension": ""
```
<sup>* REQUIRED FIELD</sup>
> Identifies in which dimension should this deposit generation take effect.
> You can obtain the dimension resource location in-game by using `/execute in` and a list of dimension resource locations will be available for you.
>
> <sup>example: `"dimension": "minecraft:the_end"`</sup>

```JSON
"biomes": [ ]
```
> A list object which contains a list of strings of which biomes (both vanilla, and modded) should this deposit generation occur.
> You can leave the list empty and it will flag all the biomes of that deposit's dimension as whitelisted.
>
> <sup>example: `"biomes": ["minecraft:dark_forest", "minecraft:plains", "minecraft:savanna"]`</sup>

```JSON
"registryName": ""
```
<sup>* REQUIRED FIELD</sup>
> Used for registry of the ore generation features, and should be a unique identifier for each deposit.
>
> <sup>example: `"registryName": "vanilla_nether_uranium_deposit"`</sup>

```JSON
"config": { }
```
<sup>* REQUIRED FIELD</sup>
> This json object houses the deposit configuration, and based on the `type` of the deposit provided, one of the following modules should be used;

## Vanilla Deposit Config module:

```JSON
"material": ""
```
```JSON
"block": ""
```
<sup>* REQUIRED FIELD</sup>
> Determines the material/block that should be used by this deposit for ore generation. The usage of `block` is beneficial for when you want to generate a specific block in the world, like a custom stone for example. If the field is set to `material`, then the value should be the `id` of a material file. Otherwise, the field should be set to `block` and its value should be he Resource Location of a block.
>
> <sup>example: `"material": "zinc"` or `"block": "minecraft:diamond_block"`</sup>

```JSON
"fillerTypes": [ ]
```
<sup>* REQUIRED FIELD</sup>
> A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
>
> <sup>example: `"fillerTypes": ["minecraft_stone", "minecraft_granite", "minecraft_deepslate"]`</sup>

```JSON
"chance": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the chance per chunk of the feature.
>
> <sup>example: `"chance": 10`</sup>

```JSON
"size": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the size of the feature.
>
> <sup>example: `"size": 16`</sup>

```JSON
"minYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the minimum Y level in which this feature can generate.
>
> <sup>example: `"minYLevel": 24`</sup>

```JSON
"maxYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the maximum Y level in which this feature can generate.
>
> <sup>example: `"maxYLevel": 128`</sup>

```JSON
"placement": ""
```
> Determines the placement type of this feature.
>
> Options: `uniform` is evenly distributed across the height range, while `triangle` favors the middle of the range.
>
> <sup>example: `"placement": "uniform"`</sup>


```JSON
"rarity": ""
```
> Determines the general rarity of this feature's occurrence.
>
> Options: `common` and `rare`.
>
> <sup>example: `"rarity": "common"`</sup>

## Sphere Deposit Config module:

```JSON
"blocks": [{ }]
```
<sup>* REQUIRED FIELD</sup>
> A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Sphere deposit can have an unlimited number of `blocks` objects.
>
> - `"material"` This field takes the material `id` as a value.
> - `"block"` This field takes the Resource Location of a block as a value.
> - `"tag"` This field takes a forge tag string as a value. (i.e. `"forge:ores/aluminum"`)
> - `"weight"` This field takes a numerical value which determines how likely this block object is to generate over other block objects in the same feature.
>
> <sup>example: `"blocks": [{"material": "iron", "weight": 10}, {"tag": "forge:ores/gold", "weight": 3}, {"block": "minecraft:diamond_block", "weight": 1}]`</sup>

```JSON
"fillerTypes": [ ]
```
<sup>* REQUIRED FIELD</sup>
> A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
>
> <sup>example: `"fillerTypes": ["minecraft_stone", "minecraft_granite", "minecraft_deepslate"]`</sup>

```JSON
"chance": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the chance per chunk of the feature.
>
> <sup>example: `"chance": 10`</sup>

```JSON
"radius": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the radius of the sphere feature.
>
> <sup>example: `"radius": 6`</sup>

```JSON
"minYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the minimum Y level in which this feature can generate.
>
> <sup>example: `"minYLevel": 24`</sup>

```JSON
"maxYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the maximum Y level in which this feature can generate.
>
> <sup>example: `"maxYLevel": 128`</sup>

## Geode Deposit Config module:

```JSON
"outerShellBlocks": [{ }],
"innerShellBlocks": [{ }],
"innerBlocks": [{ }],
"fillBlocks": [{ }]
```
<sup>* REQUIRED FIELDS</sup>
> A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A geode deposit can have an unlimited number of `blocks` objects.
>
> To generate a hollow geode, `fillBlocks` can be set to `"minecraft:air"`
>
> - `"material"` This field takes the material `id` as a value.
> - `"block"` This field takes the Resource Location of a block as a value.
> - `"tag"` This field takes a forge tag string as a value. (i.e. `"forge:ores/aluminum"`)
> - `"weight"` This field takes a numerical value which determines how likely this block object is to generate over other block objects in the same feature.
>
> <sup>example:</sup>
>
> <sup>`"outerShellBlocks": [{"material": "iron", "weight": 10}, {"tag": "forge:ores/gold", "weight": 3}]`</sup>
>
> <sup>`"innerShellBlocks": [{"material": "iridium", "weight": 5}, {"block": "minecraft:redstone_block", "weight": 2}]`</sup>
>
> <sup>`"innerBlocks": [{"tag": "forge:storage_blocks/raw_uranium", "weight": 7}, {"material": "sulfur", "weight": 3}]`</sup>
>
> <sup>`"fillBlocks": [{"block": "minecraft:air", "weight": 10}]`</sup>

```JSON
"fillerTypes": [ ]
```
<sup>* REQUIRED FIELD</sup>
> A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
>
> <sup>example: `"fillerTypes": ["minecraft_stone", "minecraft_granite", "minecraft_deepslate"]`</sup>

```JSON
"chance": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the chance per chunk of the feature.
>
> <sup>example: `"chance": 10`</sup>

```JSON
"radius": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the radius of the geode feature.
>
> <sup>example: `"radius": 6`</sup>

```JSON
"minYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the minimum Y level in which this feature can generate.
>
> <sup>example: `"minYLevel": 24`</sup>

```JSON
"maxYLevel": 0
```
<sup>* REQUIRED FIELD</sup>
> Determines the maximum Y level in which this feature can generate.
>
> <sup>example: `"maxYLevel": 128`</sup>