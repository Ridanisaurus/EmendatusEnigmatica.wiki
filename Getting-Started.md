Before starting with the setup and configuration, you need to run the mod at least once in order to generate its config folder which will house all your custom JSON files.
Once the initial run has been completed, you will find the following sub-folders inside `config/emendatusenigmatica`;
- **[Material](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Materials):** This folder is used to register new Materials, with their processed types and properties. 

- **[Strata](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Strata):** This folder is used to register your Strata. Strata are used by Materials for ore generation, and the mod creates an ore variant for each material with `ore` processed type, based on these strata.

- **[Deposit](https://github.com/Ridanisaurus/EmendatusEnigmatica/wiki/Deposits):** This folder is used to configure your Ore Generation features. These deposits will combine the data defined in your Materials and Strata to configure an ore feature, and place it in the world based on the data provided.
