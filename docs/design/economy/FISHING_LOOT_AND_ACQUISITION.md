# Fishing Loot & Acquisition Spec (first pass, tunable)

Owner: economy-designer (acquisition / meta-currency layer only).
Status: FIRST PASS. Every number here is a tuning dial, not a law. Labels on
each table say what playtest signal should move it.

Scope: this spec covers only the ECONOMY of coupling Fishing into progression:
the loot-category odds, the tome-acquisition rule, trophy values, and the
Standing guardrails. The draw/drag reel UX and the Trophy Room presentation
flow belong to the other designer. In-match card cost/power belongs to
`tcg-designer`; I consume those ratings and price acquisition only.

Source data read: `Connivances_Godot/.../data/fishing.json`,
`data/shop_economy.json`, `data/cards.json`, and
`docs/design/cards/FISHING_TACKLEBOX_AND_FISH.md`.

---

## 0. Economy anchors (do not drift from these)

- A fight pays **6 Standing**. Fishing must never out-earn fights on Standing.
- Card ownership prices (Shoppes `tier_cost`): common **8** / uncommon **16** /
  rare **32** / signature **60**.
- Deck add/trim = **12** Standing (`deck.add_cost` / `trim_cost`). Shoppes
  auto-deck fee `buy_deck_premium` = **8**.
- Bait is bought with Standing (3 .. 34) and consumed per cast. Fish sell for
  0 .. 18 Standing. See the guardrail math in section 4: fishing is
  Standing-NEGATIVE per cast across the board; its payoff is LOOT, not Standing.

---

## 1. LOOT CATEGORIES (replaces "always a fish")

On a **successful land** (after the reel minigame is won), roll a loot category:
FISH / TOME / TROPHY / JUNK. The implementer picks the **highest bracket whose
`min_lure` <= LURE_total AND `min_catches` <= fish_caught_total**, then rolls the
category weights in that bracket. Double-gating on BOTH lure and lifetime
catches is the core lever: a new lord (0 catches) is locked to the first two
brackets and can NEVER pull a tome or trophy no matter how much lure a
consumable stacks; a kitted, experienced angler occasionally does.

| bracket | min_lure | min_catches | junk | fish | trophy | tome |
|--------:|---------:|------------:|-----:|-----:|-------:|-----:|
| 0       | 0        | 0           | 35   | 65   | 0      | 0    |
| 1       | 5        | 0           | 15   | 85   | 0      | 0    |
| 2       | 9        | 8           | 8    | 88   | 3      | 1    |
| 3       | 14       | 18          | 5    | 86   | 6      | 3    |
| 4       | 20       | 30          | 3    | 86   | 7      | 4    |

Reasoning: FISH stays the overwhelming result at every tier (this is a fishing
game). JUNK (the boot) is a meaningful early sting that fades as you kit up, so
it signals "get better bait" without ever feeling like the main outcome. TROPHY
and TOME are the top-bracket trickle. At bracket 4, 4% tome x ~4 casts/outing
(Trawler) = ~0.16 tomes/outing, i.e. roughly one tome every 6 outings of a
fully-kitted angler who is also burning 15-30 Standing of bait per outing. That
is deliberately slow.

TUNE BY: tome/trophy % per outing. If tomes feel like they arrive faster than
~1 per 5-6 kitted outings, drop bracket-4 `tome` to 3 or 2. If early game feels
empty, lower bracket-0 `junk` to 25.

Implementer notes:
- Compute LURE_total exactly as the existing loop does (tacklebox + rod/boat +
  burned consumables).
- If the chosen bracket rolls TROPHY or TOME but the eligible pool is empty
  after the lure-gate / min-catches / already-owned filters, **redistribute that
  weight to FISH** (never hand back a null catch).

---

## 2. THE TOME RULE (the Shoppes-safe coupling)

A **tome** is a real card from `cards.json` that enters the player's permanent
collection. The rule that keeps this from becoming a Standing-bypass:

> **A fished tome grants OWNERSHIP of the card (it unlocks / adds to inventory),
> bypassing only the Shoppes `tier_cost`. It does NOT bypass the deck
> `add_cost` (12). To actually run a fished card you still pay 12 Standing to
> slot it, exactly like any other owned card. The tome pool is curated: commons
> and a few uncommons, with a tiny rare tail. NO signatures, NO surcharge
> "service" cards, NO engine payoff cores are ever findable as tomes.**

Why this resolves the tension (and does not break card pricing):

- The Shoppes' value was never "cards exist." It is **reliable, targeted,
  immediate** acquisition: walk in, buy the exact card you want, now, at a known
  price. Fishing is **random, slow, and bait-costly**: you cannot target the
  card you need, you pay bait across many outings, and you still pay the 12
  deck tax. So fishing cannot replace the Shoppes as a way to *get the card you
  want when you want it*.
- Bypassing only `tier_cost` means a fished tome saves you at most the 8-16
  sticker on a common/uncommon you'd likely have bought anyway. It never touches
  the 32/60 rare/signature anchors that actually define the Standing economy.
- Keeping the **deck `add_cost` (12)** intact preserves the main sink: owning a
  card and running it are still two separate Standing events. Fishing feeds the
  first, never the second.
- Excluding the **surcharge "service" cards** (heal / repair / possession-
  removal / cull: `c2, c6, c7, c8, b1, b3, b9, w5, w6`) is a consistency rule.
  Those are deliberately priced ABOVE their rarity in the Shoppes because their
  service outruns their stat-line; letting them be fished "free" would undo the
  exact surcharge policy. They stay Shoppes/chest only.
- Excluding **all signatures** and the **engine payoff cores** (`bg8` Dojo,
  `falla`, `c9`, `w8/w9/w11`, `a8/a9`, `b8`, `j6/j10`) keeps the chase layer
  intact. The chase must be earned through the priced path, not fished up.

### 2A. Tome pool (curated)

| rarity   | ids | flavor read |
|----------|-----|-------------|
| common   | w1, w2, b5, b6, c1, c4, f1, f2, f3, f4 | vanilla staples / deck-fillers; 8-Standing cards, low disruption |
| uncommon | w3, w10, a3, a5, a10, c3, c5, f5, j1, j2 | useful mid cards, no surcharge, no engine payoff |
| rare     | j3, j7, bg4 | modest non-engine rares only (Familiar, Golem Defender, Catapult) |

Within the TOME category, roll rarity by weight **common 80 / uncommon 19 /
rare 1**. Combined with tome being ~4% of top-bracket catches, a rare tome is
~0.04% of catches: a genuine chase moment, not a supply. No rare is a combo
payoff, so even that lucky pull does not warp a deck.

Implementer rules for tomes:
- `reroll_if_owned_to_cap`: skip any card the player already owns to the deck
  dup cap (same exclusion the Shoppes uses).
- `fallback_to_fish_if_pool_empty`: if the player owns the whole eligible pool,
  convert tome rolls to FISH.

TUNE BY: if players report fishing trivialized common/uncommon collecting, pull
ids OUT of the pool (shrink it) before you touch odds. If the rare tail ever
feels like a reliable source, set rare weight to 0 and make rares Shoppes-only.

---

## 3. TROPHY FISH (prestige set)

Five prestige catches gated hard behind lure AND lifetime catches. These are the
top of the fishing fantasy. Names are first-pass; `lore-keeper` owns final names
(flag: "Portal-Maw Eel" and "Theipeann Leviathan"-style names brush against the
existing sellable fish `f_eel` Seeping Portal Eel and `f_leviathan` Theipeann
Leviathan; reconcile).

| id          | name                 | lure_gate | min_catches | difficulty | prestige | sell |
|-------------|----------------------|----------:|------------:|-----------:|---------:|-----:|
| tr_glasspike| Glass-Eyed Pike      | 12        | 18          | 9          | 2        | 10   |
| tr_moonkoi  | Moonlit Koi          | 15        | 24          | 11         | 3        | 14   |
| tr_ironjaw  | Ironjaw Sturgeon     | 18        | 30          | 12         | 3        | 18   |
| tr_portalmaw| Portal-Maw Eel       | 20        | 36          | 13         | 4        | 22   |
| tr_drownking| The Drowned King     | 24        | 48          | 15         | 5        | 30   |

**Mount or sell (player's choice, one or the other, not both):**
- MOUNT -> goes to the Trophy Room for `prestige` points (display / bragging /
  collection metric). This is the encouraged, flavorful outcome.
- SELL -> a **one-time** Standing payout equal to `sell`, for the player who does
  not care about prestige.

Trophies are therefore NOT display-only and NOT a free Standing faucet: the sell
value is always below the bait cost to reach the lure gate (see section 4), and
it is one-time per catch gated behind heavy catch-count requirements. The sell
option exists only so a trophy is never a dead-weight catch.

What `prestige` UNLOCKS (a cosmetic, a Trophy Room passive, a title, etc.) is the
other designer's call. I only set the magnitudes (2..5, scaling with
difficulty). Flag to them: if prestige ever grants recurring Standing, run it
past me so it stays inside the faucet budget.

TUNE BY: if players mount nothing and always sell, the sell values are too high
relative to whatever prestige buys; cut sells ~30%. If trophies never get caught,
loosen `min_catches` before `lure_gate`.

---

## 4. ECONOMY GUARDRAILS (fishing cannot out-farm fights)

### 4A. Per-cast bait math (current numbers)

Bait costs **3 .. 4.25 Standing per lure point** (worm 3/lure up to Portal Moth
4.25/lure). Every sellable fish's lure requirement, bought in bait alone, costs
far more than the fish sells for:

| fish | lure | bait Std to reach (approx) | sell | net/cast |
|------|-----:|---------------------------:|-----:|---------:|
| minnow   | 1  | 3   | 1  | -2  |
| trout    | 2  | 6   | 1  | -5  |
| perch    | 3  | 10  | 2  | -8  |
| bass     | 5  | 15  | 3  | -12 |
| pike     | 7  | 21  | 4  | -17 |
| carp     | 9  | 27  | 5  | -22 |
| catfish  | 11 | 34  | 7  | -27 |
| sturgeon | 13 | 40  | 9  | -31 |
| eel      | 15 | 47  | 11 | -36 |
| warden   | 18 | 56  | 14 | -42 |
| koi      | 20 | 62  | 16 | -46 |
| leviathan| 22 | 68  | 18 | -50 |

Conclusion: bought-bait fishing is Standing-NEGATIVE at every tier. It is a sink,
not a faucet. Good. The draw is loot, not cash. No change needed to sell values.

### 4B. The one real exploit: free permanent-lure casts (FLAGGED)

Rod/boat/tackle lure is **permanent** (not consumed). A fully-kitted angler
(Rimesteel +5, Trawler +2, Cork Bobber +1 = +8 permanent lure) could cast with
ZERO bait and still hook fish up to lure ~8 (Gloom Pike, sell 4). With the Trawler
(4 casts/outing) that is ~16 Standing/outing at zero marginal cost, approaching
the yield of ~2.7 fights, which starts to look like a farm if outings can be
started back-to-back.

**Guardrail (recommended rule): require at least 1 bait burned per cast**
(`require_bait_per_cast: true`). This sets a hard floor cost of 3 Standing/cast
(cheapest worm). With that floor, the best realistic free-lure outcome nets about
+1 Standing/cast, ~4 Standing/outing with a Trawler, BEFORE reel-minigame losses,
which is below a single fight. Fishing can never be the optimal Standing farm.

TUNE BY: watch Standing/hour of a kitted angler who only fishes vs who only
fights. Fishing should land clearly under fights. If it creeps above, raise the
per-cast bait floor to 2 baits, or halve sell value on any catch where
`bait_burned == minimum`.

### 4C. Other faucet notes

- Consumable reward fish (`cons_roe` 6 / `cons_chum` 8 / `cons_lantern` 12) sell
  for Standing but are quest/catch REWARDS in small stacks, not shop stock. A
  bounded faucet; leave as-is but do not let them become buyable.
- Trophy sells are one-time and gated behind 18-48 lifetime catches; non-issue.
- Tomes never touch Standing inflow (they are a sink offset at most: you skip an
  8-16 sticker you still have to pay 12 to deck).

### 4D. PvP hook (do not build yet)

If PvP adds a third currency/ladder, tomes and trophies should grant only the
town/collection layer, never the PvP currency. Leave the loot block
currency-agnostic so a PvP gate can be added later without reworking odds.

---

## 5. Ready-to-implement `fishing.json` "loot" block

```json
"loot": {
  "_note": "Loot-category layer over the fish roll. First-pass, tunable. Pick the highest bracket whose min_lure<=LURE_total AND min_catches<=fish_caught_total, then roll weights. Trophy/tome redistribute to fish if their eligible pool is empty.",
  "require_bait_per_cast": true,
  "brackets": [
    {"min_lure": 0,  "min_catches": 0,  "weights": {"junk": 35, "fish": 65, "trophy": 0, "tome": 0}},
    {"min_lure": 5,  "min_catches": 0,  "weights": {"junk": 15, "fish": 85, "trophy": 0, "tome": 0}},
    {"min_lure": 9,  "min_catches": 8,  "weights": {"junk": 8,  "fish": 88, "trophy": 3, "tome": 1}},
    {"min_lure": 14, "min_catches": 18, "weights": {"junk": 5,  "fish": 86, "trophy": 6, "tome": 3}},
    {"min_lure": 20, "min_catches": 30, "weights": {"junk": 3,  "fish": 86, "trophy": 7, "tome": 4}}
  ],
  "tome": {
    "bypass": "tier_cost",
    "still_pay_deck_add": true,
    "reroll_if_owned_to_cap": true,
    "fallback_to_fish_if_pool_empty": true,
    "rarity_weights": {"common": 80, "uncommon": 19, "rare": 1},
    "pool": {
      "common":   ["w1", "w2", "b5", "b6", "c1", "c4", "f1", "f2", "f3", "f4"],
      "uncommon": ["w3", "w10", "a3", "a5", "a10", "c3", "c5", "f5", "j1", "j2"],
      "rare":     ["j3", "j7", "bg4"]
    }
  },
  "trophy": {
    "action": "mount_or_sell",
    "set": [
      {"id": "tr_glasspike",  "name": "Glass-Eyed Pike",   "lure_gate": 12, "min_catches": 18, "difficulty": 9,  "prestige": 2, "sell": 10},
      {"id": "tr_moonkoi",    "name": "Moonlit Koi",       "lure_gate": 15, "min_catches": 24, "difficulty": 11, "prestige": 3, "sell": 14},
      {"id": "tr_ironjaw",    "name": "Ironjaw Sturgeon",  "lure_gate": 18, "min_catches": 30, "difficulty": 12, "prestige": 3, "sell": 18},
      {"id": "tr_portalmaw",  "name": "Portal-Maw Eel",    "lure_gate": 20, "min_catches": 36, "difficulty": 13, "prestige": 4, "sell": 22},
      {"id": "tr_drownking",  "name": "The Drowned King",  "lure_gate": 24, "min_catches": 48, "difficulty": 15, "prestige": 5, "sell": 30}
    ]
  }
}
```

The existing `fish` array stays the FISH category unchanged; `f_boot` may stay in
it or fold into the JUNK category (implementer's choice; if folded, give JUNK a
flavor array of a couple of boot/weed/rusted-hook entries so it is not always the
same boot).

---

## 6. Cross-boundary flags

- `lore-keeper`: name the trophy set; reconcile "Portal-Maw Eel" / "The Drowned
  King" against existing `f_eel` (Seeping Portal Eel) and `f_leviathan`
  (Theipeann Leviathan).
- Reel/Trophy-Room UX designer: I set `prestige` magnitudes and the mount-or-sell
  economy rule only. What prestige UNLOCKS is yours; if it ever pays recurring
  Standing, route it past me for the faucet budget.
- `tcg-designer`: I excluded the surcharge service cards and engine cores from
  the tome pool to stay consistent with your Shoppes pricing. If you reclassify
  any of those ids, ping me so the tome pool stays aligned.
```
