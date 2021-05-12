# [custom_personality](https://github.com/Scott-Bonner/pokeemerald/tree/custom_personality)
This branch adds the function `u32 CreateCustomPersonality(u8 abilityIndex, u8 nature, u8 gender, bool32 isShiny)` to `src/pokemon.c`. Ability, nature, gender, and shininess persist because they all derive legitimately from personality. The player's OT ID is always used, so if you plan to use this for trainer pokemon leave out `OT_ID_RANDOM_NO_SHINY` from `CreateMon()`!

# [trainer_control](https://github.com/Scott-Bonner/pokeemerald/tree/trainer_control)
This branch allows greater customization of trainer pokemon and started as [Surskitty's branch](https://github.com/surskitty/pokeemerald/wiki). Some changes:
* `nameHash` re-implemented so all trainer pokemon retain base-game natures, abilities, and genders as defaults.
* Changes to ablity, nature, gender, and shininess no longer conflict witch each other.
* `MON_MALE_TRAINERMON` and `NATURE_HARDY_TRAINERMON` added to workaround a bug.
* `PLAYER_LEVEL_OFFSET` added for auto-leveling trainer pokemon to highest level player pokemon.
* `TrainerMonSwap` added for swapping out trainer pokemon if the player's pokemon reach a certain level, or at random.
### Example
* To change a trainer party, find the trainer's name in `src/data/trainer_parties.h`
```
static const struct TrainerMon sParty_Calvin1[] = {
    {
    .species = SPECIES_POOCHYENA,
    .lvl = PLAYER_LEVEL_OFFSET - 1,
    .moves = {MOVE_BITE, MOVE_HIDDEN_POWER, MOVE_FRUSTRATION},
    .heldItem = ITEM_LEFTOVERS,
    .gender = MON_MALE_TRAINERMON,
    .ability = ABILITY_SLOT_1,
    .nature = NATURE_QUIRKY,
    .shiny = TRUE,
    .ivs = BEST_IV_SPREAD_HIDDEN_POWER_FIGHTING, 
    .evs = {4, 252, 0, 252, 0, 0},
    .friendship = FRIENDSHIP_FRUSTRATION,
    .ball = ITEM_LUXURY_BALL,
    .nickname = _("Doppler"),
    .monSwaps = {
        { 
        .species = SPECIES_ZIGZAGOON, 
        .moves = {MOVE_HIDDEN_POWER, MOVE_FRUSTRATION} 
        },
        { 
        .playerLvl = 21, 
        .species = SPECIES_MIGHTYENA, 
        .lvl = PLAYER_LEVEL_OFFSET - 3, 
        .moves = {MOVE_CRUNCH, MOVE_HIDDEN_POWER, MOVE_FRUSTRATION} 
        },
        { 
        .species = SPECIES_LINOONE, 
        .moves = {MOVE_BELLY_DRUM, MOVE_HIDDEN_POWER, MOVE_FRUSTRATION} 
        },
    },
    }
};
```
### How TrainerMonSwap works
A trainer's pokemon will be swapped out if the player's highest level pokemon is greater than or equal to a `.playerLvl` in a `TrainerMonSwap`. Then a random pokemon is chosen between that `TrainerMonSwap` pokemon and any pokemon that come after it until another `.playerLvl` is reached. In the above example Calvin has randomly either a Poochyena or Zigzagoon. If the player's highest level pokemon is lvl 21, Calvin has randomly either a lvl 18 Mightyena or a lvl 20 Linoone.

![doppler](https://user-images.githubusercontent.com/81360291/117548309-4a6cce80-b002-11eb-8980-d49b427ca588.gif)
![doppler2](https://user-images.githubusercontent.com/81360291/117548323-5ce70800-b002-11eb-8989-e9774b76eebd.gif)

* If no `.lvl` is given the level of the outer `TrainerMon` struct is used.
* If no `.moves` is given the level-up moveset is used.
* If no `.playerLvl` is given a pokemon is chosen at random.
* Constants for TrainerMon can be found in `include/constants/pokemon.h` under `// trainer_control TrainerMon`
