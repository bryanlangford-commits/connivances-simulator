# The Early-ATK Gap in Quests: Options from the Card and Economy Layer

Owner: tcg-designer. Written 2027-01-01. Status: options for Bryan. No code or data has been changed.
Companion: `docs/design/ATK_GAP_OPTIONS_THREAT_LAYER.md` (pve-pressure-designer, written in parallel) owns
option D and anything about clocks, blows and loss turns. Evidence: `docs/design/QUEST_BOT_BASELINE_2027-01-01.md`.
Code citations are the Godot oracle, `C:\Work\claude code\Connivances_Godot\connivances`, branch `onboarding`.
Every predicted number below is marked **[MEASURE]**: it is my estimate, and the bot decides.

---

## 0. The short version

The gap has two parts. A fight needs a **floor** (some ATK from the first turns, so a small foe can fall early)
and a **slope** (ATK that climbs turn by turn, so the second and third foe fall later). Today there is neither.

| Rank | Option | What it gives | PvP footprint | Keeps "come back stronger"? |
|---|---|---|---|---|
| **1** | **B, as quest rewards:** a Welcome gift and one gift per finished quest line, each an existing creature or siege card, straight into the lord's deck | The **floor** | Only in "own deck" PvP; supply-capped | **Yes, directly.** This is the promise. |
| **2** | **A, the small version ("the levy"):** Swordsman and Footman trade 1 Influence for 1 Morale ATK | The **slope** | Yes, every mode; needs a PvP check | A little (a Warrior court now hits) |
| 3 | **E, earned Allies:** a quest-only roster of permanents you pick before a fight (C grown up, through the Hunter's Lodge) | The floor | **None** | Yes |
| 4 | C, authored allies per fight | The floor, first fights only | None | No, unless earned |
| 5 | D, later pressure (threat layer) | Time, not ATK | Depends | Neutral |
| Reject | A at full width (every Warrior +1) | A steep slope | Large | A little |

**Recommendation: ship B (rewards) and the small A together, then run the bot.** B alone gives a flat 2 that
never fells a 4. The levy alone gives a slope that starts too late in the first fight. Together they should reach
roughly **A40 of 2, 3, 3, 4 at turns 3 to 6** on the Waystation, against a target of **1, 2, 3, 4** [MEASURE].

---

## 1. The gap, in card terms

### 1.1 Why the first ATK lands on turn 6 to 8

Every point of steady ATK today has to travel this chain inside one fight:

1. Draw enough Influence to hire a **gate-opener** (Conjurer, Builder, Siegeman; 2 to 4 Influence) from the
   Hiring Fair. It goes to the discard.
2. Wait for the **reshuffle** (a 10-card deck reshuffles after turn 2).
3. Draw the gate-opener **and** 4 to 10 more Influence in the same hand. Buy the permanent (Hwacha 4, Brood 5,
   Catapult 6). It also goes to the discard.
4. Wait for the **second reshuffle**, draw it, and spend 1 Food to play it.

Two reshuffles between the first coin and the first blow, on a budget of 3 Food (3 plays) and 3 to 4 Influence a
turn. That is turn 6 to 8, exactly what the bot measured. The gates only apply at **buy** time
(`game_state.gd:2337-2353`, `_building_gate_ok`); a permanent already in the lord's deck plays from hand with no
gate. That single fact is why B works.

### 1.2 The game has already solved this once

The Sundering Stone tutorial hit the same wall and fixed it by seeding two Footmen and a Vanguard into the
starter (`ward_stone.gd:117-118`, `seed_starter_replace_da(["w10", "w10", "w9"])`). The Warrior Duel pre-deploys
Broods for the same reason. Putting ATK into the deck before the fight is a pattern this codebase already trusts.

### 1.3 The target

From the quest spec's one-strike bands (p=0 foes at 3 to 5, Waystation Boar 5 and Wolf 4):

| Turn | 3 | 4 | 5 | 6 |
|---|---|---|---|---|
| Spec placeholder A40 (section 4.3) | 1 | 2 | 3 | 5 |
| **Target A40 (planned deck)** | **1 or more** | **2 or more** | **3 or more** | **4 or more** |
| Target A20 (weak draw, no walls) | | | | **2 or more** |
| Today, measured | 0 | 0 | 0 | 0 |

The shape matters as much as the height: it should **climb about 1 a turn**. A flat line means every foe falls
the same turn, and one strike stops being a plan.

### 1.4 A correction to my own Strike measure

`DECK_STRENGTH_MEASURE.md` assumes Influence turns into ATK at 1/3 per turn over 3 turns, so "Strike = ATK +
Influence". The bot shows that conversion does not really start until turn 6 to 8. Strike therefore overrates
Influence-heavy decks early. It is fine for a replay nudge (which ships off), but I will re-fit `rho` and `t_ref`
against the bot once any option here lands. Noting it here so nobody builds on the old number.

---

## 2. Option A: recruits with a little base ATK

### 2.1 What it changes

Base ATK on a recruit is a **stat**, not rules text. The engine already adds a played card's `atk_generic` to the
pool (`game_state.gd:1377-1379`), and the card face already draws a stat row for it as "⚔ 1 Morale"
(`card_view.gd:312-320`). So A is pure data, with no UI, animation or art cost.

| Variant | Cards | Change | Purpose |
|---|---|---|---|
| A-full | all 11 Warriors, w1 to w11 | `atk_generic` 0 to 1 | Upper bound only. **Reject** (2.3). |
| A1 | Swordsman **w2**, Footman **w10** | `atk_generic` 0 to 1 | The levy, pure add |
| **A1b (recommended)** | Swordsman **w2**, Footman **w10** | `atk_generic` 0 to 1, **`inf` 2 to 1**, `effect1` "+2 Influence." to "+1 Influence." | The levy as a trade: a soldier brings a blade, not a purse |
| A-min | Swordsman **w2** only | as A1b | The provably capped fallback |

Card Power (`data/shop_economy.json` `power.rating`): w2 1 to 2, w10 1 to 2. Both stay inside the early Aviary
stage (max power 3).

### 2.2 Why these two

- **Swordsman and Footman are the plain soldiers.** Neither is a payoff core. Footman is the Muster's entry card;
  Swordsman is a buy trick. Their bodies swinging fits the Warrior fantasy of mass.
- **Not Pikeman (w1).** Pikeman draws the next Warrior. Base ATK on a draw engine chains: that is where a spike
  would come from.
- **Not Vanguard, Negotiator or War-Captain.** Those are the payoffs. War-Captain already gives +2 per other
  Warrior; it does not read base ATK, so the levy does not multiply it (`_muster_atk_for`, `game_state.gd:1513-1523`).
- **Trainer does not multiply it.** Trainer makes Farmers count as Warriors for musters and anthems. A Farm Hand
  under a Trainer does not gain a base stat it never had. The pitchfork mob keeps its own payoff (Pitchfork
  Volunteer f6, unchanged).
- **Dojo is separate.** Dojo pays per Warrior played, whatever that Warrior's stats.
- **Why trade the Influence (A1b over A1).** It keeps the card's total output the same, so the PvP economy barely
  moves, and it makes the card a real choice: tempo now (ATK) or the engine later (Influence toward a Catapult).
  That is a Challenge decision instead of a free upgrade.

### 2.3 The hard constraint: no 4 to 5 ATK in the early game

Bryan's words: Warriors must not "draw into 4 or 5 attack in the early game", and any new pipe must be provably
incapable of an early spike (`FACTION_IDENTITIES.md`). Worst cases, with 3 Food (3 plays) and the dup cap of 3:

| Deck | Worst early hand | A-full | A1 / A1b | A-min |
|---|---|---|---|---|
| Starter + Hiring Fair (every first fight) | 2 levies bought by turn 2, both drawn turn 3 | 3 (with a Footman's Muster) | **3** | 2 |
| Trimmed court deck (16 cards: 3 Footman, 3 Swordsman, starter) | 3 Footmen in the 3 plays | 6 plus Vanguard's Muster | **6** (about 2% of hands) | 3 |
| Same deck, the average hand | about 1.9 levies | about 3 | **about 2.4** | about 1.5 |

Honest reading: **A1b is safe on the starter path (3 at most by turn 3), but it is not provably under 4 in a
trimmed Warrior deck.** A-min is provably at or under 3 from levies in any hand. A-full breaks the rule outright.
Bryan should say whether "early game" means the Hiring Fair path (A1b passes) or any personal deck (only A-min
passes). Open question 1.

### 2.4 PvP and Creeping Doom impact

A card change is a change everywhere. Three things move:

1. **Turn-3 farm raids in PvP.** `attack_rival_permanent` (`game_state.gd:1134-1145`) lets a lord disable a
   rival's permanent by spending its DEF. The starter Rice Field is DEF 2. Today nobody has 2 ATK on turn 3, so
   nobody raids early. With the levy, two soldiers can knock out a rival's only farm on turn 3 and cut them from
   5 plays to 3. That is real rivalry (Fellowship) and on theme (a connivance), but it is also a feel-bad in a
   friends' game. It needs Bryan's call and a measured first-raid turn.
2. **Earlier monster kills.** Guarding monsters can be attacked (`attack_monster` accepts "field" or "guarding",
   `game_state.gd:3585`). A Ghoul Shaman (4) could fall on turn 4 to 5 instead of 8 or later, with its VP.
   Earlier action in a VP race is probably good, but it shifts who leads.
3. **Creeping Doom gets easier**, standalone and as the Journey finale, including the "Starter cards only"
   Challenge tiers (the levy is bought from the Fair, so the starter rule does not screen it out). The Challenge
   ladders were tuned without it.

Also: **the Sundering Stone must be retuned.** It seeds two Footmen, so the levy adds 2 ATK to the tutorial.
Either its foes' DEF rises by 1 to 2, or it seeds Vanguards instead.

**PvP check before shipping:** run the AI mirror soak (the v128 soak test harness) before and after, 50 matches,
and compare: first raid turn, first monster kill turn, match length, final VP spread, and how often the player
who raids first wins.

### 2.5 Identity and house rules

- **Faction identity:** fits "mass, not individual power" (every body swings a little). It also answers the
  standing note that Warriors are under-served on attack and that the ramp is "too narrow". The old rejection of
  "Warriors print ATK" was about magnitude (an 18-ATK turn); the levy's realistic yield is 2 to 3. It still
  touches a ruled idea, so it needs Bryan's explicit yes.
- **Keyword-first text:** clean. The ATK is a stat on the stat row. No new words, no restated rules.
- **Ride existing harms:** no penalty is added. The Influence trade is a cost on the card, not a punishment.

### 2.6 The promise

Partial. A Warrior letter to the Aviary now sends soldiers who hit, so a Warrior court does grow in ATK. Other
orders do not. The levy is mostly a Hiring Fair fix, the same for every lord, which is why it is the slope and
not the promise.

### 2.7 Bot test

Scratch copy of the Godot repo. In `data/cards.json`:

```
A1b:  w2  "inf": 1, "atk_generic": 1, "effect1": "+1 Influence."
      w10 "inf": 1, "atk_generic": 1, "effect1": "+1 Influence."
A1:   w2, w10  "atk_generic": 1          (inf stays 2)
A-min: w2 only, as A1b
A-full: w1 to w11 "atk_generic": 1       (upper bound only)
```

Optional, in `data/shop_economy.json` `power.rating`: `"w2": 2, "w10": 2`.

Runs: `fight=all deck=planned policy=all runs=200 turns=12 seed=1`, and `fight=cave_waystation deck=starter`.
The bot already scores printed ATK (`_solo_score`, non-permanent ATK x3), so it will buy and keep levies.

**Expected, Waystation, A40 at turns 3 / 4 / 5 / 6 [MEASURE]:**

| Variant | t3 | t4 | t5 | t6 |
|---|---|---|---|---|
| Today | 0 | 0 | 0 | 0 |
| A-min | 0 to 1 | 1 | 1 | 1 to 2 |
| **A1b** | **1** | **1** | **1 to 2** | **2** |
| A1 | 1 | 1 to 2 | 2 | 2 to 3 |
| A-full | 1 | 2 | 2 to 3 | 3 |

A1b alone is the right shape (a slope) but too low in the first fight. It needs a floor under it.

### 2.8 Fun lens

- **Serves:** Challenge (tempo now or engine later, on every levy), Fantasy (the soldiers actually fight),
  Sensation (the first fell lands on turn 3 or 4 instead of 8). Fellowship, as rivalry, if early raids stay.
- **Costs:** Fellowship, as a feel-bad, if a friend loses their only farm on turn 3. Discovery slightly: the Muster
  was a thing you found; now a Footman hits even alone.

---

## 3. Option B: creatures and siege into the lord's deck

### 3.1 What it changes

A creature or siege card in the personal deck skips the whole chain in 1.1. No gate, no purchase, no second
reshuffle: draw it, pay 1 Food, and it gives ATK every turn after. In an 11-card deck it is on the board by turn 2
in about 91% of fights and by turn 3 in all of them.

**The gift pool (existing cards only: no new art, text or UI):**

| Card | Gives | Rarity / Power today | Note |
|---|---|---|---|
| Brood j1 | +2 Creature, DEF 2 | uncommon / 3 | already a fishing tome |
| Armored Hound j2 | +2 Creature, DEF 3 | uncommon / 3 | already a fishing tome |
| Hwacha bg17 | +1 Siege | uncommon / 3 | counts for Siegeman |
| Encampment bg19 | +1 Morale (Morale cap 3) | uncommon / **5** | rating too high; propose **3** |
| Granary bg14 | +1 Morale, stores Food | uncommon / **5** | rating too high; propose **3** |
| Catapult bg4 | +2 Siege | rare / 4 | later gifts only (p 2 or more) |
| Owl Familiar j11 | +1 Creature | rare / 4 | later gifts only |

Encampment and Granary at 5 are leftovers of the stat-derived seed; +1 Morale under a cap of 3 is not a power-5
card. They matter here only because a 5 would hide them from the early Aviary stage and inflate Deck Power.

**Three ways to deliver it:**

| Route | How | Rulings it touches | Build |
|---|---|---|---|
| **B3, the Welcome gift** | Finishing Welcome to Theipeann lets the lord choose one of **Brood (Creature), Hwacha (Siege), Encampment (Morale)**, straight into the deck | None | Small: `grant_welcome_reward` (`meta_progress.gd:499`) plus `grant_card` / `add_to_deck` (`:826`, `:900`), and a three-card pick |
| **B2, quest-line gifts** | The **first** clear of each board quest line grants one named gift from the pool, straight into the deck, with a line of story ("The Waystation keeper sends his old hound after you") | None | Small: the same two calls on area completion |
| B1, a Quartermaster letter | A sixth Aviary order: the King sends engines of war, not people | **Conflicts** with "the Aviary sends recruits only (people)" (2026-12-15) | Small, but `_recruit_ids_by_guild` reads recruits only (`meta_progress.gd:1398`) |

**Recommendation: B3 plus B2.** They need no new ruling, they are rewards rather than purchases, and their supply
caps itself: one Welcome gift plus one per board quest line is at most 8 gifts for a lord who has done everything.
B1 stays open as a later choice for Bryan.

Suggested gifts per line (lore-keeper names and voices them): Owlbear Cave, Armored Hound; Magic Forest, Owl
Familiar; The Crags, Encampment; Drowned Mill, Hwacha; Blighted Orchard, Brood; Blackfallow, Granary; NE Cliffs,
Catapult. Matching a gift to a later boss's weakness (Creature for the Owlbear, Siege for the Stoneroc, Morale for
the Moorlord) is a nice Discovery hook if lore-keeper wants it.

### 3.2 Economy: price by the service

- A gift is a **recurring service**: about 2 ATK every turn once it lands, worth far more in a quest than a
  recruit's 2 Influence a play. That is why B3 and B2 are **rewards, not purchases**. They cost no Standing, so they
  do not touch the 30 / 6 / 16 Standing ladder or the Aviary's pace.
- If B1 is ever built, price it by its service, not its rarity: my starting point for economy-designer is a
  **24 Standing** letter (against 16), a **3-card** offer (against 5), and the same power stages.
- Deck Power (the average) rises with each gift (rated 3), so PvP matchmaking sees it. That is honest: it is
  real strength.
- No new deck rule. The supply (at most 8) is the cap; the existing dup cap (3) stays.

### 3.3 What it breaks or risks

1. **PvP with "own deck".** A lord with three gifts brings 4 to 6 ATK by turn 2 or 3: early raids and early
   monster kills, like A but only for that lord. Existing levers: the host's **Starter** deck rule, Deck Power
   matchmaking, and the supply cap. The door is already open: fishing can put Brood, Armored Hound and Catapult
   into decks today (`FISHING_LOOT_AND_ACQUISITION.md` 2A). B widens it; it does not invent it.
2. **Creeping Doom:** the Journey finale runs the lord's deck, so it gets easier for a lord with gifts. That is the
   promise working. Standalone Challenge tiers with "Starter cards only" are untouched. Monsters there target
   permanents first, so gifts also give the monsters something to hit: a real harm that already exists.
3. **Conjurer identity.** Creatures in the Conjuration market bring possessions with them
   (`SOURCE_OF_TRUTH.md` 2026-12-29). A gifted Brood arrives tame. I would **not** bolt a possession onto gifts
   (that is inventing a penalty). Instead: keep creature gifts to one or two of the pool, and let the wild magic
   stay the Conjurer's price for more.
4. **Builder identity:** a plus. "Their engines of war can be wielded easily by other factions."
5. **Dilution.** A gift's reach falls as the deck grows (about 50% by turn 3 in a 20-card deck). The bot saw the
   p=7 planned deck (23 cards) keep the starter's curve. That is honest deck-building: a lean deck sees its gifts,
   and Expression lives in that trim.
6. **The very first fight.** Only B3 reaches the Waystation: the planned deck there has no Aviary recruits yet.

### 3.4 The promise

**Strongest of any option.** Every finished side quest puts a new ATK source in the deck, so the next first clear
(fixed, authored HP) really is easier. That is exactly "go do some side quests and come back", and it feeds the
replay floor F(p) honestly: pve-pressure-designer should measure F(p) with gifts in the expected deck.

### 3.5 Bot test

No data edits needed: the bot's `deck=ids:` adds any card to the starter, and `_make_instance` builds buildings and
conjurations like recruits. Each treatment has a control with the same recruits and no gift.

```
B3, first fights (k 0 to 2):
  fight=cave_waystation | cave_into_dark | jdp_kings_word | jdp_silent_birds
  deck=ids:j1      deck=ids:bg17      deck=ids:bg19      deck=ids:j2
  control: deck=starter

B2, p=1 fights (Welcome gift + Owlbear gift + 3 stand-in recruits), one run per area:
  fight=northern_wood | the_crags | drowned_mill | blighted_orchard | blackfallow | journey_raising_theipeann
  deck=ids:bg19,j2,w10,b1,c1      control: deck=ids:w10,b1,c1

B2, p=2 fights (three gifts + 5 stand-ins):
  fight=northeast_cliffs | journey_two_apprentices
  deck=ids:bg19,j2,j11,w10,b1,c1,a3,f1      control: deck=ids:w10,b1,c1,a3,f1

Dilution check (gifts in a 25-card deck):
  deck=ids:j1,bg17,w10,w10,w1,w4,b1,b3,c1,c3,a3,a10,f1,f3,f5     control: the same without j1,bg17
```

Use the same `policy=all runs=200 turns=12 seed=1`. Optional data hygiene in `shop_economy.json`: `"bg19": 3,
"bg14": 3`. The `ids:` decks leave out the planned Aviary picks on purpose, so treatment and control differ only
by the gifts; read them as a lower bound.

**Expected, Waystation, A40 at turns 3 / 4 / 5 / 6 [MEASURE]:**

| Deck | t3 | t4 | t5 | t6 |
|---|---|---|---|---|
| Today | 0 | 0 | 0 | 0 |
| + Hwacha (bg17) | 1 | 1 | 1 | 1 |
| + Encampment (bg19) | 1 | 1 | 1 | 1 |
| + Brood (j1) | 2 | 2 | 2 | 2 |
| p=1 stand-in, two gifts | 2 to 3 | 3 | 3 | 3 to 4 |

A gift is a **floor**: flat, early and reliable. It cannot fell a 4 alone. It needs a slope on top.

### 3.6 Fun lens

- **Serves:** Narrative (each gift is a story you carry out of the quest), Expression (which gift at Welcome;
  whether to trim around your gifts), Challenge (the early turns become real decisions), Discovery (matching a
  gift to a weakness), Fantasy (the Waystation's hound runs with you).
- **Costs:** Fellowship, a little, in "own deck" PvP if a veteran's gifts outgun a new friend; the Starter rule is
  the answer. Conjurer Fantasy, a little, if creature gifts are too common.

---

## 4. Option C: start quest fights with ATK in place

**What:** a fight begins with a permanent already in the lord's Kingdom: an authored ally ("the Waystation's
watch-hound stands with you"), a camp, or a stronger Hunter's Lodge boon. Precedents: the tutorials' `after_draw`
gift and the Duel's pre-deployed Broods. The Lodge's `atk_t1` pays on **turn one only** (`game_state.gd:527-528`),
which is useless against one-strike foes; an ATK boon has to last.

**Risks and fit:**
- **PvP: none**, if it rides the Lodge's gate (quest launches only, never networked; `game_state.gd:514`). Note the
  Journey's Creeping Doom finale is a quest launch, so it would get the ally too.
- **The promise:** no, if allies are authored per fight (every lord gets the same one). Yes, only if earned.
- **Build:** code per fight, plus a pick or announcement in the briefing. Not data-testable. A bot proxy needs a
  new argument (`kingdom=j1`, place the card in the Kingdom after setup; about ten lines in `tools/solo_bot.gd`).
  Until then, `deck=ids:j1` on an 11-card deck is C with a one-turn lag.
- **Expected:** a Brood in play from turn 1 gives A40 2 / 2 / 2 / 2, the same floor as B3 but certain [MEASURE].
- **Fun:** Narrative (a named ally) and Challenge in the first fights; no Expression unless the lord picks it.

Use C for **specific story fights** where an ally is the point of the chapter. As a general fix, E does it better.

---

## 5. Option D: push pressure later (card-layer view only)

D is the threat layer's; see the companion doc. From the card side:

- D alone buys **time, not decisions**. Turns 1 to 5 would still have nothing to strike with, so a fight gets
  longer without getting more interesting. That costs Submission (dead turns) and adds no Challenge.
- D is the right partner for the ruled Fix 1 (arrivals show a turn early), and for making sure the **first blow
  lands no earlier than the turn the floor arrives**. With B3 that is turn 2 to 3.
- **PvP:** none if it is quest-only. Creeping Doom is its own tuning.

---

## 6. Option E: earned Allies (a quest-only roster)

**What:** C, earned. Quest-line clears and Lodge trophies add an existing permanent (the B pool) to an **Allies**
roster (working name; "Retinue" is taken by c4). Before a quest fight the lord picks one ally, and it starts in the
Kingdom. At p 3 or more, two.

**Why it is interesting:** no dilution (it never sits in the deck), **zero PvP footprint** (it never enters a
deck), and a real pre-fight choice: pick Creature for the Owlbear, Siege for the Stoneroc, Morale for the Moorlord.
The Seer's reveal of a weakness becomes something you act on before the fight, not just during it.

**Why it is third:** it is a new system, with a roster save, a pre-fight pick screen and Kingdom seeding, where B
reuses the deck. It also cuts against the project's "build general, not per mode" habit. And a guaranteed ally
from turn 1 can make early turns solved if the floor gets too high.

**Bot proxy:** the same `kingdom=` argument as C. **Fun:** Expression (one of our thinnest dials), Discovery,
Narrative, Challenge. Cost: Sensation only if the pick screen is clunky.

Pick E over B if Bryan wants the quest fix to never touch PvP at all.

---

## 7. Combinations

| Combo | Floor | Slope | Expected Waystation A40 t3-t6 [MEASURE] | Verdict |
|---|---|---|---|---|
| **B3 + B2 + A1b** | gifts | levy + Fair | **2 to 3 / 3 / 3 / 4** | **Recommended.** Meets the target with a climb. |
| B3 + B2 + A-min | gifts | Swordsman + Fair | 2 / 2 to 3 / 3 / 3 to 4 | If Bryan wants the provable cap |
| B3 + B2 alone | gifts | Fair (turn 6+) | 2 / 2 / 2 / 2 | Flat; foes all fall on turn 6 to 8 |
| E + A1b | ally | levy + Fair | 3 / 3 / 3 / 4 | The no-PvP-leak version of the pick |
| A1b + D | none | levy | 1 / 1 / 1 to 2 / 2 | Slope with time, but a bare first three turns |
| A-full | none | steep | 1 / 2 / 2 to 3 / 3 | Fails the Warrior spike rule |

The pve spec's first-clear bands (p=0 foes at 3 to 5) fit the recommended combo: the first striker (3 to 4) falls
on turn 3 to 4, the second (4 to 5) on turn 5 to 6.

---

## 8. Ranked recommendation

1. **B3 + B2: a Welcome gift and quest-line gifts.** Existing cards, straight into the deck, first clear only.
   The floor, and the promise itself. No ruling conflicts; small build.
2. **A1b: the levy** (Swordsman and Footman: 1 Influence traded for ⚔1 Morale). The slope. Data only. Ship it only
   after the PvP mirror soak and the Sundering Stone retune; if the spike rule means any personal deck, use
   A-min instead.
3. **E: earned Allies**, if Bryan wants zero PvP footprint. Better long-term fit for boss weaknesses, more to build.
4. **C** for individual story fights that want a named ally.
5. **D** as the threat layer's partner: Fix 1 plus a first blow no earlier than the floor. Not a fix on its own.
6. **Do not ship** A-full, or B1 without a ruling on the Aviary's recruits-only rule.

Order of work: run the bot configs (section 9) first; they need no code. If B3 plus A1b lands near 2 / 3 / 3 / 4,
hand the measured curve to pve-pressure-designer for the first-clear HP, and to qa-lead for the PvP soak.

---

## 9. Bot run sheet

All runs: `--headless --path <scratch project> --script res://tools/solo_bot.gd -- policy=all runs=200 turns=12
seed=1 out=<csv>`, with an isolated APPDATA.

| # | Data edits (scratch copy) | Deck / fight args | Compares against |
|---|---|---|---|
| R1 | A1b (2.7) | `fight=all deck=planned` | the 2027-01-01 baseline |
| R2 | A1b | `fight=cave_waystation deck=starter` | baseline starter |
| R3 | A-min (2.7) | `fight=all deck=planned` | R1 |
| R4 | A1 (2.7) | `fight=all deck=planned` | R1 (is the Influence trade worth it?) |
| R5 | A-full (2.7) | `fight=cave_waystation deck=planned` | upper bound only |
| R6 | none | B3 rows (3.5) | `deck=starter` |
| R7 | none | B2 p=1 and p=2 rows (3.5) | their controls |
| R8 | none | dilution rows (3.5) | its control |
| R9 | A1b | B3 and B2 rows (3.5) | R6, R7 (the recommended combo) |
| R10 | C / E proxy | needs `kingdom=j1` in the bot (not built) | R6 |

PvP (qa-lead, not the solo bot): the v128 AI mirror soak, 50 matches, before and after A1b, and with gift decks
under "own deck": first raid turn, first monster kill turn, match length, VP spread. Creeping Doom is not measured
by the solo bot yet; extending it to `portal_guardians` would let us check the Challenge ladders too.

---

## 10. Open questions for Bryan

1. **The Warrior spike rule.** Does "no 4 to 5 ATK early" mean the Hiring Fair path (the levy passes at 3 by turn
   3) or any personal deck (only Swordsman alone passes)? My lean: the Fair path, since a trimmed all-Warrior deck
   is a lord's own project.
2. **Is the levy inside the old "Warriors print ATK" rejection?** I read that ruling as being about size (18 ATK);
   the levy is 2 to 3. It needs your yes either way.
3. **Turn-3 farm raids in PvP.** With any early ATK, a rival's Rice Field (DEF 2) can be knocked out on turn 3. Is
   that the rivalry you want, or should the starter farm be sturdier (DEF 3) so raids start a turn later?
4. **The Welcome gift:** a free choice of Brood, Hwacha or Encampment? Or fixed by the lord's first Aviary order?
5. **Quest-line gifts:** one per board quest line on first clear, straight into the deck? And should Journey arcs
   give them too, or only the board (so side quests are where you get stronger)? My lean: board only.
6. **The Aviary's recruits-only rule:** keep it (my lean), or open a Quartermaster order later at a service price?
7. **Gifts in "own deck" PvP:** fine as is (the host can force Starter), or should gifts be quest-only cards?
8. **Rating hygiene:** Encampment bg19 and Granary bg14 from 5 to 3, and Swordsman w2 and Footman w10 from 1 to 2
   if the levy ships?
9. **E (earned Allies):** worth building later as the boss-weakness choice, or is B enough?
