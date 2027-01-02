# Quest Bot Baseline (2027-01-01)

Measurements M1 to M3 from `QUEST_COMBAT_AND_REPLAY_SPEC.md` section 9, taken with the new solo bot
(`tools/solo_bot.gd` in the Godot repo, branch `onboarding`). First pass. Numbers come from the real engine,
200 runs per fight per policy, seed 1.

## How the bot plays

- A fresh game per run, with the **planned deck** swapped in: the 10 starters plus the Aviary recruits the
  minimum path could afford by that fight (30 Standing from Welcome, 6 a fight, 16 a letter, one reply per
  finished chapter, drawn from the stage the lord's progress allows). Each reply offers 5 of a random order
  and the bot keeps the one it scores best.
- Each turn it plays its hand (Food first, then permanents that carry ATK, then gate-openers and warriors,
  then Influence, then free spells), buys from the live markets until it cannot (ATK permanents first, then
  the gates that unlock them, warriors by how many it already has, then Influence and Food), records the ATK
  pools, strikes, and ends the turn.
- Policies: **chip** (today's rule), **one_strike** (only hit a foe the pool can fell outright, simulating
  the spec's rule at TODAY's HP), **passive** (never strike; the do-nothing baseline).
- AXX = the XXth percentile of one-turn total ATK across runs (A40: about 60% of runs have at least this).

Sanity checks: focused warrior, conjuration and siege buying strategies did no better than the balanced bot
on the first fight (warrior 2%, conjuration 14%, siege 4%, balanced 10%). With six warriors added to the
starter deck the bot wins the Waystation 45% of the time, so it does use ATK when the deck has it.

## Results (planned deck, minimum path)

p = quest lines finished before this area on the minimum path; k = fights finished before this one.

| Fight | p | k | Today (chip) win% | One strike at today HP win% | Do-nothing ends | A40 total ATK t3 / t4 / t5 / t6 / t8 / t10 |
|---|---|---|---|---|---|---|
| cave_waystation | 0 | 0 | 10 | 0 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| cave_into_dark | 0 | 1 | 4 | 0 | loss t12 | 0 / 0 / 0 / 0 / 0 / 0 |
| cave_fork | 0 | 2 | 73 | 0 | holds (survive) | 0 / 0 / 0 / 0 / 2 / 4 |
| cave_snare | 0 | 3 | 1 | 0 | loss t12 | 0 / 0 / 0 / 0 / 3 / 4 |
| cave_owlbear | 0 | 4 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| wood_wardline | 1 | 5 | 24 | 1 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| wood_moving | 1 | 6 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| wood_wisp_ring | 1 | 7 | 10 | 0 | loss t12 | 0 / 0 / 0 / 0 / 0 / 1 |
| wood_warden | 1 | 8 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| crags_standing_stones | 1 | 5 | 21 | 0 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| crags_the_herd | 1 | 6 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| crags_the_bellow | 1 | 7 | 10 | 0 | loss t12 | 0 / 0 / 0 / 0 / 0 / 1 |
| crags_moorlord | 1 | 8 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| mill_weir | 1 | 5 | 24 | 1 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| mill_hulk | 1 | 6 | 3 | 0 | holds (survive) | 0 / 0 / 0 / 0 / 0 / 1 |
| orchard_rows | 1 | 5 | 28 | 1 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| orchard_swarm | 1 | 6 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| fallow_hedgerow | 1 | 5 | 24 | 1 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| fallow_blight | 1 | 6 | 0 | 0 | loss t8 | 0 / 0 / 0 / 0 / 0 / - |
| cliffs_switchbacks | 2 | 9 | 34 | 1 | loss t9 | 0 / 0 / 0 / 2 / 3 / - |
| cliffs_scree | 2 | 10 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| cliffs_weeping_face | 2 | 11 | 17 | 0 | loss t12 | 0 / 0 / 0 / 2 / 0 / 2 |
| cliffs_stoneroc | 2 | 12 | 0 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| jdp_kings_word | 0 | 0 | 10 | 0 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| jdp_silent_birds | 0 | 1 | 5 | 3 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| jdp_weeping_stone | 0 | 2 | 0 | 0 | loss t9 | 0 / 0 / 1 / 0 / 2 / - |
| jdp_grey_writ | 0 | 3 | 0 | 0 | loss t8 | 0 / 0 / 0 / 0 / 2 / - |
| jrt_quarry | 1 | 4 | 11 | 0 | loss t10 | 0 / 0 / 0 / 0 / 2 / 4 |
| jrt_order_halls | 1 | 5 | 100 | 100 | 0% loss | 0 / 0 / 0 / 0 / - / - |
| jrt_better_than_goods | 1 | 6 | 5 | 0 | loss t7 | 0 / 0 / 0 / 0 / - / - |
| jrt_third_winter | 1 | 7 | 0 | 0 | loss t8 | 0 / 0 / 0 / 0 / 0 / - |
| jta_choosing_day | 2 | 8 | 4 | 0 | loss t10 | 0 / 0 / 2 / 3 / 6 / 9 |
| jta_rose | 2 | 9 | 0 | 0 | loss t7 | 0 / 0 / 0 / 2 / - / - |
| jta_kelvans_bridge | 2 | 10 | 9 | 1 | loss t7 | 0 / 0 / 0 / 2 / - / - |
| jta_library | 2 | 11 | 0 | 0 | loss t8 | 0 / 0 / 2 / 1 / 4 / - |
| js_shipyard | 3 | 12 | 0 | 0 | loss t8 | 0 / 0 / 0 / 2 / 3 / - |
| js_northern_reach | 3 | 13 | 1 | 0 | loss t7 | 0 / 0 / 0 / 2 / - / - |
| js_western_isles | 3 | 14 | 0 | 0 | loss t8 | 0 / 0 / 0 / 0 / 2 / - |
| js_harbor_mouth | 3 | 15 | 0 | 0 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |
| jgm_harvest_fair | 4 | 16 | 100 | 100 | 0% loss | 0 / 0 / 0 / 2 / - / - |
| jgm_the_friend | 4 | 17 | 0 | 0 | loss t8 | 0 / 0 / 0 / 2 / 3 / - |
| jgm_austis | 4 | 18 | 0 | 0 | loss t8 | 0 / 0 / 0 / 2 / 3 / - |
| jgm_echec | 4 | 19 | 0 | 0 | loss t9 | 0 / 0 / 0 / 2 / 2 / - |
| jso_petition | 5 | 20 | 3 | 0 | loss t9 | 0 / 0 / 2 / 3 / 6 / - |
| jso_crags_stone | 5 | 21 | 0 | 0 | loss t7 | 0 / 0 / 0 / 2 / - / - |
| jso_keeper | 5 | 22 | 100 | 100 | 0% loss | 0 / 0 / 0 / 0 / - / - |
| jso_fifth_stone | 5 | 23 | 0 | 0 | loss t9 | 0 / 0 / 2 / 2 / 4 / - |
| jsp_bruised_sky | 6 | 24 | 1 | 0 | loss t8 | 0 / 0 / 0 / 1 / 2 / - |
| jsp_falla_unbound | 6 | 25 | 0 | 0 | loss t9 | 0 / 0 / 0 / 0 / 3 / - |
| jsp_laeres_gambit | 6 | 26 | 9 | 0 | loss t8 | 0 / 0 / 2 / 3 / 3 / - |
| jpt_ashes | 7 | 28 | 0 | 0 | loss t9 | 0 / 0 / 0 / 1 / 3 / - |
| jpt_storytellers | 7 | 29 | 0 | 0 | loss t9 | 0 / 0 / 0 / 1 / 3 / - |
| jpt_grey_cowls | 7 | 30 | 0 | 0 | loss t8 | 0 / 0 / 0 / 0 / 2 / - |
| jpt_pearl | 7 | 31 | 0 | 0 | loss t9 | 0 / 0 / 0 / 0 / 2 / - |

## What it says

1. **Almost no ATK exists before turn 6.** The median one-turn ATK is 0 through turn 5 in nearly every fight,
   at every point in the campaign. The first reliable 2 ATK arrives around turns 6 to 8.
2. **Why: no recruit carries base ATK.** Every recruit's ATK is conditional (musters, War-Captain, anthems).
   Steady ATK only comes from creatures and siege/morale buildings, which sit behind a Conjurer, Builder or
   Siegeman gate and cost 4 to 10 Influence against 3 to 7 Influence a turn. Each fight starts with no
   permanents, so a lord buys them, waits for the reshuffle, then plays them.
3. **Deck growth barely helps.** The Aviary only sends recruits (people), so the personal deck grows in
   Influence and conditional combos, not ATK. The p=7 planned deck (13 recruits) shows the same early curve
   as the starter. The "come back stronger after side quests" promise has little to work with today.
4. **Today's chip rule is already hard on the minimum path.** Most fights are won 0 to 30% of the time; the
   three "survive" chapters (Order Halls, Harvest Fair, Keeper) are 100%. One strike at today's HP is about 0%
   everywhere, as the spec expected.
5. **Do-nothing loss turns** are in the table (M3). Many fights end on turns 7 to 9, before the ATK curve
   starts.

## Caveats

- The bot does not change the Auspice, send cards to Legend for deck thinning, use the Poison Room or Armory
  exchanges, or plan combo turns. A skilled human will beat it somewhat. It is a floor, not a ceiling.
- The planned deck assumes the minimum path. Side quests and fishing can add Brood or Armored Hound, which
  are real ATK; the bot can measure those with `deck=ids:...`.
- M4 (minutes per fight) is not measured; that needs a human.

## Rerun

    "<godot>" --headless --path "<project>" --script res://tools/solo_bot.gd -- fight=<mode|area|board|journey|all>
        deck=planned policy=all runs=200 turns=12 seed=1 out=<csv>

Run it with an isolated APPDATA so no real save is touched.
