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
        { .species = SPECIES_ZIGZAGOON, .moves = {MOVE_HIDDEN_POWER, MOVE_FRUSTRATION}, .playerLvl = MON_SWAP_RANDOM },
        { .species = SPECIES_MIGHTYENA, .moves = {MOVE_CRUNCH, MOVE_HIDDEN_POWER, MOVE_FRUSTRATION}, .playerLvl = 21 },
        { .species = SPECIES_LINOONE, .moves = {MOVE_BELLY_DRUM, MOVE_HIDDEN_POWER, MOVE_FRUSTRATION}, .playerLvl = MON_SWAP_RANDOM },
    },
    }
};
```
### How MonSwap works
The monSwap pokemon is found that is closest to the **player's** highest lvl pokemon without going over. Then a random pokemon is chosen between that monSwap pokemon and any `MON_SWAP_RANDOM` pokemon that come after it. In the above example Calvin has randomly either a Poochyena or Zigzagoon. If the player's highest level pokemon is 21 or over, Calvin has randomly either a Mightyena or Linoone.