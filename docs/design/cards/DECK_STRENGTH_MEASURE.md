# Deck Strength: how we measure a lord's deck

Owner: tcg-designer. Written 2027-01-01. Status: spec, not built.
Companion to `docs/design/QUEST_COMBAT_AND_REPLAY_SPEC.md` (pve-pressure-designer), which owns how quest HP
scales. This doc only supplies the measures that spec reads.
Supersedes the "sum of Power" matchmaking hook in `SHOP_ROTATION_AND_POWER.md` section 2 (Bryan's 2027-01-01
ruling: average, not sum).

All code citations are the Godot oracle, `C:\Work\claude code\Connivances_Godot\connivances`, branch `onboarding`.

## Bryan's rulings (2027-01-01)

- The HP nudge reads **Strike**, only goes up, and ships switched off.
- **Deck Power stays hidden.** Do not show it on the Your Deck screen (obfuscated); it is an internal measure.
- **0 is a legal rating**, and starters are 0 by rule. BUILT: `card_power()` in `scripts/meta_progress.gd`.
- **Your Spell Book** rates 4, or 5 with Deeper Reading or an ATK inscription. BUILT: `spellbook_power()`.
- **Brood j1 and Armored Hound j2** re-rated 5 to 3. BUILT in `data/shop_economy.json`.
- `deck_power()` now returns the average (a float). BUILT, test `tests/test_deck_power_v153.gd`.

## The short version

We keep two numbers, because they answer two different questions.

| Measure | Question it answers | Use it for |
|---|---|---|
| **Deck Power** (the average Card Power) | How good are the cards in this deck? | The Your Deck screen, PvP matchmaking, the Aviary as a soft signal |
| **Strike** (expected ATK on a mid-quest turn) | How hard does this deck hit? | The quest HP replay nudge |

Recommendation: quest HP keys off **Strike**, not Deck Power. No blend. Reasons in section 2.

---

## 1. Deck Power: the average, as ruled

### Definition

```
Deck Power = ( sum of card_power(id) over every card in the deck ) / ( number of cards in the deck )
```

- Every copy counts (a deck list is a flat id array with duplicates as copies; `MetaProgress.base_deck()`,
  `scripts/meta_progress.gd:821-827`).
- `card_power(id)` is the existing 1..5 rating from `data/shop_economy.json` `power.rating`, read at
  `scripts/meta_progress.gd:727-732`.
- The five starters (kn, da, rf, fh, ai) score **0**, the base game's power. Today they already read 0, but only
  by accident of plumbing: they have no rarity, so `card_power` returns 0 before it ever looks at the rating
  (`meta_progress.gd:728-730`). See section 4 for why that should become an explicit rule.
- Shown to one decimal (1.2, not 1 or 12). Range 0.0 (pure starter) to 5.0.
- Measured on the deck the match actually loads, not the saved list. `_apply_profile_base_deck()` silently falls
  back to the starter when the saved deck is empty or illegal, or when a "Starter cards only" challenge tier is
  running (`scripts/game_state.gd:634-650`, the challenge check at 640-641). Score what was shuffled.

Today's `deck_power()` returns an integer **sum** (`meta_progress.gd:735-741`) and has no callers anywhere in
the repo (the only other reads of `card_power` are the price nudge at 697 and the Aviary gate at 1433). Changing it
to return the average is safe.

### Worked examples

| Deck | Cards | Sum | **Deck Power** |
|---|---|---|---|
| A. Starter only (kn x2, da x5, rf, fh, ai) | 10 | 0 | **0.0** |
| B. Starter + 2 early Aviary recruits: Footman w10 (1) + Channeler a3 (3) | 12 | 4 | **0.3** |
| C. Trimmed to 10: kn x2, Vanguard w9 x3 (4), Footman w10 x3 (1), War-Captain w11 (5), Negotiator w4 (2) | 10 | 22 | **2.2** |
| D. Bloated 40: starter + every pick kept (w10 x3, w1 x3, a3 x3, a10 x3, c1 x2, f1 x3, f3 x2, b1 x3, c7 x3, w9 x3, a7 x2) | 40 | 70 | **1.75** |

The sum would call deck D (70) more than three times as strong as deck C (22). The average calls C the stronger
deck, which matches how deck-builders play: a lean deck sees its best cards more often.

### What it is good for

- **The Your Deck screen.** One readable number beside the card count. The status line already exists at
  `scripts/deck_builder.gd:113-114` ("10 / 50 cards · 30 Standing"); add "Deck Power 1.2". It moves when you add
  or trim, so it teaches that trimming matters without a tutorial line.
- **PvP matchmaking.** Pairing lords of similar average is fair in the way that matters for a VP race: card
  quality. Padding a deck to look weak also makes it weaker (dilution is real in a deck-builder), so the average
  is hard to smurf.
- **The Aviary, as a soft signal only.** The Aviary gates each recruit by its own power against the progression
  stage (`shop_economy.json` `aviary.stages`, `meta_progress.gd:1409-1438`). Keep that. Do **not** gate the
  Aviary on Deck Power: the average rises with every recruit you keep, so a gate would close the door on the
  lords doing best, which is a penalty, not a kind of fun. An optional nicety later: make sure each King's reply
  holds at least one recruit above your current average, so a letter never feels like a step down.

---

## 2. Is Card Power the right input for quest HP? No. Use Strike.

Card Power rates awesomeness: flexibility, engines, services, VP. A one-strike MINION only asks one thing: can
this deck put enough ATK in one turn's pool? Those are different. Two decks with the same Deck Power:

| 20-card deck (starter + 10 recruits) | Deck Power | Strike | Strike Index |
|---|---|---|---|
| Warriors: Pikeman w1 x3, Footman w10 x3, Vanguard w9 x3, War-Captain w11 | 1.15 | 9.7 | 2.4 |
| Service: Seer a10 x3, Channeler a3 x3, Cleric c7 x2, Exorcist c6 x2 | 1.10 | 6.0 | 1.5 |

If Deck Power drove HP, taking a Seer (Power 3, no ATK) would make minions tougher without making you hit
harder. That punishes exactly the off-plan picks that make decks personal (Expression). Strike does not.

### How ATK actually reaches a quest foe (what the measure has to model)

- ATK lives in three pools: Creature, Siege, Morale (`gs.atk_creature / atk_siege / atk_generic`). They reset
  every turn to what your Kingdom's permanents give (`game_state.gd:807-812`, `_kingdom_atk()` at 3500-3513),
  so a pool is already "use it or lose it" per turn.
- Cave beasts can be typed: a beast `woundedBy` creature, siege or generic reads only that pool; `any` reads the
  sum (`scripts/antagonists/cave_base.gd:10-11`, `_pool_for` at 236-241). Bosses take a soft x2 from their
  weakness type (Owlbear Creature, `cave_owlbear.gd:17` and 149-161; Stoneroc Siege; Moorlord Morale).
- Hand is 5 (`OPENING_HAND`, `game_state.gd:79`; +1 under Mystic at 2897-2898).
- **Every non-spell play costs 1 Food** (`game_state.gd:1198-1219`), and you start each turn with 3 Food plus
  farm output (`BASE_FOOD`, `game_state.gd:80`). Food, not hand size, is often the real cap on plays.
- Caves run the lord's own deck **and** a live market (`cave_base.gd:28-38`). Almost every personal recruit gives
  Influence, not ATK; the lord turns that Influence into Siege engines, beasts and Morale buildings bought
  mid-fight. So the personal deck mostly kills **through the market**. A measure that only summed printed ATK
  would score the starter deck 0 and every Farmer deck 0, which is wrong.

### The Strike measure

One pure function. Inputs: the loaded deck's card dictionaries (so the bound Spell Book's inscriptions are
already folded in via `spellbook_card()`, `meta_progress.gd:2389`), plus five dials.

| Dial | Default | Grounding |
|---|---|---|
| `H` hand size | 5 | `OPENING_HAND` |
| `F0` base Food | 3 | `BASE_FOOD` |
| `t_ref` reference turn | 4 | a mid-quest turn (a guess; confirm against bot runs of the cave stages) |
| `rho` market ATK per Influence | 1/3 | Hwacha 4 Inf for 1 Siege, Catapult 6 for 2, Trebuchet 8 for 3, Brood and Armored Hound 5 for 2 Creature, Tiger 8 for 3, Armory 4 for 1 (2 for 1 with the set) |
| `B` assumed board for board-counting anthems | 1 creature, 1 siege | what a lord has usually bought by turn 4 |

Steps:

1. **Cards.** `N` = deck size. Skip any possession (`isPossession`). Their `drawOnPlay` field is reused for
   "On defeat: draw N", so a naive sum would miscount (cards.json p1-p10).
2. **Reach** of a permanent (the chance it has been drawn and is on the board by `t_ref`):
   `r = min(1, (t_ref - 1) * H / N)`. A 10-card deck: 1.0. A 40-card deck: 0.375.
3. **Effective hand.** `H_eff = min(N, H * (1 + d))`, where `d` is the average extra draw per card:
   `drawOnPlay`, plus "reveal the top, draw it if it matches" (Pikeman w1, Mage Caller a2) valued at that
   guild's share of the deck. Passive draw from permanents (Familiar j3) adds `r` each.
4. **Plays per turn (the Food cap).** `F = F0 + (H_eff / N) * (Food on one-shot cards) + r * (Food on
   permanents)`. Non-spell play fraction `phi = min(1, F / non-spell cards in hand)`. Spells cost no Food, so they
   always play. Plays `P = min(H_eff, F)`.
5. **Per-turn yield** of any field x: one-shot cards give `(H_eff / N) * phi * x` per copy; permanents give
   `r * x` per copy.
   - `I` = yield of Influence.
   - `A_creature`, `A_siege`, `A_morale` = yield of `atk_creature`, `atk_siege`, `atk_generic`, plus the
     conditional table below.
6. **Strike.**
   - Typed: `Strike_type = A_type + rho * I * (t_ref - 1)`
   - Any: `Strike_any = A_creature + A_siege + A_morale + rho * I * (t_ref - 1)`

   With the defaults, `rho * (t_ref - 1) = 1`, so **Strike = direct ATK + Influence per turn.** The market term
   counts in full toward whatever type the foe needs, because a player who can read the foe buys the right type.
7. **Strike Index** = `Strike / Strike(starter deck)`. The starter scores 4.0 (0 ATK, 4 Influence a turn), so
   the starter is Index 1.00 by definition.

**Conditional and granted ATK** (value per copy given the card is played; then scaled like any one-shot).
`p` = chance another card in hand counts as a Warrior = `(W - 1) / (N - 1)` for a Warrior payoff card,
`W / (N - 1)` for a non-Warrior one. `n = round(P) - 1` other plays. Binomial on `(n, p)`.

| Card | Rule in code | Modeled value |
|---|---|---|
| Footman w10 | +1 Morale if 2+ Warriors (`game_state.gd:1516-1518`) | 1 x P(at least 1 other Warrior) |
| Pitchfork Volunteer f6 | same muster, but it is a Farmer | 1 x P(at least 2 Warriors among the others) |
| Vanguard w9 | +2 Morale if 3+ Warriors (`game_state.gd:1514-1515`) | 2 x P(at least 2 other Warriors) |
| War-Captain w11 | +2 Morale per other Warrior (`game_state.gd:1519-1522`) | 2 x expected other Warriors |
| Negotiator w4 | +1 Influence per other Warrior | adds expected other Warriors to `I` |
| Necromancer a8 | +1 Morale per Augury Mage x Auspice change (`game_state.gd:1549-1556`) | expected Mages played x expected change cards in hand (ai, a3, a7, falla) |
| Doomsayer a9 | under Hunter, +1 Morale per Mage (`game_state.gd:1335-1336`) | P(a change card in hand) x (1 + expected other Mages) |
| Handler c3, Conjure Master c9 | +1 Creature per active creature | `B` creatures + `r` x creature permanents in deck |
| Siegeman w5 | +1 Siege per active Siege (`game_state.gd:1311-1312`) | `B` siege + `r` x siege permanents in deck |
| War-Works Operator b8 | +1 Morale per Siege/Armory/Morale building, max 4 (`game_state.gd:1889-1897`) | min(4, `B` siege + `r` x such buildings in deck) |
| Morale buildings (bg13, bg14, bg19) | +1 Morale each per turn, all capped at 3 (`MORALE_CAP`, `game_state.gd:1560`, 1585-1590) | permanents at 1 each, total capped at 3 |
| Cleric c7 | +3 only vs Possessions | 0 in quests (caves have no possessions) |
| Dojo bg8, Armory bg11, Poison Room bg10 | convert Influence or Food to Morale | v1: ignore; they barely reach lord decks (the Aviary is recruits only) |

Auspice effects are left out on purpose. Quests open in Harvest (`cave_owlbear.gd:63`) but seasons turn, and a
measure that moves with the weather is not a measure of the deck.

### Worked Strike examples

| Deck (from above) | N | Plays | Influence/turn | Direct ATK | **Strike** | **Index** | Deck Power |
|---|---|---|---|---|---|---|---|
| A. Starter | 10 | 5.0 | 4.0 | 0 | **4.0** | 1.00 | 0.0 |
| B. Starter + w10 + a3 | 12 | 5.0 | 5.0 | 0 (one lone Warrior never musters) | **5.0** | 1.25 | 0.3 |
| C. Trimmed 10 (warriors, no Food) | 10 | **3.0** | 5.9 | 2.9 Morale | **8.8** | 2.19 | 2.2 |
| D. Bloated 40 | 40 | 4.9 | 8.2 | 0.4 Morale | **8.6** | 2.14 | 1.75 |
| Warriors 20 | 20 | 5.0 | 7.1 | 2.6 Morale | **9.7** | 2.42 | 1.15 |
| Service 20 | 20 | 5.0 | 6.0 | 0 | **6.0** | 1.50 | 1.10 |

Deck C is the lesson. Deck Power calls it nearly twice as strong as the Warriors 20. Strike calls it about even,
because it trimmed Farm Hand and Rice Field and can now play only 3 of its 5 cards a turn. (The model spreads
the Food cap evenly; a good player plays their best 3, so C is a touch better than 8.8. Close enough for a
nudge.)

### What quest HP should key off

- **MINION (one strike):** `Strike_type` for the pool that minion reads (`any` uses `Strike_any`).
- **BOSS (carry-over):** `Strike_any`. The weakness x2 is authored into the boss, not the measure.
- **Reference point:** a par Strike per progression stage, matching the Aviary stages (0, 2, 4 areas cleared).
  Seed guesses: 4.0, 6.0, 8.0. Replace them with headless bot runs before tuning anything on them.
- **Nudge input:** `max(0, (Strike - par) / par)`, handed to the pve spec, which owns the cap (about half the
  gap) and the mapping to HP. Upward only (section 3).
- **Variance note for pve-pressure-designer:** Strike is an average. A one-strike minion with HP equal to Strike
  dies on roughly half of turns. A minion meant to be "killable most turns" wants HP well under Strike.
- **Snapshot** Strike once, at a fresh launch, from the deck the match actually loaded (`game_state.gd:494`,
  634-650), and keep it with the run so a Resume does not re-score it.

---

## 3. Gaming risks

**Sandbagging for easy replays.** Deck add and trim are free today (`shop_economy.json` `deck.add_cost` and
`trim_cost` are 0). A lord can drop to the starter before a replay and put everything back after, at no cost.
So the deck nudge must be **upward only**: it can raise HP above the progression floor and tier, never lower it.
Then sandbagging buys nothing below the floor, and rewards stay keyed to the chosen tier, not to HP. A lord who
chooses a starter deck on purpose is playing a challenge, and the Challenges page already has a "Starter cards
only" tier for that (`game_state.gd:640-641`).

**Deck thinning raises the average.** Correct, and we want it. Thinning is real strength in a deck-builder: you
see your best cards more often. Both measures agree in the common case. Where they disagree, Strike is the
honest one: thinning out your Food sources raises Deck Power but can lower Strike (deck C). For the display and
matchmaking, a thinned deck reading as stronger is right. For HP, Strike already catches the case where it is
not.

**Tiny decks.** The floor is 10 cards (`shop_economy.json` `deck.min`), two hands. The average swings 0.1 to 0.5
per card at that size, which is honest volatility, and one decimal shows it fine. Strike handles it through
reach (every permanent is on the board by turn 3) and the Food cap.

**Bloated decks.** The average falls as you pad, and so does real consistency, so padding to look weak for
matchmaking costs the player the strength they were hiding. Strike stays fairly high in a bloated deck because
every recruit gives +2 Influence against Devoted Aid's +1. That is true in play, so it is not a bug.

**Inflating the score.** Stuffing in high-Power cards with no ATK raises Deck Power only, which pairs you
against tougher rivals and leaves quest HP alone. That is self-harm, not an exploit.

**Not modeled, on purpose.** In-match thinning (King's Note to Legend, Hunter w6, Sacrificer c2), Mystic's
extra card, and Auspice swings. These are play skill, and the measure should not pre-pay for them.

---

## 4. Ratings gaps and hygiene

**The clamp.** `card_power` clamps a rated card to 1..5 (`meta_progress.gd:732`). A literal `"kn": 0` in the
rating list is inert today (no rarity, early return) and would read as **1** the day starters get a rarity (for
the Collection binder, say). Recommendation: let 0 be a legal rating (clamp 0..5) and return 0 for
`STARTER_IDS` explicitly (`meta_progress.gd:36`), so "starters are the base game's power" is a rule and not a
side effect.

| Card | Rated? | How a lord could own it | Needs a rating? |
|---|---|---|---|
| **Your Spell Book** (`spellbook`) | No, reads **0** | Bound at the Scriptorium and added straight to the deck (`meta_progress.gd:2375-2383`) | **Yes, the only real gap.** A free-to-play draw 2 that can carry +2 Creature or +2 Morale. Reading it as a starter understates most mid-game decks. It is per-lord, so it needs a rule, not a table entry: recommend 4, or 5 with Deeper Reading or an ATK inscription. |
| Owl Familiar j11 | rare, Power 4 (set 2027-01-01, Bryan: same as Familiar j3) | Nowhere: in-match conjuration market only (cards.json qty 3); not in the Aviary (recruits only), not in the fishing tome pool (`data/fishing.json:77-81`) | Done. Bryan: it is a regular conjuration and rates the same as the other Familiar. |
| Repair Master b2 | No rarity, no rating | Nowhere: retired, no qty, never sold (tests `test_shop_economy_v89.gd:40`, `test_farmers_market_v118.gd:73`) | No. Leave it unrated. |
| Possessions p1-p10 | No | Nowhere: they live in the conjuration market and score to Legend; they never enter a personal deck | No. Keep them out of the measure entirely (step 1 of Strike). |
| Starters kn, da, rf, fh, ai | 0 by plumbing | Everyone | Already 0. Make it explicit (above). |
| Forge Trophy cards (future) | n/a | Not built | Yes, when the forge ships. |

**Worth a second look.** Fishing can now put conjurations into a lord's deck (tome pool: j1 Brood, j2 Armored
Hound as uncommons; j3, j7, bg4 as rares). The 11-30 pass never revisited the conjuration block, which was
stat-seeded. Brood and Armored Hound sit at **5**, level with War-Captain, the best Warrior payoff, for a
2-Creature permanent at 5 Influence. In a 12-card deck one Brood moves the average by 0.4. My lean: 3 each. Bryan's call, since he is
filling ratings now.

---

## 5. Fun lens

**Serves**
- **Challenge.** A strong deck meets replays that still ask something of it, and the reading stays honest: a
  minion's HP tracks how hard you hit, not how fancy your cards are.
- **Expression.** Strike ignores picks that do not add ATK, so taking a Seer, a healer or a Channeler never makes
  the world tougher. The Deck Power number is also a small mark of the deck you built, shown where you build it.
- **Discovery.** The Food cap is real and unwritten. Players find out for themselves that the leanest deck is not
  always the hardest-hitting one. Keep Strike off the screen so that stays a discovery, not a spreadsheet.
- **Fellowship (a little).** Fair matchmaking makes the VP race feel like a contest between friends, not a
  stomp.

**Costs**
- **Challenge, if overdone.** Rubber-banding can make growth feel hollow ("I got stronger and the world caught
  up"). That is why the nudge is small, capped, upward only, and first clears stay authored.
- **Discovery, if Strike is shown.** A visible Strike would invite players to tune toward the scaler. Show Deck
  Power; keep Strike a design and QA number.
- Sensation, Fantasy, Narrative and Submission are untouched.

---

## 6. Open questions for Bryan

1. **Show Deck Power on Your Deck, one decimal?** Recommend yes, "Deck Power 1.2" on the status line. Keep Strike
   hidden (QA overlay only).
2. **Quest HP nudge keys off Strike, not Deck Power?** Recommend Strike, no blend. Deck Power stays for display,
   matchmaking and the Aviary.
3. **Upward-only nudge?** Recommend yes. Deck edits are free, so a two-way nudge is farmable in two clicks.
4. **Par reference:** a par Strike per progression stage (recommend), or the lord's own Strike when they first
   cleared that quest? Par is simpler and never double-counts with the progression floor.
5. **Your Spell Book's rating:** recommend a rule of 4, or 5 with Deeper Reading or an ATK inscription.
6. **Starters at a literal 0:** recommend we allow 0 in the rating file and return 0 for starters by rule, so your
   "starters are 0" holds even if starters later get a rarity.
7. **Brood j1 and Armored Hound j2 at 5:** re-rate now that fishing puts them in decks? My lean: 3 each.
8. **The cards you asked about.** The only cards a lord can own today that lack a rating are the five starters
   (0 by your ruling) and Your Spell Book. Everything the Aviary or fishing can hand out is already rated.
