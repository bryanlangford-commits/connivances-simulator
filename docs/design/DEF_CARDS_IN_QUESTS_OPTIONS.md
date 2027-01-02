# DEF Cards in Quests: Options and Recommendation

design-lead, 2027-01-02. Bryan's question: in missions where monsters never attack our permanents, should foes
choose between the objective and our permanents, or should +2 DEF cards (Retinue, Golem Defender...) stay out of the
Hiring Fair? Recommendation only. No code or card data changed.

## 1. What the code does today (Godot oracle)

- **DEF is a threshold, not health.** A Creeping Doom monster can disable a permanent only if its ATK is at or above
  the permanent's effective DEF (`portal_guardians.gd:337-391`, `game_state.gd:2980 effective_def`). A Wall it
  cannot beat blocks it (Bulwark). Rival raids in PvP and the vs-AI Duel spend ATK equal to DEF
  (`game_state.gd:1123-1145`). The Long Winter's Risen (ATK 3) also checks DEF (`four_horsemen.gd:350`).
- **No quest fight reads DEF.** Quest harassment calls `cave_base._disable_one`, which takes the first standing
  permanent in Kingdom order, whatever its DEF (`cave_base.gd:84-94`). The Castle's counter-fire and the Treant's
  roots also ignore DEF (`castle_siege.gd:287`, `treant_siege.gd:191`).
- **Harassment exists in 23 of 54 quest fights** (15 of the 23 hand-coded stages, 8 of the 31 Journey chapters),
  plus the Castle and the Summoner's Plight. The other 31 quest fights never touch a permanent.
- **Market:** every `cave_base` and `story_chapter` fight already drops Walls and the Trophy Room from the fair as
  dead cards (`cave_base.gd:37`). Nothing else is filtered, so the DEF recruits below all appear.

## 2. Inventory

| Card | DEF part | Rest of the card | Live in | Dead in |
|---|---|---|---|---|
| Fortifier `b6` (4) | Attach to a building: +2 DEF | +2 Influence, unlocks Buildings | CD, PvP, Long Winter finale | all 54 quests, Castle |
| Master Mason `b10` (4) | Remodel: +2 DEF, twice each | same | CD, PvP, Long Winter finale | all quests; **sold in the Castle fair, where it does nothing** |
| Meurtrière `b5` (3) | Attach to a Wall: +2 DEF | same | CD, PvP | all quests (no Walls sold there at all) |
| Retinue `c4` (3) | Attach to a creature: +2 DEF | +2 Influence, unlocks Conjurations | CD, PvP | all quests, Summoner's Plight |
| Golem Defender `j7` (7) | Other creatures +2 DEF | +2 Creature ATK (live everywhere) | aura: CD, PvP | aura dead in quests; **sold in Summoner's Plight and Giving Tree** |
| Walls / Portcullis / Fortress `bg3/6/7` | Bulwark, Wall Set, Fortress aura | Portcullis +2 Influence | CD, PvP; Castle as a decoy (it disables a Wall first) | all cave/Journey fights (already filtered) |
| Gargantuan trophy | Creatures +2 DEF | | CD | quests |
| Expediter `b4` | Drawback: building enters at -2 DEF | +2 Influence | CD, PvP (a real cost) | quests (the cost is free) |

The recruits are not blank in quests: they are "+2 Influence, unlocks X" with a dead rider. That is a worse
Contractor or Conjurer's Aid taking a slot in a 6-slot fair. Golem Defender keeps its 2 ATK, so it is weak, not dead.

## 3. Options

**A. Foes choose: the objective or your permanents (Bryan's idea, applied to all quest fights).** Each foe either
batters the objective or disables a permanent whose DEF is at or below its blow. Readable rule: "It hits your best
card it can break; if it can break none, it hits the objective." The catch: if the blow is *diverted* from the
objective, raising DEF sends more damage to the objective, so DEF cards become a trap. If the blow lands *on top of*
the objective damage, it is a new harm in 31 fights that had none, and it deepens the early-ATK gap (the bot shows
about 0 ATK before turn 6). Serves Challenge. Costs Challenge readability and breaks "ride existing harms".

**B. Grip: make existing harassment respect DEF.** Each harassing foe gets a **Grip** number on its card (like the
planned `blow`). When it harasses, it uses the Creeping Doom rule the player already knows:
1. Non-fliers must take a standing Wall first. A Wall whose DEF is above the Grip blocks the harassment (Bulwark).
2. Otherwise it takes your highest-VP permanent with effective DEF at or below its Grip. Ties go to the newest.
3. Nothing in reach: nothing is disabled, and the log says "The swarm can't get a grip on your works."

First-pass Grip: **3** for ordinary harassers, **4** for a boss's swipe, **6** for a boss's frenzy (so a frenzy can
break a lone Wall). These line up with printed DEF: +2 lifts a Catapult (3), Hwacha (2), Brood (2), Hound (3) or
Tiger (3) out of reach of Grip 3, and Golem Defender's aura does the same for a whole pack. Walls return to the fair
in harass fights only. No new harm: DEF can only make a harassment fizzle, never make it worse.
Serves Challenge (a readable plan: "build above the Grip"), Fantasy (the Builder fortifies, the Conjurer shields
its summons), Expression (a defensive deck becomes a real choice). Costs: a little difficulty in 23 fights.

**C. Filter the fair where nothing threatens permanents.** Add one antagonist hook, `threatens_permanents()`, and
in fights where it is false, drop Fortifier, Master Mason, Meurtrière and Retinue (10 copies) from the fair, the
same way Walls and the Trophy Room are already dropped. Golem Defender and Expediter stay (they still do their main
job). The briefing says "Nothing here strikes your permanents," so a lord can trim their own deck before the fight
(trimming is free). Serves Challenge (fewer dead buys), a small Expression gain (tailoring the deck to the fight).
Costs a little Discovery (the player is told instead of finding out). Cards already in the lord's deck still draw
dead; the briefing line is the answer to that.

**D. Retune the DEF cards so they always do something.** Example: Fortifier and Master Mason gain "or Repair 1"
(repair is the Builder's own job per `FACTION_IDENTITIES.md`). Serves Expression and keeps every card live
everywhere. Costs card-text simplicity, and these cards are tuned for Creeping Doom and PvP, so any buff there is a
balance change. tcg-designer's call, not mine.

**E. Hybrid (recommended): B + C, D held in reserve.**

## 4. Recommendation

Do **B + C**, and do not do A.

- **B** turns the harm that already exists in 23 fights into a decision DEF cards can answer. That is the exact
  "give meaning to +2 DEF" Bryan asked for, without a new penalty.
- **C** removes the DEF recruits from the 31 fights where no harm exists, so they stop eating fair slots.
- **Tutorial fairs, small fixes:** drop Master Mason from the Castle fair (the lesson there is repair, and the
  counter-fire ignores DEF). Leave the Summoner's Plight alone for now: Golem Defender is sold there for its ATK,
  and the Treant could get a Grip later, but that tutorial is bot-verified and should not move until Bryan plays it.
- **Why not A:** diverted blows make DEF a trap; stacked blows invent a harm and widen the early-ATK gap. B gets
  Bryan's intent (foes that care about your board) in the fights that already have harassment.
- **D** only if playtest shows the DEF recruits still feel bad in the harass fights after B.

**Fun kinds.** Served: Challenge (a readable Grip to plan around), Fantasy (the fortified village), Expression
(defense is a real deck identity, and the deck is tailored per fight). Slight cost: Discovery (the briefing tells
you). Fellowship: a small gain, because a lord's defensive cards now do the same job in quests as in Play with
Friends, so a deck travels between modes. Narrative: unchanged.

**Risk to PvP and Creeping Doom: none from B or C.** Both touch only quest antagonists (`cave_base._disable_one`,
`story_chapter` harass config, quest `market_filter`s). `effective_def`, `portal_guardians`, rival raids, card data
and Card Power are unchanged. Only D would move PvP/CD balance. Engineering scope looks small from reading the code,
but engineering must confirm.

## 5. Edge cases

- A disabled Golem Defender or Fortress gives no aura (already true in `effective_def`), so losing one can bring
  others into reach. The log should name it.
- The defended objective is never a harassment target (already true).
- Fliers pass over Walls (the printed Bulwark rule). A foe needs a `fly` flag; the default is ground.
- Journeyman/Veteran/Champion tiers do not change Grip (the damage-invariance rule, spec section 11).

## 6. Tests (for qa-lead)

1. Grip 3 harasser, Catapult (3) and Catapult + Fortifier (5): only the bare Catapult is disabled.
2. A standing Wall (6) vs Grip 4: nothing disabled. Vs Grip 6: the Wall is disabled, nothing else.
3. All permanents above Grip: no disable, the "can't get a grip" line appears, the batter is unchanged.
4. Brood (2) with an active Golem Defender vs Grip 3: safe. Disable the Golem: the Brood is in reach next harass.
5. In a fight with `threatens_permanents() == false`, 100 fair rolls never show b5, b6, b10 or c4. The Castle fair
   never shows b10.
6. Creeping Doom, PvP raids and the Long Winter finale: targets and DEF thresholds are identical before and after.

## 7. Handoffs

- **pve-pressure-designer:** a Grip per harassing foe (first pass above), and the `fly` tags.
- **tcg-designer:** confirm the filter list, and own option D if it is needed.
- **economy-designer:** the Aviary prices of the DEF recruits may be high for what they do in the quests-only
  part of the game.
