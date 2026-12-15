# Fishing Mini-Game — Tacklebox, Fish & Economy Spec (first pass)

Owner: tcg-designer (card/economy layer only).
Status: PROTOTYPE / try-out. Numbers are FIRST-PASS and tunable. Easy to back out
(one `data/fishing.json` + one "Fishing" button under the Shoppes).

Scope note: this spec covers the CARD model (tacklebox "deck"), the FISH
"monster" table, the catch/sell economy, consumable reward fish, and the
rod/boat upgrade ladder. It does NOT cover the reel minigame feel or the screen
flow — that is the other designer. We only expose two numbers the reel loop
consumes: a fish's `difficulty` and the player's effective `reel` power.

---

## 0. How it maps onto the existing game (so it stays coherent & cheap)

| Combat concept            | Fishing equivalent                                  |
|---------------------------|-----------------------------------------------------|
| The monster / threat      | The FISH (has difficulty + lure requirement)        |
| Your combat deck          | Your TACKLEBOX (baits + reels + tackle cards)       |
| ATK / damage              | REEL power (resolved by the other designer's loop)  |
| Influence / luring a card | LURE (attract a fish so it is catchable)            |
| Winning a fight (+6 Std)  | Landing a fish, then selling it (1 .. 18 Std)       |
| Buying cards in Shoppes   | Buying bait/reels/rods/boats in the Fishmonger shop |
| Card rarity tiers         | Fish rarity tiers (common/uncommon/rare/signature)  |

Economy anchor (from `Connivances_Godot/.../data/shop_economy.json` and the
Standing-economy memory): a normal fight pays **6 Standing**; cards cost **8 /
16 / 32 / 60** by rarity; deck add/trim is **12**. Fishing payouts and shop
prices below are tuned to sit inside that same band so Fishing never trivializes
or starves the main Standing economy.

Two resolved values the loop reads each cast:
- **LURE_total** = sum of lure from the tacklebox cards you bring + rod/boat lure
  bonuses + any consumable fish burned this cast. Determines WHICH fish you can
  hook (a fish is eligible only if `base_lure <= LURE_total`).
- **REEL_total** = sum of reel from your tacklebox cards + rod/boat reel bonuses.
  The reel minigame scales its target against `fish.difficulty - REEL_total`
  (exact feel owned by the other designer; we just hand over the two numbers).

---

## 1. FISH TABLE (the "monsters")

13 catchable species on an easy -> hard ladder, plus one junk catch for flavor.
`difficulty` = what the reel loop scales against. `base_lure` = LURE_total needed
to make the fish eligible to hook. `sell` = Standing from selling the fish.

| id            | name                  | rarity    | difficulty | base_lure | sell |
|---------------|-----------------------|-----------|-----------:|----------:|-----:|
| f_boot        | Waterlogged Boot (junk)| junk     | 1          | 0         | 0    |
| f_minnow      | Theip Minnow          | common    | 1          | 1         | 1    |
| f_trout       | Dappled Trout         | common    | 2          | 2         | 1    |
| f_perch       | Silverscale Perch     | common    | 3          | 3         | 2    |
| f_bass        | Reedwater Bass        | uncommon  | 4          | 5         | 3    |
| f_pike        | Gloom Pike            | uncommon  | 5          | 7         | 4    |
| f_carp        | Old Gold Carp         | uncommon  | 6          | 9         | 5    |
| f_catfish     | Mudhollow Catfish     | rare      | 7          | 11        | 7    |
| f_sturgeon    | Rimewater Sturgeon    | rare      | 8          | 13        | 9    |
| f_eel         | Seeping Portal Eel    | rare      | 9          | 15        | 11   |
| f_warden      | Lake Warden           | signature | 11         | 18        | 14   |
| f_leviathan   | Theipeann Leviathan   | signature | 13         | 22        | 18   |
| f_falla_koi   | Falla's Koi (rare sig)| signature | 12         | 20        | 16   |

Notes:
- `f_boot` is the "miss" outcome — rolls when LURE_total is very low or by a
  small junk weight; sells for 0, keeps early casts from feeling empty while
  signaling "get better bait."
- Selling is intentionally grindy at the bottom (1 Std) and only rewarding at
  the top. A signature fish (14-18 Std) beats a single fight (6 Std); a minnow
  does not. This pushes players up the bait/rod ladder, which is the loop.
- `f_falla_koi` is a flavor/lore catch (ties to Falla); treat as a rare trophy
  fish, optionally gated behind the quest's late tier.

---

## 2. TACKLEBOX "DECK" CARDS

The tacklebox is the deck. Three card roles: **BAIT** (adds LURE), **REEL**
(adds REEL power), **TACKLE** (small mixed/equipment helpers). You bring a
tacklebox into an outing the way you bring a deck into a fight.

### 2A. Bait (adds LURE)

| id            | name            | tier | lure | buy (Std) |
|---------------|-----------------|-----:|-----:|----------:|
| bait_worm     | Garden Worm     | 1    | +1   | 3         |
| bait_anchovy  | Anchovy         | 1    | +2   | 6         |
| bait_shiner   | Silver Shiner   | 2    | +3   | 10        |
| bait_frog     | Spring Frog     | 2    | +4   | 14        |
| bait_glowgrub | Glowgrub        | 3    | +6   | 22        |
| bait_portalmoth| Portal Moth    | 3    | +8   | 34        |

### 2B. Reels (adds REEL power)

| id            | name            | tier | reel | buy (Std) |
|---------------|-----------------|-----:|-----:|----------:|
| reel_handline | Handline        | 1    | +1   | 5         |
| reel_clinker  | Clinker Reel    | 2    | +3   | 14        |
| reel_brass    | Brass Spinner   | 3    | +5   | 28        |

### 2C. Tackle (small mixed helpers / equipment-style cards)

| id            | name            | tier | effect                          | buy (Std) |
|---------------|-----------------|-----:|---------------------------------|----------:|
| tk_bobber     | Cork Bobber     | 1    | lure +1, reel +1                | 8         |
| tk_sinker     | Lead Sinker     | 2    | reel +2 (helps land, no lure)   | 12        |
| tk_chumbag    | Chum Bag        | 2    | lure +3 but junk-weight +1      | 10        |
| tk_netgaff    | Net Gaff        | 3    | reel +3 vs difficulty >= 7 only | 20        |

### 2D. Starter tacklebox (what a brand-new lord owns, free)

| id            | name          | qty |
|---------------|---------------|----:|
| rod_cane      | Cane Pole     | 1   | (starter rod — see §4)
| bait_worm     | Garden Worm   | 3   |
| bait_anchovy  | Anchovy       | 2   |
| reel_handline | Handline      | 1   |
| tk_bobber     | Cork Bobber   | 1   |

Starter math: Cane Pole (lure +1 / reel +1) + a couple of baits gets LURE_total
into the 4-8 range and REEL_total to ~2-3 — enough to reliably hook commons
(base_lure 1-3, difficulty 1-3) and occasionally an uncommon. Exactly the "early
fish are easy" feel Bryan asked for.

---

## 3. CONSUMABLE REWARD FISH

Special fish earned as catch/quest rewards. Slot one into an outing for a
ONE-TIME high LURE spike (consumed on use), OR sell it at the Fishmonger
instead. This is the "catch good fish -> use them as super-bait or cash" loop.

| id            | name           | use effect (one-time)          | fishmonger sell (Std) |
|---------------|----------------|--------------------------------|----------------------:|
| cons_roe      | Glimmer Roe    | +10 LURE this cast             | 6                     |
| cons_chum     | Barrel of Chum | +15 LURE this cast             | 8                     |
| cons_lantern  | Lanternfish    | +20 LURE and +2 REEL this cast | 12                    |

Design intent: a consumable is the only way an early player briefly reaches the
base_lure of a signature fish (18-22) before owning tier-3 bait and a good rod —
a tempting gamble, since you also have to out-reel a difficulty 11-13 monster to
actually land it. The sell value is the safe alternative. Keep the owned stack
small (these are rewards, not shop stock) so the decision stays meaningful.

---

## 4. UPGRADE TRACK (rods + boats, persistent gear)

Rods and boats are PERSISTENT: bought once, owned forever, each tier replaces
the last. This keeps the system lightweight (no rod cards clogging the deck) and
gives a clean progression ladder parallel to the main game's rarity costs.

### 4A. Rods (own one; its bonus applies to every outing)

| id            | name          | reel | lure | buy (Std) |
|---------------|---------------|-----:|-----:|----------:|
| rod_cane      | Cane Pole     | +1   | +1   | starter   |
| rod_ash       | Ash Rod       | +2   | +2   | 20        |
| rod_fenwood   | Fenwood Rod   | +4   | +3   | 45        |
| rod_rimesteel | Rimesteel Rod | +6   | +5   | 90        |

Rod prices mirror the uncommon/rare/signature card band (16/32/60) so a top rod
is a genuine mid-game investment, not an impulse buy.

### 4B. Boats (own one; affects outing capacity)

| id          | name     | effect                                  | buy (Std) |
|-------------|----------|-----------------------------------------|----------:|
| boat_dock   | The Dock | starter: draw 4 tackle, 1 cast/outing   | starter   |
| boat_rowboat| Rowboat  | +1 cast/outing                          | 25        |
| boat_skiff  | Skiff    | +2 casts/outing, +1 tackle draw         | 60        |
| boat_trawler| Trawler  | +3 casts/outing, +2 tackle draw, lure +2| 120       |

"Casts per outing" = how many fish you can attempt per trip (the outing's
equivalent of turns). More casts = more Standing per trip, so boats convert
Standing into throughput; rods convert Standing into reach (bigger fish).

---

## 5. DIFFICULTY SCALING RULE (over time + with better bait)

Keep it to one simple, tunable rule set:

1. **Eligibility by lure.** Each cast, a fish is eligible only if
   `fish.base_lure <= LURE_total`. Better bait/rod/consumables raise LURE_total,
   which unlocks bigger fish. This is the primary "better bait = better fish"
   lever and needs no extra config.

2. **Tier unlock by progress.** A soft cap stops a new player from hooking a
   Leviathan on turn one even if they burn a consumable:
   `tier_cap = 1 + floor(fish_caught_total / 6)` (1=common, 2=+uncommon,
   3=+rare, 4=+signature). Only fish whose rarity tier `<= tier_cap` roll. So
   the pool itself drifts harder over time, independent of bait.

3. **Roll among eligibles.** From fish that pass (1) and (2), weight toward the
   HIGHEST eligible tier (e.g. weight = tier^2) so investing in lure actually
   changes what you reel in, not just widens the pool. Always leave a small junk
   weight (f_boot) when LURE_total is low.

4. **Reel check (handed to the other designer).** The landed/lost outcome is the
   reel minigame scaling against `fish.difficulty - REEL_total`. Higher rods/
   reels shrink that gap. We only guarantee the two numbers exist and are
   summed as described; the feel/curve is theirs.

Net effect Bryan asked for: early fish are easy (low base_lure, low difficulty,
reachable with starter gear); as the player buys bait (more lure), rods/reels
(more reel), and progresses (tier_cap rises), the pool shifts to high-lure,
high-difficulty, high-value fish. Everything above is a flat number in
`fishing.json`, so it is trivial to retune or rip out.

---

## 6. Suggested `fishing.json` top-level shape (for the Godot implementer)

```
{
  "_meta": { "note": "Fishing mini-game tuning surface. First-pass, tunable.", "updated": "2026-12-14" },
  "scaling": { "tier_cap_per": 6, "tier_weight_pow": 2, "junk_weight_lowlure": 2, "lowlure_threshold": 3 },
  "fish":        [ { "id": "f_minnow", "name": "Theip Minnow", "rarity": "common", "difficulty": 1, "base_lure": 1, "sell": 1 }, ... ],
  "bait":        [ { "id": "bait_worm", "name": "Garden Worm", "tier": 1, "lure": 1, "buy": 3 }, ... ],
  "reels":       [ { "id": "reel_handline", "name": "Handline", "tier": 1, "reel": 1, "buy": 5 }, ... ],
  "tackle":      [ { "id": "tk_bobber", "name": "Cork Bobber", "tier": 1, "lure": 1, "reel": 1, "buy": 8 }, ... ],
  "consumables": [ { "id": "cons_roe", "name": "Glimmer Roe", "lure": 10, "reel": 0, "sell": 6 }, ... ],
  "rods":        [ { "id": "rod_cane", "name": "Cane Pole", "reel": 1, "lure": 1, "buy": 0, "starter": true }, ... ],
  "boats":       [ { "id": "boat_dock", "name": "The Dock", "casts": 1, "draw": 4, "lure": 0, "buy": 0, "starter": true }, ... ],
  "starter_tacklebox": [ { "id": "rod_cane", "qty": 1 }, { "id": "bait_worm", "qty": 3 }, ... ]
}
```

Field meanings are the tables above. `rarity: "junk"` on f_boot keeps it out of
the tier-cap unlock math. All buy/sell values are Standing.
