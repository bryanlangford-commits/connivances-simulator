# Falla, second pass, and the Spell Book inscription budget

Owner: tcg-designer. Status: PROPOSAL, nothing built. Date: 2026-12-26.
Supersedes the recommendation in `FALLA_THE_UNBOUND.md` (Clear Sight), which Bryan rejected.
Read against the live Godot data (`connivances/data/cards.json`, `journey_chapters.json`,
`shop_economy.json`) and engine (`scripts/game_state.gd`, `scripts/antagonists/*.gd`,
`scripts/meta_progress.gd`), not memory.

---

# Part 1: Falla

## What Bryan asked for

His words: "It too black and white - its the opposite of being an augury mage, sure, but I am looking
for 'Oh falla wasn't hurt by that thing because she wasnt an augury mage' ... looking for something
rewarding in the absence of something else."

So the shape is: something in the game puts a burden on the sworn (the order's oath, the Auspice's grip,
the conspiracy), Falla doesn't carry it because she isn't one of them, and going without it pays her
back. Clear Sight was a mirror of the Mage Caller. What we want is a burden she gets to skip.

## 1. Inventory: what singles out Augury Mages today

Every check in the engine compares `subtype == "Augury Mage"` by name. Falla's subtype is null and her
guild is Factionless, so she is never counted. But look at what those checks actually do:

| Where | What it does to Augury Mages | Kind |
|---|---|---|
| `a2` Mage Caller (`_scry_top`) | Reveal top, draw it if an Augury Mage | Reward |
| `a6` Herbalist | +1 Food per Augury Mage played this turn | Reward |
| `a8` Necromancer (`_recompute_necro_atk`) | Each Augury Mage +1 ATK per Auspice change this turn | Reward |
| `a9` Doomsayer | Under Hunter, +1 ATK per Augury Mage | Reward |
| `j_sleep` Sleep Spell, `requiresAugury` | Can only be bought with an Augury Mage played. Parked: not stocked in markets yet | Gate |
| `ai` Augury Initiate | Its Auspice use is `"mystic-harvest"` only | Limit on one card |
| `AUSPICE_ANY_IDS` = `a3`, `a7`, `falla` | All three grant an `"any"` Auspice use. Falla sits in the same bucket as the Channeler | Neutral |
| Collection / Shoppes grouping | UI only | None |
| Story chapters (`story_chapter.gd`, `journey_chapters.json`) | The chassis only knows beasts, batter, harass (disable a permanent) and arrivals. "The Birds Will Not Fly", the rookery chapter and "Falla Unbound" are about the order in prose, but no chapter rule reads card type | None |
| Monster abilities (`monster_abilities.gd`) | No option targets a guild | None |

**Conclusion: nothing in the game hurts the sworn today.** Being an Augury Mage only ever helps, so
being *not* one can only ever be a loss. That's why every Falla idea so far has read as "the opposite".
To get Bryan's read we need at least one small rule that puts a cost on the order.

**Existing seams that can carry the burden with very little new code:**

- **The Auspice-use strings** (`auspice_uses`: `"any"` / `"mystic-harvest"`, consumed in
  `change_auspice`). They already tell apart *who* granted a change. A third string can carry a cost.
  (Option A.)
- **The Famine Auspice and the things that already force it:** the Noxious Beast's rolled "Breath of
  Famine" (`portal_guardians._force_auspice`), the Famine Horseman in Long Winter (`four_horsemen.gd`),
  the Giving Tree's opening season, and Dark Magic once it's ported (see defects below). A burden on the
  sworn under Famine would be delivered by threats that already exist. (Option B.)
- **`antagonist.purchase_tax(card, mtype)`**, the seam the Dragon's Hoard Tax uses, plus the Ghoul
  Shaman's Grave Tax as a precedent for a standing tax by type. A chapter or boss can tax Augury Mages by
  subtype without touching core rules. (Option C.)

Bryan's own "Game changes" notes point the same way: "slow the pace of the changes in auspice and make
it more prudent for Augury mages (rather than making their strength changing them)." A cost on the
order's season-turning does exactly that.

## 2. Options

### Option A: The Order's Tithe (no new keyword) RECOMMENDED

**The burden:** the order charges for the full turn of the seasons. Its two full season-turners pay a
tithe each time they use it. The Initiate's two gentle seasons stay free. That keeps every tutorial
intact, and the order teaches its students for nothing.

**Card text changes (rules box only):**

```
Channeler (a3)        +2 Influence
  MAY pay 1 Influence to change the Auspice.

Witchdoctor (a7)      +3 Influence
  MAY pay 1 Influence to change the Auspice.

Augury Initiate (ai)  unchanged: "MAY change Auspice to Mystic or Harvest."

Falla                 unchanged: "MAY change the Auspice freely."
```

Falla's own card doesn't change. The word "freely" now does double duty: any season, and no tithe.
Lay the three cards side by side and the story tells itself. The order's mages pay the order to turn
the wheel. Falla turns it and owes them nothing.

**At the table:** "My Channeler turned the season and the order took its coin. Falla turned it and kept
every bit. Of course she did. She isn't one of theirs."

**UI beat (small, but it's what lands the read):** when a tithe is paid, one Influence coin flies from
the pool into a small sealed coffer by the Auspice banner. Log line: "The order takes its tithe." When
Falla changes the season the coffer stays shut and the log reads "Falla owes the order nothing." Use
that exact line. It's the moment Bryan described.

**Power notes:**

| Card | Cost | Net Influence on a turn it changes the season | Off-change | VP | Counts as Augury Mage |
|---|---|---|---|---|---|
| Channeler `a3` | 3 | +1 (was +2) | +2 | 1 | Yes |
| Witchdoctor `a7` | 4 | +2 (was +3) | +3 | 1 | Yes |
| **Falla** | 3 | **+2** | +2 | 2 | No |

- Falla becomes the most efficient season-turner in the game. That matches canon: the Auspice is her
  personal gift, a rare and prized talent.
- The Witchdoctor stays the better Influence card on turns you don't swing the season, and both mages
  keep every order synergy (Herbalist, Doomsayer, Necromancer, Mage Caller). An Augury deck still wants
  its mages. It just turns the season more carefully, which is Bryan's pacing goal.
- **Keep Falla at 3 Influence, 1 Food, 2 VP, +2 Influence.** My v1 bump to 4 was only there to pay for
  Clear Sight. Here her own text doesn't grow. She gets better because the order got pricier. Signature
  cap of 2 copies stays. Shop service rating stays **4** (economy-designer owns the Standing price).

**Combo risks:**

- **Necromancer (`a8`)** gets tamer. Each Augury swing now costs Influence, so the tested 6 mages x 5
  changes = 30 ATK line needs 5 spare Influence it rarely has. That's a health win.
- **Falla becomes the Necromancer's best enabler.** Her free change still counts toward the anthem, and
  every *augur* gets +1 from it while she gets 0. That's an irony worth keeping (the order profits from
  the gift it threw away). It's bounded by the 2-copy cap, plus the Ghoul Shaman trophy as a third free
  source.
- **Nightmare "Omens"** (first change each turn draws a card) favours whichever source is free. Fine.
- **The AI doesn't change the Auspice today** (there's no AI path into `change_auspice`), so there's no
  AI retune.
- **PvP:** Falla becomes a contested card in the shared recruit row. That's a good "the one everyone
  wants" moment. The tithe is private (only your own Influence), so it adds no new player-vs-player
  threat.

**Engine hooks (plain words):**

1. Data: `a3` and `a7` get `"auspiceTithe": 1`. Their text changes as above.
2. In `play()`, a card with `auspiceTithe` appends a tithed use (e.g. `"any:tithe1"`) instead of
   `"any"`. `falla` keeps appending a plain `"any"`.
3. `_find_auspice_use(target)` prefers a free use that permits the target before a tithed one, so the
   player never pays when Falla or an Initiate could have done it.
4. `change_auspice`: if the use it consumes is tithed, require `influence >= 1` (else reject with "The
   order's tithe is 1 Influence."), subtract it, and emit the tithe note for the UI.
5. The Auspice picker shows "1 Influence" on a change that will be tithed.
6. Tests: update `test_auspice_v13.gd` and `test_necromancer_anthem_v1.gd`. Add one test showing that a
   Falla use and a Channeler use together let the free one go first.

Small: one data key, one new use string, about ten lines in `change_auspice`, one log line and one coin
animation.

### Option B: The Hungry Season (no new keyword)

**The burden:** the Auspice grips those sworn to read it. When Famine comes, the order fasts.

**Auspice text change (Famine):**

```
Famine: All Farms produce no Food. Augury Mages give 1 less Influence.
```

Falla: unchanged. Optional payoff line if Bryan wants her to visibly *gain*, not just be spared:
`The Famine: +1 Influence.` (I'd start without it.)

**At the table:** "The Noxious Beast breathed Famine over the field and my augurs went hollow. Falla still
gave me her full two."

**Why it's attractive:** the hurt comes from threats that already exist. Breath of Famine, the Famine
Horseman's ride, Dark Magic and a rival's Channeler all become "the thing that hurt the order", and none
of that needs new threat design. The Herbalist (+1 Food per mage) and the Irrigator ("Ignore Famine") turn
into the order's natural answers, which deepens Famine as a whole.

**Power notes and risks:**

- Under Famine, an augur gives +1. Falla gives +2.
- **The Giving Tree tutorial (the Augury lesson) opens on Famine.** It would punish the very faction it
  teaches on turn 1. Either exempt tutorials or open it on another season. That's a real cost.
- **Long Winter:** while the Famine Horseman rides, Augury decks are taxed for his whole ride. That might
  be too sharp in a mode that already starves Farms.
- **PvP hate:** a rival can swing to Famine to choke your augurs. It zeroes their own Farms too, so
  it's a real choice, but it sharpens a weapon that already exists.
- Falla only shines while Famine is up, which makes her payoff swingy and mode-dependent.

**Engine:** one branch in `play()` (Augury Mage + Famine + no Irrigator this turn: Influence minus 1, with
the card's own contribution floored at 0), plus the Auspice data text. Tiny code, but a global rules change
to a shared system, so it carries more QA risk than A.

### Option C: The Grey Writ (campaign conspiracy hook, uses an "Unsworn" label)

**The burden:** once the conspiracy surfaces after the Creeping Doom (Bryan's "3/4 fake end game"), the
order's leadership starts calling in its sworn. In those chapters the order's price climbs. Augury Mages
cost +1 Influence to recruit (through the existing `purchase_tax` seam, like the Dragon's Hoard Tax),
and, combined with A, the tithe rises to 2.

**Falla:** type line `Recruit · Unsworn`. Glossary only, never in the rules box:

> **Unsworn.** Of no order. Effects that tax, bind or recall Augury Mages pass her by.

She's already immune by subtype. The label exists so the read shows on the card when the Grey Writ is
in force.

**At the table:** "Varro's writ doubled the order's price. Everyone sworn paid it. Falla didn't."
(Order Master Hesketh Varro is a proposed name, approved by Bryan for try-out.)

**Power notes and risks:** it's the most dramatic option and it lines up with the story (the order's
coffer funds the Connivance; see the lore proposal below). But it's narrow: campaign only, a few
chapters, nothing in PvP. On its own it fails "rewarding" most of the time.
**Scope:** the chapter pressure and its frequency belong to `pve-pressure-designer`. Hand-off: a
`purchase_tax` rule in `story_chapter.gd` keyed on `subtype == "Augury Mage"`, and an optional
`tithe_bonus` chapter field. Both are data-driven.

## 3. Recommendation: Option A, with C as the late-campaign escalation

Ship A now. It's constant, it's in every mode, it touches two Augury cards and no Falla text, and it
delivers Bryan's exact sentence every time the season turns. Keep C on the shelf for the conspiracy arc
("Piecing It Together", e.g. "The Grey Cowls"), where the tithe going up is the order showing its hand.

**Final numbers**

```
Falla                                         3 Influence · 1 Food
Recruit                                       VP 2 · +2 Influence
-------------------------------------------------------------------
MAY change the Auspice freely.
```

```
Channeler (a3)                                3 Influence · 1 Food
Recruit · Augury Mage                         VP 1 · +2 Influence
-------------------------------------------------------------------
MAY pay 1 Influence to change the Auspice.
```

```
Witchdoctor (a7)                              4 Influence · 1 Food
Recruit · Augury Mage                         VP 1 · +3 Influence
-------------------------------------------------------------------
MAY pay 1 Influence to change the Auspice.
```

- Tithe = 1 Influence, paid at the moment of change, from the pool.
- Augury Initiate: untithed.
- Ghoul Shaman trophy and Dark Magic: not Augury Mages, so untithed.
- Falla's data: `subtype` stays null. No "Unsworn" tag until Option C is built.
- Keyword-first note: Falla's "+2 Influence" lives on the stat row and is not restated in the rules box.

**Lore proposals (Bryan owns canon; lore-keeper to voice):**

1. *The order's tithe.* The Augury order takes a coin each time one of its full mages turns the season
   for a lord. Initiates turn the gentle seasons for free as part of their teaching.
2. *Where the coin goes.* The coffer by the Auspice banner is the order's. In the conspiracy arc it turns
   out the tithe has been funding the Connivance. Paying it was helping the people who broke Falla.

---

# Part 2: Bind Your Spell Book, the inscription budget

## Read this first: what "Influence cost" means for a deck card

A card in your personal deck **never pays its `cost_inf` in a match.** `buy_cost()` only applies to
market buys, and deck-building has no cost budget (`meta_progress.gd`: min 10, max 50, a dup cap,
nothing else). Take an owned Amelioration (printed 9) put into your deck: it plays for 1 Food each time
it comes up.

So the Spell Book's printed Influence cost can't be a price. **It is the budget meter.** It holds the
card's power inside one rarity band compared with the other cards a lord could put in that slot. That
matches the spec's "you choose the shape, not the size." The cap is the size. The inscriptions are the
shape.

(Alternative if Bryan wants the cost felt in-match: make the surcharge an Influence *cast* cost paid on
play, the way the Dojo and the Armory spend Influence. That's a small new rule, it changes the
fantasy, and it isn't what I recommend. Noted so the choice is explicit.)

## The base card

```
<Lord's name>'s Spell Book                     6 Influence · 1 Food
Conjuration · Spell                            VP 2
-------------------------------------------------------------------
Draw 2 cards.
```

- Built as a clone of `j4` Empowered Spell Book: `drawOnPlay: 2`, `vp: 2`, `cost_food: 1`, subtype
  `Spell`.
- Max 1 copy in a deck (dup cap 1, tighter than the signature cap of 2).
- Proposal: you must own an Empowered Spell Book (`j4`) to bind one. It's the blank book you write in.
- Binding 30 Standing, re-inscribing 10 Standing (from the spec, economy-designer's dials).
- Food: like `j4` today, it costs 1 Food to play. See defect 3 below. If Bryan rules that every Spell
  costs 0 Food, the Book gets a hidden +1 Food and the cap should drop to 8.

## Slot rule and cap

- **Up to 2 inscriptions, each a different one.**
- Each inscription adds its surcharge to the printed cost. **Hard cap: 9 Influence** (Amelioration's
  level, the top of the rare band for conjurations). So there are 3 surcharge points to spend.
- The cap checks the **authored** printed cost, never an in-match price. No discount (Scriptorium,
  Usurp, Dark Bargain) can open up room for more inscriptions.
- Rules box order: the base draw line first, then the inscriptions in table order.

## The inscriptions

"Wiring" says how an engineer hooks it up. **Data** = set a key that `play()` already reads for any
card, with no code. **Hook** = `play()` keys the existing effect on a card *id* today, so add a one-line
data-key check that calls the same code.

| # | Inscription | Learned by owning | Rules text added | +Inf | Reuses (existing card's effect) | Wiring |
|---|---|---|---|---|---|---|
| 1 | Deeper Reading | `j8` Amelioration | Base line becomes "Draw 3 cards." | +2 | `drawOnPlay` (Amelioration `j8`) | Data: `drawOnPlay` 3 |
| 2 | The Lean Page | `j5` Dark Magic | "Change the Auspice to Famine." | +1 | Dark Magic's forced Famine (MD §2: no use consumed, counts as a change for the Necromancer) | Hook: `forcesAuspice: "famine"`. **Blocked until `j5` itself is ported (defect 2)** |
| 3 | Hen-Wife's Blessing | `j1` Brood | "+1 Food." | +2 | `food` on a non-permanent (Farmer `f1`) | Data: `food` 1 |
| 4 | Familiar's Eye | `j3` Familiar | "The Mystic: Draw a card." | +1 | `mysticDraw` (Conjurer's Aid `c1`) | Data: `mysticDraw` 1 |
| 5 | Seal-Sight | `j_sleep` Sleep Spell | "Reveal one hidden monster seal condition." | +1 | `revealsSeal` (Seer `a10`) | Data: `revealsSeal` true. No-ops in modes without seals (the `has_method` guard) |
| 6 | Hound's Bite | `j2` Armored Hound | "+2 Creature ATK." | +2 | `atk_creature` on play (Armored Hound `j2`) | Data: `atk_creature` 2 |
| 7 | Tiger's Roar | `j9` Tiger | "+2 Morale ATK." | +3 | `atk_generic` on play (Vanguard `w9`'s payout pool) | Data: `atk_generic` 2 |
| 8 | Golem's Care | `j7` Golem Defender | "Heal a creature." | +2 | `heal_uses += 1` (Cleric `c7`, via `HEALER_IDS`) | Hook: `grantsHeal: 1` |
| 9 | Gryphon's Flight | `j6` Gryphon | "You may move a card you played this turn to Legend." | +1 | `legend_send_uses += 1` (Sacrificer `c2`) | Hook: `grantsLegendSend: 1` |
| 10 | Roost Master's Eggs | `j10` Sir Cluckles | "+2 Influence." | +2 | `inf` on a non-permanent (Pikeman `w1`) | Data: `inf` 2 |

Text follows the attack-type ruling (one symbol, type as a word). Render "Creature" and "Morale" with
the single ATK symbol, the way the live cards do.

**How I priced them** (anchored to real cards): `j4` to `j8` is +1 draw and +1 VP for +3, so +1 draw is
about +2. +1 Food is about one more card played, so +2. Pikeman pays 2 for +2 Influence. Typed one-shot
ATK +2 is +2. Untyped Morale ATK is the most flexible damage in the game (the Armory sells it at 4
Influence each), so +3. Heal is a service the economy prices high, so +2. A Legend send, a seal reveal,
a Mystic-only draw and a double-edged Famine are each +1.

**Sample legal books at the cap (9):** Deeper Reading + Seal-Sight (draw 3, read a seal). Hen-Wife's
Blessing + The Lean Page (draw 2, +1 Food, force Famine). Hound's Bite + Gryphon's Flight. Tiger's Roar
alone. Golem's Care + Familiar's Eye. Every one of them lands next to Amelioration (draw 3, 3 VP) and
not above it.

**Not sources:** `j11` Owl Familiar isn't in the rarity table, so it can't be owned (it isn't in
`collectible_ids()`). Possessions, monsters and Auspices aren't collectible. If Owl Familiar becomes
collectible later, it's a natural source for a "+1 Influence, draw nothing" page.

## Banned pairs

| Pair | Why |
|---|---|
| Deeper Reading + Familiar's Eye | Draw 4 under Mystic, on top of Mystic's own turn-start draw. This is the big-hand engine Supplier and Necromancer decks want. Keep one Book at a maximum of 3 cards drawn. |

Everything else is either capped by the budget (any pair with Tiger's Roar; Hound's Bite + Golem's Care
is 4) or fine. Watch items, not bans:

- **The Lean Page + Hen-Wife's Blessing in PvP:** you starve every rival's Farms and feed yourself. It's
  one card with one copy, so it can't lock anyone out, and the Irrigator answers it. If it shows up in
  friend tests as griefing, ban the pair.
- **The Lean Page + Seal-Sight:** read that a seal wants Famine, then trip it on purpose. That's skill
  expression. Allowed.
- **With Falla Option B,** The Lean Page becomes an anti-Augury weapon. That's another reason I
  recommend A.

## The Scriptorium (`bg12`) combo flag: resolved, no interaction

- `bg12` reads "Spells cost 2 less Influence." That's a **buy** discount. The Book is authored into the
  deck and never bought, so the Scriptorium never touches it. The cap rule above (cap checks the
  authored cost) closes the door if the Book is ever made buyable.
- Separately, **`bg12`'s discount isn't implemented in Godot.** `buy_cost()` has no Spell branch. It's
  text only today. See defect 1.

## Data shape for the build

- Profile: `spellbook: {name: String, inscriptions: [id, id]}`.
- New data file, e.g. `data/spellbook_inscriptions.json`: each entry holds `{id, name, source_id, text,
  surcharge, delta}`, where `delta` is the key changes from the table.
- At match build: clone `j4`, set id `spellbook`, the name, `cost_inf = 6 + sum(surcharge)`, apply each
  `delta`, then join the rules text.
- Bind screen: an inscription is selectable only when `MetaProgress.owns(source_id)`. Grey out the
  banned pair and anything that would go past 9.
- PvP open question for Bryan: do personal decks (and therefore Books) come to friend matches, or does
  PvP use standard decks? The Book is balanced for either, but every seat should follow the same rule.

---

# Defects found while reading (check before treating anything as balance)

None of these appear in `docs/qa/TEST_PLAN.md` as far as I could find. They're for qa-lead to confirm.

1. **Scriptorium `bg12`: "Spells cost 2 less Influence" isn't implemented.** `buy_cost()` has no
   branch for it.
2. **Dark Magic `j5` doesn't force Famine in Godot.** There's no `j5` case in `play()`. It *does* draw 3
   through `drawOnPlay: 3`, but its card text only says "Change Auspice to Famine." The MD §8 line is
   "Change Auspice to Famine; Draw 3 cards," and MD §2 says it forces Famine and counts as a change.
   Data, text and engine all disagree. Inscription 2 waits on this fix.
3. **Spells and Food.** `play()` says "Spells cost NO Food," but only `j_sleep` carries `spell: true`.
   `j4`, `j5` and `j8` are subtype `Spell` without the flag, so they cost 1 Food. That needs a designer
   ruling: is the flag meant for every Spell, or only targeted ones?
4. **Sleep Spell `j_sleep` is parked** (kept out of markets, not playable). It's in the rarity table,
   so it counts as collectible, but confirm a lord can actually come to own one. If not, Seal-Sight has
   no source until it's unparked.
5. **Owl Familiar `j11`** is missing from `shop_economy.json` rarity, so it can't be collected. That may
   be intended (a fishing or quest reward?). Worth confirming.
