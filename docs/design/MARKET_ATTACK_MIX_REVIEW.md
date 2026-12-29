# Mercenary Market: Attack Mix Review

> **2026-12-29:** Bryan ruled: silent, single-player only, random type, not in PvP, "give me your best recommendation". Option B is BUILT in Godot (`_building_attack_floor`): the Building row always shows one Siege or Morale building while any remain in its supply. Option A (measure) is still worth running. See `docs/SOURCE_OF_TRUTH.md`.

Owner: design-lead. Status: RECOMMENDATION ONLY (Bryan asked for a gut check, 2026-12-27). Step 1 done 2026-12-27: Warlord and Oracle now do what their text says (Godot a48cb5c). Measuring and the Building-row floor await his rulings.
Oracle checked: `Connivances_Godot/connivances` (`data/cards.json`, `scripts/game_state.gd`,
`scripts/antagonists/*.gd`). Line numbers below are from those files as of today.

Bryan's question: can a player go too long without a way to buy attack, so they drift into Conjurations
because that row "always has attack"? Proposed fix: the market must always hold 5+ cards that carry
attack (Morale, Muster, Creature or Siege).

**Short answer: yes, the concern is real, but it lives in the Building row, not the market as a whole.
The 5-of-12 rule as worded would rarely fire, because the Conjuration row already supplies 3 of the 5.
Recommended: measure first, then a floor of 1 attack building in the Building row, plus a way to cycle
that row.**

---

## 1. Ground truth

### How the market works today
- Three rows: 6 Recruits, 3 Buildings, 3 Conjurations (`game_state.gd:78-80`).
- Each row is a shuffled supply; the opening deal is the top N (`_make_market`, `game_state.gd:3681-3699`).
- A slot refills **only when bought** (`_refill_market`, `game_state.gd:3738-3762`). Unbought cards
  never leave.
- Possessions are shuffled into each row's supply, never the opening deal (`_seed_row_possessions`,
  `game_state.gd:3828-3839`). Row caps: Recruit 4, Building 2, Conjuration 2 (`POSS_CAP`, `game_state.gd:3768`).
- Buying a Conjuration has a 50% chance to loose a possession onto a Conjuration slot (`DABBLE_CHANCE`,
  `game_state.gd:3448`, `_dabble` 3453-3475).
- **The only row-cycling tools touch the Recruit row** (Usurp and Market Gardener both use
  `usurp_replace`, `game_state.gd:2969-2990`). Nothing cycles the Building or Conjuration rows.
- **The Conjuration row only stocks Creatures.** Spells are parked and filtered out
  (`game_state.gd:3628-3632`). So every non-possessed Conjuration slot is an attack card by construction.
- **The starter deck has zero attack** (`cards.json:51-227`: King's Note x2, Devoted Aid x5, Rice Field,
  Farm Hand, Augury Initiate). Your first attack has to come from the market (or a court deck).
- Kills are binary: total ATK must cover the target's full HP in one turn (`can_attack_monster`,
  `game_state.gd:3252-3259`). Monster HP runs 4 to 9, the Portal 7 (`cards.json:3108-3292`). Attack has
  to stack from several sources, which favors recurring sources.

### Purchase gates
| Row | Gate | Bypasses (code) |
|---|---|---|
| Recruits | none | n/a |
| Buildings | Builder played this turn (all but Fields and Dojo); Dojo needs a Warrior | Siegeman unlocks Siege (`game_state.gd:2172-2186`, flag set at 1302-1304) |
| Conjurations | Conjurer played this turn | Soothsayer under Mystic, Commander + Pikeman free conjuration, Noxious Beast trophy (`_conjuration_gate_open`, `game_state.gd:2159-2169`) |

Two gate texts are **not wired** (engineering/QA, not a design change):
- Warlord (w8) says "You may buy Siege this turn" (`cards.json:505`) but only `isSiegeman` sets the
  Siege flag (`game_state.gd:1302-1304`); Warlord only applies its discount (1234-1235).
- Oracle (a1, 4 copies) says "Libraries & Armories need no Builder this turn" (`cards.json:647`); there is
  no Oracle check anywhere in `scripts/` (the comment at `game_state.gd:2146` admits it is unported).

Both bugs make buildings harder to reach than the card text promises, which adds to the Conjuration pull.

---

## 2. Attack share by row (live supply counts)

Assumes the full general pool (no tutorial filter). "Questline" = `cave_base` stages, which drop Walls and
Trophy Room (`cave_base.gd:37-38`).

### Recruits: 117 copies, 0 with direct attack
Every Recruit has `atk_* = 0`. All recruit attack is conditional and one-shot (only on the turn it is drawn).

| Tier | Cards (copies) | Total | Share |
|---|---|---|---|
| A. Fires from your hand | Vanguard 3, Footman 4, War-Captain 1, Pitchfork Volunteer 1 (Muster); Necromancer 1, Doomsayer 2 (auspice) | 12 | 10% |
| B. Needs permanents already down | Siegeman 3, War-Works Operator 2, Handler 3, Conjure Master 1 | 9 | 8% |
| C. Narrow | Cleric 4 (only vs Possessions) | 4 | 3% |
| Any attack | | 25 | 21% |

Enablers with no attack of their own: Trainer 4 (Farmers count as Warriors), Commander 2.

### Buildings: 53 copies general, 41 questline
| Kind | Cards (copies) | General | Questline |
|---|---|---|---|
| Direct, recurring | Siege: Hwacha 4, Catapult 3, Trebuchet 3, Ballista 2. Morale: Granary 3, Encampment 3, War Room 2 | 20 (38%) | 20 (49%) |
| Activated / conditional | Armory 3, Poison Room 2, Dojo 2, Trophy Room 3 (general only) | 10 | 7 |
| No attack | Fields 6, Caravans 6, Scriptorium 2, Walls/Portcullis/Fortress 9 (general only) | 23 | 14 |

Morale buildings are capped at +3 total per turn (`MORALE_CAP`, `game_state.gd:1496`).

### Conjurations: 26 copies, 100% direct attack
Brood 5, Armored Hound 4, Familiar 3, Gryphon 3, Golem Defender 3, Tiger 3, Owl Familiar 3, Sir Cluckles 2.
Plus 2 possessions in the supply (Lesser Demon, Nether Beast). When spells return (11 copies) the row
drops to about 70% attack.

### Opening-deal odds (hypergeometric, no possessions in the opening deal)
| What | General | Questline |
|---|---|---|
| Recruit row: no attack recruit of any tier | 23% | 23% |
| Recruit row: no Tier A recruit | 51% | 51% |
| Building row: no direct-attack building | 23% | 12% |
| Building row: no attack building of any kind | 8% | 3% |
| Conjuration row: no attack card | 0% | 0% |
| Expected direct-attack slots (Rec / Bld / Conj) | 0 / 1.1 / 3.0 | 0 / 1.5 / 3.0 |

### Over a chapter (the real problem)
Assume the player buys attack buildings when they show and leaves Fields/Caravans alone. Each attack
buy refills with attack about 38% of the time (49% questline), and non-attack residue never leaves.
- From 1 attack building showing, the row hits zero after about 1.6 attack buys (2.0 questline).
- From 3 showing, after about 5 (6 questline).
- Nothing can cycle the Building row, so it stays dry until the player spends Influence on a Field or
  Caravan just to dig.

The Conjuration row refills with attack about 93% of the time (26 of 28) and is only dried out by
possessions, which cap at 2 of 3 slots.

Caveat: Fields and Caravans are decent buys (VP, DEF, Legend Influence/Food), so real players dig more
than this worst case. That is exactly what to measure.

---

## 3. Is "conjurations always have attack" a real pull?

**It is not the price. It is the supply.**

| Card | Row | Cost | ATK each turn | ATK per Influence | VP |
|---|---|---|---|---|---|
| Brood / Armored Hound | Conj | 5 | 2 Creature | 0.40 | 2 |
| Tiger | Conj | 8 | 3 Creature | 0.38 | 3 |
| Familiar | Conj | 6 | 2 Creature (+1 draw) | 0.33 | 2 |
| Gryphon | Conj | 10 | 3 Creature | 0.30 | 3 |
| Owl Familiar | Conj | 4 | 1 Creature | 0.25 | 1 |
| Trebuchet | Bld | 8 | 3 Siege | 0.38 | 2 |
| Catapult / Ballista | Bld | 6 / 9 | 2 / 3 Siege | 0.33 | 2 |
| Hwacha | Bld | 4 | 1 Siege | 0.25 | 1 |
| Encampment / Granary | Bld | 5 | 1 Morale (cap 3 total) | 0.20 | 2 |
| Footman | Rec | 2 | +1 Morale, only with 2+ Warriors, only when drawn | n/a | 1 |
| War-Captain | Rec | 5 | +2 per other Warrior, only when drawn | n/a | 1 |

- Best-in-row efficiency is close to parity (Brood 0.40 vs Trebuchet 0.38). Conjurations are slightly
  better at the cheap end (5 Influence buys 2 ATK; the cheapest 2-ATK building is 6).
- Both permanent rows need a key recruit played first, and the keys are about equally common (Builder +
  Siegeman 25 copies, Conjurer 24). Chance of no key in the opening 6 is about 23-24% for each.
- **The asymmetry is what a key buys you.** Play a Conjurer and the Conjuration row shows 3 attack
  options, almost every time. Play a Builder and the Building row shows about 1, often 0 later in the
  chapter. Conjuration also has three gate bypasses; buildings have one live bypass (Siegeman) and two
  that are printed but unwired (Warlord, Oracle).
- Conjuration's built-in tax is the possession risk (dabbling). That is a real counterweight, but it
  bites after the purchase, so it does not stop the drift; it just makes the drift costly.

Verdict: a real pull, moderate in strength, strongest mid-chapter. It is not a Conjuration overtuning
problem; it is a Building row reliability problem.

---

## 4. Bryan's rule: "5+ attack-bearing cards in the market"

### Pros
- Simple to say and easy to test: count the cards.
- Visible fairness: the player can trust there is always a fight-path on offer.
- Softens shared-market denial in PvP (one player cannot strip every attack card).

### Cons
- **The Conjuration row already supplies 3 of the 5.** The rule fails at the opening deal only about 12%
  of the time (7% questline), and a fix that lands in the Conjuration row changes nothing. It does not
  address the actual drought (Buildings) and can reinforce the Conjuration pull.
- **"Attack-bearing" is fuzzy for Recruits.** Footman is attack for a Warrior deck and blank for an
  Augury deck. Siegeman and Handler do nothing without permanents. A count that includes them can be
  satisfied by cards that are not real options.
- **Visible is not buyable.** An attack building with no Builder in your deck is not a choice.
- **Crowd-out.** The non-attack cards are also the cards that unlock attack: Builders and Conjurers are
  the gate keys, plus Repair, Heal, Farmers and Trainer (the Farmer-then-War-Captain plan Bryan likes).
  A high floor across the Recruit row pushes those out.
- **Warrior hard constraint.** More Muster cards in the early Recruit row raises the odds of an early
  4-5 ATK spike, which FACTION_IDENTITIES forbids.
- The engine has no data tag for conditional attack. The existing helper `atk_types_of`
  (`game_state.gd:3478-3487`) only reads ATK fields and the Morale flag, so it sees zero attack in the
  Recruit row. Counting Muster needs a new tag (tcg-designer).

### Edge cases any floor rule must answer
| Case | Recommended handling |
|---|---|
| Which slots count | Buyable only. Haunted (possessed) and razed slots do not count, and neither does a covered host. |
| When it checks | Opening deal and every refill. Also after a possession is banished and after a raze. |
| How it enforces | "Dig": draw until a qualifying card appears; skipped cards go to the bottom. One pass max, like the bounded loop already in `_refill_market` (`game_state.gd:3742-3743`). |
| Supply runs out | The floor quietly lapses. Never loop, never conjure cards from nowhere. |
| Possession drawn while digging | Follow the existing cap rule (it seizes or sinks); the dig continues for the next real card. |
| Usurp / Market Gardener | Recruit-row tools. If the floor is Building-only, they are untouched and stay blind. |
| Morale cap | A Morale building is dead attack for a player already at +3. In a shared market the floor cannot know whose cap, so accept it, or count Siege only (see Option B notes). |
| PvP shared market | Host-side, same for everyone. It weakens hate-buying the last siege engine. Acceptable, but name it. |
| Tutorials and narrow pools | Off by default via `market_filter` (e.g. `"attack_floor": 0`). Summoner's Plight's Farm-only Building row is deliberate (`treant_siege.gd:45-54`); Storming the Castle already forces a Hwacha (`castle_siege.gd:53`). |
| Raze-out loss | Market slots are a doom resource (`_raze_one_market`, `_no_market_remains`, `game_state.gd:3004-3032`). A dig never adds slots, so the loss state is unchanged, but pve-pressure-designer should confirm. |
| Stage needs a specific type | An "any attack" floor can still show the wrong type for a boss weakness. Optional upgrade: prefer cards that `answers_need` (`game_state.gd:3491-3502`), which already exists. |
| Hidden rule | Digging is invisible. Give it a one-line in-world explanation in the market subtitle (e.g. "The quartermaster always keeps one engine of war for hire"). |

---

## 5. Alternatives

### Option A: Measure first (do this regardless)
Headless bot runs plus a per-turn log: buyable direct-attack slots per row, whether the player had the
gate open, and which row each attack purchase came from. Questions to answer:
- From turn 4 on, what share of turns show 0 buyable Siege/Morale buildings? (Proposed alarm: over 25%.)
- What share of attack purchases come from the Conjuration row, per lord? (Alarm: over 60% for players
  not running a Conjurer-heavy court.)
- How many Influence go into Fields/Caravans purely to dig?

### Option B: Building-row floor of 1 (recommended fix if A confirms)
**Rule:** "The Building row always shows at least one Siege or Morale building, while any remain in its
supply." Enforced on the opening deal and every refill by the dig described above. Market-filter switch,
default on for free play and questlines, off for the tutorials.
- Opening drought drops from 23% (12% questline) to 0, and the mid-chapter "dry row" absorbing state goes
  away.
- Crowd-out is small: 2 of the 3 slots stay free for Fields, Caravans, Libraries, Armories.
- It fixes the row that is actually broken and targets the true counterweight to Conjurations: shared,
  recurring, permanent attack (FACTION_IDENTITIES: Builder engines "can be wielded easily by other
  factions"). Siegeman gives Warriors their own key to it.
- It leaves the Recruit row alone, so the Farmer-then-War-Captain plan and the Warrior early-ATK constraint
  are untouched. War Room counts as Morale, so the floor actually feeds the pitchfork-army plan.
- Variant to consider: Siege only (12 copies). Cleaner (no Morale-cap dead draws), but it digs harder and
  empties Siege faster. I lean Siege or Morale.

### Option C: Let the player cycle the Building row
A Builder (or the Usurp auspice) that can replace one Building-row card, the Market Gardener template
applied to buildings. This fixes the residue with player agency instead of a hidden rule, and pairs well
with B. Card-level design: **tcg-designer.**

### Option D: Data-only supply tuning
Shift building copies toward attack (example: Hwacha 4 to 5, Encampment 3 to 4, Caravans 3 + 3 to 2 + 2).
Direct-attack share goes 38% to about 42%, opening drought 23% to about 19%. Cheapest, no new rule, but a
small effect, and it does nothing about residue. Copy counts and power: **tcg-designer.**

### Not recommended now
- **A Recruit-row attack slot or floor.** Recruit attack is conditional by design, a floor there invites
  the early Warrior spike, and it crowds the gate keys. Revisit only if A shows Warrior and Augury players
  are stuck even with a reliable Building row.
- **Bryan's 5-of-12 as worded.** If he wants a whole-market number anyway, make it "at least 2 direct-attack
  cards among the Recruit and Building rows," which in practice means Option B with a bit more teeth.

### My recommendation
1. Fix the two unwired gates (Warlord Siege, Oracle Library/Armory). They are free reliability wins for
   the Building row and may shrink the problem on their own.
2. Run Option A.
3. If the numbers confirm, ship Option B (floor of 1), and ask tcg-designer for Option C as the
   player-facing companion. Hold D as a tuning lever.

---

## 6. Who owns what

| Item | Owner |
|---|---|
| Warlord and Oracle gates: wire the code to the text, or change the text | engineering + QA; tcg-designer rules on which side changes |
| A data tag for conditional attack (if any count ever needs Muster) | tcg-designer |
| A Building-row cycling card (Option C), copy-count tuning (Option D) | tcg-designer |
| Floor interaction with market raze, haunts and Time Crisis | pve-pressure-designer sign-off |
| Court (Aviary) decks bringing attack from Town, which changes how much the market matters for veterans | economy-designer, for awareness only |
| Telemetry and the floor test cases | qa-lead |

## 7. How QA would test Option B
- 1,000 seeded opening deals (general and questline): 0 deals with no Siege/Morale building while one
  remains in the supply.
- Buy the only attack building: the refill is an attack building if any remain; skipped cards sit at the
  bottom in their original order.
- Supply with no attack buildings left: refill behaves exactly as today; no hang.
- Possession drawn mid-dig with the row at cap: sinks per the existing rule, the dig continues.
- Haunted attack building: does not count; the next refill restores the floor.
- Tutorial with `"attack_floor": 0`: byte-identical market to today for the same seed.
- PvP: both clients show the same row after a dig (host-authoritative).

## 8. Needs Bryan's ruling
1. Is the target "a reliable Building row" (my read) or "attack everywhere"?
2. Floor counts Siege and Morale, or Siege only?
3. Hidden dig, or a visible in-world line in the market subtitle?
4. On in PvP, knowing it softens attack denial?
5. Approve measuring first (Option A) before any rule ships?
