# Items, the Blacksmith Forge, and Trophies (spec draft)

> Status: **DRAFT / proposal, 2026-11-30.** Captures Bryan's 2026-11-30 vision from the
> cave-trophy conversation. Decisions are flagged **[DECISION]**; nothing here is built.
> Owners: design-lead + tcg-designer (card layer) + pve-pressure-designer (drop tables).
> This is Phase 6 territory (it folds in the parked War Chest ceremony), not Phase 5.

## 1. The vision, in one breath

Bosses drop **thematic components** (wings, teeth, hide, horn). Components are **items**,
held in a new per-lord **inventory** (not cards). At the **Blacksmith** in town you combine
components; if you happen to hold a **complete recipe** (which the game never shows you), the
forge produces a **Trophy** - a real card added to your collection. Trophies have abilities,
**synergize with the Trophy Room**, and still cost Influence to slot into a deck like any
bought card. The mystery of the recipes is the hook: you experiment, and discovery feels earned.

This also gives the parked **War Chest** a real payload: a chest drops components, so "a War
Chest awaits" stops being flat Standing and becomes the front door to this system.

## 2. The loop

1. **Clear a boss / open a chest** -> roll its **drop table** -> 1+ components land in your
   **inventory**.
2. **Visit the Blacksmith** -> pick components to attempt a forge.
3. If the chosen components match a **recipe** you have not yet discovered -> **forge succeeds**,
   the Trophy card joins your **collection** (catalog), and the recipe is now **known**.
4. If they do not match -> a **miss** (see [DECISION] on miss cost below).
5. **Slot the Trophy** into your deck from Your Deck, paying the usual Influence/Standing add cost.
6. In a match, the Trophy is an **Active Trophy** permanent -> it fuels the **Trophy Room**
   (bg5: +2 Morale ATK per Active Trophy per Trophy Room), finally making that card live.

## 3. Data model (proposed)

New data file `data/forge.json` (one tuning surface, same pattern as `shop_economy.json`):

- **`items`**: `{ id: {name, rarity, art_id, flavor} }`. Components. E.g. `owlbear_claw`,
  `owlbear_feather`, `bogthing_core`.
- **`item_rarity` / drop weighting** (see section 5).
- **`drop_tables`**: `{ source_id: {rolls, table:[{item, weight}], guaranteed:[...]} }` keyed by
  boss mode id or chest id. The cave boss `cave_owlbear` is the first entry.
- **`recipes`**: `{ recipe_id: {inputs:{item:count}, output_card, hidden:true} }`. Inputs are a
  multiset of components; output is a trophy card id. **Hidden from the UI by default.**

MetaProgress profile gains:
- **`inventory`**: `{ item_id: count }` (a multiset, exactly like `unlocks` for cards).
- **`recipes_known`**: `[recipe_id, ...]` (for the "you've discovered N of ? recipes" meter).

Trophy cards themselves are **real cards in `cards.json`**, flagged `isTrophyMonster` (so the
existing Trophy Room / Dank Beast ATK math already counts them), with a Standing rarity + cost
entry in `shop_economy.json` so the Your-Deck add flow prices them with the existing machinery.
**They are forge-only, not shop-stocked** (add them to `chest_only` or a new `forge_only` guard
so they never appear in the Shoppes rotation).

## 4. The Blacksmith (town) UX

- A new town building beside the Shoppes and Your Deck: **"The Blacksmith."**
- Shows your **inventory** (components with counts + rarity) and a **forge bench**: drag/select
  components, press **Forge**.
- **Recipes are a mystery.** The player sees only what they hold and a discovery meter
  ("Trophies forged: 3"). No recipe list, no "you need X + Y" hints. [DECISION] how much nudge,
  if any (none / a vague thematic hint per component / a "these feel related" shimmer).
- On a **hit**: a forge ceremony (anvil strike, the Trophy card revealed and flying to the
  collection). This is also the **chest-open ceremony** reused.
- On a **miss**: feedback that nothing formed. [DECISION] does a miss **consume** the components
  (costly experimentation, protects against brute-forcing) or **return** them (free experimentation,
  friendlier)? Recommended middle: a miss returns the components but costs a little Standing or a
  "forge heat" charge, so brute-forcing is paced without punishing curiosity.

### Anti-brute-force (the real design risk)

With hidden recipes and a small component set, a player could just try every pair. Guards:
- Components are **rare** (section 5), so you rarely hold enough to spam attempts.
- A **miss cost** (above) paces attempts.
- Recipes want **2-3 components**, often **cross-boss** (an Owlbear claw + a Bog-Thing core), so
  you cannot complete a recipe until you have cleared multiple sources. This stretches discovery
  across the campaign instead of letting one boss hand you everything.

## 5. Rarity model for drops

Four item tiers mirroring the card ladder for legibility: **Common / Uncommon / Rare / Fabled**
components. A boss's drop table is weighted so most clears give common bits and the signature
"wings / fang" pieces are rare chase items.

- **Guaranteed vs rolled:** a boss may **guarantee** one common component (so every clear
  advances you) plus a **rolled** rare slot (the chase). [DECISION] exact odds; first pass:
  guaranteed 1 common, 70/22/7/1 common/uncommon/rare/fabled on the rolled slot.
- **Fabled** components gate the best Trophies, so a chase Trophy is a genuine multi-run goal,
  matching the Standing economy's "lofty multi-run" top tier.

## 6. Trophy cards (card-layer, tcg-designer owns)

- A Trophy is an `isTrophyMonster` permanent: a DEF body that sits in play, counts as an **Active
  Trophy** (feeds Trophy Room + Dank Beast), and carries **1-2 abilities** themed to the beast it
  came from (e.g. an Owlbear Trophy: a chunky taunt-ish body; a Stalker Trophy: a small evasive
  ATK piece).
- **Still costs to deck.** Forging grants the card to your **collection**; slotting it into Your
  Deck pays the normal Influence (in-match) and Standing add-cost (meta) like any card. Forging
  is not a shortcut past deckbuilding, it is a *source*.
- **Power rating:** Trophies get Power ratings in `shop_economy.json` like everything else, so
  their deck-power score and (if ever shop-legal) price behave. Likely **Rare/Signature** tier.
- This is what finally makes **Trophy Room (bg5)** worth buying: today it pays 0 because nothing
  grants Trophies outside the old monster-acquire path; forged Trophies are a reliable supply.

## 7. Ties to existing systems

- **War Chest (Phase 6, parked):** the chest *is* a drop-table source. `mark_area_stage_done`
  already returns `chest: "war_chest"` and the end card says "a War Chest awaits (forge ceremony
  coming soon)." This spec is that ceremony. Chests go to the inventory as components (or a
  guaranteed component + a roll).
- **Trophy Room (bg5):** revived, see section 6.
- **Shoppes / Your Deck:** reuse the add-to-deck cost + legality. Trophies are forge-only in the
  catalog.
- **MetaProgress:** `inventory` + `recipes_known` alongside `unlocks` / `decks` / `campaign_progress`.
- **Lore:** components and Trophies are lore-keeper flavor (the beast rendered down to a relic).

## 8. Open decisions (Bryan)

1. **Miss cost:** consume components / return them / return-but-charge (recommended).
2. **Recipe nudges:** zero hints (pure mystery) vs a faint thematic shimmer on relatable components.
3. **Drop odds + guaranteed slot** (section 5 first pass).
4. **How many Trophies at launch** (one per boss? a handful cross-boss?) and their power tier.
5. **Is this Phase 6** (after the cave is tuned and playtested), or sooner?
6. **Discovery meter:** show "N forged" only, or "N / total" (revealing how many exist)?

## 9. Phased build plan (once approved)

1. **Data + inventory:** `forge.json`, MetaProgress `inventory` + `grant_item` / drop-roll on
   boss clear (wire into `mark_area_stage_done`). Headless-testable.
2. **Forge logic:** recipe match + `forge(components)` -> grant trophy card, mark recipe known.
   Pure, headless-testable. No UI yet.
3. **Trophy cards:** author 1 per boss in `cards.json` + ratings; confirm Trophy Room math counts
   them (it already does).
4. **Blacksmith UI:** inventory view + forge bench + ceremony (reuses the end-card/chest ceremony).
5. **Chest integration:** the War Chest becomes a drop source; retire the flat-Standing placeholder.

Everything through step 3 is engine/data and unit-testable before any art or UI, so the system
can be proven headless the way the cave pack and the shop economy were.
