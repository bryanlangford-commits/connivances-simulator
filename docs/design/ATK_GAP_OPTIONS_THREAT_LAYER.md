# The Early-ATK Gap in Quests: Options from the Threat Layer

Draft, 2027-01-01. Owner: pve-pressure-designer. No code or data was changed. This is an options comparison for
Bryan, built on the solo bot's measurements (`QUEST_BOT_BASELINE_2027-01-01.md`). The card-layer companion is
`cards/ATK_GAP_OPTIONS_CARD_LAYER.md` (tcg-designer, written in parallel). Code citations are to the Godot oracle,
branch `onboarding`.

Numbers marked **[PREDICT]** are my forecasts for the bot. They are meant to be proven wrong quickly.

---

## 0. The short version

- **The real curve has three eras.** Turns 1 to 5 are a **dead zone**: the planned deck has 0 ATK. Turns 6 to 8 are
  the **arrival**: 1 to 2 ATK. From turn 9 the **deck fight** starts: about +1 ATK a turn. Today, most fights end
  in the dead zone or the arrival.
- **Why it is slow.** Every fight starts with no permanents. To get steady ATK, a lord buys a gate card (a Conjurer,
  Builder or Siegeman), waits for a reshuffle, plays it with 4 to 10 Influence in the same turn, buys the
  permanent, waits for another reshuffle, and then plays it. That is **two reshuffles and a same-turn gate**, with
  about 3 Influence and 3 Food a turn from the starter.
- **D alone cannot fix this.** Pushing pressure later buys about **1 ATK of kill power for each turn of delay
  after turn 7, and nothing before turn 6**. A fight that waits for the deck runs 10 to 12 turns, and its first 5 or
  6 turns are a countdown the player cannot touch.
- **C fills the dead zone.** A lent ally gives the player something to do from turn 1, but it only works if foe HP
  is authored around it. Under one strike, HP that is a little too high turns the ally into a spectator. A little
  too low, and the ally wins the fight alone.
- **My ranking:**
  1. **C plus a little D**: a lent ally and one telegraphed grace turn, for early first clears.
  2. **A curve contract** handed to the card layer, to shrink the dead zone itself.
  3. **B and standing Lodge boons**, to keep the "come back stronger" promise.
  4. **D as a long clock**, only as a fallback.
  5. **A alone** comes last.
- **Bot-testable configs** for the Waystation and the Ravens are in section 6.

---

## 1. What the measurement says, read as a threat designer

| Fact (baseline doc) | What it means for pressure |
|---|---|
| A40 one-turn ATK is 0 through turn 5 in nearly every fight, at every p. | Nothing the threat does before turn 6 can be answered. Any damage there is a countdown, not a challenge. |
| First reliable 2 ATK arrives on turns 6 to 8. | Under one strike, the smallest fellable foe before turn 8 has HP 0 to 1. |
| Do-nothing losses come on turns 7 to 9. | Most clocks run out during the arrival, before the deck fight. |
| The p=7 planned deck has the same early curve as the starter. | Deck growth does not reach the early turns. The replay floor F(p) has little to measure. |
| Six added warriors lift the Waystation from 10% to 45%. | The bot uses ATK when the deck has it. The gap is supply, not play skill. |

**Reachability first.** My spec's lint (T6) says a one-strike foe's HP must be at or below A20 two turns before the
clock ends. With clocks ending on turns 7 to 9, A20 there is 0 to 1. **Every one of the 115 one-strike foes fails
the lint at any HP above 1.** So no band in spec section 4.4 can be tuned yet. One of these options has to make the
state reachable first.

**Two doc mismatches found along the way** (surfaced, not resolved):
1. The 12-29 ruling "Market balance ... Goal: a player can act within 3 or 4 turns" (`SOURCE_OF_TRUTH.md` line 95)
   is missed: the bot's first ATK arrives on turns 6 to 8. Either the goal means "can buy something useful" (which
   it meets), or it is not met. Bryan's call.
2. The `cave_waystation.gd` header says the Waystation is lost "~turn 11 unspent". The batter (1,1,2,2,... on 16)
   ends it on turn 9, which the bot confirms.

---

## 2. The four options, plus E

Each option gets the same checks: what it changes, its risk outside quests, fight length, the "come back stronger"
promise, fit with my spec, and the fun lens.

**Minutes are estimates** until M4 (human timing) exists. I assume 60 to 90 seconds a turn early and 90 to 120
seconds once permanents and strikes are in play: about **9 to 12 minutes for an 8-turn fight, 12 to 16 for 10
turns, and 15 to 20 for 12 turns**.

### A. Give some recruits a little base ATK (for example warriors +1)

- **Changes:** card data. This is tcg-designer's layer. I only judge it as a pressure input.
- **Effect on the curve:** small and late. Warriors are not permanents, so each gives 1 ATK only on the turn it is
  played. Every play costs 1 Food, and the starter has about 3 Food. A bought warrior still waits for one
  reshuffle. I expect A40 to gain about 1 from turn 4 or 5, and about 2 once the lord owns 3 or 4 warriors.
- **Risk outside quests: yes, everywhere.** Cards are shared, so PvP, Creeping Doom, the Long Winter and the
  tutorials all change. Creeping Doom's Portal monsters (4 to 9, one strike) come into reach sooner, which may be
  good, since the same gap probably exists there (see open question 8). Still, it is a global change made to fix a
  quest problem.
- **Length:** a fight might shorten by 1 turn.
- **Promise:** weak. Warriors help everyone equally. They help more only if the Aviary sends more of them.
- **Spec fit:** moves the curve a little. The bands still fail the lint at today's clocks.
- **Fun:** serves Challenge (warriors become a real early plan) and Expression (a warrior deck becomes a choice).
  Costs: it may blur the faction identities (`FACTION_IDENTITIES.md`). That is tcg-designer's call.

### B. Let the Aviary or quest rewards add creatures or siege to a lord's deck

- **Changes:** the economy and the reward layer (economy-designer and tcg-designer). A creature or siege card in
  the personal deck is drawn like any card, needs no gate, and lands as a permanent that pays ATK every turn after.
- **Effect on the curve:** real but slow. One such card in a 12-card deck is in the opening hand about 40% of the
  time and lands by turn 3 most of the time. That is 1 to 2 ATK from turns 2 to 4 in most runs. But it only
  starts once the rewards start. The first clears at p=0 (the Waystation, the Ravens) are unchanged.
- **Risk outside quests: yes.** Creeping Doom runs the personal deck (`portal_guardians.gd:20`,
  `uses_profile_deck` returns true), and so does the Long Winter's "yours" tier (`four_horsemen.gd:165`). I could
  not confirm whether networked PvP uses personal decks. If it does, B is a PvP power change. **Measure before
  shipping.**
- **Length:** mid and late fights shorten by 1 to 3 turns.
- **Promise: strong.** This is the promise made literal: side quests give a deck that hits earlier.
- **Spec fit:** this is what makes F(p) mean something. Today F(p) is about 1 for the early turns.
- **Fun:** serves Expression (which beast you bring home), Discovery (what the reply holds), and Narrative (the
  creature you earned). Costs: Challenge, if stacked creatures trivialize early fights. The one-strike ceiling and
  added strikers (spec 5.7) cover that.

### C. Start quest fights with some ATK already in place (go deep)

Four shapes, from most authored to least:

| Shape | What it is | Built on |
|---|---|---|
| **C1. A lent ally** | Each early fight authors a helper in the Kingdom from turn 1: "The Waystation Watch: 2 Siege ATK each turn." Same for every lord. Part of the first clear. | `cave_base` already places a fight-owned card (`_place_object`, `cave_base.gd:52-63`). An ally is a second one that carries ATK. `_kingdom_atk` already pays it every turn (`game_state.gd:3500-3525`). |
| **C2. The objective fights back** | The defended place has ATK. It may step down at half integrity. | Same. **Death-spiral risk:** losing integrity loses ATK. Park it, or keep it for one set piece. |
| **C3. Standing Lodge boons** | The two ATK trophies (Moorlord's Horn +1, Echec Plume +2, today "on your first turn") become "+1 ATK each turn" for the quest. | `_apply_lodge_boons` (`game_state.gd:512-537`). It is already gated on `campaign_area`, off when networked, and off in tutorials and Challenges. |
| **C4. A camp already built** | The fight opens with one of its own Hiring Fair Siege or Morale buildings already standing. | The 12-29 market balance floor (one Siege or Morale building in the row). |

**Why the Lodge's turn-1 ATK does little today.** Under chip it is a 1 or 2 point head start. Under one strike, a
turn-1 ATK boon fells something only if a foe that small is up on turn 1. C3 turns it into a standing ally.

**Three rules a lent ally must obey** (the threat layer's contribution):

- **C-R1, the scenery test.** The ally alone must lose, ideally on the last turn. If the ally can win by itself,
  the threat is switched off. The bot needs one more policy: **ally-only** (strike with whatever is in the pool,
  never buy).
- **C-R2, one step of deck ATK must be enough.** A lord who gets their first 2 deck ATK on time (A40 at turn 8)
  should win. That is where the deck test lives.
- **C-R3, author HP around the ally, not around the deck alone.** Under one strike there are two kinds of foe. A
  foe at or below the ally's number is **fodder**: the ally fells it every turn. A foe above it is a **headliner**:
  it needs ally plus deck in one blow. The fight's shape is fodder arriving faster than the ally can clear it, plus
  one headliner for the deck. That is the Ravens' own story: "You cannot kill a whole sky of them."

**What C changes and risks:**

- **Outside quests: untouched**, if the ally lives in `cave_base` and `story_chapter` and C3 stays behind the
  Lodge's existing gate. One thing to check: whether any Challenge launches a `cave_base` fight without
  `campaign_area`. If one does, it inherits the fight's ally.
- **Edge cases for engineering:**
  - Flag allies `_cave_ally` and exempt them wherever `_cave_obj` is exempt (harassment, `cave_base.gd:87`), and
    also from the Sacrificer and Legend moves.
  - A disabled ally pays 0, which `_kingdom_atk` already does.
  - The ally's ATK type is a teaching choice. A Creature ally is doubled by the Owlbear's Creature x2. A Morale
    ally teaches the Moorlord's weakness.
  - If an ally is ever harassable, make it a building (Siege or Morale) so it can be repaired. `can_repair`
    refuses creatures.
  - Turn-1 ATK: `_init_player` runs before `antagonist.setup()` (`game_state.gd:493-496`), so setup can add the
    ally's ATK to the pool directly. `end_turn` re-reads the Kingdom after that.
- **Length:** 8 to 9 turns, about 9 to 13 minutes. Turns 1 to 5 now have a decision: which foe the ally takes.
- **Promise:**
  - C1 is neutral. It is authored, so every lord gets the same help, and it fades after the first arcs.
  - C3 is strong and readable: "my trophies hunt with me."
  - C1 then C3 tells a story. Early on, the town lends you help. Later, your own trophies and deck replace it.
- **Spec fit:** the lint's curve becomes ally plus deck. The one-strike band splits into fodder (at or below the
  ally) and headliners (the ally plus A40 at t_kill).
- **Fun:**
  - Serves **Challenge**: the dead zone gets decisions, and the goal reads in one line ("the Watch gives 2, the
    Boar needs 5, find 3 more").
  - Serves **Narrative**: the falconers' hawks finally fly east. Lore-keeper gets an ally per fight.
  - Serves **Fantasy**: the people of Theipeann stand with you.
  - Serves **Discovery**: which foe is fodder and which is yours.
  - C3 adds **Expression**, one of our thin dials: which trophies you hang now changes how your hunts open.
  - Costs: a little of the deck's role in the first two fights. The ally decides most of the outcome there, and I
    think that is right for a teaching fight. It also costs some Challenge if C-R1 is broken.

### D. Push each fight's pressure later (go deep)

**The levers, and what each one actually buys:**

| Lever | What it does | Data-only today? |
|---|---|---|
| **D1. Grace turns** | No damage for the first N turns, shown on the board ("The pack circles the yard. It charges on turn 3"). | Hand-coded fights: yes, one line. Chapters: needs a `batter.start` key. |
| **D2. Later arrivals** | Move `arrive` turns later. | Yes (`story_chapter.gd:123-124`, `:150`). |
| **D3. Longer clock** | More integrity. | Yes. |
| **D4. A shaped ramp** | Foes appear, then ready, then strike (Spirit Island's explore, build, ravage). This is Fix 1 taken one step further. | Needs code. |
| **D5. Cap hygiene** | The `per_beast` cap must be at least the number of foes that can be alive, or the first kills are invisible. **The Ravens have 4 foes and cap 3, so the first kill saves nothing.** | Yes. |

**What D cannot do.**
- It does not move the deck's curve. It only moves where the fight starts.
- On the measured curve, each turn of delay after turn 7 buys about 1 ATK of kill power, and each turn before
  turn 6 buys nothing.
- To make the spec's p=0 band of 3 to 5 fellable, the clock must run to turns 11 to 13. The first 5 or 6 of those
  turns can only be a countdown. **That is my lineage's named failure: a threat the player cannot influence is not
  a game, it is a countdown.**
- A survive fight is worse. The player's effect before turn 8 is zero, so "holding" is decided almost entirely by
  the schedule.

**What D changes and risks:**

- **Outside quests: untouched**, if it is done in the fight scripts and chapter data. One contrast to watch: the
  Seeping Portal arc ends in Creeping Doom, which does not get D. Gentle, late-starting chapters followed by an
  unchanged finale will feel like a cliff.
- **Length:** 10 to 12 turns, about 12 to 20 minutes, with 3 to 6 turns of nothing to strike. Repeated over 54
  fights, that is the **ramp tax**: every fight starts from zero, so the same opening is replayed every time. D
  makes the ramp longer and quieter. C makes it busier.
- **Promise:** weak today. A stronger deck would finish sooner, but the measured deck growth does not reach the
  early turns, so there is little to show. D plus B would keep the promise.
- **Spec fit:** with a long enough clock, the bands become reachable without new content. But only the top of the
  fight is playable.
- **Fun:**
  - Serves **Submission**: a calm opening.
  - Serves **Discovery**, if the charge turn is shown.
  - Costs **Challenge**: empty turns, a later first decision.
  - Costs **Sensation**: nothing to hit.
  - D5 and a single telegraphed grace turn cost nothing and serve Challenge and Discovery. **Keep those whatever
    else is chosen.**

### E. My additions

- **E1. C1 plus one telegraphed grace turn (D-lite).** This is the recommended first-clear shape for the early
  fights (section 6, configs W-CD and R-CD). It stays quest-only and is testable now.
- **E2. A curve contract for the card layer.**
  - The threat layer states the curve it needs. The card layer chooses how to deliver it.
  - **Target:** the p=0 planned deck reaches A40 of at least 1 by turn 3, 2 by turn 4 and 3 by turn 5 (the spec's
    old placeholder), without lent help.
  - Candidates, all tcg-designer's to judge:
    - A (warriors +1).
    - "Hires report for duty": in quest fights, a Hiring Fair purchase goes on top of the draw pile instead of
      into the discard. This cuts out both reshuffle delays and is one quest-gated line in `buy()`
      (`game_state.gd:2278`). It overlaps the Swordsman's job, which is exactly why it is the card layer's call.
    - A cheaper first gate.
  - From the threat side, E2 is what lets mid-campaign fights (k of 5 or more) test the deck instead of the
    schedule.
- **E3. Fade the lent ally as the curve arrives.**
  - Authored allies appear on board p 0 to 1 and in Journey arcs 1 and 2, then stop. Lodge boons (C3) and deck
    growth (B) take over.
  - A variant for later: an ally that "rides home on turn 7", shown from turn 1. That is a telegraphed hand-over
    that makes the ramp matter. Not in the tests.

---

## 3. Combinations

| Combination | Verdict |
|---|---|
| C1 + D-lite (E1) | **Best for first clears at k of 4 or less.** Fills the dead zone. Fights of 8 to 9 turns. Quest-only. |
| E1 + E2 | **Best overall.** The ally covers the opening arcs while the card layer moves the curve. The ally fades (E3) as the curve arrives. |
| B + C3 | **The promise pair.** Side quests give you standing ATK (trophies) and earlier ATK (creatures). Cap the stack (open question 4). |
| D alone | Reachable on paper. Long and quiet in play. Fallback only, for a fight whose story will not take an ally. |
| A alone | Too small, and global. It may be a fine part of E2. |
| C1 at +2 under **today's chip rule** | **Fails C-R1.** The ally chips every foe to death by itself. Lent allies only make sense with one strike, or at +1 under chip. |

---

## 4. Revising my spec's curve and bands with the real A40

I have not edited `QUEST_COMBAT_AND_REPLAY_SPEC.md`. These are the revisions it needs.

**4.3, placeholder curve, replaced by the measured curve (p=0, planned deck, no ally):**

| Turn | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Spec placeholder A40 | 0 | 0 | 1 | 2 | 3 | 5 | 7 | 8 | - | - |
| **Measured A40** | 0 | 0 | 0 | 0 | 0 | 0 | ~1 | 2 | ~3 | 4 |
| With a +2 ally (C1) | 2 | 2 | 2 | 2 | 2 | 2 | ~3 | 4 | ~5 | 6 |
| E2 target (no ally) | 0 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | - | - |

Turn 7 and turn 9 are interpolated. Turn 10 comes from fights that survived that long (cave_fork and cave_snare),
so it may be biased upward. **I need A20 as well as A40**, and D-config runs will measure turns 9 to 11 without
that bias.

**4.4, bands:** the p=0 band of 3 to 5 is unreachable at today's clocks. The revised bands depend on the option:

| Home p | 0 | 1 | 2 |
|---|---|---|---|
| No fix (today's clocks) | fails the lint at any HP above 1 | same | same |
| C1 with a +2 ally | fodder **2**, headliner **4 to 6** | fodder 2, headliner 5 to 7 | ally fades; use E2 or B |
| D only (clock to turns 11 to 12) | **2 to 4** | 3 to 4 | 3 to 5 |
| E2 target met | 3 to 5 (as written) | 4 to 6 | 5 to 7 |

**Other revisions:**

- **4.5:** add Fix 3, **the cap is at least the number of foes alive at once** (D5).
- **4.5:** add the lent ally as a first-clear component:
  - Descriptor `allies: [{id, name, art_id, atk_creature|atk_siege|atk_generic, harassable}]`.
  - The rules C-R1 to C-R3 from section 2.
- **4.6:** the Ravens worked example is invalid. It assumed 1, 2 and 3 ATK on turns 3 to 5. Replace it with R-CD
  (section 6).
- **5.2:**
  - The F(p) placeholder (+10% a progress point) is too steep for today's decks, which do not hit any earlier at
    higher p. Returns would grow harder while decks do not grow stronger. Use the measured ratio. With B or C3
    shipped, F will rise honestly.
  - Lent allies stay on every return tier, and the tiers add strikers as ruled.
- **5.6:** the Owlbear return numbers hang on F. Recompute them after measurement.
- **8.1:** add steps for ally support (`cave_base._place_ally` plus the `allies` chapter key), a `batter.start`
  key for chapters, and a cap lint.
- **8.2, T6:** the reachability lint reads ally plus deck. Add **T15, scenery**: the ally-only policy loses every
  fight.
- **8.2, T14:** split the target by k:
  - k of 1 or less (teaching fights): 80 to 90%.
  - k from 2 to 4: 60 to 75%.
  - k of 5 or more: 50 to 70% (as written).

---

## 5. Comparison at a glance

| | A | B | C1 ally | C3 Lodge | D long clock | E1 (C1 + D-lite) | E2 curve contract |
|---|---|---|---|---|---|---|---|
| Fixes p=0 first clears | a little | no | **yes** | no (Lodge opens at p 1) | on paper | **yes** | yes |
| Fills the dead zone | partly | partly | **yes** | yes | **no** | **yes** | yes |
| PvP and Creeping Doom untouched | **no** | **no** (Creeping Doom) | yes | yes | yes | yes | depends on the mechanism |
| Fight length | -1 turn | -1 to -3 | 8 to 9 turns | -1 turn | 10 to 12 turns | 8 to 9 turns | 7 to 9 turns |
| Come back stronger | weak | **strong** | neutral | **strong** | weak | neutral | neutral |
| Bot-testable now | with card edits | with `deck=ids:` | scratch code | scratch code | data or one line | scratch code | scratch code |
| Owner | tcg-designer | economy + tcg | me + lore-keeper | me + economy | me | me | tcg-designer |

---

## 6. Bot-testable configs

Apply these to a scratch copy and run `fight=cave_waystation` and `fight=jdp_silent_birds`, `deck=planned
policy=all runs=200 turns=12 seed=1`. **Please add an `ally_only` policy** (strike with the pool, never buy) for
the scenery test C-R1.

### 6.1 The one scratch helper C needs (in `cave_base.gd`)

```gdscript
func _place_ally(id: String, nm: String, art: String, atk_key: String, atk: int) -> void:
	gs.kingdom.append({"id": id, "name": nm, "art_id": art, "guild": obj_guild, "type": "Ally", "subtype": "",
		"def": 3, "vp": 0, "permanent": true, "isWall": false, "isCreatureType": false, "disabled": false,
		"canLegend": false, "_cave_ally": true, "_uid": gs._next_uid, atk_key: atk})
	gs._next_uid += 1
	gs.set(atk_key, int(gs.get(atk_key)) + atk)  # pays on turn 1; end_turn re-reads the Kingdom after
```

For chapters, in `story_chapter.gd` `setup()`, right after `_place_object()`:
`for a in (c.get("allies", []) as Array): _place_ally(a.id, a.name, a.art_id, a.atk_key, a.atk)` (read the
fields from the dictionary). Neither test fight harasses, so exempting `_cave_ally` in `_disable_one` can wait
until a fight needs it.

### 6.2 The Waystation (`cave_waystation.gd`)

**Today:** integrity 16. Batter 1,1,2,2,2... (`:76`). Boar 9 to 11, Wolf 7 to 9. Do-nothing loss on turn 9. Chip
10%, one strike 0%.

| Config | Exact changes | Chip win [PREDICT] | One-strike win [PREDICT] | Length |
|---|---|---|---|---|
| **W-C** (C alone, today's rules) | In `setup()` after `_place_object()`: `_place_ally("waystation_watch", "The Waystation Watch", "waystation", "atk_siege", 1)`. Nothing else. | 25 to 40% | 0 to 2% | 9 turns |
| **W-D** (D alone) | `:76` becomes `var dmg: int = 0 if turn_no <= 2 else mini(2, int(ceil((turn_no - 2) / 2.0)))`. Do-nothing loss moves to turn 11. Briefing tip: "The pack circles the yard for two days before it charges." | 25 to 35% | 0 to 2% | 10 to 11 turns |
| **W-D1** (D with real-curve HP) | W-D, plus `wolf_hp := 3` and `boar_hp := 4 + (randi() % 3) - 1` (3 to 5). | 75 to 90% | **45 to 60%** | 10 to 11 turns |
| **W-CD** (recommended) | Ally at **2** (`..., "atk_siege", 2)`). `:76` becomes `var dmg: int = 0 if turn_no <= 1 else mini(2, int(ceil((turn_no - 1) / 2.0)))`. Do-nothing loss on turn 10. `wolf_hp := 2` (no jitter). `boar_hp := 5 + (randi() % 3) - 1` (4 to 6). | 95%+ (a one-strike config only; under chip the ally wins alone) | **65 to 80%** | 8 to 9 turns |

**How W-CD should play:**
- On turn 1 the Watch fells the Wolf. That teaches "one blow" on turn one.
- The Boar needs the ally's 2 plus 2 to 4 of the lord's own ATK in one turn, before the turn-10 batter.
- The ally alone never fells the Boar, so it loses on turn 10 (C-R1 holds).
- A deck that reaches A40 on turns 8 to 10 wins (C-R2 holds).
- **Expected A40 total ATK:** 2 through turn 6, about 3 on turn 7, 4 on turn 8, about 5 on turn 9.

### 6.3 The Ravens (`jdp_silent_birds`, `journey_chapters.json:54-125`)

**Today:**
- Integrity 16, survive 7, `per_beast 1, cap 3`.
- Ravens 4±1 (A on turn 1, B arriving turn 2, D arriving turn 5). Matriarch 7±1, arriving turn 4.
- Do-nothing loss on turn 7. Chip 5%, one strike 3%.

| Config | Exact changes (data unless noted) | Chip win [PREDICT] | One-strike win [PREDICT] | Length |
|---|---|---|---|---|
| **R-C** (C alone) | Scratch `allies` support. `"allies": [{"id": "falconers_hawks", "name": "The Falconers' Hawks", "art_id": "dire_raven", "atk_key": "atk_creature", "atk": 1}]`. Nothing else. | 15 to 30% | 3 to 5% | 7 turns |
| **R-D** (D alone) | `raven_a` add `"arrive": 4`. `raven_b` arrive 2 to **5**. `raven_c` (Matriarch) 4 to **7**. `raven_d` 5 to **8**. `batter.cap` 3 to **4**. `win.turns` 7 to **10**. Do-nothing damage 1,2,2,3,4,4 from turn 4, lost on turn 9. | 30 to 45% | 0 to 5% | 10 turns, the first 3 with nothing on the board |
| **R-D1** (D with real-curve HP) | R-D, plus every Raven `"hp": 2, "var": 0`, Matriarch `"hp": 5, "var": 1`. | 70 to 85% | **50 to 60%** | 10 turns |
| **R-CD** (recommended) | See the list below this table. | 80 to 90% | **55 to 65%** | 9 turns |

**R-CD, exact changes:**
- The `allies` entry from R-C, with `"atk": 2`.
- `objective.integrity` 16 to **13**. `batter.cap` 3 to **4**. `win.turns` 7 to **9**.
- Ravens all `"hp": 2, "var": 0`: A (turn 1), B (arrive 2), D (arrive 5), plus four new Ravens copied from
  `raven_b`: `raven_e` arrive 3, `raven_f` arrive 6, `raven_g` arrive 7, `raven_h` arrive 7.
- Matriarch `"hp": 5, "var": 1`, arrive 4.

**How R-CD should play:**
- The hawks take one Raven a turn.
- The Matriarch (4 to 6) is above them, and on turn 7 two Ravens land at once. Those are the deck's jobs.
- **Ally-only trace:** damage 0,1,1,1,2,2,3,2,1. That is 13 on 13, lost on the last turn (C-R1 holds).
- **A lord whose deck reaches 2 ATK on turn 8** fells two Ravens that turn and finishes at 11 or 12 (C-R2 holds).
- So the win rate is about the share of runs with 2 deck ATK by turn 8, which is A40's definition: about 60%.
- **The fine knob is integrity.** At 14, the ally alone wins (about 95%, and C-R1 fails). At 12, the A40 line
  loses.
- The tip becomes: "The falconers' hawks take one raven a turn. When the flight comes two at a time, or the
  Matriarch lands, that is yours to fell."
- **Expected A40 total ATK:** 2 through turn 6, about 3 on turn 7, 4 on turn 8, about 5 on turn 9.
- **If you also apply Fix 1 (arrivals a turn early),** the hawks can fell each single arrival before it ever hits.
  Ally-only damage drops to about 7, so integrity must drop to about **7** to keep C-R1. This is a real tuning
  consequence of Fix 1: it needs integrity retuned wherever a lent ally exists.

### 6.4 What would change my mind

- **W-D1 or R-D1 at 60% or better, with median fights under 10 turns:** D is cheaper than I think. Move it up.
- **W-CD or R-CD above 90% one strike:** the deck still does not matter. Lower integrity or the ally, and push E2
  harder.
- **The ally-only policy winning either C config:** C-R1 fails. Shrink the ally before anything else.

---

## 7. Ranked recommendation

1. **E1: a lent ally plus one telegraphed grace turn**, for first clears on board p 0 to 1 and Journey arcs 1 to 2.
   Also keep **D5** (the cap is at least the number of foes alive) and **Fix 1** everywhere. Quest-only, readable,
   and story-rich. Test with W-CD and R-CD.
   - *Fun:* Challenge, Narrative, Fantasy, Discovery.
   - *Cost:* the deck matters less in the first two fights.
2. **E2: a curve contract to tcg-designer**, with the target A40 of at least 2 by turn 4 and 3 by turn 5 on the
   p=0 planned deck. I favour "hires report for duty" as the candidate to measure first; A is another. This is
   what lets later fights test the deck instead of the schedule.
   - *Fun:* Challenge, Expression.
   - *Cost:* possible PvP spillover, depending on the mechanism.
3. **B + C3: the promise pair.** Creatures and siege from the Aviary or rewards, and ATK trophies that stand each
   turn. Measure them in Creeping Doom before shipping.
   - *Fun:* Expression (a thin dial), Narrative, Discovery.
   - *Cost:* Challenge, if uncapped.
4. **D as a long clock**, only for a fight whose fiction will not take an ally.
   - *Fun:* Submission.
   - *Cost:* Challenge and Sensation, over 10 to 12 turns.
5. **A alone**, because it is global and small. It may still be the right tool inside E2.

**Penalty check:** nothing here invents a harm. E1 adds help and a shown grace turn. D5 makes an existing kill
count. The tuning knobs (integrity, arrivals) are harms the fights already have.

---

## 8. Open questions for Bryan

| # | Question | My recommendation |
|---|---|---|
| 1 | Should early fights be **authored puzzles** (a lent ally decides most of it, and the deck only matters from turn 8) or **deck tests** (which need 10 to 12 turns, or a card-layer curve change)? | Puzzles for the first 2 arcs, deck tests after that, once E2 lands. |
| 2 | Is a lent ally right for the fiction of every early fight (the Watch, the falconers, a shepherd's dogs), fading out after arc 2? | Yes. Lore-keeper writes one per fight. |
| 3 | What first-clear win rate do you want for the first two fights: 80 to 90% (teaching), or the spec's 50 to 70%? | 80 to 90% for k of 1 or less. |
| 4 | Should the ATK trophies (Moorlord's Horn, Echec Plume) become "+1 ATK each turn" for the quest, with Lodge standing ATK capped at 2? | Yes, capped. |
| 5 | Can a lent ally be harassed (disabled, then repaired)? | Not in the first two fights. Later, yes, as a shown counterplay, built as a building so it can be repaired. |
| 6 | The 12-29 goal "a player can act within 3 or 4 turns": is it met (they can buy) or missed (they cannot strike until turns 6 to 8)? | Restate it as a measurable target: A40 of at least 2 by turn 4. |
| 7 | Do lent allies come along on Returns? | Yes, on every tier. The tiers add strikers, as ruled. |
| 8 | The same curve probably leaves Creeping Doom's Portal monsters (4 to 9, one strike) out of reach until turn 9 or later. Should the bot measure Creeping Doom next? | Yes. C and D do not reach it. Only E2 or B would. |

**Measurements I am asking for:**
- A20 alongside A40.
- The `ally_only` policy.
- The D configs run to turn 12, to get the late curve without survivorship bias.
- A run with Lodge boons on.
- A run with `deck=ids:` including j1 or j2 (a proxy for B).
- M4 minutes per fight from a human.
