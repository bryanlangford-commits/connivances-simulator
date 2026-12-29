# The Cave of the Owlbear. Mission Pack (Exploring West)

**Status:** Design spec, first real content area after onboarding. Owned by
`pve-pressure-designer` (threat / escalation / boss / chest-forge). This is Phase 5
content on the Phase 4 campaign framework (`PHASE4_CAMPAIGN_FRAMEWORK_SCOPE.md`,
`META_PROGRESSION_AND_CAMPAIGNS.md` section D). Card-rarity-inside-chest is a
`tcg-designer` handoff; deep canon is a `lore-keeper` handoff. Both flagged inline.

**Hard rules honored:** no em dashes; canonical spelling Theipeann; single-player
first; every threat named with its counterplay and price.

**Engine grounding (verified, Godot `onboarding` branch):** this pack is built on the
reachable siege/clock chassis proven by `castle_siege.gd`, `treant_siege.gd`, and
`four_horsemen.gd`, NOT on the corked creeping-doom monster queue (see
`V11_MONSTER_PRESSURE_BASELINE.md`). Those three antagonists already give us, live:
a defended object with an integrity loss clock (treant Town 28), layered HP broken in
order (castle Wall -> Golem -> Keep), an escalating batter schedule, disable-a-permanent
harassment that persists until repaired, typed weaknesses, and a two-phase boss with a
short finale clock (Long Winter: Death falls, all four rise as The Risen). Everything in
stages 1, 2, 4 and the boss is assembled from that existing vocabulary.

---

## 1. Cave name + lore hook (light; lore-keeper refines, Bryan owns canon)

**Area title: The Cave of the Owlbear.** (Keeps the id `cave_of_the_owlbear` the
framework already scaffolds.) **Local name of the cave: the Weeping Hollow.**

Veil-magic from the Seeping Portal does not stay put. It runs west, slow as
groundwater, down the dirt roads and into the old wood, and where it pools it warps
what it touches. Beasts along the western farms have turned: heavier, hungrier, wrong
in the eye. The worst of them has denned in a cliffside cave the locals call the Weeping
Hollow, for the dark water that always drips from its roof. An owlbear, a beast already
caught half between two natures, drank deep of the seepage and became something that
raids waystations and drags off farmers in daylight. Put it down, and learn that the
seepage is only beginning to spread.

> **lore-keeper handoff:** the Portal/veil-magic seepage tie, the owlbear's canon
> status, and the western-wood geography are canon-level. Drafted here as a hook only.

---

## 2. The staged pack (4 stages + a boss)

Difficulty is quoted as a **Pressure Index** relative to a player who just finished
"Welcome to Theipeann" on a near-starter deck (10 cards: `STARTER = kn x2, da x5, rf,
fh, ai`, lightly grown by a few shop buys). Onboarding's closing fights anchor the
scale: the Treant (24 HP behind a Town integrity-28 clock that kills around turn 10 if
ignored) and the Castle (29 layered HP, no hard loss) both sit at Pressure ~1.0. All HP
/ clock / schedule numbers below are **first-pass, tune in playtest.**

### Stage 1. The Waystation (Bryan's P1, the entrance fight). Pressure ~1.1

You hold a waystation at the cave mouth while a warped pack comes off the dirt road.

- **Threat:** two warped beasts, a Dire Boar (10 HP) and a Fen-Wolf (8 HP), struck in
  either order (both active at once, no gate). A gentle batter on the **Waystation**
  (a defended permanent, integrity 16), escalating 1,1,2,2 capped at 2 per turn.
- **Win:** both beasts felled.
- **Loss:** Waystation integrity hits 0. The clock is real but generous (unspent, it
  expires around turn 11; a near-starter deck should win by turn 6 to 7).
- **Counterplay / price:** attack the beasts with any ATK; the only "cost" is that you
  cannot also be spending every resource on board-building, so it teaches that a run has
  a tempo. No harassment yet. This is the confidence beat.
- **Feel:** just above onboarding. A player who panics and only builds still has slack.

### Stage 2. Into the Dark (Bryan's P2, once inside). Pressure ~1.4

Past the mouth the light fails and the Gloom rises. This beat introduces the
repair-under-pressure lesson from the Castle, now with a real loss clock behind it.

- **Threat:** one **Lantern** (a defended permanent, integrity 14) is your light. A
  **Gloom** clock rises +1 each turn; at each threshold (4 / 8 / 12) it bites the Lantern
  for an escalating 1 / 2 / 3 per turn. Every other turn the dark **gropes** and disables
  one standing permanent (persists until you repair it with a repair recruit, exactly the
  Castle lesson). A Cave-Lurker (18 HP) blocks the passage.
- **Win:** fell the Cave-Lurker (reaching the next chamber).
- **Loss:** Lantern integrity hits 0 (the dark takes you). Hard clock ~ turn 10 to 11 if
  you never damage the Lurker and never shore up tempo.
- **Counterplay / price:** kill the Lurker fast to end the clock early; OR buy/play repair
  and a morale engine to outlast the Gloom. The price is a split focus: every turn spent
  repairing the Lantern is a turn not spent on the Lurker. That squeeze is the stage.
- **Telegraph:** the Gloom thresholds are printed on the objective line ("Gloom 6/12")
  so the player sees the bite coming two turns out.

### Stage 3. The Fork (Bryan's P3, the decision tree). Pressure ~1.7

The passage splits. This is the one beat that is not naturally combat; see the
feasibility table (section 7) for how it is realized. The **buildable** version is a
**fork-before-combat**: a short choice screen picks which encounter you fight, and the
choice sets a `path` flag that carries into the boss.

Two tunnels, pick one:

- **The Flooded Gallery (the cautious path).** Slower, safer. A steady drip raises
  **Rising Water** (a soft clock), and a lone Bog-Thing (22 HP) wades toward you. Lower
  harassment, longer clock. Pressure ~1.5. Choosing this arrives at the boss with your
  camp intact (boss defended-object starts full).
- **The Bone Stair (the bold path).** Fast and mean. Two beasts in quick succession, a
  Cliff-Stalker (12 HP) then a Marrow-Hound (14 HP), heavy groping (disable every turn),
  short clock. Pressure ~1.9. Choosing this scouts the owlbear's lair: you arrive at the
  boss knowing its weakness (the boss reveals its typed weakness from turn 1) and deal a
  one-time opening wound to it.

- **Win:** clear the chosen tunnel's encounter.
- **Loss:** the chosen tunnel's clock maxes (Flooded Gallery: Rising Water drowns the
  passage ~ turn 12; Bone Stair: a defended Rope-Bridge integrity 10 collapses ~ turn 8).
- **Counterplay / price:** the choice itself is the counterplay. The bold path is harder
  but forges a better run into the boss; the cautious path is survivable but gives the
  boss no gift. Neither is a trap option. **The price of safety is a tougher boss open;
  the price of boldness is a tougher stage.** That is the decision Bryan wants to feel.

### Stage 4. The Snare (Bryan's P4, the trap puzzle). Pressure ~2.0

The owlbear's den is ringed by an old deadfall, half-sprung and groaning. This beat is a
puzzle realized on the combat surface: a mechanism you **disarm in order with the right
attack type** before it fires. It leans directly on the new one-symbol typed-attack
scheme (`ATTACK_TYPES_SPEC.md`): one strike symbol, the type is a word, effectiveness is
resolved at the target.

- **Threat:** a **Deadfall** with three triggers that must be neutralized **in order**:
  1. the **Rope** (needs Siege / the heavy type; morale and creature do little),
  2. the **Counterweight** (needs Morale),
  3. the **Trigger-Stone** (needs Creature).
  Each trigger holds carry-over HP (chip over turns, Castle-style). A **Winding** clock
  ticks +1 each turn; at Winding 6 the Deadfall **fires** on your camp (a defended
  permanent, integrity 12) for a heavy 6, then re-winds. Hitting a trigger with the wrong
  type still chips it but at a quarter rate, so a mismatch is a wasted turn, not a wall.
- **Win:** all three triggers neutralized in order (the trap is disarmed, the den opens).
- **Loss:** camp integrity hits 0 (the deadfall buries your supply line).
- **Counterplay / price:** the puzzle is "bring the right three attack types in the right
  order before the Winding fires twice." The price is deck-shape: a mono-type deck can
  brute the triggers at the quarter rate but will usually eat a fire doing it, so the
  stage rewards a player who diversified attack types across the cave. Telegraph: the
  Winding count and the live "needs Siege/Morale/Creature" read are printed, so the
  solution is legible, never guesswork.

> This is the hardest pre-boss beat on purpose: it is the gate check that the player can
> field more than one attack type, which the boss then demands.

### Boss. The Owlbear (Bryan's P5). Pressure ~2.5, with an enrage spike

A boss, not a bigger stage, because it is **two phases** on the Long Winter template
(Death falls, The Risen rise): dropping it to 0 does not win. See section 4.

---

## 3. Escalation curve across the pack

The pack is tuned to feel like a descent: slack at the mouth, a squeeze in the dark, a
real choice at the fork, a thinking wall at the snare, then a boss that spikes twice.

| Stage | Pressure | New threat introduced | Loss clock | What it teaches |
|---|---|---|---|---|
| 1 Waystation | ~1.1 | defended object + gentle batter | generous (~t11) | a run has tempo; combat is safe to learn |
| 2 Into the Dark | ~1.4 | rising clock + persistent disable | hard (~t10) | repair under pressure; end the clock by killing fast |
| 3 The Fork | 1.5 / 1.9 | branch; risk-for-reward choice | path-dependent | a real decision with a priced consequence |
| 4 The Snare | ~2.0 | ordered typed disarm + fire clock | hard (~t8 to the first fire, camp dies on the 2nd) | field more than one attack type |
| Boss Owlbear | ~2.5 + spike | two-phase enrage finale | finale clock (~4) | everything above, at once, then a sprint |

The curve rises monotonically except that the Fork lets the player **self-select** the
stage-3 difficulty, which is the point: the pack bends, it does not only climb. The gap
from 2.0 (Snare) to 2.5 (Boss) is deliberately the largest single step, so the boss reads
as an event.

Anti-death-spiral: every stage is a fresh `new_game` with the player's own deck at full
(board-driven launch, `PHASE4_CAMPAIGN_FRAMEWORK_SCOPE.md` 4.4), so a bad stage never
bleeds into the next. Losing a stage costs a retry, not the run. Losing is earned by a
clock the player watched rise, never by a surprise.

---

## 4. The boss: The Owlbear

**Why it is a boss and not a harder stage:** it is the only encounter in the pack that
**transforms**. It uses the Long Winter finale structure that already ships.

**Phase 1, the Stalking Owlbear (HP ~26).**
- **Threat:** each turn it **swipes** a standing permanent (disable, persists until
  repaired) and batters your **Camp** (defended permanent, integrity carried from stage 3:
  full ~18 if you took the Flooded Gallery, ~18 but pre-wounded to ~12 if the Bone Stair
  cost you, designer-tune) on an escalating 1,2,3 capped 3.
- **Weakness:** it has one typed weakness (first-pass: Creature, the hunter's-beast
  answer). If you took the **Bone Stair** at the Fork, the weakness is revealed from turn 1
  and the boss enters already wounded (a one-time opening hit). If you took the **Flooded
  Gallery**, the weakness is hidden until you first strike it and there is no opening wound.
- **Phase change:** reduced to 0 HP, it does NOT die. It **enrages.**

**Phase 2, the Enraged Owlbear (the finale, ~4-turn clock).**
- The Owlbear rises bloodied and berserk. **Any ATK wounds it now** (the typed gate
  drops, matching The Risen). It has a small HP bar (~10) but its swipe escalates hard
  each finale turn (disable up to two permanents, Camp batter ramps), and a **Frenzy
  clock** counts down from ~4. This is the sprint.
- **Win:** finish the Owlbear in phase 2 before the Frenzy clock expires.
- **Loss:** Camp integrity hits 0 at any point, OR the Frenzy clock reaches 0 (it breaks
  past you into the farms).

**Counterplay / price across the fight:** phase 1 rewards patience and typed focus;
phase 2 punishes it, forcing you to dump everything. The price of a slow, safe phase 1 is
a thinner Camp and fewer resources banked for the Frenzy sprint. The boss is survivable
but costly: you will usually finish phase 2 with your board in tatters, which is exactly
the state that then forges the chest (section 5).

**Edge cases (reachability first):**
- Player enters the boss with zero permanents: nothing to swipe, so phase 1 is pure race.
  Still legal; the Camp is a seeded defended object, not a player permanent, so the loss
  clock still exists and the boss is still beatable and losable.
- Player has no Creature-type ATK and took the Flooded Gallery: phase 1 weakness never
  reveals its bonus, but any ATK still chips the Owlbear at base rate, so it is slower,
  never a wall. (It never becomes unkillable; that would be the corked-queue mistake.)
- Camp destroyed on the same turn the Owlbear would die: resolve the player's attack
  first, so a lethal blow wins even as the Camp falls (reward the kill).

---

## 5. The chest hook: forging the Owlbear's War Chest

A boss clear forges a **War Chest** per `WAR_CHESTS_SPEC.md`: performance forges the
**Grade** (a guaranteed floor), then a short upward-only Omen Cast opens it. I own the
**forge / Seal% side**; card-rarity tables inside the chest are a `tcg-designer` handoff
(WAR_CHESTS section 11). This is a **Tier B War Chest** (module/area capstone), per that
spec's award cadence.

**Chest type:** War Chest (Tier B): 2 to 3 slots, Common to Rare range, 2 free Omen
Casts, Silver+ guarantees one Rare-eligible slot.

**"Beat it plainly / cleanly" -> Seal%.** Bryan's "plainly / cleanly" maps to a small
set of forge inputs measured during the **boss fight only** (the chest is the boss's, so
earlier stages do not dilute it). All upward, none can drop the floor:

| Forge input (boss fight) | What it reads | Seal% contribution (first-pass) |
|---|---|---|
| **Par turns** | finished the boss at or under par (par ~10 total boss turns) | +15% flat (the WAR_CHESTS par bonus, tuned up for a capstone) |
| **Camp standing** | Camp integrity remaining at the kill, as a fraction of its start | up to +35% (full Camp = clean; a gutted Camp = little) |
| **Clean enrage** | finished phase 2 within its first 2 Frenzy turns (a decisive kill) | +25% |
| **Composure** | you ended the fight with no permanent left disabled (you repaired through) | +10% |
| **Bold-path bonus** | you took the Bone Stair at the Fork (you earned the fight the hard way) | x1.15 multiplier on the above, before banding |

Sum, cap at 100, then band by `WAR_CHESTS_SPEC.md` 4.2 (Tin / Iron / Bronze / Silver /
Gold). Worked read: a scrappy clear (over par, Camp at ~25%, slow enrage, something left
disabled) lands around Seal ~15 to 25% = **Tin/Iron**, floor-only but never empty. A
typical clean-ish clear (par, Camp ~60%, decisive enrage) lands ~50 to 70% = **Bronze to
Silver**. A flawless bold-path clear (par, Camp near-full, 1-turn enrage, nothing
disabled, x1.15) pushes into **Gold.** So "plainly" = you win and get a real but modest
chest; "cleanly" = Camp intact and a fast decisive finish = Gold-track.

**Guaranteed floor (the no-fail line):** a clear at Seal 0% (scraped it, Camp at a sliver,
everything disabled) still forges a **Tin War Chest** with a non-empty floor and one free
Omen Cast. **A boss clear is never empty.** This is the hard floor from WAR_CHESTS 4.2,
applied here so a win always advances the deck.

**Overflow -> Fortune:** performance past what the Grade needed converts to Fortune (the
banked luck currency), per WAR_CHESTS section 3.1, so a player who crushes the boss banks
luck for a later area's chest rather than wasting the surplus.

> **tcg-designer handoff:** which cards sit in the Owlbear chest's rarity band, the pull
> odds, the per-slot floor-to-ceiling contents, and the Fortune earn/spend numbers. I set
> the Seal% rubric and the Grade mapping; I do not set the card pool.

---

## 6. Economy fit (Standing)

Keyed to Bryan's slow pace (roughly one card per run; Common 8 / Uncommon 16 / Rare 32 /
Signature 60; the Welcome grant is 16). First-pass, tune in playtest with `tcg-designer`.

| Field | Value | Reasoning |
|---|---|---|
| `unlock_cost` | **0 (free)** | **Soft-lock prevention. This is the FIRST exploration area; it must be free to open so a new player who spent all 16 Welcome Standing at the shop is never dead-ended.** See the flag below. |
| `stage_reward` | **{standing: 2}** per stage (stages 1 to 4) | 8 Standing across the four stages, paid per first-clear, so a player who explores keeps moving even with an empty purse. |
| `clear_reward` | **{standing: 10, chest: war_chest}** | Boss clear pays 10 Standing and forges the War Chest (section 5). |
| **Full-clear total** | **18 Standing + 1 War Chest** | Slightly above the Welcome 16, as the first real area should pay a touch more than the free tutorial. 18 buys one Uncommon (16) with change, or two Commons, and the chest drips ~1 card. That meaningfully grows a deck without trivializing it (Rare 32 / Signature 60 stay far off). |

**Soft-lock flags (critical constraint):**
- **This area being free to open is the guarantee.** Because it costs 0 and pays Standing
  per stage, a player can always earn their way forward regardless of how they spent their
  Welcome Standing. There is no reachable dead-end at this area.
- **Override the framework placeholder.** `PHASE4_CAMPAIGN_FRAMEWORK_SCOPE.md` 3.1 shows
  `unlock_cost: 6` in its example record. **That value must be 0 for the live Cave of the
  Owlbear**, or the soft-lock constraint is violated. Flagging the discrepancy rather than
  silently assuming the example was intent.
- **Replay earn rate is a `tcg-designer` call (Phase 4 Q4).** My only requirement: whatever
  replays pay, the *first-clear* stage + clear rewards above must be enough that a
  non-hoarding player leaves the Cave able to afford at least one shop card. If replays pay
  reduced Standing (anti-farm), that is fine; the first-clear numbers carry the no-dead-end
  guarantee.
- **The first LATER area (north/east) is where soft-lock risk actually lives**, if its
  `unlock_cost` ever exceeds what a cleared Cave can bank (18 + chest). Out of scope here,
  but flagged for whoever specs area #2: keep area #2's unlock_cost at or below ~12 so a
  single Cave clear always opens it.

---

## 7. Feasibility table (the 6 beats)

Labels: **(a)** buildable now with existing systems · **(b)** buildable now with a small
twist · **(c)** needs a new system (design-lead / engineering handoff).

| Beat | Build label | How it is realized / what is new |
|---|---|---|
| **P1 Entrance fight** | **(a)** | Combat stage on the treant/castle chassis: two beasts + a defended Waystation with an integrity clock. Pure reuse. |
| **P2 Inside the cave** | **(a)**, light twist | Same chassis; the only new idea is a **rising Gloom clock** that bites a defended Lantern at thresholds. Mechanically this is the treant integrity clock plus the castle disable; no new system. Presentation of "rising gloom" is a reskin. |
| **P3 Decision tree** | **(b)** buildable; **(c)** for the full tree | **Buildable (b):** a **fork-before-combat** = a small 2-option choice overlay shown at stage start that (i) selects which encounter variant `new_game` runs and (ii) writes a `path` flag read by the boss. New seam: a lightweight choice screen + one persisted flag. Modest, not a narrative engine. **Stretch (c):** a true multi-node branching decision tree with narrative state (several choices, remembered consequences, text outcomes) is a new system; flagged as a design-lead/engineering build if Bryan wants more than a single fork. |
| **P4 Trap puzzle** | **(b)** | Realized on the layered-target chassis (castle Wall->Golem->Keep order) + Long Winter typed weaknesses + a fire clock. New rule: **wrong-type hits chip at a quarter rate** (a small `attack()` twist) and the disarm must proceed **in order**. No free-form puzzle engine. **Stretch (c):** a non-combat lever/room puzzle (no ATK at all) would be a new interaction system; not recommended for this pack. |
| **P5 Boss fight** | **(a)** | Two-phase enrage boss on the Long Winter finale template (Death falls -> The Risen rise, short clock). Fully existing vocabulary. |
| **P6 Chest tumbler** | **(c)**, already specced | The War Chest forge + Omen Cast open is `WAR_CHESTS_SPEC.md` Phase 6 (a new reward-ceremony UI surface, engineering-sized). **The forge inputs / Seal% rubric (section 5) are design-ready now.** Interim per `PHASE4_CAMPAIGN_FRAMEWORK_SCOPE.md` 4.6: a boss clear pays the flat 10 Standing and logs a chest owed until Phase 6 ships. So the pack is shippable and satisfying before the ceremony exists. |

**New-system asks to call out (design-lead / engineering):**
1. **Pre-stage choice overlay + a persisted `path` flag** (for P3). Smallest new seam in
   the pack. Needed before stage 3 and the boss can read the fork.
2. **Wrong-type-chips-at-quarter-rate + strict disarm order** in `attack()` (for P4). A
   small extension of the existing typed-attack and layered-target logic.
3. **War Chest forge + open ceremony** (for P6), already specced in `WAR_CHESTS_SPEC.md`
   Phase 6; engineering sizes the UI surface. Interim flat-Standing path already defined.
4. (Optional) a **rising-clock-reduces-defended-object** presentation helper if we want the
   Gloom (P2) and Rising Water (P3) to read visually rather than as a bare counter.

---

## 8. New art asks (batch list for Bryan)

Grouped so Bryan can batch tomorrow. He named: a cave, dirt roads, a magic forest to the
north, and sheer-face cliffs to the north-east. Mapped to where each lands:

**Area / board (for the bulletin board now, the map in Phase 7):**
- An **Exploring West** establishing piece: the dirt road leaving Theipeann west, a
  cliffside **cave mouth** (the Weeping Hollow) in sheer north-east cliffs, the **magic
  forest** off to the north. One illustration can carry the cave + road + cliffs + forest
  as the area art.

**Stage 1, The Waystation:**
- A **Waystation** card (signpost / cart / lean-to by the dirt road under the cliffs) as
  the defended object.
- Two warped-beast cards: a **Dire Boar** and a **Fen-Wolf**.

**Stage 2, Into the Dark:**
- A **Lantern** card (the defended light) and a dim **cave-interior** backdrop (the Gloom).
- A **Cave-Lurker** beast card.

**Stage 3, The Fork:**
- A **forked-tunnel** illustration for the choice screen (two mouths, one wet, one bony).
- **Flooded Gallery** path: a **Bog-Thing** card (water-logged beast); a flooded-gallery
  backdrop. This path can face toward the **magic forest to the north** if Bryan wants the
  cautious route to daylight.
- **Bone Stair** path: a **Cliff-Stalker** and a **Marrow-Hound** card; a bone-strewn stair
  backdrop against the cliffs.

**Stage 4, The Snare:**
- A **Deadfall** trap illustration, ideally readable as three parts: **Rope**,
  **Counterweight**, **Trigger-Stone** (or three small cards, one per trigger).
- A **Camp** / supply-cache card as the defended object (carries into the boss).

**Boss, The Owlbear:**
- The **Owlbear** in two states if possible: **Stalking** (phase 1) and **Enraged /
  bloodied** (phase 2). Two arts make the transform land; one plus a tint is the fallback.
- The deepest-cave **lair** backdrop.

**Chest:**
- The **War Chest** art already exists as an ask in `WAR_CHESTS_SPEC.md` (lacquered,
  iron-banded yoroi-bitsu with an auspice seal disc). Not a new ask. A cave-specific **seal
  cosmetic** would be a nice-to-have, not required.

---

## 9. Open questions for Bryan

1. **Fork depth:** is one fork at stage 3 (the (b) build) enough, or do you want a real
   multi-node decision tree (the (c) new system)? I recommend the single fork for this
   pack and saving a full tree for a later area.
2. **Trap as combat vs true puzzle:** the Snare (P4) is realized as a typed-ordered combat
   disarm (b). Are you happy with that, or do you want a non-combat lever puzzle (c, a new
   interaction system I would not build into the first area)?
3. **unlock_cost = 0:** confirm the Cave opens free (my recommendation, for soft-lock
   safety), overriding the `6` placeholder in the framework doc.
4. **Standing numbers:** 2 per stage + 10 on clear (18 + chest total). Comfortable with the
   first real area paying a touch above the Welcome 16?
5. **Camp carry-over from the Fork:** should the Bone Stair genuinely pre-wound the boss
   Camp (bold path costs you going in), or only grant the upside (known weakness + opening
   wound)? First-pass gives it both the upside and a small cost; easy to make upside-only.
</content>
</invoke>
