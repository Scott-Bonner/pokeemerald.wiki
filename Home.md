## [custom_personality](https://github.com/Scott-Bonner/pokeemerald/tree/custom_personality)
This branch adds the function `u32 CreateCustomPersonality(u8 abilityIndex, u8 nature, u8 gender, bool32 isShiny)` to src/pokemon.c. Ability, nature, gender, and shininess persist because they all derive legitimately from personality. The player's OT ID is always used, so if you plan to use this for trainer pokemon leave out `OT_ID_RANDOM_NO_SHINY` from `CreateMon()`!

## [trainer_control](https://github.com/Scott-Bonner/pokeemerald/tree/trainer_control)
This branch allows greater customization of trainer pokemon and started as [Surskitty's branch](https://github.com/surskitty/pokeemerald/wiki). Some changes:
* `nameHash` re-implemented so all trainer pokemon retain base-game natures, abilities, and genders as defaults.
* Changes to ablity, nature, gender, and shininess no longer conflict witch each other.
* `MON_MALE_TRAINERMON` and `NATURE_HARDY_TRAINERMON` added to workaround a bug.
* `PLAYER_LEVEL_OFFSET` added for auto-leveling trainer pokemon to highest level player pokemon.
* `TrainerMonSwap` added for swapping out trainer pokemon if the player's pokemon reach a certain level, or at random.

 [_Example trainer_control Trainer_](https://github.com/Scott-Bonner/pokeemerald/wiki/trainer_control-example)

***
