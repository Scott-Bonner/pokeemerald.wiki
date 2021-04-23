## [custom_personality](https://github.com/Scott-Bonner/pokeemerald/tree/custom_personality)
This branch adds the function `u32 CreateCustomPersonality(u8 abilityIndex, u8 nature, u8 gender, bool32 isShiny)` to src/pokemon.c. Ability, nature, gender, and shininess persist because they all derive legitimately from personality. The player's OT ID is always used, so if you plan to use this for trainer pokemon leave out `OT_ID_RANDOM_NO_SHINY` from `CreateMon()`!

## [trainer_control](https://github.com/Scott-Bonner/pokeemerald/tree/trainer_control)
This branch allows greater customization of trainer pokemon and started as [Surskitty's branch](https://github.com/surskitty/pokeemerald/wiki). Some changes:
* `nameHash` re-implemented so all pokemon retain base-game natures, abilities, and genders as defaults.
* Changes to ablity, nature, gender, and shininess no longer conflict witch each other.
* Constants `MON_MALE_TRAINERMON` and `NATURE_HARDY_TRAINERMON` added to workaround bug.

There were some bugs relating to shininess and custom nature being incompatible, which the implementation of custom_personality fixes. Also added are constants `MON_MALE_TRAINERMON` and `NATURE_HARDY_TRAINERMON` to workaround a design flaw where assignments of `MON_MALE` and `NATURE_HARDY` are ignored. A limitation of this branch is if any of `.ability` `.nature` `.gender` `.shiny` are set then all of them will be changed. If you don't set a variable the default `0` cases are used: first ability, hardy nature, male, non-shiny. If desired the logic could be changed in `u8 CreateNPCTrainerParty()` to use defaults from base-game `nameHash` or random values.
