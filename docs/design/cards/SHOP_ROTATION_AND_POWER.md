# The Shoppes: Rotating Stock + Card Power (spec)

Status: PROPOSAL for Bryan's review (he asked me to spec this inline). Phase 1-4 QA
feedback, items 3, 9, 10, 10a, 10b. Nothing built yet. Numbers here are dials, all
destined for `data/shop_economy.json` so they stay editable without code.

Supersedes the "show every sellable card, grouped by rarity" shop from Phase 3b
(`SHOP_ECONOMY_PHASE3B.md`); pricing tiers and the deck band from that doc stay.

## Goals (from Bryan)

1. Do not show every card every time. Keep a small rotating stock (~16), weighted by
   rarity, that refreshes over time. (#9)
2. Lay the shop out by faction, then by cost, as card tiles you can see, not a list of
   names. Show the cost clearly. (#10)
3. Give every card a Power ("awesomeness") rating that nudges its price up or down from
   the rarity average, and that we can reuse later to compare two decks' strength for
   matchmaking. (#10a)
4. Make it explicit that buying adds the card to your catalog; you still have to add it
   to your personal deck before it is in your games. (#3, #10b)

## What the card data already gives us

- Faction = the card's `guild` field: Warrior, Augury Mage, Builder, Conjurer, Farmer,
  Factionless (just `falla`). Possession tokens are not sellable and never appear.
- Per-card art exists at `res://art/<id>.png`, so tiles can show the real card face.
- Rarity per card and the tier costs already live in `data/shop_economy.json`.

## 1. Rotating stock

- The shop holds a saved, per-profile stock of up to **16 distinct cards**.
- Each slot is filled by a **weighted roll over rarity** (so the mix varies run to run
  but trends affordable), default weights:
  - common 50, uncommon 30, rare 15, signature 5
  - Guardrails: at least **3 commons** in every stock (so a near-broke lord always has
    something to buy), and at most **2 signatures**.
- The draw excludes cards the lord already owns up to that card's duplicate cap, and
  cards tagged `chest_only`, so the stock is always things you can still use.
- **Refresh cadence:** the stock rerolls when the lord **completes a mission** (any
  Welcome chapter or exploration stage). It is stable between menu visits inside the
  same run, so you can leave and come back to deliberate on a purchase. This ties the
  shop to progression and stops reroll-spam for one target card.
  - Optional later: a manual "Seek new wares" reroll button that costs a little Standing.

Anti-soft-lock (Bryan's rule): the first area (Cave) is free and the early quests are
free, so a new lord is never priced out of progressing by the shop; the commons floor
above reinforces it.

## 2. Card Power (awesomeness) and its price effect

- Every sellable card gets an integer **Power 1..5** (5 = a chase bomb). Stored as a
  `power` map in `shop_economy.json`; unrated cards fall back to a per-rarity baseline.
- Baseline Power by rarity: common 2, uncommon 3, rare 4, signature 5.
- **Price formula (proportional, keeps the rarity bands mostly intact):**
  `price = round( tier_cost[rarity] * (1 + 0.15 * (power - baseline[rarity])) )`
  - Example (rare base 32): Power 5 -> 37, Power 4 -> 32, Power 3 -> 27.
  - A strong common still costs less than a weak uncommon, so rarity still reads at a
    glance while the rating gives a real, legible nudge.
- **Matchmaking hook (data only, no matchmaking yet):** a deck's power score is just the
  sum of its cards' Power. Expose `MetaProgress.deck_power(cards)` now so a later PvP
  matchmaker can pair similar-strength decks. Starter cards get Power ratings too.

First-pass Power ratings will be seeded from the existing signals (rarity, cost, effect)
and flagged as tunable; this is the part most worth a second designer pass later, but it
starts honest.

## 3. Layout: faction, then cost, as tiles

- Replace the rarity-grouped text rows with **faction sections** in a fixed order:
  Warrior, Augury Mage, Builder, Conjurer, Farmer, Factionless. Only factions that have
  cards in this rotation show up.
- Each card is a **tile**: the card art, its name, a clear **cost badge** in Standing,
  **Power pips** (1..5), a rarity-tinted border, an **owned x/cap** note, and a Buy
  button (disabled/"Owned" at cap, dimmed when you cannot afford it).
- Tiles sort by cost ascending within each faction, and lay out in a scrollable wrap so
  16 tiles read as a shelf, not a column.

## 4. Copy

- Shop header line (replaces the current hint):
  "Buy a card to add it to your catalog. You still add it to your personal deck in Your
  Lands before it rides to battle."
- After a buy, a short toast: "Added to your catalog." plus the deck reminder.

## Open decisions for Bryan

- **D1 Add-to-deck fee.** Today the economy is: buy costs Standing, adding a card to your
  deck is free, removing (trimming) costs Standing and is permanent. Item #3 reads like
  you want **adding to the deck to cost a fee too**. Which do you want?
  - (a) Keep it as built: buying costs, adding is free, only trimming costs. (The copy
    just teaches "bought is not the same as in your deck.")
  - (b) New: adding a bought card to the deck also costs Standing (a second small sink).
- **D2 Rarity weights / stock size.** Default 16 cards at common50/uncommon30/rare15/
  signature5 with a 3-common floor. Good, or do you want it leaner (fewer, rarer) or
  richer?
- **D3 Reroll cadence.** Refresh on mission completion (my pick), vs every shop visit, vs
  a paid manual reroll. On mission completion reinforces "about one card a run."
- **D4 Power scale.** 1..5 with the 0.15 proportional price nudge. Fine, or do you want a
  wider swing so a great card visibly costs more?
