# Market Possessions by Row (card layer)

> **2026-12-29:** Bryan revised WHERE possessions live: "ALL possessions live in the conjuration deck. They may only be exposed by buying conjurations." Each row's possessions are now shuffled into the Conjuration deck; a conjuration purchase looses any drawn on the refill, and each seizes a slot in its home row below (caps unchanged). Built in Godot.

Owner: tcg-designer. Date: 2026-12-17. Implements Bryan's ruling of 2026-12-17 (possessions by market row).
Data: `Connivances_Godot/connivances/data/cards.json`, `conjurations` list, ids p1 to p10.
Numbers are first-pass and pending playtest.

## The ruling this serves (summary, not restated on cards)
- Three kinds of possession, one per market row. Each lurks shuffled in its row's market deck and seizes a
  slot when drawn into that row; the card it lands on is its host.
- Pool = cap per row: Recruit 4 (of 6 slots), Building 2 (of 3), Conjuration 2 (of 3). A row is never fully
  clogged. Running out is fine.
- Monster raids never burn a possessed slot.
- Kill: banish with ATK >= DEF (Cleric: -2), or the Exorcist's Destroy (host spared). The possession goes to
  the killer's Legend (scores VP) and its on-defeat fires. Without the Exorcist the host goes to the bottom
  of its market deck.

## Final pool (8 live)

| id | Name | Row | DEF | VP | Auspice (+1 DEF) | On defeat (effect1) | Engine fields |
|---|---|---|---|---|---|---|---|
| p8 | Hungry Ghost | recruit | 2 | 1 | Famine | Draw a card. | drawOnPlay 1 |
| p9 | Fox-Spirit | recruit | 3 | 2 | Mystic | Draw 2 cards. | drawOnPlay 2 |
| p10 | Hollow Reaper | recruit | 3 | 2 | Harvest | You may move a card to Legend this turn. | onDefeatLegend |
| p2 | Demon | recruit | 4 | 3 | Hunter | Draw a card. You may move a card to Legend this turn. | drawOnPlay 1 + onDefeatLegend |
| p6 | Haunting | building | 4 | 3 | Mystic | Draw 2 cards. | drawOnPlay 2 |
| p5 | Cursed | building | 5 | 3 | Harvest | Draw 3 cards. | drawOnPlay 3 |
| p4 | Nether Beast | conjuration | 3 | 2 | Famine | Draw 2 cards. | drawOnPlay 2 |
| p1 | Lesser Demon | conjuration | 3 | 2 | Hunter | You may move a card to Legend this turn. | onDefeatLegend |

Every card's rules box reads "On defeat: ..." and nothing else (keyword-first). effect2 is "" on all of them.

## Retired alternates (qty 0, no possessionRow; kept drop-in ready)
| id | Name | Would sit in | DEF | VP | On defeat | Why benched |
|---|---|---|---|---|---|---|
| p3 | Evil Possession | conjuration | 4 (was 3) | 3 | Draw 3 cards. | At DEF 3 it paid 3 VP + 3 cards, strictly better than Nether Beast at the same cost; the row's outlier. DEF raised to 4 so the alternate is sane if revived. Name is also the weakest in the set. |
| p7 | Undead Rising | building | 4 | 3 | Draw a card. You may move a card to Legend this turn. | Its rulebook on-defeat (draw 3, play any, end-of-turn three-way choice, Famine auto-play) is not built. Rewritten to a buildable reward; `onUndeadRising` flag removed. |

The engine (`_row_possession_defs`) already excludes qty 0 and falls back to `POSS_ROW_DEFAULT` for rows,
so the alternates stay out of every pool until someone sets qty back to 1.

If Bryan wants the original Undead Rising back, it needs one new effect:
`onDefeatReveal: 3` = put the top 3 of your deck into a "risen" zone; you may play them this turn at normal
cost; at end of turn each unplayed one goes to hand, top of deck, or Legend (player picks per card).
The Famine clause (auto-play all, then all to Legend) should be dropped either way: it is a hidden
mode switch on a card that is only visible for a moment.

## Reasoning

### Which to keep
- **Conjuration (2 of 3):** Nether Beast and Lesser Demon, one draw reward and one Legend reward, both DEF 3
  / VP 2. The conjuration row is where the Conjurer's own dabbling loosed possessions, so it stays the
  cheaper, more frequent row. Evil Possession benched (see above).
- **Building (2 of 3):** Cursed and Haunting. Buildings are the most expensive hosts (4 to 12 Influence), so
  this row carries the biggest kills: DEF 4 and 5, VP 3, the most cards drawn. Undead Rising benched as
  unbuildable.

### Recruit row design (3 new + Demon)
The recruit row is the cheapest, busiest market and the one a new player leans on first. Four
possessions can take 4 of its 6 slots, so the row must be clearable early:
- **Ladder of DEF 2 / 3 / 3 / 4.** Hungry Ghost at DEF 2 is clearable with almost any early ATK (free
  with a Cleric). Demon at DEF 4 is the row's "big one."
- **VP ladder 1 / 2 / 2 / 3, total 8.** Whole live pool = 18 VP (recruit 8, building 6, conjuration 4),
  against 19 VP for the old seven. Possession VP stays a side pot next to monsters (4 to 7 VP each).
- **Rewards mix draw and Legend.** Legend sends are good in a deck-builder (bank a played card's VP and thin
  the deck) but only on a turn you have a card worth retiring. Demon got +1 draw on top of its Legend send so
  it is no longer the same card as Hollow Reaper with +1 VP; that justifies its DEF 4.
- **Auspice tags balanced 2/2/2/2** across the live eight (Famine: Nether Beast, Hungry Ghost. Hunter:
  Lesser Demon, Demon. Harvest: Cursed, Hollow Reaper. Mystic: Haunting, Fox-Spirit).

### Farming check
- Live pool is finite: every possession is qty 1 and goes to Legend when killed, so nothing loops in a
  normal match. Max haul from the full pool is 18 VP, 11 cards, 3 Legend sends.
- **Watch: dabble mode.** `_dabble()` (Summoner's Plight) mints a fresh random possession instance on a
  conjuration buy, with replacement. That is repeatable VP. It should draw only from conjuration-row,
  qty > 0 possessions (p1, p4), never Hungry Ghost (DEF 2, free with a Cleric). Engineering note, not a
  data change.

## Names and flavor
Plain English names like the rest of the set, Japanese-key in the art. Lore frame (WORLD_AND_LORE_REFERENCE,
FACTION_IDENTITIES): possessions are wild-magic backlash from young, barely leashed conjuring, a greed tax,
not portal monsters. Recruit possessions are that backlash catching hold of the people you would hire.

Flavor lines (not on the card: effect2 renders as a plain rules line, so flavor there would read as rules.
Ship these if a separate flavor field is added):
- **Hungry Ghost:** "It came through a careless summoning with nothing but appetite, and found a hireling
  who had not eaten in days."
- **Fox-Spirit:** "Her answers got cleverer. Her smile got wider. No one in Theipeann can say when she
  stopped blinking."
- **Hollow Reaper:** "He still walks the rows at dusk with his scythe. The thing inside him is not
  cutting grain."
- **Demon:** "Hire it, and it will hire you."

## Art
`card_view.gd` keys art by card id, so p8, p9, p10 render with no art until `art/p8.png` etc. exist.
`art_id` was added on the new three as a placeholder hint (only some table views honor it):
- p8 Hungry Ghost -> p3 art (robed spectre; p3 is benched, so no live collision). New art wanted.
- p9 Fox-Spirit -> p6 art (a person seized by a dark presence). Collides with live Haunting; **needs its
  own art most** (a kitsune shadow over a hired seer).
- p10 Hollow Reaper -> p7 art (straw-hatted skeletal reaper; p7 is benched). Good fit; could ship as is.

## Open flags for engineering
1. **No new effects needed** for the live eight. All rewards use drawOnPlay and onDefeatLegend; Demon and
   benched Undead Rising use both together (the engine checks them independently).
2. **auspiceBuffHP is not applied to possessions.** `banish_cost()` reads raw `def` minus Cleric; the
   +1 DEF under the tagged Auspice (rulebook 8D) only applies to Trophies and monsters today. Either apply
   it in `banish_cost` (and the DEF shown on the card) or drop the field. Recommendation: apply it; it is
   the only reason the tags exist and it makes Auspice choice matter for clearing.
3. `POSSESSION_IDS` (dabble) still lists p3 and p7 and not p8 to p10; see Farming check.
4. Rulebook 8D table and the MD "Nth Creature Possession" trigger text are superseded by this doc; queue
   for the next MD.
