# Early-ATK Gap: Bot Results for Options A to D (2027-01-01)

Measured with `tools/solo_bot.gd` (Godot repo, onboarding) against the proposals in
`cards/ATK_GAP_OPTIONS_CARD_LAYER.md` (tcg-designer) and `ATK_GAP_OPTIONS_THREAT_LAYER.md`
(pve-pressure-designer). 200 runs per fight per config, seed 1, planned deck (minimum path). Every change was
applied in memory or in a scratch script only; no game file changed. Baseline: `QUEST_BOT_BASELINE_2027-01-01.md`.

## 1. Card layer, all 55 quest fights, today's chip rule and today's HP

Configs:
- **base**: the game today.
- **levy** (A1b): Swordsman w2 and Footman w10 trade 1 Influence for 1 Morale ATK.
- **a1**: w2 and w10 gain 1 Morale ATK, Influence unchanged.
- **afull**: every Warrior w1 to w11 gains 1 Morale ATK (upper bound only).
- **gift_brood / gift_hwacha / gift_camp** (B): one Welcome gift in the deck (Brood j1, Hwacha bg17, Encampment bg19).
- **combo**: levy plus the Brood gift.
- **ally_brood** (C/E stand-in): a Brood already standing in the Kingdom at the start of every fight.

| Config | Mean win% (all 55) | Board | Journey | Fights won 50%+ | Median A40 t1/t3/t4/t5/t6 |
|---|---|---|---|---|---|
| base | 12 | 12 | 12 | 4/54 | 0 / 0 / 0 / 0 / 0 |
| levy | 13 | 14 | 12 | 4/54 | 0 / 0 / 0 / 0 / 1 |
| a1 | 14 | 16 | 13 | 4/54 | 0 / 0 / 0 / 0 / 1 |
| afull | 18 | 23 | 15 | 6/54 | 0 / 0 / 0 / 1 / 2 |
| gift_brood | 32 | 37 | 27 | 16/54 | 0 / 2 / 2 / 2 / 2 |
| gift_hwacha | 21 | 25 | 17 | 11/54 | 0 / 1 / 1 / 1 / 1 |
| gift_camp | 20 | 23 | 18 | 10/54 | 0 / 1 / 1 / 1 / 1 |
| combo | 34 | 40 | 29 | 16/54 | 0 / 2 / 2 / 2 / 3 |
| ally_brood | 35 | 39 | 32 | 17/54 | 2 / 2 / 2 / 2 / 2 |

| Fight | base | levy | a1 | afull | gift_brood | gift_hwacha | gift_camp | combo | ally_brood |
|---|---|---|---|---|---|---|---|---|---|
| cave_waystation | 10 | 11 | 11 | 15 | 91 | 48 | 42 | 94 | 96 |
| cave_into_dark | 4 | 5 | 8 | 20 | 13 | 6 | 6 | 23 | 14 |
| cave_fork | 73 | 77 | 76 | 83 | 100 | 93 | 89 | 100 | 100 |
| cave_snare | 1 | 1 | 0 | 1 | 1 | 2 | 2 | 2 | 3 |
| cave_owlbear | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| wood_wardline | 24 | 30 | 31 | 45 | 93 | 59 | 52 | 96 | 96 |
| wood_moving | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| wood_wisp_ring | 10 | 12 | 15 | 34 | 22 | 16 | 16 | 28 | 22 |
| wood_warden | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| crags_standing_stones | 21 | 25 | 28 | 36 | 91 | 54 | 47 | 94 | 95 |
| crags_the_herd | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| crags_the_bellow | 10 | 12 | 15 | 34 | 22 | 16 | 16 | 28 | 22 |
| crags_moorlord | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mill_weir | 24 | 30 | 31 | 45 | 93 | 59 | 52 | 96 | 96 |
| mill_hulk | 3 | 5 | 6 | 17 | 12 | 5 | 5 | 15 | 15 |
| orchard_rows | 28 | 31 | 35 | 48 | 95 | 66 | 56 | 98 | 99 |
| orchard_swarm | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| fallow_hedgerow | 24 | 30 | 31 | 45 | 93 | 59 | 52 | 96 | 96 |
| fallow_blight | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| cliffs_switchbacks | 34 | 38 | 42 | 55 | 91 | 64 | 62 | 93 | 99 |
| cliffs_scree | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| cliffs_weeping_face | 18 | 24 | 29 | 49 | 40 | 29 | 29 | 47 | 38 |
| cliffs_stoneroc | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jdp_kings_word | 10 | 11 | 11 | 15 | 91 | 48 | 42 | 94 | 96 |
| jdp_silent_birds | 5 | 7 | 9 | 13 | 100 | 56 | 43 | 100 | 100 |
| jdp_weeping_stone | 0 | 0 | 1 | 2 | 1 | 1 | 2 | 3 | 1 |
| jdp_grey_writ | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jrt_quarry | 11 | 12 | 15 | 21 | 68 | 32 | 27 | 74 | 77 |
| jrt_order_halls | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| jrt_better_than_goods | 5 | 6 | 9 | 15 | 75 | 23 | 14 | 84 | 100 |
| jrt_third_winter | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jta_choosing_day | 4 | 17 | 18 | 52 | 10 | 9 | 79 | 23 | 14 |
| jta_rose | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 7 | 14 |
| jta_kelvans_bridge | 9 | 12 | 11 | 20 | 87 | 30 | 25 | 91 | 100 |
| jta_library | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| js_shipyard | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 3 | 10 |
| js_northern_reach | 1 | 1 | 1 | 1 | 11 | 1 | 1 | 16 | 32 |
| js_western_isles | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| js_harbor_mouth | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jgm_harvest_fair | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| jgm_the_friend | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |
| jgm_austis | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| jgm_echec | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jso_petition | 3 | 4 | 5 | 8 | 36 | 8 | 8 | 41 | 50 |
| jso_crags_stone | 0 | 0 | 0 | 1 | 4 | 0 | 0 | 8 | 22 |
| jso_keeper | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| jso_fifth_stone | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 |
| jsp_bruised_sky | 1 | 1 | 2 | 3 | 13 | 2 | 1 | 16 | 37 |
| jsp_falla_unbound | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jsp_laeres_gambit | 9 | 11 | 11 | 15 | 38 | 23 | 11 | 37 | 28 |
| jpt_ashes | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 3 |
| jpt_storytellers | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jpt_grey_cowls | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| jpt_pearl | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |


Reading it: the **levy barely moves anything** (+1 point), and even every Warrior at +1 ATK only reaches 18%.
Warriors are not permanent and each play costs Food, so they rarely stack early. **One creature in the deck
(the Brood gift) nearly triples the mean win rate** (12% to 32%) and lifts the early ATK line to 2 from turn 3.
A standing ally does about the same, one turn sooner. Note these are one gift; the card-layer doc's full
plan adds a gift per finished quest line, which compounds later.

## 2. Threat layer, two representative fights

| Config | What changed | Waystation chip | Waystation one strike | Ravens chip | Ravens one strike |
|---|---|---|---|---|---|
| base | the game today | 10% | 0% | 5% | 3% |
| C | a lent ally only (Hwacha siege 1 / Owl Familiar creature 1) | 59% | 1% | 83% | 19% |
| D | later pressure only (Waystation: 2 grace turns; Ravens: arrivals 4/5/7/8, cap 4, survive 10) | 50% | 2% | 70% | 39% |
| D1 | D plus one-strike HP (Waystation Wolf 3, Boar 4 +/- 1; Ravens 2, Matriarch 5 +/- 1) | 87% | 64% | 88% | 87% |
| **CD** | ally 2 ATK, 1 grace turn, one-strike HP (Waystation Wolf 2, Boar 5 +/- 1; Ravens per the threat doc R-CD) | 100% | **84%** | 89% | **86%** |
| CD, ally alone | the CD fight with the deck never played | | 0% | | 0% |

Reading it: under one strike, **no single lever is enough**. An ally alone or later pressure alone stays near
0 to 40%. The pve designer's pick, **ally plus one grace turn plus one-strike HP**, reaches 84 to 86%, and the
"ally alone must lose" rule holds (0% in both fights). D1 (later pressure plus lower HP, no ally) is the
runner-up at 64 to 87%, with longer fights (mean end turn about 10).

## 3. Caveats

- The bot is a floor: no Auspice play, no Legend thinning, no combo planning.
- Allies here are stand-ins (real cards in the Kingdom), so harassment could disable them; neither test fight
  harasses. The real ally would be a fight-only card.
- The "arrivals a turn early" and "living foes deal the damage" fixes are not in these runs (they need code).
- PvP and Creeping Doom were not measured. Any card-layer change (A or B) reaches them; C and D do not.
