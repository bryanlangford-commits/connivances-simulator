# Farmer Recruits and Market Mix

Owner: tcg-designer. Status: APPROVED and BUILT 2026-12-16 (Godot `onboarding`). Bryan said yes to all six
open questions and four Farmers (f6 to f9; Hedge-Mender f10 stays in reserve). Built: Task 1 cards, Fix A,
Fix B, Fix C, the qty-0 fix, and the Task 3 cues (title, subtitle, teaching copy, "Hired" tag, victory line).
One deviation: Summoner's Plight did NOT get `qty_halve_farms`, because Fix C already took the fields to
3 + 3 and halving again would leave a Farm-only row of 4 copies for 3 slots. Fix D is not built (measure first).
Date: 2026-12-15.
Oracle checked: `Connivances_Godot/connivances` (`data/cards.json`, `data/shop_economy.json`,
`scripts/game_state.gd`, `scripts/meta_progress.gd`, `scripts/antagonists/*.gd`).

Three asks from Bryan:
1. More early Farmer recruits, so a Farmers letter in the Aviary is not "the whole guild."
2. Why the in-match market feels "gummed up with farmers," and how to fix it without Task 1 making it worse.
3. A name for the in-match market that says "for this chapter only."

---

## 0. Ground truth (what the live game actually does)

These facts drive every recommendation below.

- **Food is the play cost.** Every non-spell card costs 1 Food to play (`play()`); you start each turn at
  `BASE_FOOD` 3 plus Kingdom farm output, and draw to 5. Early on you have more cards than Food, so a
  Farmer that refunds its own Food (all of f1 to f5 give at least +1 Food) is genuinely good.
- **Farmer value falls off a cliff mid-chapter.** The starter deck already has a Rice Field (+2 Food/turn
  once down) and a Farm Hand. Once one field is in the Kingdom you have about 5 Food for a 5-card hand,
  and a Farmer's Food is wasted. From then on f2 to f5 are "2 Influence for 3 Influence," and players
  stop buying them.
- **Unbought cards never leave.** The market only refills a slot when it is bought (`_refill_market`).
  There is no sweep, decay, or rotation. The only cycling tools are the Usurp auspice
  (`usurp_replace`, one recruit slot) and Conjure Master (Conjurers only).
- **`qty_halve_farms` only touches Farm BUILDINGS** (`subtype == "Farm"`), never Farmer recruits
  (`subtype == "Farmer"`). It is on in two tutorials (Sundering Stone, Storming the Castle).
- **Latent bug found while checking this:** `_make_market` clamps `qty < 1` up to 1, so Repair Master
  (b2, `qty: 0`, text says "no longer in the supply") still appears in every general market as 1 copy.
  This matters here because "Aviary-only" cards need `qty: 0` to actually mean zero. See section 4.

---

## 1. Task 1: New early Farmer recruits

### Design brief
- Common or uncommon, Power 3 or lower, so all of them enter the Aviary's stage-1 pool.
- Only effects the engine already supports, each templated from a named existing card.
- Distinct from f1 to f5 (which are all "+2 Influence, +N Food, small auspice rider"), never strictly
  better than f1 Farmer (cost 2, +2 Influence, +1 Food, 1 VP, Power 3).
- **Guild invariant I am proposing: "A Farmer always pays for its own meal."** Every Farmer gives at
  least +1 Food, so it is Food-neutral to play. That keeps the faction's food-support identity crisp even
  as the cards diversify, and it makes every Farmer a free body for the Trainer mob and the War Room.
- Each new card does one job that the current five do not: the pitchfork mob, market cleanup, cycling,
  and graceful retirement.

### The cards

| id | Name | Rarity | Cost | VP | Inf | Food | Rules text | Power | Market qty |
|---|---|---|---|---|---|---|---|---|---|
| f6 | Pitchfork Volunteer | common | 2 | 1 | +1 | +1 | The Muster: if you played 2+ Warriors this turn, +1 ⚪ ATK. | 2 | 1 |
| f7 | Market Gardener | uncommon | 3 | 1 | +1 | +1 | You MAY replace one card in the Recruit row. It goes to the bottom of the supply; the new card costs 1 less this turn. | 3 | 2 |
| f8 | Sower | common | 2 | 1 | 0 | +1 | Draw a card. | 2 | 1 |
| f9 | Old Granger | common | 2 | 1 | +1 | +1 | MAY move this card to Legend. | 2 | 0 (Aviary-only) |
| f10 (reserve) | Hedge-Mender | common | 3 | 1 | +1 | +1 | Repair 1 disabled Farm. | 2 | 0 (Aviary-only) |

All are `guild: "Farmer"`, `type: "Recruit"`, `subtype: "Farmer"`, `cost_food: 1`, `permanent: false`.
Because the subtype is Farmer they pick up Trainer (w3), War Room (bg13) and Muster counting for free.

### Card notes

**f6 Pitchfork Volunteer** (the sanctioned pitchfork army, FACTION_IDENTITIES "Farmers + Warriors")
- Template: **Footman (w10)** Muster ("if you played 2+ Warriors this turn, +1 ⚪ ATK").
- Implementation: add `"f6"` to the Muster registration check in `play()` (the `w9/w10/w11` line) and give
  it the same branch as w10 in `_muster_atk_for`. Idempotent recompute already handles play order.
- Why it is fair: it is Footman with 1 Influence traded for 1 Food. Not strictly better than f1 (less
  Influence, conditional ATK). With a Trainer it counts itself, so Trainer + Volunteer + one more Farmer
  already fires it. That is the mob fantasy working as designed.
- Early-ATK guardrail (Warrior hard constraint): in the chapter market it is 1 copy, so +1 ATK at most.
  Worst case from a court deck is three Volunteers plus two Warriors in one 5-card hand, about +3 ATK
  (+4 with a Footman), which matches existing Footman/Vanguard lines and needs several Aviary letters to
  assemble. Flag for playtest, not a blocker.
- Flavor: *"He came for the harvest supper and stayed for the war."*

**f7 Market Gardener** (the self-cleaning farmer; directly serves Task 2)
- Template: **the Usurp auspice replacement** (`usurp_replace`): old recruit to the bottom of the supply,
  top card revealed into the slot at 1 less Influence this turn.
- Implementation: in `play()`, `if _mid == "f7": usurp_replacements += 1`. The recruit-slot button
  already appears whenever `usurp_replacements > 0` (table.gd ~2477). Only change needed: relabel the
  button from "Replace (Usurp)" to a source-neutral "Replace", and the FX chip "Usurp x1" to "Replace x1".
- Why it is fair: weaker stats than f1 (cost 3, +1/+1) in exchange for market control. Effectively worth
  about +1 Influence when you buy the revealed card. Power 3 because market control is a real service in
  PvP (it is the single-slot version of the parked "Market Refresh" idea, MD section 14).
- The joke that sells it: the farmer who takes the surplus to market is the card that clears farmers off
  the market.
- Flavor: *"She clears the stalls by noon and fills them again by one."*

**f8 Sower** (the free body)
- Template: **Familiar (j3) / Empowered Spell Book (j4)** `drawOnPlay`. Data-only: `"drawOnPlay": 1`.
- Why it is fair: Food-neutral and card-neutral, no Influence. On its own it is close to a blank that
  thins itself out of your hand. Its value is being a FREE Farmer for Trainer, Negotiator, War Room and
  the Muster, plus 1 VP. That is exactly the low-power support piece the guild lacks.
- Combo check: a chain of Sowers draws through your deck but each one only replaces itself, so it is
  bounded by copies (market 1, court dup cap 3). With two War Rooms each Sower is +2 ⚪, a late-game,
  rare-building payoff that the War Room was designed to reward. Acceptable.
- Flavor: *"Scatter today, and tomorrow comes up green."*

**f9 Old Granger** (graceful retirement; court card)
- Template: **King's Note (kn)** `canLegend`. Data-only: `"canLegend": true`. `_intrinsic_legend_ok` is
  generic (only kn is gated to once per turn), and the Legend gold gleam affordance already keys off
  `canLegend`, so this card teaches itself.
- Why it is fair: f1 minus 1 Influence, plus the option to retire to Legend (keeps its 1 VP, leaves your
  deck). It answers the exact complaint that farmers clog your DECK late: play it early for Food, retire
  it once the fields are up. Self-only cull, so it is not in the surcharge class of Hunter/Sacrificer.
- Aviary-only (market qty 0): it is a court card whose payoff is shaping your permanent deck.
- Flavor: *"Forty harvests in his hands. Theipeann will remember every one."*

**f10 Hedge-Mender** (RESERVE, only if Bryan wants a fifth)
- Template: **Groundskeeper (b9)** farm repair (`farm_repair_uses += 1`, keyed by id in `play()`).
- Held back because farm repair is Builder craft and this blurs the Groundskeeper. Ship only if the
  Farmers letter still feels thin after f6 to f9.
- Flavor: *"A gap in the hedge is a gap in the larder."*

### Aviary effect
Farmers pool goes from 5 cards to 9 (f1 to f9): commons f1, f2, f3, f4, f6, f8, f9; uncommons f5, f7.
A 5-card reply is now 5 of 9 instead of 5 of 5, so two Farmers letters will usually differ.

### Data entries needed in `shop_economy.json`
- `rarity`: `"f6": "common", "f7": "uncommon", "f8": "common", "f9": "common"` (and `"f10": "common"` if used).
- `power.rating`: `"f6": 2, "f7": 3, "f8": 2, "f9": 2` (`"f10": 2`).
- Without a rarity entry `aviary_pool` silently drops the card, so both entries are required.
- No surcharge entries proposed. economy-designer may want to review f7 (market control) once PvP exists.

---

## 2. Task 2: Why the market gums up, and the fix

### Diagnosis (in order of how much Bryan actually feels it)

**Cause 1, the biggest: every order tutorial hard-codes Agriculturist (f3) and Reaper (f4) at 4 copies
each into a tiny pool.** These are the modes Bryan replays most.

| Mode (antagonist) | Recruit copies | Farmer copies | Farmer share | Expected farmers in the opening 6 | Farm share of building row |
|---|---|---|---|---|---|
| Sundering Stone (`ward_stone`) | 22 | 8 | 36% | 2.2 | 75% (halved fields + Dojo only) |
| The Giving Tree (`giving_tree`) | 13 | 8 | 62% | 3.7 | 42% |
| Storming the Castle (`castle_siege`) | 17 | 8 | 47% | 2.8 | 13% |
| Summoner's Plight (`treant_siege`) | 17 | 8 | 47% | 2.8 | 100% (Farm-only by design) |

In The Giving Tree, 13 copies feed 6 slots, so the row barely moves, and the seer also gifts f2/f3/f4 into
your hand. Of course it feels like a farmers' market.

**Cause 2: the general pool repeats the same five farmers.** Questlines (all `cave_base` children:
Cave, Cliffs, Wood, Crags, Mill, Orchard, Fallow) use the full pool. Farmers are 19 of 125 recruit copies
(15%), 22 if you count Teramancer's Farmer chip (18%). But at 3.8 copies per card (every other guild is
2.2 to 2.7) and with f2 to f5 sharing the same "+2 Influence, +1 Food" line, the row reads as one brown
card on repeat. Opening row: about 0.9 farmers expected, 64% chance of at least one.

**Cause 3: farmers are the residue.** Because unbought cards never leave, the row converges on whatever
nobody wants. Farmers are bought early (Food is scarce) and ignored once a field is down, so they become
that residue. Rough model, player never buys a farmer: each non-farmer purchase refills with a farmer at
p of about 0.15, rising toward 0.19 as the supply thins. Expected farmers in the 6 slots go from about 0.9
at the start to about 2.9 after 12 purchases and about 4.3 after 20. That is the "gummed up" curve.

**Cause 4: Farm buildings amplify it.** Tiered Field (bg1, 5 copies) and Irrigated Field (bg2, 6 copies)
are the two most duplicated buildings in the game (no other building exceeds 4). They are 19% of building
copies in the general pool and 24% in questlines (Walls and Trophy Room are excluded there). Chance of at
least one Field in the opening 3 building slots is about 47% (general) and 57% (questlines), and they also
go unbought after you own one or two, so they sit in a row that only has 3 slots.

**Not the cause:** cost. f1 is priced right (Power 3, bought early). f2/f4 are auspice-conditional and
often "a worse f1," which makes them the most likely to sit, but repricing them to 2 would make them
strictly better than f1. Leave costs alone and fix supply.

### Fix A (data only): a total Farmer copy budget for the general market

**Budget: 12 Farmer-subtype copies in the general in-match market (down from 19), including the new cards.**
That is about 10% of the pool and about 1.5 copies per card, in line with how lightly the other guilds
repeat.

| id | Card | Old qty | New qty | Why |
|---|---|---|---|---|
| f1 | Farmer | 4 | 3 | The iconic early food card; keep it most common. |
| f2 | Irrigator | 4 | 1 | Famine-only rider; most often passed. |
| f3 | Agriculturist | 4 | 2 | Best pure Food; keep a real presence. |
| f4 | Reaper | 4 | 1 | Harvest-only rider. |
| f5 | Supplier | 3 | 1 | Uncommon engine piece; scarcity suits it. |
| f6 | Pitchfork Volunteer | new | 1 | Mob crossover; one copy keeps the early-ATK guardrail. |
| f7 | Market Gardener | new | 2 | The unclogger; needs to show up to matter. |
| f8 | Sower | new | 1 | Free body. |
| f9 | Old Granger | new | 0 | Aviary-only (court card). |
| | **Total** | **19** | **12** | |

Result: pool 125 to 118 copies. Expected opening farmers 0.9 to 0.6; chance of at least one 64% to 48%.
The no-buy drift drops to about 1.9 farmers after 12 purchases and 2.8 after 20, before counting Market
Gardener, which actively removes them. Teramancer (c5, Farmer chip) stays at 3; it is a Conjurer card.

Note that the tutorials read each card's `qty` from cards.json, so this table alone also shrinks them
(f3/f4 drop from 8 to 3 copies there). Fix B makes that explicit and per-mode.

### Fix B (data only): per-mode overrides in the four tutorials
Use the existing `market_filter` `"qty"` key, so these stay stable even if the general numbers move again.

- **Sundering Stone (`ward_stone`):** replace `f4` with `f6` in `recruit_ids`; `"qty": {"f3": 2, "f6": 2}`.
  Farmers 4 of 18 (22%). Bonus: the Volunteer teaches the Warrior-Farmer crossover in the Warrior lesson,
  which f3/f4 never did (no Trainer in that pool).
- **The Giving Tree (`giving_tree`):** `"qty": {"f3": 1, "f4": 1}`. The seer already gifts the farmers each
  stage needs, so the market copies are redundant. Suggest also adding `a6` Herbalist and `a2` Mage Caller
  so the 6-slot row has something to cycle through (tutorial owner's call; flag to design-lead).
- **Storming the Castle (`castle_siege`):** `"qty": {"b1": 3, "f3": 2, "f4": 2}` (keep the existing b1 line).
  Farmers 4 of 13 (31%).
- **Summoner's Plight (`treant_siege`):** `"qty": {"f3": 2, "f4": 2}` and add `"qty_halve_farms": true`.
  Farmers 4 of 13 (31%). The Farm-only building row is deliberate (fields for building possessions to
  seize), so keep it Farm-only, just thinner.

### Fix C (data only): thin the Farm buildings in the general pool
Tiered Field bg1 5 to 3, Irrigated Field bg2 6 to 3 (11 to 6 copies; 19% to 11% general, 24% to 15% in
questlines). This is just making `qty_halve_farms` the default. Side benefit: slightly scarcer Kingdom Food
makes Farmer recruits worth buying for longer, which itself reduces the residue. Watch Famine turns and the
Ghoul's food-spent seal in playtest (flag to pve-pressure-designer, who owns seal tuning).

### Fix D (code, optional): a structural guard
Only if A to C plus Market Gardener still leave the row stale after playtest.

**D1. Order cap (recommended if needed): at most 3 of one order showing in the 6 Recruit slots.**
On a refill (and the opening deal), if the drawn card would be the 4th of its guild, put it on the bottom
of the supply and draw again, giving up after one pass through the supply. Make it a `market_filter` key
(`"guild_cap": 3`, default 3, `0` = off) so narrow teaching pools can switch it off.
- Pros: guild-agnostic (also prevents a wall of Warriors), small code (refill + deal), no new UI, players
  never see it unless it saves them.
- Cons: a hidden rule; slightly dampens a Trainer-mob player who wants many Farmers on offer; must not
  loop in tiny pools; in PvP it is a (minor) shared-information wrinkle.

**D2. "Hirelings move on": a recruit that sits unbought for 3 of your turns leaves at end of turn**
(to the bottom of the supply; slot refills).
- Pros: kills stagnation for every guild, adds tempo, and is the perfect mechanical echo of the
  "Mercenary Market" name in Task 3.
- Cons: new rule plus a "leaving soon" marker and animation; can snatch a card a player was saving for;
  market slots are already a doom resource (razes, Ruling 2 market attacks, Time Crisis), so this needs
  pve-pressure-designer sign-off before it ships. Bigger build than D1.

My call: ship A, B, C and Market Gardener first. Measure. Reach for D1 if needed; hold D2 as a theme
feature for later.

### What to measure in playtest
- Farmers visible in the Recruit row at turns 3, 6, 9 (target: averages at or under 1.5 in questlines).
- Turns a given card sits unbought (any guild). If any card averages 6+ turns, D1 is warranted.
- How often Market Gardener's Replace is used, and on which guild.

---

## 3. Task 3: Naming the in-match market

The distinction to sell: **the Aviary raises your court (sworn, permanent, from the King); the in-match
market hires help for this chapter (paid, temporary, local).** The current UI calls it "The Market" /
"MARKET" with a "Recruits" row (table.gd ~892, ~1530, ~2311).

| Option | Reads as | Fit | Risk |
|---|---|---|---|
| **The Mercenary Market** (Bryan's) | Paid help that leaves when the job ends | Clearest one-word "temporary" signal; strong contrast with "court"; betrayal-flavored (loyal only to the coin), which suits a game called Connivances | "Mercenary" leans Warrior; buildings and conjurations are not mercenaries (the subtitle covers it) |
| The Hiring Fair | Farmhands and servants hired for a term (historical English hiring fairs) | Lovely with Theipeann's pastoral tone; a fair comes and goes | Most players read "fair" as a festival, so the temporariness is not self-evident |
| The Camp Market (or Field Market) | The traders who follow you out to the fight | Accurate (chapters happen out in the field, the court lives in Town) | Bland; does not say "they leave" |

**Recommendation: go with Bryan's "The Mercenary Market."** It is the only option that explains the rule by
itself, and "mercenaries vs. your court" is a contrast players will remember. Keep the three row labels
plain (Recruits / Buildings / Conjurations) so the card-type teaching does not change.

Small UI cues that reinforce "this chapter only" (cheapest first):
1. **Subtitle under the drawer header:** "Hired for this chapter only. Your court is raised in the Aviary."
2. **Fix the teaching copy** at table.gd ~893 ("Purchases go to your deck") to "Purchases join your deck for
   this chapter, then move on." Same for the line ~889 ("which go into your deck").
3. **A small "Hired" tag** on cards bought in-match, wherever they show during the chapter (hand, discard,
   played). This is the one cue with real gameplay value: it tells you which cards are court and which are
   temporary. Text tag, no new art.
4. **Chapter victory line:** "Your hirelings take their pay and move on. Your court returns with you to
   Theipeann." Sits next to the existing falcon line.
5. Lexicon note: the Aviary also sends "recruits," and Recruit is a card type in both places. That is fine;
   the place name (Aviary vs Mercenary Market) carries the permanence, not the card type.

Market Gardener's name still works under the rename (a market gardener is a real trade); its text should
say "the Recruit row" so it is clear which row it touches.

---

## 4. Engineer checklist (once Bryan approves)

Data, `data/cards.json`:
- [ ] Add f6, f7, f8, f9 (f10 only if approved) to `recruits` with the fields in section 1.
- [ ] f8 `"drawOnPlay": 1`; f9 `"canLegend": true`.
- [ ] Market qty per the Fix A table. bg1 `qty` 3, bg2 `qty` 3 (Fix C).

Data, `data/shop_economy.json`:
- [ ] `rarity` and `power.rating` entries for each new id (section 1). Required or the Aviary drops them.

Code, `scripts/game_state.gd`:
- [ ] f6: add `"f6"` to the Muster registration line in `play()`; in `_muster_atk_for` treat `"f6"` like `"w10"`.
- [ ] f7: in `play()`, `if _mid == "f7": usurp_replacements += 1`.
- [ ] `_make_market`: honor `qty: 0` as "not in the supply" (`continue` instead of clamping to 1). Needed
      for Aviary-only f9/f10, and it also fixes Repair Master (b2) leaking into every market. Confirm with
      Bryan that b2 should indeed be gone (its own text says so).
- [ ] (Optional, Fix D1) `guild_cap` in the recruit deal/refill.

Code, `scripts/table.gd`:
- [ ] Relabel the "Replace (Usurp)" slot button and the "Usurp x" FX chip to source-neutral "Replace".
- [ ] Task 3 copy: drawer title, subtitle, teaching lines, "Hired" tag, victory line.

Code, `scripts/antagonists/`:
- [ ] Fix B `qty` overrides in `ward_stone.gd`, `giving_tree.gd`, `castle_siege.gd`, `treant_siege.gd`
      (and the f4 to f6 swap in ward_stone once f6 exists).

Tests: Muster with f6 (with and without Trainer, both play orders), f7 replace then buy at -1, f8 draw,
f9 Legend send (two in one turn allowed), Aviary pool contains f6 to f9 at stage 1, `qty: 0` cards never
appear in any market row.

---

## 5. Open questions for Bryan
1. Approve the guild invariant "every Farmer gives at least +1 Food"?
2. Four new Farmers (f6 to f9), or add the reserve Hedge-Mender (f10) for five?
3. Is Old Granger Aviary-only (my recommendation) or also 1 copy in the chapter market?
4. Repair Master (b2): confirm it should be out of the supply (fixing the qty-0 clamp removes it).
5. "The Mercenary Market": approve the name and the subtitle wording?
6. Giving Tree: OK to add Herbalist/Mage Caller to its market so the row moves (design-lead call)?
