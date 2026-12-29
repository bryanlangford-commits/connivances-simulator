# Shop Economy, Phase 3b. The Shoppes at Theipeann

**Owner:** tcg-designer. **Status:** Build handoff, first-pass numbers ready to
implement. Engineering (Phase 3, `town_shop` flag) turns these into GDScript
constants and the buy-flow. Values marked "first-pass, revisit after playtest"
are deliberate defensible guesses, not open holes.

> ## What the game does today (checked against the code 2026-12-20). Use these, not the numbers below.
> - **Welcome to Theipeann pays 30 Standing**, not 16 (`WELCOME_REWARD` in `scripts/meta_progress.gd`).
> - **Deck cap is 50**, not 30 (`data/shop_economy.json`). Adding and trimming cards is free.
> - **The Aviary replaced the Shoppes** (2026-12-15): 16 Standing sends a letter, and the reply offers 5 recruits to
>   keep 1 from. The shelf and price tables below are history, kept for the reasoning and the rarity ladder.

> ## Bryan's rulings, 2026-11-27 (these OVERRIDE the numbers below where they conflict)
> The rarity *assignments* (which card is which tier) and the tier set
> (Common/Uncommon/Rare/Signature) stand. The *pace* does not. Build the whole
> economy as editable data (one dials file), so costs/rarity/availability are a
> one-file change; Bryan wants to feel it before committing.
> - **Keep tier names** Common/Uncommon/Rare/Signature.
> - **DECK_MAX = 50** (not 30). Min 10, dup cap 3, Signature dup cap 2, starters exempt.
> - **Signatures stay shop-buyable for now**, accepted ONLY because it is cheap to
>   change later. Chase exclusives will come from a separate mechanic (chests, and
>   a possible light crafting system for new "technologies"); do not lean on
>   Signatures as the chase.
> - **Pace must be MUCH slower than section 2 below.** Target roughly ONE card per
>   mission run, with top-tier cards as lofty multi-run goals. First-pass cost
>   dials set accordingly (engineering): Common 8, Uncommon 16, Rare 32,
>   Signature 60. The 16-Standing Welcome grant should buy about one to two cards,
>   not four to eight. These are dials, not final.
> - **Standing is a DUAL sink.** It also buys access to mission paths / area tracks
>   (the old "backlog" second sink is now first-class). The earn-rate table must
>   budget BOTH sinks so neither starves. Full balance waits on the Phase 4 mission
>   framework; until then only the Welcome grant (16) exists.
> - **Trimming is allowed but COSTS Standing and is permanent** to the player's
>   personal deck. The starting 10 (kn x2, da x5, rf, fh, ai) is preserved as an
>   untouched TEMPLATE so missions can be replayed on the base deck for better
>   rewards. Trim-cost dial lives with the deck dials; exact shape (paid per
>   removal vs other) is an open builder-UX question, see engineering note.

**Reconciles / keys off:**
- `docs/design/META_PROGRESSION_AND_CAMPAIGNS.md` (sections A.4, B, F). Standing
  currency, shop frame, the handoff list this doc answers.
- `docs/design/FACTION_IDENTITIES.md`. Warrior early-ATK constraint especially.
- `docs/design/WAR_CHESTS_SPEC.md`. The luck/earned path; this doc owns the
  chosen path and the shared rarity ladder both use.
- `Connivances_Godot/connivances/data/cards.json` (source of truth for effects).

**Hard rule honored throughout:** no em dashes anywhere. Canonical spelling
Theipeann.

---

## 0. Economy anchor (the one fact everything hangs on)

Completing Welcome to Theipeann grants **16 Standing** (fixed by Bryan). The
whole tier/cost table below is tuned so that 16 Standing is a *satisfying but not
complete* first expansion: it adds roughly **4 to 8 cards** to a 10-card starter
depending on whether the player buys tall (a bomb) or wide (staples), and it
leaves the deck well short of both the deck-size cap (30) and the catalog (75
sellable cards). The drip is paced by Standing scarcity and by Signature pricing,
not by hiding cards from the shop.

---

## 1. Rarity ladder (tier set)

Four tiers. Names are player-facing; Bryan should bless them (section 8).

| Tier | Role in the economy | Spelling of intent |
|---|---|---|
| **Common** | staples and filler; the backbone you buy wide | cheap, you own many |
| **Uncommon** | synergy pieces and mid buildings; the bulk of the catalog | the workhorse tier |
| **Rare** | engines, big buildings, strong creatures, Warrior ATK payoffs | a real investment |
| **Signature** | build-around bombs and faction-defining permanents | the chase, slow even in the shop |

---

## 2. Rarity to Standing cost

| Tier | Standing cost |
|---|---|
| Common | 2 |
| Uncommon | 4 |
| Rare | 6 |
| Signature | 10 |

GDScript:

```gdscript
const RARITY_COST := {
    "common": 2,
    "uncommon": 4,
    "rare": 6,
    "signature": 10,
}
```

What 16 Standing buys (the "satisfying but not complete" check):

- 8 Commons (deck 10 to 18), the widest haul.
- 4 Uncommons (10 to 14).
- 1 Rare + 5 Commons (10 to 16).
- 1 Signature + 3 Commons (10 to 14).
- 1 Signature + 1 Rare (10 to 12), the tallest haul.

The 4-to-8 card spread is the tall-vs-wide decision we want at the first open,
and none of these fills the deck (max 30) or the collection (75). First-pass,
revisit after playtest.

---

## 3. Sellable set ("Allowed?")

Default: all Recruits + all Buildings + all non-possession Conjurations are
sellable. Exclusions, each by id with reason:

| Excluded id | Reason |
|---|---|
| kn, da, rf, fh, ai | Starters. Already owned at profile creation (section 5); not sold. |
| p1, p2, p3, p4, p5, p6, p7 | Possessions. Monster-side wild-magic backlash, not player cards. Never shop-sellable (and not chest-sellable either). |
| b2 (Repair Master) | Retired. cards.json effect text: "Consolidated into House Hand / Contractor; no longer in the supply." Not a live card; keep it out of the shop so it cannot be bought into a deck the match engine no longer supports. |

Everything else is sold. There is **no chest-only withholding in v1**: a card
unlocked by the shop or by a War Chest is simply owned for both paths
(`META...md` section B), so a separate chest-only list is maintenance debt we do
not need. The onboarding "slow drip" is delivered by Standing scarcity plus the
10-Standing Signature price, not by hiding cards. See section 7 for the one clean
hook if Bryan later wants true chase cards.

**Count:** 75 sellable ids (Warriors 11, Augury 10, Builders 9, Conjurers 9,
Farmers 5, Falla 1, Buildings 19, Conjurations 11).

---

## 4. Rarity assignment

### 4.1 The rule (maintainable default)

Apply in order; first match wins. Then apply the override list in 4.2.

1. **Starters / possessions / retired**: not sellable (section 3).
2. **Signature** if the card is a faction-defining build-around or a 3-VP
   permanent bomb: Dojo, Fortress, War Room, Gryphon, Sir Cluckles, Conjure
   Master, Falla.
3. **Buildings** default **Rare**; small/simple farms, caravans, cheap siege, and
   Morale/food utility buildings drop to **Uncommon** (bg1, bg2, bg14, bg15,
   bg16, bg17, bg19).
4. **Recruits with a scaling-ATK payoff** (the Warrior mass-ATK and Augury burst
   pieces) are **Rare**: w7, w8, w9, w11, a8, a9, b8. This is the faction
   identity constraint turned into pricing (section 6).
5. **Creatures** (Conjuration, has ATK): **Uncommon** at 2 ATK, **Rare** at 3 ATK;
   the draw-engine creature (Familiar) is Rare.
6. **Draw/utility spells**: Uncommon for a single effect (Empowered Spell Book,
   Sleep Spell), Rare for draw 3 / Auspice-swing (Dark Magic, Amelioration).
7. **Recruits with a real synergy or enabler effect**: **Uncommon**.
8. **Everything else** (vanilla +Influence or +Food, simple repair, simple heal,
   simple +DEF attach): **Common**.

### 4.2 Per-id rarity (authoritative; this is the blank Rarity column, filled)

Warriors: `w1` Common, `w2` Common, `w3` Uncommon, `w4` Uncommon, `w5` Uncommon,
`w6` Common, `w7` Rare, `w8` Rare, `w9` Rare, `w10` Uncommon, `w11` Rare.

Augury Mages: `a1` Uncommon, `a2` Common, `a3` Uncommon, `a4` Uncommon,
`a5` Uncommon, `a6` Uncommon, `a7` Uncommon, `a8` Rare, `a9` Rare, `a10` Uncommon.

Builders: `b1` Common, `b3` Uncommon, `b4` Uncommon, `b5` Common, `b6` Common,
`b7` Uncommon, `b8` Rare, `b9` Common, `b10` Uncommon. (`b2` excluded.)

Conjurers: `c1` Common, `c2` Uncommon, `c3` Uncommon, `c4` Common, `c5` Uncommon,
`c6` Uncommon, `c7` Common, `c8` Uncommon, `c9` Signature.

Farmers: `f1` Common, `f2` Common, `f3` Common, `f4` Common, `f5` Uncommon.

Factionless: `falla` Signature.

Buildings: `bg1` Uncommon, `bg2` Uncommon, `bg3` Rare, `bg4` Rare, `bg5` Rare,
`bg6` Rare, `bg7` Signature, `bg8` Signature, `bg9` Rare, `bg10` Rare,
`bg11` Rare, `bg12` Rare, `bg13` Signature, `bg14` Uncommon, `bg15` Uncommon,
`bg16` Uncommon, `bg17` Uncommon, `bg18` Rare, `bg19` Uncommon.

Conjurations: `j1` Uncommon, `j2` Uncommon, `j3` Rare, `j4` Uncommon, `j5` Rare,
`j6` Signature, `j7` Rare, `j8` Rare, `j9` Rare, `j10` Signature,
`j_sleep` Uncommon.

Distribution: 15 Common, 32 Uncommon, 21 Rare, 7 Signature.

GDScript shape (engineering can paste the map; one entry per id):

```gdscript
const CARD_RARITY := {
    "w1":"common","w2":"common","w3":"uncommon","w4":"uncommon","w5":"uncommon",
    "w6":"common","w7":"rare","w8":"rare","w9":"rare","w10":"uncommon","w11":"rare",
    "a1":"uncommon","a2":"common","a3":"uncommon","a4":"uncommon","a5":"uncommon",
    "a6":"uncommon","a7":"uncommon","a8":"rare","a9":"rare","a10":"uncommon",
    "b1":"common","b3":"uncommon","b4":"uncommon","b5":"common","b6":"common",
    "b7":"uncommon","b8":"rare","b9":"common","b10":"uncommon",
    "c1":"common","c2":"uncommon","c3":"uncommon","c4":"common","c5":"uncommon",
    "c6":"uncommon","c7":"common","c8":"uncommon","c9":"signature",
    "f1":"common","f2":"common","f3":"common","f4":"common","f5":"uncommon",
    "falla":"signature",
    "bg1":"uncommon","bg2":"uncommon","bg3":"rare","bg4":"rare","bg5":"rare",
    "bg6":"rare","bg7":"signature","bg8":"signature","bg9":"rare","bg10":"rare",
    "bg11":"rare","bg12":"rare","bg13":"signature","bg14":"uncommon","bg15":"uncommon",
    "bg16":"uncommon","bg17":"uncommon","bg18":"rare","bg19":"uncommon",
    "j1":"uncommon","j2":"uncommon","j3":"rare","j4":"uncommon","j5":"rare",
    "j6":"signature","j7":"rare","j8":"rare","j9":"rare","j10":"signature",
    "j_sleep":"uncommon",
}
```

Any id not in this map (starters, possessions, b2) is not sellable; the shop
list is exactly `CARD_RARITY.keys()`.

---

## 5. Deck legality rules

```gdscript
const DECK_MIN := 10        # cannot go below the starter size
const DECK_MAX := 30        # first-pass; room to grow over many campaigns
const DECK_DUP_CAP := 3     # per purchasable card id
const DUP_CAP_SIGNATURE := 2  # per-rarity tightening for build-around bombs
```

Rules the shared legality checker enforces (builder UI and `new_game`):

1. **Size band:** 10 to 30 cards inclusive. First-pass; revisit after playtest.
   Max is above 10 so the deck can grow into a "longer personalized end-game
   deck," and 30 keeps 16 Standing clearly partial.
2. **Duplicate cap:** at most **3** copies of any one *purchasable* card id, and
   at most **2** copies of a **Signature**. The Signature tightening is combo
   insurance (section 6).
3. **Starters are exempt from the dup cap.** A profile owns a fixed quantity of
   each starter (kn x2, da x5, rf x1, fh x1, ai x1); the player may include up to
   that owned quantity and no more, because starters are not purchasable. This is
   what keeps **da x5 legal** while the general cap stays at 3. Implement the cap
   as `min(DECK_DUP_CAP_for_rarity, owned_quantity)`, where starters have a fixed
   `owned_quantity` and purchasables have effectively unlimited owned quantity
   capped by the rarity rule.
4. **Only owned cards.** A card id may appear in the base deck only if it is in
   the profile `unlocks` (or is a starter). The checker **flags, never crashes**,
   if a later patch retires a card already in a saved deck (grandfather it in the
   save, grey it in the builder, block it at `new_game` with a clear message).
5. **Tutorials ignore all of this.** Welcome to Theipeann and any scripted
   tutorial force their own decks. Legality applies to non-tutorial modes only.

No per-rarity *count* cap beyond the Signature dup tightening in v1. If playtest
shows decks over-stuffed with Rares, add a "max N Rares+Signatures" cap later;
not needed for first ship.

---

## 6. Combo / power flags (and how the caps cover them)

The structural thing to remember: a card's `Cost Inf` is its **in-match market
acquisition cost**, not a play cost. Cards already in your base deck are played
from hand for free and generate their resources. So buying an expensive card into
your base deck with Standing effectively *pre-pays its in-match Influence cost and
compresses your curve*. The Standing price is the brake: expensive, powerful cards
are Rare/Signature and therefore a slow drip. Keep this correlation if any card is
repriced.

| Risk | Cards | Mitigation in this spec |
|---|---|---|
| **Warrior early 4-5 ATK spike** (the hard faction constraint) | w9 Vanguard, w10 Footman, w11 War-Captain, w8 Warlord, w7 Commander, bg8 Dojo | The three ATK payoffs (w9, w11, and Dojo) plus Warlord/Commander are **Rare/Signature**, so assembling the mass-ATK core costs a lot of Standing and arrives slowly. The match-start hand is a random 5-of-N draw (live rule per MD 12A), so even an owned core rarely lands together early. w10 Footman is Uncommon as the cheap tee-up, acceptable alone. **Watch in playtest; if an early spike appears, push w10 to Rare and/or lower its dup cap.** |
| **Sir Cluckles + Brood snowball** | j10 (Signature, cap 2), j1 Brood (Uncommon, cap 3) | Signature dup cap 2 caps the anthem; Broods cost 5 Influence each in-match and all pieces are board permanents the threat side can attack. Not an early play (43+ Influence for the full combo). Flagged. |
| **Familiar draw engine** | j3 (Rare, cap 3) | 3x Familiar is +3 cards/turn but each is a 6-cost board permanent exposed to monsters; dup cap 3 bounds it. Acceptable. |
| **Scriptorium spell discount loop** | bg12 (Rare), j4/j5/j8 spells | Set bonuses stack (two Scriptoria = spells cost 4 less), but these are slow permanents and the payoff is card draw, not damage. Rare pricing + building slot cost is the brake. Watch if combined with Caravan Influence. |
| **Conjure Master / big creatures bought past the curve** | c9 (Signature), bg7/bg13, j6/j9 | Signature at 10 Standing + Signature dup cap 2 keeps multiples slow; these are VP-bearing permanents, which is working as intended for a deck-building end-game. |

None of these is a true infinite loop; the engine has no untapped repeatable cost
exploit in the sellable set that I can find. The dup cap and the Standing price
curve are sufficient first-pass brakes.

---

## 7. Shop vs chest split (the drip hook)

v1: the shop sells the full sellable set; chests (pve-pressure-designer /
`WAR_CHESTS_SPEC.md`) roll from the same ids with duplicate-to-Fortune
protection. Give engineering one optional per-card boolean:

```gdscript
const CARD_CHEST_ONLY := {}   # empty in v1; ids set true are hidden from the shop
```

If Bryan later wants genuine chase cards (bought only by luck, never by Standing),
flip specific Signatures (`j6`, `j10`, `bg8`) to `true` here. I recommend leaving
it empty for v1 so the first expansion is fully deterministic and teachable; the
Signature price already makes them a slow drip. **Chest odds and per-chest
contents are a pve-pressure-designer handoff; this doc only guarantees the shared
rarity ladder (sections 1 to 2) that chests should reuse.**

---

## 8. Starter base deck

**Confirmed as-is:** kn x2, da x5, rf x1, fh x1, ai x1 (10 cards), matching the
current creeping-doom starting deck so a fresh profile can immediately play a
non-tutorial mode. GDScript:

```gdscript
const STARTER_DECK := ["kn","kn","da","da","da","da","da","rf","fh","ai"]
const STARTER_OWNED := {"kn":2,"da":5,"rf":1,"fh":1,"ai":1}  # fixed owned qty
```

Note for the builder UI: 5x Devoted Aid is a lot of vanilla +1 Influence. Let the
player **remove** starter copies when editing (down to DECK_MIN total), so trimming
da to make room for bought cards is a real early decision. Players cannot **add**
starters beyond STARTER_OWNED (they are not purchasable). This is intended deck
hygiene, not a change to the default.

---

## 9. Earn-rate sketch for later campaigns (not final; coherence only)

The 16 onboarding grant is fixed. Sketch so future areas stay coherent with the
cost table. All first-pass, revisit after playtest; final per-area tuning is a
shared call with pve-pressure-designer (pacing) and Bryan (budget).

| Source | Standing | Logic |
|---|---|---|
| Welcome to Theipeann (whole campaign) | 16 | fixed, Bryan |
| Each area stage clear (4 per area) | +2 | 8 per area from stages |
| Area boss clear | +8 | plus a War Chest |
| **Area total (e.g. Cave of the Owlbear)** | **16** | one onboarding-sized expansion per area |

So each cleared area funds roughly one more "satisfying expansion," and a handful
of areas (Owlbear east, Pirates south, the West cave) carries a player from the
10-card starter toward the 30-card cap without any single area completing the
collection. If Standing also buys campaign-track access (the `META...md` backlog
second sink), keep track-access cheap (suggest 4 to 6 Standing, or free for the
first ring) and set per-area grants above track costs so the two sinks do not
starve each other. That split is a design-lead/Bryan call; flagged, not decided.

---

## 10. Open questions for Bryan

1. **Tier names.** Common / Uncommon / Rare / Signature. Bless or rename
   ("Signature" is the only non-generic one; alternatives: Masterwork, Crest).
2. **DECK_MAX = 30.** Is a 30-card personalized base deck the end-game target, or
   do you want it smaller (keeps match-start draw tighter) or larger (longer
   grind)? I picked 30 as "clearly partial after 16 Standing." First-pass.
3. **Signature chase cards.** Leave all Signatures shop-buyable (my rec), or make
   `j6`/`j10`/`bg8` chest-only so War Chests have a true exclusive? (Section 7.)
4. **Hand-played permanents and market gates.** Buildings/Conjurations in the
   base deck are played from hand; the §7 Builder/Conjurer gates govern *market
   acquisition*, not hand-play, so I am assuming hand-play is ungated. Confirm
   that is the intended rule before the builder lets players stock gated
   permanents.
5. **Starter trimming.** OK to let players remove starter copies (da especially)
   down to DECK_MIN? I recommend yes.
6. **Second sink coexistence.** If Standing also buys bulletin-board track access
   (the backlog idea), confirm the grant/cost split in section 9 so neither sink
   starves.
