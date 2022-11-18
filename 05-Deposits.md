# Deposits:
**Note:** EE does not come with any pre-configured deposits, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\deposit` config folder inside the root config folder.
- Create a *.json file inside this folder for each deposit you wish to add to the game.
- You can create multiple deposits for the same material to have different generation options.
- Below you will find a more detailed break down of each Deposit Data object, what is required for each deposit, and a brief explanation of each module and data field.
- An example of a complete deposit file can be found here. [ADD EXAMPLES LINK]

***

## Deposit Core module:

`"type": "string"` - _[* Required]_

> Determines the type of the deposit. At the moment, there are 3 available deposit types `"emendatusenigmatica:vanilla_deposit"`, `"emendatusenigmatica:sphere_deposit"`, and `"emendatusenigmatica:geode_deposit"`, with more deposits planned for future updates.
>
> <sup>example: `"type": "emendatusenigmatica:geode_deposit"`</sup>

`"dimension": "string"` - _[* Required]_

> Identifies in which dimension should this deposit generation take effect.
> You can obtain the dimension resource location in-game by using `/execute in` and a list of dimension resource locations will be available for you.
>
> <sup>example: `"dimension": "minecraft:the_end"`</sup>

`"biomes": ["string"]` - _[* Required]_

> A list object which contains a list of strings of which biomes (both vanilla, and modded) should this deposit generation occur.
> You can leave the list empty and it will flag all the biomes of that deposit's dimension as whitelisted.
>
> <sup>example: `"biomes": ["minecraft:dark_forest", "minecraft:plains", "minecraft:savanna"]`</sup>

`"registryName": "string"` - _[* Required]_

> Used for registry of the ore generation features, and should be a unique identifier for each deposit.
>
> <sup>example: `"registryName": "vanilla_nether_uranium_deposit"`</sup>

Based on the type of the deposit provided, one of the following modules should be used.

## Vanilla Deposit Config module:
_[All fields are Required]_
- `"material"` _[interchangeable with `block`]_: Determines the material that should be used for by this deposit for ore generation. This field takes the material `id` as a value.
- `"block"` _[interchangeable with `material`]_: This field can be used instead of `material` if you wish to generate a specific block in the world instead of material ore. This field takes the Resource Location of a block as a value.
- `"fillerTypes"`: A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
- `"chance"`: Determines the chance per chunk of the feature.
- `"size"`: Determines the size of the feature.
- `"minYLevel"`: Determines the minimum Y level in which this feature can generate.
- `"maxYLevel"`: Determines the maximum Y level in which this feature can generate.

## Sphere Deposit Config module:
_[All fields are Required]_
- `"blocks"`: A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Sphere deposit can have an unlimited number of `blocks` objects.
- _object data:_
   1. `"material"` This field takes the material `id` as a value.
   2. `"block"` This field takes the Resource Location of a block as a value.
   3. `"tag"` This field takes a forge tag string as a value. (i.e. `"forge:ores/aluminum"`)
   4. `"weight"` This field takes a numerical value which determines how likely this block object is to generate over other block objects in the same feature.
- `"fillerTypes"`: A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
- `"chance"`: Determines the chance per chunk of the feature.
- `"radius"`: Determines the radius of the sphere feature.
- `"minYLevel"`: Determines the minimum Y level in which this feature can generate.
- `"maxYLevel"`: Determines the maximum Y level in which this feature can generate.

## Geode Deposit Config module:
_[All fields are Required]_
- `"outerShellBlocks"`: A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Geode deposit can have an unlimited number of `outerShellBlocks` objects.
- `"innerShellBlocks"`: A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Geode deposit can have an unlimited number of `innerShellBlocks` objects.
- `"innerBlocks"`: A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Geode deposit can have an unlimited number of `innerBlocks` objects.
- `"fillBlocks"`: A list of objects which contains the `material`, `tag`, or `block` of the feature, and the `weight` of each object. A Geode deposit can have an unlimited number of `fillBlocks` objects. To generate a hollow geode, `fillBlocks` can be set to `"minecraft:air"`.
- _object data:_
   1. `"material"` This field takes the material `id` as a value.
   2. `"block"` This field takes the Resource Location of a block as a value.
   3. `"tag"` This field takes a forge tag string as a value. (i.e. `"forge:ores/aluminum"`)
   4. `"weight"` This field takes a numerical value which determines how likely this block object is to generate over other block objects in the same feature.
- `"fillerTypes"`: A list object which contains a list of strings of Strata entries. This field takes a list of strata `id`s as a value.
- `"chance"`: Determines the chance per chunk of the feature.
- `"radius"`: Determines the radius of the sphere feature.
- `"minYLevel"`: Determines the minimum Y level in which this feature can generate.
- `"maxYLevel"`: Determines the maximum Y level in which this feature can generate.