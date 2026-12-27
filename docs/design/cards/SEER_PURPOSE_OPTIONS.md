# The Seer: three ways to see what's coming

Owner: tcg-designer. Status: **Option B (Foresee) CHOSEN by Bryan and BUILT 2026-12-27** (Godot `onboarding` a48cb5c, test `test_seer_and_gates_v145`): all three market rows, seal reveal kept as "Reveal one hidden seal", rating 3. Owlbear-weakness extra not built. Date: 2026-12-27.
Read against the live Godot data and engine (`connivances/data/cards.json`, `data/shop_economy.json`,
`data/journey_chapters.json`, `scripts/game_state.gd`, `scripts/antagonists/*.gd`), not memory.
Supersedes `docs/design/SEER_SECOND_SKILL_OPTIONS.md`, which was written for the old sim's Bot/Duel
mode families (see "Why not the earlier menu" at the end).

Bryan: "The seer seems only to have one ability and that's for the creeping doom. If we are to keep him
in the market, we need him to have a purpose." Fantasy brief: the one who sees what's coming.

---

## 1. Why he's weak now

**The card** (`cards.json:931-965`, `a10`): Augury Mage, 3 Influence, 1 Food, 1 VP, +2 Influence,
"Reveal one hidden monster seal condition." (`revealsSeal: true`), qty 3. Shop rating **2**
(`shop_economy.json:60`), uncommon (`:88`).

**The second line only works in one engine.** `play()` runs the reveal only if the antagonist has the
method: `if bool(card.get("revealsSeal", false)) and antagonist and antagonist.has_method("reveal_seal")`
(`game_state.gd:1293-1296`). The only `reveal_seal()` in the codebase is `PortalGuardians`
(`portal_guardians.gd:392`), so it only works in Creeping Doom and in PvP (which runs on the Portal
engine). Every story chapter runs on `story_chapter.gd`, which extends `cave_base.gd`, and that base
starts by emptying the monster apparatus (`_clear_doom`, `cave_base.gd:42-46`). The Cave, Cliffs and
Crags quests use the same base. Long Winter, the Treant and the Castle siege have no seals either. In all
of those modes the line quietly does nothing.

**Even where it works, it's thin.** It reveals the *first* hidden guardian in queue order, not one you
pick (`portal_guardians.gd:393-400`). The Ghoul's seal is already visible (`:412` comment), and every
seal shows itself the moment it breaks (`:202`). It's information with a small ability rider
(`:403-406`), and in solo you often can't act on it.

**Every card on his chassis has a live line in every mode.** Oracle, Mage Caller, Channeler, Soothsayer,
Scribe and Herbalist all cost 3 / 1 Food / 1 VP / +2 Influence (`cards.json:615-824`). Each one does
something wherever it's played: the Library/Armory gate, the Augury scry (`game_state.gd:1227`), the
season change (`:1279`), the conjuration gate (`:1208`), the Mystic draw (`:1283`), the Food per mage
(`:1259`). Outside the Portal, the Seer is the only one on that chassis that's just "+2 Influence for 3."
That's a card that loses value when you buy it, and players notice.

**One other hidden thing exists outside the Portal:** the Owlbear's weakness on the cautious path
(`cave_owlbear.gd:22`, revealed on first strike at `:130-131`). No other chapter hides anything. Story
beasts show their weakness on the row (`cave_base.gd:144-149`) and the batter schedule is fixed
(`story_chapter.gd:159-167`). So "reveal the hidden thing" can't carry him across the campaign.
Information isn't scarce there, so the Seer has to *do* something with what he sees.

---

## 2. The options

All three keep the chassis (3 Influence, 1 Food, 1 VP, +2 Influence), keep `revealsSeal` as a rider
where seals exist, and touch no other card. Each looks at a different future: **the enemy's next blow
(A), the market's next arrival (B), and your own next draw (C).**

### Option A: Forewarned (he sees the blow coming)

```
Seer                                          3 Influence · 1 Food
Recruit · Augury Mage                         VP 1 · +2 Influence
-------------------------------------------------------------------
Forewarned. Reveal one hidden seal.
```

Glossary (not printed once a glossary exists):

> **Forewarned.** The enemy's next blow against you before your next turn is turned aside. A blow that
> would disable one of your permanents doesn't. A batter on your ward deals 1 less. You hold one
> Forewarning at a time.

Interim printed text, following the Falla precedent (no glossary yet):
"Forewarned: the enemy's next blow before your next turn is turned aside (no disable, or 1 less batter).
Reveal one hidden seal."

- **Portal modes:** the first monster that would disable one of your permanents (`portal_guardians.gd:246`)
  or siege your Wall (`:252`) fails to. In PvP the shared monster pass goes most-VP-first, and the leader
  is the one who most needs this.
- **Story chapters:** every one of the 31 chapters with a `batter` has it trimmed by 1. In the 8 chapters
  with `harass`, and on the Owlbear's swipe (`cave_owlbear.gd:212`), the disable is stopped instead.
  `take_turn` harasses before it batters (`story_chapter.gd:150-167`), so "next blow" is always clear.
- **Rides on:** the existing harms. Every disable site already emits `permanent_disabled`: Portal
  `:246/:252/:677`, `cave_base.gd:91`, `four_horsemen.gd:338/:374`, `castle_siege.gd:110`,
  `treant_siege.gd:127`, the PvP raid at `game_state.gd:1088`, and `_batter` at `cave_base.gd:74`.
  No new penalty anywhere. It only softens harm that already exists.
- **Rating:** 3 (up from 2). Cost unchanged.
- **Complexity:** one new keyword, one per-player token that lasts through the enemy turn, and a
  visible "turned aside" moment. **That UI is mandatory** (the Falla lesson: players don't see things
  that fail to happen). A small eye glyph on the Kingdom while you hold it, and a log line: "The Seer saw
  it coming. Your Siege Tower stands."
- **Combo risk with Augury cards:** none. No Augury card reads disables or batters.
- **Real risk is on the threat side.** In the 10 `survive` chapters the batter is the whole clock (caps
  of 2-3). If a Seer shows up in about 65% of hands, that's roughly 1 integrity a turn back, and that
  changes chapter tuning. It also edges toward the Builders' job (repair is theirs,
  `FACTION_IDENTITIES.md:19`), with prevention competing against cure. **pve-pressure-designer must
  sign off** before this is built. The 1-point batter trim is my guess, not a measured number.

### Option B: Foresee (he sees who comes to market)

```
Seer                                          3 Influence · 1 Food
Recruit · Augury Mage                         VP 1 · +2 Influence
-------------------------------------------------------------------
Foresee. Reveal one hidden seal.
```

Glossary:

> **Foresee.** Look at the top 3 cards of one market's supply (Recruits, Buildings or Conjurations). Put
> one back on top and the others on the bottom.

Interim printed text: "Foresee: look at the top 3 of a market supply; put one on top, the rest on the
bottom. Reveal one hidden seal."

- **The moment:** three faces come up the road. You put the Pikeman on top and send the other two away.
  You buy the card in the Recruit row you came for, the slot refills, and the Pikeman steps into it.
  Buy him too if you have the Influence, or leave him waiting for next turn.
- **Every mode has a market,** including every story chapter. `cave_base.market_filter` only drops
  Walls and the Trophy Room (`cave_base.gd:37-38`). So the Seer is live wherever he can be bought.
- **Portal modes:** the same, plus monsters raze market slots when your board is empty
  (`portal_guardians.gd:262-263`) and the refill pulls from the supply you arranged. PvP: the supply
  is shared (`game_state.gd:340`), so whoever buys from that row next gets your pick. You can bury the
  card a rival is waiting on, which fits "starve out other players" (`FACTION_IDENTITIES.md:24`).
- **Possessions:** a possession among the 3 goes to the bottom unless you choose it. That's the same
  place the engine already sends a possession that hits its row cap (`game_state.gd:3750`). So the Seer
  sees the haunting coming and turns it away, using a behavior that already exists.
- **Rides on:** `_refill_market`, which takes the top of the supply (`mdeck.pop_back()`,
  `game_state.gd:3745`), the same top Usurp and the Market Gardener reveal (`:2984`). Foresee only
  reorders an array the game already has. It adds no new market rule, no discount, and no extra
  replacement.
- **Doesn't step on the Market Gardener.** `f7` (`cards.json:1845-1877`, rating 3) replaces a card
  blind at 1 less. Foresee replaces nothing. It *chooses what the Gardener will reveal*. The two
  cooperate across factions instead of competing.
- **Rating:** 3 (up from 2). Cost unchanged.
- **Complexity:** one keyword, one "pick 1 of 3" overlay (the scry overlay at `table.gd:3768` already
  shows a card in the inspection profile, so the 3-card version extends it), and a row choice (Recruit
  tab first, Buildings and Conjurations beside it).
- **Combo risk with Augury cards:**
  - Seer + a Channeler/Witchdoctor turning the season to Usurp (`game_state.gd:2898-2899`): you pick the
    card, then the Usurp swap reveals it at 1 less. It's a real 2-card Augury play, capped at one
    discount by the existing single `_fortune_turn` flag (`:1968`). Healthy.
  - Seer + Soothsayer under the Mystic (`:1208`): foresee the Conjuration supply, put a creature on top,
    and buy it with no Conjurer. That gives the Augury the mid-game attack route the designer asked for
    (`FACTION_IDENTITIES.md:35`), but it also feeds the "everyone leans on conjurations" worry Bryan
    raised about the market. Watch it in playtest.
  - Digging for the single Necromancer (`a8`, qty 1) gets more reliable. That's mild, since he still
    costs 5.
  - Mage Caller looks at your *deck*, not the market, so the two don't interact.

### Option C: Cast Out the Omen (he sees your own fate)

```
Seer                                          3 Influence · 1 Food
Recruit · Augury Mage                         VP 1 · +2 Influence
-------------------------------------------------------------------
Look at the top card of your deck. You may send it to Legend.
Reveal one hidden seal.
```

No keyword needed. It's short enough to print as is.

- **The moment:** the top card flips. It's a Farmer from your starting ten. Send it to Legend. Your
  deck is one card leaner and you lose nothing, because Legend cards still score (`calc_vp` counts the
  Legend zone, `game_state.gd:3079-3084`).
- **Every mode has a deck,** so it works the same everywhere. In story chapters it works within the
  chapter only, since each stage is a fresh `new_game` from the profile deck (`cave_base.gd:28-29`). The
  campaign deck is never touched.
- **Rides on:** the scry reveal (`_scry_top`, `game_state.gd:3150-3159`, and the `top_revealed` overlay,
  `table.gd:3755`) and `send_to_legend` (`game_state.gd:3089`). It's the faction's stated job: "wield it
  ... to thin decks" (`FACTION_IDENTITIES.md:23`).
- **Doesn't step on the Hunter.** The Hunter season and the Hunter warrior send a card you've *played*
  (`game_state.gd:2924-2944`). The Seer sends one you *haven't drawn yet*. It's a different decision.
- **Rating:** 3 (up from 2). Cost unchanged.
- **Complexity:** the lowest of the three. The existing reveal overlay gets two buttons ("Send to
  Legend" / "Leave it on top"). The Expediter's offer prompt (`expediter_offer`, `net_session.gd:63`) is
  the precedent for a choice inside a play.
- **Combo risk with Augury cards:**
  - Seer then Mage Caller: if the Seer shows an Augury Mage, leave it, and Mage Caller's scry
    (`game_state.gd:1227-1228`) draws it every time. It's a cute guaranteed hit, and fair.
  - Necromancer (`:1477-1478`): a thinner deck means more mages per hand, so the one burst window comes
    more often. That's on-identity, but it's the one to watch in long Creeping Doom games.
  - Hunter season + Seer gives two sends a turn. Long games could snowball. **Dial if needed:** "If it's a
    Starter, you may send it to Legend." That keeps the main use and caps the ceiling.
- **Weakness:** thinning pays off slowly. In an 8-turn chapter with 3 copies you might thin 2 cards.
  It's real but quiet, and new players undervalue it. It's the safest pick, not the most exciting one.

---

## 3. Recommendation: Option B, Foresee

- **It lands in every mode for the same reason:** every mode has a market and every player shops. It
  does the same thing in a story chapter as in PvP. No mode-dependent harm, no dead text.
- **The player gets a fun choice every time it's played.** Three cards and one pick is exactly the kind
  of market decision Bryan said he wants more of. It's also an organic partial answer to his Merc Market
  worry: a player short on attack can dig the Recruit or Building supply for Warriors or Siege, without
  any rule forcing a market mix. (That market question is still parked, per Bryan. This just helps
  alongside it.)
- **It rides the Augury's own season.** Usurp is an Auspice, and the market replacement is its effect.
  The Seer is the augur who sees the Usurp before it lands. It combines with the Channeler and the
  Market Gardener instead of copying either.
- **It adds no new rule to the market.** It reorders an array the refill already reads. No discount,
  no extra buy, no penalty anywhere.

**A is the better fantasy and the worse fit.** "He saw the blow coming" is the most literal Seer, but it
changes the threat layer's numbers in every chapter and needs pve sign-off. If Bryan wants the Augury
to have a defensive role, make A a *different* Augury card later, not the Seer. **C is the fallback** if
the picker UI is too costly right now. It's half the engine work and squarely on identity, just quieter.

**Keep the seal reveal as the rider on whichever option.** It's the lore (the seals are Augury craft,
`FALLA_v3_OPTIONS.md:48-50`), Falla's Unheard moment builds on a Seer reveal (`:80`), and it costs
nothing where it does nothing. Two optional follow-ons:

1. Shorten the printed rider to "Reveal one hidden seal." (data key `revealsSeal` unchanged, so the
   Spell Book's Seal-Sight inscription keeps working, `FALLA_AND_SPELL_BOOK_v2.md:304`).
2. Give `cave_owlbear.gd` its own `reveal_seal()` that sets `weakness_known` and returns "weak to
   Creature." The existing `has_method` guard picks it up with no change to the card. If this is built,
   the rider reads "Reveal one hidden seal or weakness."

---

## 4. Engine work, in plain words

### For B (recommended)

1. **Data:** on `a10` add `"foresee": 3`. Keep `revealsSeal`. Update the text. Set the rating to 3 in
   `shop_economy.json:60`.
2. **Play:** when a card with `foresee` is played, offer the pick. The supplies are already arrays
   whose last element is the top (`recruit_deck.pop_back()` at `game_state.gd:2984`, `mdeck.pop_back()`
   at `:3745`). Show the last 3 (fewer if the supply is short, none if it's empty).
3. **New method** `foresee_pick(row, uid)`: move the chosen card to the top of that supply and the
   others to the bottom (`push_front`, as Usurp already does at `:2980`). Forward it over the network
   the way `usurp_replace` does (`:2970-2971`). "Choose none" is allowed and leaves the order as it was.
4. **Table:** a pick-1-of-3 overlay built from the scry reveal (`table.gd:3768`), with row tabs.
   Default to the Recruit row. Possessions show in the overlay so the player sees what they're burying.
5. **AI:** the AI never spends choice effects today (`_ai_play_phase`, `game_state.gd:837`, ignores
   Usurp and the season). Leave the order untouched for the AI, or later pick its best `_ai_card_score`
   (`:909`).
6. **Save/net:** nothing new to save. The supply order is already state. The pick is one forwarded
   action.
7. **Tests:** the pick becomes the next refill. A possession doesn't surface unless picked. It works in
   a story chapter (no Portal). It works on all three rows. A short supply shows what's there. A PvP
   pick by seat 1 is what seat 2 sees after a buy.

### For A (if chosen)

A per-player `forewarned` flag that survives `end_turn` and clears at your next turn start. A single
helper (for example `gs.turn_aside(owner)`) is checked at every harm site listed in Option A before the
`disabled = true` write, and in `_batter` before the subtraction. In the PvP monster pass, check the
*victim's* snapshot, not the working set (the same trap `_kingdom_of` already guards,
`game_state.gd:2790`). Add the eye glyph and the log line. Tests per site.

### For C (if chosen)

In `play()`, a card with `castsOut` runs a reveal like `_scry_top`, then offers two buttons. A new
method moves `deck.back()` through `send_to_legend` (`game_state.gd:3089`), forwarded like the other
choices. The rest reuses the existing overlay.

---

## Found while reading (for qa-lead)

1. **PvP discount leak (existing, not caused by any option here).** The Usurp and Market Gardener
   "1 less this turn" stamps `_fortune_turn = turn` (`game_state.gd:2985`) and checks it against `turn`
   (`:1968`). In a match, `turn` only goes up once per *round* (`:743`), so a slot one seat replaced
   stays discounted for every later seat that round. Please confirm whether that's intended. Option B
   avoids it by design (no discount).
2. **Earlier Seer menu is out of date.** `docs/design/SEER_SECOND_SKILL_OPTIONS.md` was written for the
   sim's Bot/Duel modes, and its pick ("the next card you play costs 1 less Influence") misreads the
   rules: cards are *played* for Food and *bought* with Influence (MD section 4, "Play cards from hand
   (1 Food each)"). Its Scry-2 option overlaps the Mage Caller, and its Storm Warning is an earlier
   version of Option A. Suggest marking it superseded by this file.
3. **Dead-text display (optional UI).** Until the rider has a home in every mode, `card_view` could dim
   the seal line when the active antagonist has no `reveal_seal`. That's a small honesty win on the
   card face.

## Why not the earlier menu

Of the old six: Read the Omens (discount) is mis-specified against Godot (item 2 above). Portent
(bank a resource for next turn) is fine, but it's an economy card with augury art, not foresight.
Foretell (scry 2) overlaps the Mage Caller. Storm Warning became Option A. Weak-Point Sight
(ignore Wall DEF) only has a target in PvP. Ward the Omen has no target in most chapters.
