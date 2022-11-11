# Materials:
**Note:** EE does not come with any pre-configured materials, and therefore creation of materials should be completely done by the modpack developer from scratch.

- First locate the `emendatusenigmatica\material` config folder inside the main config folder.
- Create a .json file inside this folder for each material you wish to add to the game.
- Below, you will find a more detailed break down each Material Data object and explain what is necessary and what isn't.
- All related Data Generation will be done by the mod the next time you run your game. However, while EE is capable of creating a tint-based textures for your material types, you can provide your own textures through a Resource Pack should you like to have a more refined looking textures.
- I've created a set of textures for all Vanilla and most Modded materials to be used if needed, and it can be accessed [HERE].
- Should you require any additional information, please visit our Discord. 


***

# Material Data:
- `"id"` [Required]: This field is used for all registry naming conventions, and should be a unique identifier for each material.
- `"source"` [Required]: This field identifies whether the material added is `vanilla`, `modded`, or `alloy` which affects recipes, and other data generation.