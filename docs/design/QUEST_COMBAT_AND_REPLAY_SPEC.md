# Quest Combat Types and Quest Replay Scaling

Spec draft, 2027-01-01. Owner: pve-pressure-designer. Built on Bryan's rulings of 2027-01-01 (logged by the
design lead in `docs/SOURCE_OF_TRUTH.md`). No code here; engineering builds from this. Every number marked
**[TUNE]** is a first pass. Every number marked **[MEASURE]** is a placeholder until the measurement in section 9
exists. Code citations are to the Godot oracle, branch `onboarding`, at
`C:\Work\claude code\Connivances_Godot\connivances`.

Companion doc: `docs/design/cards/DECK_STRENGTH_MEASURE.md` (tcg-designer, in progress) owns how deck strength
is measured. This spec only says what it needs from that measure (section 5.4).

## Bryan's rulings on section 11 (2027-01-01)

These win over anything below that disagrees.

1. Keyword **Enduring** for foes whose wounds stay. One strike stays the unmarked default.
2. Set pieces stay **Enduring**.
3. Replay tiers use the Challenges words: **Journeyman / Veteran / Champion** (not Normal / Hard / Heroic).
4. Returns are posted on the Bulletin Board, at most 2 at a time, unlocked once one more quest line is finished.
5. Journey chapters are **not** replayable yet.
6. **A return is not a rerun of the quest line.** The area becomes a container with bespoke return chapters (for
   example "Giant rats have moved into the Owlbear Cave", "The Magic Forest is glowing"). This pulls section 7
   forward: the container IS the replay model, scaled by the section 5 floor and tier.
7. Yes to both first-clear fixes (living foes deal the damage; arrivals show a turn early). Also: different
   creatures may hit for different amounts, and a foe's blow should be shown on its card.
8. Extra strikers on higher tiers count as "damage unchanged" (no single hit grows).
9. The deck nudge reads **Strike**, only goes up, and is built but switched off.
14. Long Winter's Risen stay as they are for now.

Card-side rulings (Deck Power hidden, 0 legal, Spell Book 4/5, j1 and j2 at 3) are in
`cards/DECK_STRENGTH_MEASURE.md`.

---

## 0. The short version

1. **One strike is the default for every foe.** Land its full number in one blow or it is untouched. This is
   already the rule for every Portal monster, in solo and in multiplayer.
2. **Some foes are Enduring.** Their wounds stay from turn to turn. Bosses are Enduring, and so are a few
   set-piece foes built to be worn down. The keyword goes on the type line; one strike needs no label.
3. **First clears stay authored.** Minion HP on a first clear must be reachable in one turn by the deck a lord is
   likely to have at that point. That means cutting 115 one-strike HP numbers that were tuned for chipping.
4. **Replays scale:** `HP = first-clear HP x progress floor x tier`, plus a small capped nudge for Enduring foes
   only. The size of any single hit never changes. Harder tiers add hitters you can kill, not bigger hits.
5. **Later:** a quest area can hold a pool of random fights and a treasure table, and feed the Forge.

---

## 1. What the code does today

| Fact | Where |
|---|---|
| The rulebook is one strike: "Must equal or exceed target DEF", "use it or lose it", ATK "cannot carry over turns", fix #47 "binary kill or don't". | Master Instructions lines 173, 273-274, 720 |
| Portal monsters are one strike. `attack_monster` refuses if ATK is below HP, spends exactly the HP, and the striker takes the monster and its VP. | `game_state.gd:3580-3603` (refusal at 3589-3591) |
| Portal monster HP is small: Ghoul Shaman 4, Minotaur 5, Stalker 5, Gargantuan 6, Dank Beast 6, Fiend 7, Nightmare 7, Dragon 8, Noxious Beast 9, the Portal 7. | `cards.json:3111-3295` |
| The Warrior tutorial already ruled chipping "the exact wrong model" and teaches one strike. | `ward_stone.gd:8-17` |
| Quest fights chip: `attack()` spends `min(pool, hp)` and the wound stays. | `cave_base.gd:183-203` (chip at 193-195) |
| 23 board-area fights extend `cave_base`; `story_chapter.gd` runs all 31 Journey chapters from data. | `scripts/antagonists/*.gd`; `story_chapter.gd:1-17` |
| Castle, Treant and the Long Winter riders also chip. | `castle_siege.gd:169-189`, `treant_siege.gd:160-172`, `four_horsemen.gd:248-266` |
| ATK resets every turn to what your permanents give. The threat acts after you strike, in the same `end_turn`. | `game_state.gd:2833-2845` |
| The starter deck has no ATK at all. Every point of quest ATK is bought from the Hiring Fair during the fight, and hires last the chapter. | `cards.json:53-218`; `SOURCE_OF_TRUTH.md` line 93 |
| **In 44 of 54 quest fights, the objective's damage ignores how many foes are alive.** All 23 hand-coded fights use a flat schedule; 21 of 31 chapters use `every/cap`. Only the 10 "survive" chapters use `per_beast`. `_alive_beasts()` exists and nothing calls it. | e.g. `cave_waystation.gd:76`; `story_chapter.gd:163-171`; `cave_base.gd:265` |
| Arriving foes step in and hit on the same monster turn, before the player can answer. | `story_chapter.gd:148-171` (arrivals run before the batter) |
| Replaying a cleared step pays nothing, and a cleared quest drops off the board. | `meta_progress.gd:1160-1183`, `1217-1218` |
| Progress is counted already, and it already gates deck growth: the Aviary's power cap rises at 0, 2 and 4 cleared quest lines. | `meta_progress.gd:1399-1418`; `shop_economy.json:28-30` |
| Card Power is 1..5 per sold card; starters have no rarity, so they read 0. `deck_power` returns a SUM today. | `meta_progress.gd:677-678`, `726-741` |
| Antagonist script variables are saved and loaded by reflection. | `antagonist.gd:148-166` |

The fact in bold is the one that matters most. One strike only creates pressure if a foe you could not kill this
turn **costs you something** by staying alive. Today, in most fights, it does not.

---

## 2. Foe types

### 2.1 The rules

**One strike (the default, no label).**
- To fell it, spend ATK equal to or above its number **in one blow**. A typed foe counts only the matching pool
  (`woundedBy`, `cave_base.gd:236-241`).
- Too little ATK: the strike is refused and **nothing is spent** (as `game_state.gd:3589-3591` does). The player
  keeps the ATK for another target this turn.
- Enough ATK: spend exactly its number. The rest stays in the pool for other foes this turn.
- At end of turn all ATK is gone (it is already, `game_state.gd:2842-2845`).
- A one-strike foe never shows a wound. It is whole until it falls.

**Enduring (the keyword).**
- Any ATK of the right type wounds it. The wound stays across turns. This is exactly today's `cave_base` chip.
- Phase rules, multipliers and enrage stay as built (the Owlbear's Creature x2, `cave_owlbear.gd:141-161`).

**Why this split.** One strike is the PvP rule and has to stay: with chip damage, one lord softens a monster and
another steals the kill and its VP. Solo play gets the same rule so the game teaches one thing. Enduring is kept
for foes whose whole fight is about wearing them down. It is a set piece, not the norm.

### 2.2 Naming: Bryan asked for options

"Minion" does not fit a Dragon or a Nightmare out of the Portal. Five options:

| # | Option | How it reads | For | Against |
|---|---|---|---|---|
| **A** | **Enduring** keyword on carry-over foes; one strike unmarked | Type line: "Boss . Enduring". Reminder: "Enduring: wounds stay from turn to turn." | Names the rule, not the role, so no foe gets a demeaning word. Works for set pieces that are not bosses (the Blight-Wretch). Portal monsters need no label. Short. No clash in `cards.json` or the docs. | Players must learn that unmarked means one strike. The Sundering Stone tutorial already teaches exactly that. |
| B | **Lasting Wounds** keyword | "Lasting Wounds: wounds stay from turn to turn." | The most literal option. | Two words, and clunky on a type line. |
| C | Role pair **Foe / Boss** | "Foe" one strike, "Boss" carry-over | Plain. | Set pieces that carry over would have to be called Boss, which cheapens the word. "Boss" on a card type line is gamey and hurts Fantasy. |
| D | Role pair **Monster / Titan** | "Titan" carries over | Strong Fantasy for the Stoneroc and the Leviathan. | A Swarm-Queen or a Mill-Hulk is no titan. It is still a role word pretending to be a rule. |
| E | A keyword on one-strike foes, **One Blow**; bosses unmarked | "One Blow: fell it in a single strike." | Explicit. | It marks 115 quest foes and every Portal monster. That is noise, and it goes against keyword-first card text. |

**Recommendation: A, Enduring.** "Boss" stays a UI word for banners and briefings ("The Owlbear, boss of the
Weeping Hollow"), never rules text. Engineering never needs the word "minion" either.

### 2.3 The tag

- The beast descriptor (`cave_base.gd:10-11`) gains **`enduring: bool`**, default `false`.
- `story_chapter.gd` copies beast fields straight from JSON (`story_chapter.gd:110-125`), so a chapter beast only
  needs `"enduring": true` in `journey_chapters.json`.
- The four hand-built bosses (`cave_owlbear`, `cliffs_stoneroc`, `crags_moorlord`, `wood_warden`) have their own
  `attack()`. They are Enduring by construction and report `"enduring": true` from `targets()`.
- `targets()` and `attack_read()` (`cave_base.gd:126-140`, `206-227`) pass `enduring` to the UI.
- The descriptor also gains **`blow: int`** (default 0), used only by section 4.5.

### 2.4 UI readability (the ux-director owns the final look)

| | One strike | Enduring |
|---|---|---|
| Badge | The strike symbol and its number ("strike 6"), using the existing `badge` hook (`table.gd:2543`). No heart. | Heart badge "current/max". |
| Wound bar | **None.** | **A bar under the art.** Wounds show as a dark segment that is still there next turn. |
| Type line | No keyword. | "Enduring". Tooltip: "Enduring: wounds stay from turn to turn." |
| Ready glow | Glows only when your matching pool is at or above its number (`attackable`, with `can_attack` changed per 8.1). | Glows when you have any matching ATK. |
| Refused strike | "The Fen-Wolf needs 6 in one blow. You have 4. Your ATK is kept." | Not possible; any ATK lands. |
| Under the tile | "need 6 ATK" (exists, `table.gd:2624-2627`) | "wounded 12 of 26" |

The test of readability: without opening a tooltip, a player can tell which foes they can fell right now, and
which foes remember being hit.

### 2.5 Edge cases

- **HP can never be 0 or less** (`story_chapter.gd:116` clamps to 1). Keep that clamp for scaled HP.
- **Exactly enough ATK** fells it.
- **Typed one-strike foe and the player has none of that type:** it cannot be felled. In a "fell all" fight that is
  a wall. Rule: a typed one-strike foe's first-clear number must be reachable by a weak draw (section 4.3), or the
  foe becomes "any ATK".
- **A multiplier on a one-strike foe** (a typed weakness that doubles): it counts toward the number. 3 Creature
  at x2 fells a 6.
- **Player has no permanents and no ATK:** one-strike foes stand, the clock runs, and the loss is reachable.
  Survive chapters can still be held.
- **Enrage / phase 2:** stays Enduring. The Frenzy clock is the sprint.
- **Save and resume:** scaled HP, tier and nudge live in antagonist script variables, so the reflective save
  (`antagonist.gd:151-166`) keeps them. HP is computed **once**, in `setup()`, and never recomputed on load.
  Constants such as `P1_MAX` (`cave_owlbear.gd:14-15`) must become variables for this to work.

### 2.6 Single player vs multiplayer

- PvP and Creeping Doom change nothing. They are one strike today.
- **Enduring never appears on a shared monster** in this version. A wound on a shared foe invites kill-stealing,
  which is the exact reason PvP is one strike. If a shared Enduring boss is ever wanted, it needs its own credit
  rule first (damage share or last hit). That is a separate ruling.

---

## 3. Which foes are which

**Rule of thumb.** A foe is Enduring if it is (a) the headline foe of an area boss fight or a Journey arc's
finale, or (b) a lone set piece whose fight is built around wearing it down behind a rising clock. Everything
else is one strike.

### 3.1 Board areas (the 23 hand-coded fights)

Every area follows the same shape: two strikers, then three, then a lone set piece, then a boss. That makes the
split clean. "Provisional first clear" numbers are **[TUNE][MEASURE]** targets from the bands in 4.4.

| Area | Fight | Foe | Today's HP | Type | Provisional first clear |
|---|---|---|---|---|---|
| Owlbear (home p=0) | `cave_waystation` | Dire Boar / Fen-Wolf | 9-11 / 7-9 (`:55-56`) | one strike | **5 / 4** |
| | `cave_into_dark` | Cave-Lurker | 17-19 (`:59`) | Enduring | keep |
| | `cave_fork` Bone Stair | Cliff-Stalker / Marrow-Stag | 11-13 / 13-15 (`:86-87`) | one strike | **5 / 6** |
| | `cave_fork` Flooded | Bog-Thing | 21-23 (`:102`) | Enduring | keep |
| | `cave_snare` | Rope / Counterweight / Trigger-Stone | 9-11 / 9-11 / 10-12 (`:80-86`) | Enduring (a mechanism, built to chip) | keep |
| | `cave_owlbear` | The Owlbear | 26, then 10 (`:14-15`) | **Enduring, boss** | keep |
| Magic Forest (p=1) | `wood_wardline` | Mire Elk / Thornhide Boar | 9-11 / 7-9 (`:57-58`) | one strike | **5 / 4** |
| | `wood_moving` | Bramble Hound / Mire Elk / Root Lurker | 12-14 / 7-9 / 9-11 (`:57-59`) | one strike | **6 / 4 / 5** |
| | `wood_wisp_ring` | Wisp-Thrall | 19-21 (`:62`) | Enduring | keep |
| | `wood_warden` | The Hollow Warden | 26, then 10 (`:15-16`) | **Enduring, boss** | keep |
| The Crags (p=1) | `crags_standing_stones` | Crag Auroch / Moor Pony | 10-12 / 7-9 (`:57-58`) | one strike | **5 / 4** |
| | `crags_the_herd` | Herd Bull / Moor Pony / Dire Raven | 12-14 / 7-9 / 9-11 (`:55-57`) | one strike | **6 / 4 / 5** |
| | `crags_the_bellow` | Stone-Bull | 19-21 (`:62`) | Enduring | keep |
| | `crags_moorlord` | The Moorlord | 26, then 10 (`:16-17`) | **Enduring, boss** | keep |
| Drowned Mill (p=1) | `mill_weir` | Fen Eel / Bloatfrog | 9-11 / 7-9 (`:54-55`) | one strike | **5 / 4** |
| | `mill_hulk` | The Mill-Hulk | 23-25 (`:62`) | Enduring (area finale) | keep |
| Blighted Orchard (p=1) | `orchard_rows` | Blight Wasp / Orchard Crow | 8-10 / 7-9 (`:54-55`) | one strike | **5 / 4** |
| | `orchard_swarm` | Drone Wasp / Orchard Crow | 10-12 / 7-9 (`:57-58`) | one strike | **5 / 4** |
| | `orchard_swarm` | The Swarm-Queen | 15-17 (`:59`) | Enduring (area finale) | keep |
| Blackfallow (p=1) | `fallow_hedgerow` | Hedge-Boar / Blight-Hound | 9-11 / 7-9 (`:55-56`) | one strike | **5 / 4** |
| | `fallow_blight` | The Blight-Wretch | 23-25 (`:56`) | Enduring (area finale) | keep |
| NE Cliffs (p=2) | `cliffs_switchbacks` | Scree Ram / Cliff Hawk | 9-11 / 7-9 (`:56-57`) | one strike | **6 / 5** |
| | `cliffs_scree` | Rockback Troll / Cliff Hawk / Crag Lurker | 12-14 / 7-9 / 9-11 (`:56-58`) | one strike | **7 / 5 / 6** |
| | `cliffs_weeping_face` | Seep-Warped Cragspawn | 19-21 (`:60`) | Enduring | keep |
| | `cliffs_stoneroc` | The Stoneroc | 26, then 10 (`:14-15`) | **Enduring, boss** | keep |

"Home p" is the fewest quest lines a lord can have finished on arriving (from `unlock_requires` in
`campaigns.json`). All ±1 jitter stays.

### 3.2 Your Journey (31 chapters in `journey_chapters.json`, 99 foes)

**Enduring (11):** each arc finale's `wake_on_death` headliner, plus four named set pieces.

| Arc (home p) | Enduring foes | One-strike foes today | Provisional first-clear band |
|---|---|---|---|
| Dark Portents (0) | The Hollow Warden 16, `jdp_grey_writ` | 4-14 (Ravens 4, Matriarch 7, Mire Hart 14) | **3-5** |
| Raising Theipeann (1) | The Antler Wraith 18, `jrt_third_winter` | 8-13 | **4-6** |
| Two Apprentices (2) | The Uncalled Thing 15 (`jta_choosing_day`); The Bound Nightmare 20 (`jta_library`) | 7-12 | **5-7** |
| Sails North and West (3) | The Harbor Leviathan 26, `js_harbor_mouth` | 9-14 | **5-7** |
| The Grace Master's Pupil (4) | Old Stalker 17 (`jgm_the_friend`); The Big Grey 18 (`jgm_austis`); Master of the Crags 26 (`jgm_echec`) | 9-16 | **6-8** |
| The Stones of Old (5) | The Thing in the Hills 28, `jso_fifth_stone` | 12-16 | **6-8** |
| The Seeping Portal (6) | none (the finale is Creeping Doom, already one strike) | 14-24 (Captain 18, Minotaur 20, Gargantuan 24) | **7-9** |
| Piecing It Together (7) | The Cellar Warden 26 (`jpt_grey_cowls`); The Last of Them 32 (`jpt_pearl`) | 12-20 | **8-10** |

**The anchor for the top of the curve is the live game.** The Seeping Portal chapters use Portal monster names
(Stalker, Ghoul, Fiend, Minotaur, Gargantuan, Nightmare, Noxious Beast) at 14 to 24 HP. The same monsters in
Creeping Doom, which a lord fights at the end of that same arc, are one strike at 4 to 9 (`cards.json:3111-3273`).
The 7-9 band puts the chapters in line with the fight that follows them.

### 3.3 Tutorials, Challenges and the finale

| Fight | Type | Change |
|---|---|---|
| Sundering Stone (`ward_stone.gd`) | one strike | none (it is the teacher) |
| Storming the Castle (`castle_siege.gd`) | Enduring (Wall Line, Golem, Keep are structures) | Tag only. The Builder lesson is carry-over siege. |
| Summoner's Plight Treant (`treant_siege.gd`) | Enduring, boss | Tag only |
| The Giving Tree | no combat | none |
| The Long Winter (`four_horsemen.gd`) | Enduring riders and Risen | Tag only in this version (it is a live Challenge ladder). Making the Risen one strike is open question 8. |
| Creeping Doom / PvP (`portal_guardians.gd`, `game_state.gd:3580`) | one strike | none |

With the tags, the four tutorials teach both rules: the Stone teaches one strike, and the Castle and Treant show
the Enduring keyword on a wound bar.

### 3.4 The headline

- **141 quest foes: 26 Enduring and 115 one strike.**
- Of the 26 Enduring foes, **11 are true bosses** (4 board-area bosses and 7 Journey arc finales). The other 15 are
  set pieces (Cave-Lurker, Bog-Thing, the three Snare triggers, Wisp-Thrall, Stone-Bull, Mill-Hulk, Swarm-Queen,
  Blight-Wretch, Cragspawn, Uncalled Thing, Old Stalker, Big Grey, Cellar Warden).
- **HP that must change: all 115 one-strike numbers** (27 in 12 hand-coded fights, 88 in all 31 chapters). Every
  one was tuned for chipping, and most are two to three times what one turn can reach.
- **Enduring HP stays as tuned** (the Owlbear's 26 is correct for an Enduring boss), pending the boss check in 9.
- Shorter one-strike fights take pressure off the flat clocks, so the clocks get a recheck once the new HP is in
  (section 4.5 and test T13).

---

## 4. First clear: fixed and authored

### 4.1 The promise

A first clear never reads your deck. It is the same fight for every lord. That is what lets "go do some side
quests and come back" pay off. If the fight scaled to your deck, getting stronger would buy nothing.

### 4.2 The planned deck

For each fight, the **planned deck** is the deck a lord is likely to carry in, on the **minimum path** (Journey
only, no side quests):

- the 10 starter cards (`meta_progress.gd:31`), plus
- the Aviary recruits the lord could afford from the Standing of every earlier fight (30 from Welcome, 6 a fight,
  clear bonuses, 16 a letter, one keeper per reply), at that stage's power cap (`shop_economy.json:28-30`), plus
- the Hiring Fair buys made during the fight itself (this is where all early ATK comes from).

Side quests put the lord above the planned deck, so the fight gets easier. That is the promise, working.

### 4.3 The method

For every one-strike foe, the designer authors one number, **t_kill**: the turn the foe is meant to become
fellable. Then:

- **First-clear HP = A40(planned deck, t_kill)**, where A40 is the one-turn matching ATK that 40% of planned-deck
  runs have reached by that turn (so about 60% of lords can fell it on time). [MEASURE]
- **Hard rule (no walls):** HP must be at or below **A20 at the clock's turn minus 2**. A weak draw must still be
  able to fell it two turns before the objective falls. The lint test T6 enforces this on every foe.
- Use the **top** of the ±1 jitter for the check.
- Enduring foes are checked on cumulative ATK instead: a planned deck should fell them with about 20 to 30% of
  the objective left. [MEASURE]

**Placeholder burst curve** (p=0, starter plus Hiring Fair) until the bot measures the real one [MEASURE]:

| Turn | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| A40 one-turn ATK | 0 | 0 | 1 | 2 | 3 | 5 | 7 | 8 |

### 4.4 Bands by progress

The provisional numbers in section 3 come from these bands, anchored low by the starter's zero ATK and high by
Creeping Doom's 4-9 one-strike monsters. First strikers sit at the bottom of a band, the third striker or a late
arrival at the top.

| Home p | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| One-strike band | 3-5 | 4-6 | 5-7 | 5-7 | 6-8 | 6-8 | 7-9 | 8-10 |

### 4.5 Two telegraph fixes that one strike needs

**Fix 1: arrivals show a turn early.** Today a new foe arrives and hits on the same monster turn
(`story_chapter.gd:148-171`). With one strike, that is a blow the player could never answer. A foe due on turn N
now steps in at the **end** of monster turn N-1 (after the batter, with a "steps in" note). It is on the board and
strikeable through the player's turn N, and hits on turn N if still standing. Authored damage timing does not
change. The player just gets one turn to answer.

**Fix 2: killing a striker eases the pressure.** In 44 of 54 fights, felling a foe does nothing until the last one
falls. One strike then feels like a chore rather than a decision. For **one-strike fights** (not Enduring set
pieces, whose rising clocks are the point):

- each living, active one-strike foe gives its **`blow`** to the objective each monster turn, capped at the fight's
  existing `cap`. That is the `per_beast` model `story_chapter` already has (`story_chapter.gd:166-167`), moved
  onto the foe. It is the Sundering Stone's rule too ("every living raider batters it", `ward_stone.gd:5`).
- Migrate by the **do-nothing rule**: set each `blow` so a lord who fells nothing loses on the same turn as today.
  The Waystation loses on turn 9 today (16 integrity against 1,1,2,2,2...). Two foes with blow 1 and cap 2 lose on
  turn 8. Close enough, and felling the Wolf halves the bleeding at once.
- No new harm is added. The same damage now comes from a source the player can remove.

### 4.6 Worked: the Ravens (`jdp_silent_birds`, `journey_chapters.json:54-125`)

Today: survive 7 turns, terraces 16, `per_beast 1, cap 3`, Ravens 4±1, the Matriarch 7±1 arriving on turn 4,
another Raven on turn 5. A lord who fells nothing takes 1+2+2+3+3+3+3 = 17 and loses on the last turn.

**One strike at today's HP (the wall).** On the placeholder curve, no Raven (4 to 5) can fall before turn 6, and
the Matriarch (6 to 8) needs 7 or more in one turn. Damage runs 1,2,2,3,3 through turn 5, then 3 on turn 6 (one
Raven down, three still on the terraces), then 2 on turn 7. That is 16: **a loss even for a lord who strikes
every time they can**, at the middle of the jitter as well as the top. The Eight Kinds audit names this fight as
feeling unwinnable early (`EIGHT_KINDS_OF_FUN.md:21`).

**Proposed first clear:** the first Raven **2**, the other Ravens **3** (no jitter on any Raven), the Matriarch
**5 ± 1**, plus Fix 1. The first Raven is a gift that teaches "one blow".

| Turn | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| ATK (A40) | 0 | 0 | 1 | 2 | 3 | 5 | 7 |
| Player fells | | | | Raven A (2) | Raven B (3) | Matriarch (5) | Raven D (3) |
| Still standing at dusk | A | A, B | A, B | B, M | M, D | D | none |
| Damage | 1 | 2 | 2 | 2 | 2 | 1 | 0 |

Total 10: the terraces hold at 6. With the Matriarch at 6, the lord fells Raven D on turn 6 and the Matriarch on
turn 7 instead, for the same total. A lord who waits it out and never strikes still takes 17 and loses, so holding
requires striking. The tip ("A raven falls to 3 to 5 ATK of any kind", `journey_chapters.json:61`) becomes "A
raven falls to one blow of 3."

---

## 5. Replays

### 5.1 How a return opens

- After a **board area** is cleared, and once the lord has finished **at least one more quest line** (so the floor
  has moved and the return feels like a return), the area can post a **Return** on the Bulletin Board with a story
  hook. The Owlbear's is "The Owlbear's mate has moved into the Weeping Hollow." Lore-keeper writes a hook per area.
- At most **2 Return postings** on the board at once, so they never crowd out new quests.
- A return runs the area's fights in order, as authored, at the chosen tier. Press On, Resume and the end card work
  as they do today.
- **Your Journey chapters do not get returns** in this version (open question 5).

### 5.2 The formula

For each foe, computed once in `setup()`:

```
p      = areas_completed_count()            (meta_progress.gd:1399; only ever rises)
p_home = the area's home progress           (Cave 0; Wood, Crags, Mill, Orchard, Blackfallow 1; Cliffs 2)
F(p)   = A40(expected deck at p, t_ref) / A40(planned deck at p_home, t_ref)      [MEASURE]
         placeholder until measured: F = 1 + 0.10 x max(0, p - p_home)             [TUNE]
T      = tier multiplier: Normal 1.00, Hard 1.15, Heroic 1.30                      [TUNE]

Enduring:    HP = round(HP_first x F(p) x T) + nudge                 (nudge, 5.4)
One strike:  HP = min( round(HP_first x F(p) x T), C(p) )            (no nudge)
             C(p) = top of the one-strike band at p, plus 1          (4.4; for p 8 and up the band is 9-11)
```

Then the usual ±1 jitter. **What never changes:** every `blow`, every batter schedule and cap, every swipe and
disable count, every clock length, every objective's integrity.

### 5.3 The tiers

Bryan's model, built on the Challenges ladder pattern (`CHALLENGES_AND_ACHIEVEMENTS.md` §3-§6): Normal is open,
and each tier opens when the one below is cleared on that area.

| Tier | HP (T) | Count | Ability |
|---|---|---|---|
| **Normal** | x1.00 (the floor) | as authored | none |
| **Hard** | x1.15 | **+1 striker** in each fight | none |
| **Heroic** | x1.30 | **+2 strikers** (the second arrives on turn 3, shown a turn early) | one secondary ability per boss fight, where a fitting one exists (5.7) |

**An added striker** is a one-strike foe in the fight's own art and voice (a cub, a second wolf). Its HP is the
fight's strongest one-strike foe at this tier. Its `blow` is **1**, the smallest hit any fight already deals, and
the fight's cap rises by 1 for each striker added. No single hit grows. The total grows only while a foe you can
fell is still standing.

### 5.4 The deck nudge (optional, Enduring foes only)

- `deck_equiv_p(deck)`: the progress point this deck plays like. It comes from the companion measure
  (`DECK_STRENGTH_MEASURE.md`). It may be Bryan's average Card Power, mapped through a table of the expected
  average at each p, or expected ATK per turn if tcg-designer finds that tracks better. This spec only needs the
  mapping.
- `nudge = clamp( 0.5 x HP_first x (F(deck_equiv_p) - F(p)), 0, 0.20 x floor HP )`
- **Only upward.** A deck below expectation gets the floor, never less.
- **Half the gap, then capped.** A deck that is 10 HP-worth stronger meets at most 5 more HP, so a strong deck
  still feels strong.
- **Never on one-strike foes.** One more point can move a kill by a whole turn. Their threat stays readable.
- Read **once, at the start of the return run**, and stored for the whole run.
- Note for tcg-designer: an average flags a deck full of strong economy cards as strong even if it has little ATK.
  That is safe here only because one-strike foes ignore the nudge and Enduring foes accept any ATK.

### 5.5 Why sandbagging does not pay

- **The floor** reads `areas_completed_count`, which replays never change and which only rises.
- **The nudge** is at most half the strength a lord gives up. Trimming your best cards to dodge 4 HP costs you
  about 8 HP-worth of damage. You come out behind every time.
- **Stalling progress** to keep p low holds back the Aviary's power cap (`meta_progress.gd:1409-1418`). The same
  number that raises the floor raises your recruits.
- **Choosing Normal** is allowed and pays the least. That is a choice, not an exploit.

### 5.6 Worked: the Cave of the Owlbear

**First clear (p=0, authored, unchanged by anyone's deck):**
- Owlbear: Enduring. Phase 1 is **26** with Creature x2; phase 2 is **10** with a Frenzy clock of 4
  (`cave_owlbear.gd:14-17`).
- Camp 18 on the Flooded path, 12 on the Bone Stair (with a -4 opening wound) (`cave_owlbear.gd:83-93`).
  Batter 1,2,3 capped at 3; phase 2 batter 3,4,5; one swipe, then two (`:205-225`).
- Waystation: Boar **5**, Wolf **4** (one strike). Bone Stair: Stalker **5**, Marrow-Stag **6**.

**A return at p=3 (F = 1.30) and at p=8 (F = 1.80).** Placeholder F. Cub HP is capped at C(3) = 8 and C(8) = 12.

| | p=3 Normal | p=3 Hard | p=3 Heroic | p=8 Normal | p=8 Hard | p=8 Heroic |
|---|---|---|---|---|---|---|
| Owlbear phase 1 / phase 2 | 34 / 13 | 39 / 15 | 44 / 17 | 47 / 18 | 54 / 21 | 61 / 23 |
| Owlbear cubs (one strike, blow 1) | none | 1 at 8 | 2 at 8 | none | 1 at 12 | 2 at 12 |
| Waystation Boar / Wolf | 7 / 5 | 7 / 6 | 8 / 7 | 9 / 7 | 10 / 8 | 12 / 9 |
| Camp, batter, swipes, Frenzy | **unchanged** | **unchanged** | **unchanged** | **unchanged** | **unchanged** | **unchanged** |

**With the nudge, p=3 Normal:** a deck that plays like p=5 (F = 1.50) gets nudge = 0.5 x 26 x 0.20 = 2.6, so 3
(the cap is 20% of 34, about 7). Phase 1 becomes 37. The same lord trimmed to the starter would face 34 and strike
with nothing.

**The Heroic ability for the Owlbear is count, not the Mender.** The Mender spec rules the Owlbear out, because it
would heal away the Bone Stair's opening wound (`MONSTER_HEALER_POWER.md:89`). The Hollow Warden is its best fit
(`:87`).

### 5.7 Where HP alone fails, and what fixes it

1. **One strike is a cliff, not a slope.** A number under your burst costs nothing. A number over your ceiling is
   a wall. Raising minion HP only moves the turn you can first fell them, and past the ceiling it breaks the fight.
   *Fix:* the ceiling C(p), no nudge on one-strike foes, and pressure from **count** instead. Each extra striker
   needs its own blow, and while it lives it hits.
2. **A strong deck against an Enduring boss never loses, it just takes longer.** More HP means more turns under a
   fixed clock, so it works until the deck's output outruns the clock. After that, extra HP only makes a longer,
   duller fight. That costs Submission and adds no Challenge.
   *Fixes, in order of preference:*
   - **Escorts.** ATK is one pool. Every cub alive is a tax on boss damage and one more hit on the Camp.
   - **Abilities that attack carry-over itself**, which only Enduring foes can be hurt by: the Mender (heals
     wounds, `MONSTER_HEALER_POWER.md`), or a Muster that raises fallen strikers (`ward_stone.gd:12-13`).
   - **The finale clock.** The Frenzy, Rout and Unmaking clocks test a burst over 4 turns. That is the one check a
     big deck cannot sit out.
   - **Keep T at or below 1.3.** A Heroic return should take no more than about 2 more turns than Normal for the
     expected deck [MEASURE].
3. **Flat clocks ignore kills.** If the damage does not care who is alive, count adds time but not threat.
   *Fix:* the `blow` model of 4.5 for one-strike fights, so each added striker is a real source you can remove.

---

## 6. Rewards per tier (Standing only)

Anchors: a campaign fight pays 6, and the quest line's clear bonus is 10 to 15 (`campaigns.json`). About 18
Standing an hour (`CHALLENGES_AND_ACHIEVEMENTS.md` §8). Today a replayed step pays 0 (`meta_progress.gd:1175-1184`).

| Tier | Per won fight | First clear of this tier on this area (once) | Worst case, repeat only |
|---|---|---|---|
| Normal | 2 | +4 | about 6 an hour |
| Hard | 3 | +6 | about 8 an hour |
| Heroic | 4 | +10 (later, also a Forge component, section 7) | about 10 an hour |

All [TUNE] for economy-designer. Every repeat stays under the campaign fight, so the story stays the best-paying
path. One-time total is 20 per area, 140 across the seven board areas.

- **Town ticks** (Aviary reply, ventures, studies): a tier's first clear ticks; Normal repeats do not. This is the
  Challenges rule (`CHALLENGES_AND_ACHIEVEMENTS.md` §5).
- **No board refresh** on a return's completion, so returns cannot be used to reroll the board.
- **No War Chest** on a return until the Forge lands (section 7).
- **Lodge boons** apply as they do in any quest launch (`game_state.gd:512`).
- A loss pays nothing and changes nothing.

---

## 7. Later phase: an area as a container (lighter detail)

Once returns work, a cleared area can become a place you **delve** instead of a fixed line.

- **Data:** `areas[].delve = {encounters: [{mode, weight, min_p}], finale: [mode ids], treasure: drop_table_id,
  length: 3}`. The encounters are the area's own fights (and later new ones) reused as a pool.
- **A delve:** draw `length` fights by weight with no repeats, then one finale (a boss or a set piece). The same
  scaling formula and tiers apply.
- **Telegraph:** the next fight's name and briefing show before you commit. Random, never blind.
- **Treasure:** each won fight rolls the area's table. The finale gives one guaranteed common component, and
  Heroic adds a roll. Components, rarity and recipes are `ITEMS_FORGE_AND_TROPHIES.md` §3 and §5. The drop table
  is what the War Chest becomes (`ITEMS_FORGE_AND_TROPHIES.md` §7).
- **Guard:** delve rewards replace the per-fight Standing in section 6. They are not added on top.
- This is where Discovery lives long term: which fights, which parts, which recipe.

---

## 8. Migration plan (build order) and tests

### 8.1 Build order

| Step | Change | Where |
|---|---|---|
| 1 | Add `enduring` (default false) and `blow` (default 0) to the beast descriptor and its doc comment. Replace the "chip-over-turns" header. | `cave_base.gd:10-11`, `:125` |
| 2 | **The strike rule.** In `can_attack`, a one-strike foe is attackable only when its matching pool is at or above its HP. In `attack`, a one-strike foe either spends exactly its HP and falls, or is refused, spends nothing and shows the "needs N in one blow" message. The Enduring branch is today's code. | `cave_base.gd:174-203` |
| 3 | `targets()` and `attack_read()` return `enduring`, plus `badge` for one-strike foes. | `cave_base.gd:126-140`, `206-227` |
| 4 | Tile: a wound bar only when `enduring`; the strike badge otherwise; the refusal line. | `table.gd:2454-2627` |
| 5 | Tag the Enduring foes from section 3: data in `journey_chapters.json`; `"enduring": true` in the 15 hand-coded descriptors; `targets()` of the four custom bosses and of Castle, Treant and the Long Winter. | as listed |
| 6 | **First-clear HP.** Set the 115 one-strike numbers from bands (after measurement M1). | the 12 fight files in 3.1, `journey_chapters.json` |
| 7 | **Fix 1, arrivals a turn early.** Move the arrival loop after the batter and trigger on `turn_no >= arrive - 1`. | `story_chapter.gd:148-171` |
| 8 | **Fix 2, blows.** Add `_blows()` to `cave_base` (sum of living, active one-strike `blow`, capped). Convert the 12 hand-coded one-strike fights and the 21 `every/cap` chapters that have one-strike foes, tuned by the do-nothing rule. Enduring set-piece clocks stay. | `cave_base.gd`, the fight files, `story_chapter.gd:163-171` |
| 9 | **HP through one door.** `cave_base._hp(base, enduring) -> int` returns `base` on a first clear and the 5.2 formula on a return. Replace literal HP in every `setup()`. Boss `P1_MAX`/`P2_MAX` constants become saved variables. | all 23 fight files; `cave_owlbear.gd:14-15`, `:45-47`, `:120`, `:193` and the three sister bosses |
| 10 | **Return plumbing.** Return hook data in `campaigns.json`. `MetaProgress`: `return_open(id)`, `campaign_progress[id].returns = {tier: {clears, first}}`, and `grant_return_clear(id, mode, tier)` (kept separate from the idempotent `mark_area_stage_done`, `meta_progress.gd:1161`). A launch meta `quest_return = {area, tier, p, nudge_p}` that, **unlike** challenge meta, survives `campaign_area` (`game_state.gd:655-664`). | `meta_progress.gd`, `game_state.gd`, `data/campaigns.json` |
| 11 | **Tier picker** (reuse the Challenges overlay, `CHALLENGES_AND_ACHIEVEMENTS.md` §6.1), Return postings on the board, end-card lines. | board UI, `table.gd` end card |
| 12 | **Added strikers** per tier (5.3) and the Heroic abilities (Mender on the Hollow Warden, later). | `cave_base.gd`, boss files |
| 13 | Deck nudge behind a flag, **off** by default (open question 11). | `cave_base._hp` |
| 14 | Later: delves (section 7). | new |

Steps 1 to 8 are the first-clear fix and stand on their own. Steps 9 to 13 are replays.

### 8.2 Tests (headless `--script`, the project's fast loop)

| # | Proves |
|---|---|
| T1 | One strike, pool below HP: refused; pool and HP unchanged; the message names both numbers. |
| T2 | One strike, pool equal to HP: felled; pool drops by exactly HP; the rest fells a second foe in the same turn. |
| T3 | Typed one strike: only the matching pool counts, and a x2 weakness counts toward the number. |
| T4 | Enduring: a partial strike leaves a wound that is still there after `end_turn`. |
| T5 | Data lint: every foe in every fight reports `enduring` as a bool. Section 3's counts hold: 26 Enduring, 115 one strike. |
| T6 | **Reachability lint:** every one-strike first-clear HP (top of jitter) is at or below A20 at the clock turn minus 2, from the measured table. Fails the build otherwise. |
| T7 | **First-clear invariance:** with no `quest_return` meta, every HP equals the authored number (seeded). Challenges test C1 still passes. |
| T8 | Formula: for each p and tier, HP matches the table. The nudge is never negative, never over 20%, never on one-strike foes. A trimmed deck gets nudge 0 with the floor unchanged. |
| T9 | **Damage invariance:** at Hard and Heroic, every blow, batter step, swipe count and clock equals the first clear. Only the added strikers' +1 each differs. |
| T10 | Fix 1: a foe due on turn N is on the board and strikeable during the player's turn N. Felling it then means it never hits. With no strikes, damage timing matches today. |
| T11 | Fix 2: felling a one-strike foe lowers that same dusk's damage by its blow. A do-nothing lord loses within 1 turn of today's loss turn. |
| T12 | Rewards: a tier's first clear pays once and repeats pay the repeat. `areas_completed_count` is unchanged by any return. Normal repeats do not tick the town. |
| T13 | Save mid-return, then load: HP, tier and nudge are identical, and nothing is recomputed. |
| T14 | **Bot soak** (M1's bot, 200 runs per fight): Journey-only planned deck wins 50-70% of first clears; a deck with side quests done wins 80-90%; Heroic at the expected deck wins 40-60% and takes at most about 2 more turns than Normal. |

---

## 9. Measurements I need (reachability before balance)

| # | What | Why | How |
|---|---|---|---|
| M1 | **One-turn ATK curve** A20/A40/A50 by fight turn, for the planned deck at each p, by ATK type | Every one-strike number and F(p) | A solo bot for `cave_base` fights. The mirror-match AI (`game_state.gd:891-971`) already plays, buys and attacks, and needs a solo adapter. |
| M2 | Cumulative ATK by turn, same decks | Enduring boss checks, the "+2 turns" Heroic cap | same bot |
| M3 | Do-nothing loss turn per fight | Fix 2 migration | a bot that never buys |
| M4 | Minutes per fight and per return | Standing an hour, section 6 | QA timing |

Until M1 exists, the section 3 numbers are bands, not answers.

---

## 10. Contradictions found (not resolved here)

1. **Master Instructions line 274** says a partial ATK spend "is wasted". **Fix #47** (line 720) and the code
   (`game_state.gd:3589-3591`) refuse the strike and waste nothing. This spec follows the code and #47. Line 274
   looks like stale wording for the design lead to queue.
2. **`CAVE_OF_THE_OWLBEAR_PACK.md:127-128`** says a wrong-type hit on a Snare trigger chips at a quarter rate. The
   code requires the matching pool (`cave_base.gd:180`, `236-241`), so a wrong type does nothing. Worth a designer
   call. It does not change the types here.
3. **`deck_power` returns a sum** (`meta_progress.gd:735-741`) and its comment calls it the seed of PvP
   matchmaking. Bryan has ruled average. Changing it touches that future use, so tcg-designer's doc should say
   whether matchmaking also moves to the average.

---

## 11. Open questions for Bryan

| # | Question | My recommendation |
|---|---|---|
| 1 | The keyword for carry-over foes (2.2) | **Enduring.** One strike needs no label. "Boss" stays a banner word. |
| 2 | Should lone set pieces (Cave-Lurker, Blight-Wretch, and the rest) be Enduring, or cut down to one strike? | **Enduring.** They are built around a rising clock and wearing the foe down. Naming the rule lets them keep that without being called bosses. |
| 3 | Tier names: Normal / Hard / Heroic, or three rungs of the shared ladder (Journeyman / Veteran / Champion)? | **The shared ladder words.** The Challenges doc keeps one vocabulary so a rank means the same everywhere. Your words work too; pick whichever reads better on the board. |
| 4 | Where do returns live? | **As Bulletin Board postings** with a story hook, at most 2 at a time, after one more quest line is finished. |
| 5 | Do Your Journey chapters get returns? | **Not yet.** Story chapters replay oddly, and the Journey already hints at the board after a loss. Revisit with delves. |
| 6 | A full-line return, or a short one (one fight plus the boss)? | **The full line** first. It needs no new content. A short return can come later. |
| 7 | Fix 1 (arrivals wait a turn) and Fix 2 (living strikers deal the damage) change how first clears feel. OK? | **Yes to both.** Without them one strike is either unanswerable or pointless. The do-nothing rule keeps today's clocks honest. |
| 8 | Should the Long Winter's Risen become one strike? | **Not now.** It is a live Challenge ladder. Revisit after returns ship. |
| 9 | Added strikers raise a fight's total damage (+1 each, cap +1 each). Is that inside "damage stays unchanged"? | **Yes.** No single hit grows; you can remove the extra by felling it. If not, count only adds time, and Hard becomes "longer" rather than "harder". |
| 10 | Card Power average, or expected ATK a turn, for the nudge? | **Leave it to tcg-designer.** The nudge reads it only through `deck_equiv_p`, so the measure can change without touching this spec. |
| 11 | Ship the nudge on or off? | **Built but off.** The tier already lets a strong lord pick a harder fight. Turn it on only if playtests show Heroic is trivial for top decks. |

---

## 12. Fun lens

| Choice | Serves | Costs |
|---|---|---|
| One strike as the default | **Challenge** (a clear threshold you can plan a turn around), Fellowship (the PvP rule stays sound and solo teaches it) | A little Sensation: fewer "chip" moments. The clean fell makes up for it. |
| Enduring as a keyword | **Fantasy** (a boss that remembers being hit), **Narrative** (the wound bar tells the fight's story), Challenge | None found |
| The wound bar on Enduring foes only | **Discovery** (readable at a glance), Sensation | None |
| First clears fixed and authored | **Narrative** (the "come back stronger" promise pays off), Challenge | None |
| The reachability rule and lint | **Challenge** (hard but never a wall; the Ravens become fair) | None. A penalty is not fun, and this removes one. |
| Arrivals wait a turn | **Discovery** (see it coming), Challenge | None |
| Living strikers deal the damage | **Challenge** (every fell is a visible win), **Narrative** (the loss reads "the pack was still on the wall") | None: it rides the existing batter |
| Replays with a progress floor | **Submission** (a ritual you return to), Challenge | Narrative, a little, offset by the return hook |
| A player-chosen tier | **Expression** (one of our thinnest dials: you pick your fight), Challenge | None |
| Count and abilities over bigger hits | **Challenge** (new decisions, not bigger numbers), Discovery (what joined this time) | Fight length, watched by the "+2 turns" cap |
| The deck nudge | Challenge for top decks | **Expression** if it feels like a punishment for building well. That is why it is half, capped, and off by default. |
| Delves | **Discovery** (our strongest dial), Submission, Fantasy (relics from the beast) | Narrative, if they become pure grind |

**Penalty check:** nothing new punishes the player. Harder tiers turn up harms the game already has: more of the
same beasts, existing powers (the Mender, Muster), existing clocks. The one-strike rule is already the game's
rule. This spec makes the quests keep it.
