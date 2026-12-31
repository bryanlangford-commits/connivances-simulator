# Challenges and Achievements

First pass for playtest, written 2026-12-31 from Bryan's request (quoted in section 0). Every number marked
[TUNE] is a starting guess. Owner: design-lead. Economy numbers want a pass from economy-designer; tier flavor
lines want a pass from lore-keeper.

## 0. What Bryan asked for

> "I would like to create challenges and achievements - for now, this would be a rename of the game modes as
> challenge modes, however, the challenges need to be tiered within the game modes... For example the creeping
> doom (which should not be altered for the main stage quest line) within the challenges mode would have options
> like 'starter cards only' or 'your deck' as options with difficulty and number of monsters. Each of these would
> have variant rewards in standing or achievements. Also the hardest modes might give trophies for the hunters
> lodge or trophy rooms."

The kinds of fun he is after: **Challenge** (tiers, harder settings), **Submission** (a ladder you climb and come
back to), **Expression** (Starter vs Your Deck, trophies you choose to hang). Trophies add **Fantasy** (the hunter's
wall). Achievements add **Discovery** if some of them are found rather than read.

## 1. The one hard rule

**The Your Journey Creeping Doom does not change.** A quest-board launch carries `campaign_area`, and
`GameState._take_challenge_meta()` (already in the build) throws the challenge away whenever `campaign_area` is
set. Every knob in this doc is read through `gs.challenge_opt(key, default)`, and every default is today's
number. So with no challenge, every mode plays exactly as it does now. QA test C1 checks this.

## 2. Naming and where it lives

- The Campaign page's right column header **"GAME MODES" becomes "CHALLENGES"** (both layouts in
  `main_menu.gd`: the wrapped campaign layout and the flag-off single column).
- Under it, three rows: **Creeping Doom** (The Seeping Portal), **The Long Winter** (Riders of the Frozen Gate),
  **Conjurer Duel** (Mirror match vs the AI). Each row's sub-line shows progress, e.g. "Veteran cleared. Champion
  is open."
- **Play with Friends moves under its own header, "WITH FRIENDS"**, below the challenges. It is not a
  challenge: no tiers, no challenge rewards. Its half-VP Standing rule (12-29 ruling) stays as built.
- A quiet **"Achievements"** text button sits at the bottom of the right column (section 6).
- No active lord: clicking a challenge says "Choose a lord to take on a challenge." and opens Profiles (same
  pattern as `_begin_welcome`). Rewards need a profile to land on.

## 3. The tier ladders

One shared rank ladder so the words mean the same thing everywhere: **Apprentice, Journeyman, Veteran, Champion,
Legend.** Creeping Doom, the flagship, uses all five. The Long Winter and Conjurer Duel use four (no Champion).

**Unlocking:** Apprentice is open from the start. Each tier opens when you clear the tier just below it in the
same mode. Clearing means winning (section 3.4). A locked tier shows "Clear Journeyman to open."

**Lodge trophies:** only the **Legend** tier of each mode grants one (three in all). Hardest modes, per Bryan.

### 3.1 Creeping Doom (The Seeping Portal)

Today's standalone Creeping Doom is exactly **Journeyman**. Nothing a player has now is lost.

| Tier | Deck | Guardians (Ghoul included) | Monster powers | Seals | Fifth Protector | First clear | Repeat |
|---|---|---|---|---|---|---|---|
| Apprentice | Your Deck | 3 (Ghoul + 2) | off | Ghoul's shown | none | 5 | 1 |
| Journeyman | Your Deck | 4 (Ghoul + 3, today) | off | Ghoul's shown | wakes after 3 turns (today) | 8 | 3 |
| Veteran | **Starter only** | 4 | on (solo set, 3.1.1) | Ghoul's shown | wakes after 3 | 12 | 5 |
| Champion | Your Deck | 5 (Ghoul + 4) | on | **all hidden** | wakes after 2 | 16 | 6 |
| Legend | **Starter only** | 5 | on | all hidden | wakes after 2 | 24 + trophy | 8 |

All Standing values [TUNE]. Champion and Legend are the same threat: one with the deck you built, one with bare
starter cards. That is Bryan's "starter cards only / your deck" split, made into the two crowns of the ladder.

**Knobs (all existing or one line each):**

| Key in `challenge` | Default (today) | Where it is read |
|---|---|---|
| `deck` ("yours" / "starter") | "yours" | `portal_guardians.uses_profile_deck()` returns `deck != "starter"` |
| `guardians` (total, Ghoul included) | 4 | `setup()`: single-player `guard_count = guardians - 1` (pool of 10 holds 4 + 1 reserve easily) |
| `powers` (bool) | false | `setup()`: `rolled = Abilities.roll(...)` in single-player too, filtered to the solo set |
| `seals_hidden` (bool) | false | `setup()`: the Ghoul's `seal_visible` starts false |
| `fifth` (bool) | true | `setup()`: when false, `gs.reinforcement = {}` |
| `fifth_wakes` (turns) | 3 (`FIFTH_SEAL_TURNS`) | `_seal_met("late3")` |

#### 3.1.1 Monster powers in single-player: a technical flag

Powers are rolled only when `player_count() > 1` today. From my read of the code, the **passive** powers already
fire in single-player once `rolled` is set, because their hooks in `game_state.gd` are not gated on player count:

- Fire in solo: Shadow Veil (Stalker), Festering Wounds and Swamp Fog (Dank Beast), Hoard Tax (Dragon), Poisoned
  Wells (Noxious Beast), and all six boons (Nightmare, Fiend).
- Do not fire in solo (they live in the shared turn's `_strike`, `_wildfire`, `_passes_walls`, `monster_atk` and
  `_force_auspice`): everything the Minotaur and Gargantuan can roll, Unseen Blade, Ambush, Rotting Hide, Wildfire,
  Take Wing, Breath of Famine, Contagion.

**Tonight's version (the "solo set"):** roll only from options that fire in solo. The Minotaur and Gargantuan
get no power. Three small pieces of work: a filtered roll, an `_announce_ability(id)` call on single-player
unseal (today only the shared turn announces), and `_card_for_display` must list only the solo options in "Wakes
with one of:" or the card tells a lie. **Engineering must confirm** the passive hooks behave in solo; I am not
qualified to promise it.

Side effect worth knowing: with `ROLL_LIMITS` (drain 2, lock 1) over the solo set, the Dragon, Noxious Beast,
Stalker and Dank Beast end up with the same power every game; only the two boon monsters vary. That costs some
Discovery. **Later pass:** wire the strike-time powers into the solo monster turn so all three options can roll.
That is a rules change to the single-player turn and needs pve-pressure-designer.

### 3.2 The Long Winter (Riders of the Frozen Gate)

Today's Long Winter is exactly **Journeyman** (starter deck, today's clock).

| Tier | Deck | Winter deepens every | Rider HP | War grows per turn | Risen HP | Finale clock | Risen disable cap | First clear | Repeat |
|---|---|---|---|---|---|---|---|---|---|
| Apprentice | Your Deck | 5 rider-turns | printed | +2 | 6 | 6 | 2 | 5 | 1 |
| Journeyman | Starter (today) | 4 (today) | printed (8/10/9/15) | +2 (today) | 6 | 5 | 2 | 10 | 6 |
| Veteran | Your Deck | 4 | printed +2 each | +3 | 7 | 5 | 2 | 12 | 7 |
| Legend | **Starter only** | 3 | printed +2 each | +3 | 7 | 4 | 3 | 20 + trophy | 8 |

All [TUNE]. The 8% spoils roll (+15 Standing) stays on Journeyman and up, as today. It is a nice surprise
(Sensation, Discovery) and its expected value is small (+1.2 a win).

**Note for Bryan:** Journeyman's repeat is **6, down from today's 10** per win. Reason in section 8: at 10 the
Long Winter out-earns a campaign fight per hour. The first clear pays 10, so no one feels the cut on day one.

**Knobs:** `deck` (`four_horsemen` gains `uses_profile_deck()` returning `deck == "yours"`; default "starter"),
`deepen_every` (`DEEPEN_EVERY`), `rider_hp_bonus` (added to hp and max_hp in `setup()`), `war_growth` (the `+2` in
`take_turn`), `risen_hp` (`FIN_HP`), `finale_clock` (`FIN_CLOCK`), `risen_cap` (`FIN_DISABLE_CAP`). Each is a
constant swapped for `gs.challenge_opt(key, CONST)`.

### 3.3 Conjurer Duel (mirror match vs the AI)

The Duel runs on the creeping_doom antagonist as a match, so **the challenge dict needs a `mode` of
"creeping_doom" and its own `id` of "duel"**. `new_match()` does not read the challenge meta yet; it needs the same
`challenge = _take_challenge_meta()` line `new_game()` has.

In the Duel, "Your Deck" means **every** seat runs your deck (it is a mirror), so the deck rule is a flavor of
fight, not a difficulty knob. Legend is "beat three copies of yourself."

| Tier | Rivals | Rival skill | Deck (all seats) | Guardians | First clear | Repeat |
|---|---|---|---|---|---|---|
| Apprentice | 1 | Easy | Your Deck | players + 1 (today) | 4 | 1 |
| Journeyman | 2 | Normal | Your Deck | players + 1 | 6 | 3 |
| Veteran | 2 | Hard | **Starter** | players + 1 | 10 | 5 |
| Legend | 3 | Hard | Your Deck | players + 1 | 16 + trophy | 7 |

All [TUNE]. Monster powers are already on in every match. Knobs are the existing `new_match(mode, difficulty,
ai_count, use_personal)` arguments, set from the tier.

**Custom table:** the old free setup overlay stays, reached by a "Custom table" button under the Duel's tier
list, labelled "No rewards. Set the table however you like." That keeps the free choice (Expression) without a
farm.

**The Duel's half-VP payout (flag for Bryan):** `table.gd _pay_match_standing()` pays half your final VP as
Standing at the end of **every** vs-AI duel, win or lose. If a quick 1-rival Easy duel ends near 25 VP in about
15 minutes, that is roughly 13 Standing a game and 50 an hour: by far the best farm in the game, and it predates
this spec. The 12-29 ruling says "multiplayer"; the 12-20 QA note (#21) asked whether it applies against AI and
was never answered. **Recommendation:** half-VP stays for Play with Friends only (it rewards playing together:
Fellowship). Duel challenges pay their tier reward on a win; the Custom table pays nothing.

### 3.4 What counts as a clear

- Creeping Doom and The Long Winter: the mode's own win (`gs.won`). A loss pays nothing and changes nothing.
- Conjurer Duel: the human has the most VP alone at match end (`winner == human`). A tie, a loss, or a shared
  monster defeat (`match_monsters_won`) is not a clear.
- **First clear** pays the first-clear amount only (not first plus repeat). Every later clear of that tier pays the
  repeat amount.
- Clearing a higher tier does **not** credit the lower ones. Each rung is cleared on its own; that is the ladder.

### 3.5 Lodge trophies

| Trophy | From | Boon (existing kind) | Line on the Lodge wall |
|---|---|---|---|
| The Portal Keystone | Creeping Doom: Legend | `draw_t1`, 2 | Draw 2 extra cards on your first turn |
| The Riders' Iron Bridle | The Long Winter: Legend | `atk_t1`, 2 | +2 ATK on your first turn |
| The Rival's Signet | Conjurer Duel: Legend | `inf_t1`, 2 | +2 Influence on your first turn |

Lore one-liners for each are a lore-keeper task (placeholder: the Keystone is "a shard of the Portal's ring, cold
in the hand").

- Each matches the strongest existing trophy of its kind (Hill Thing draw 2, Crag Master ATK 2, Leviathan
  Influence 2), so with the one-boon-per-kind wall rule it is **a choice, not a power bump**. Its real value: a
  skilled lord can earn it early, and it wears the challenge's name. Good for Expression, and it keeps the power
  curve flat.
- Lodge boons work only in Your Journey and Bulletin Board quests (`_apply_lodge_boons` needs `campaign_area`).
  So a challenge trophy **never makes challenges easier**. No loop.
- Earned before the Lodge opens: the trophy waits in your stores. The end card says "It waits for the Hunter's
  Lodge." and the Lodge lists it once open.
- Engineering: add a `challenge_trophies` list to `town_buildings.json` lodge (id, mount name, boon, from);
  `lodge_mounts()` returns studied specimens plus earned challenge trophies, and `lodge_mount` and `lodge_boons`
  look up both sources.
- "Trophy rooms" (the Forge's Trophy cards, `ITEMS_FORGE_AND_TROPHIES.md`) are not built. When the Forge lands,
  Legend clears are a natural source of a component. Parked, not tonight.

**Fun bug found while checking boon kinds (for QA):** `repair_t1` (the Blighted Heartwood) gives Repair on turn
one, when nothing is broken yet. Unless repair uses carry over, it is a boon too small to notice. I avoided that
kind for the new trophies.

## 4. Achievements (first list: 16)

Rules: each is detected from end-of-game state or a simple counter on the profile. Each is earned once. Standing
from achievements is one-time, so it can never be farmed. Titles are worn by choice (section 6).

**Hidden** ones show as "???" with a one-line hint until earned. That protects Discovery: the hint teaches a
player to look, not what to do.

| # | Name | Condition | Reward |
|---|---|---|---|
| 1 | Warden of the Portal | Clear Creeping Doom: Champion | Title "Warden of the Portal" |
| 2 | Portal-Sealer | Clear Creeping Doom: Legend | Title "Portal-Sealer" |
| 3 | Winterbreaker | Clear The Long Winter: Legend | Title "Winterbreaker" |
| 4 | Lord of Mirrors | Clear Conjurer Duel: Legend | Title "Lord of Mirrors" |
| 5 | Every Rung | Clear all 13 tiers | 20 Standing, title "Legend of Theipeann" |
| 6 | Not a Stall Lost | Win a Creeping Doom challenge, Veteran or higher, with no market slot razed (no `_razed` slot at the end) | 3 Standing |
| 7 | The Silent Watch (hidden) | Win a Creeping Doom challenge, Journeyman or higher, with no monster ever breaking its seal, the Fifth Protector included (no `unsealed: true` in `monster_states` at the end). Hint: "Some watches end before they begin." | 5 Standing, title "Who Kept the Watch" |
| 8 | Strange Allies (hidden) | Win a Creeping Doom challenge with powers on while the Fiend or Nightmare is still in the field. Hint: "Some monsters are better left alive." | Title "Friend of Strange Things" |
| 9 | Seal-Reader | In one Creeping Doom challenge, reveal 3 hidden seals (Seer, Seal-Sight) before they break. Counter: successful `reveal_seal()` calls this game | 3 Standing |
| 10 | An Early Spring | Win a Long Winter challenge with the winter never reaching Deep Winter (highest `stage` this game is 2 or less) | 5 Standing |
| 11 | The Risen Undone | Win a Long Winter challenge with at least 3 turns left on the finale clock | 3 Standing |
| 12 | Twice Their Worth | Win a Conjurer Duel challenge with 2 or more rivals and at least double the best rival's VP | 5 Standing |
| 13 | From Your Own Hand | Win a Your Deck challenge, Journeyman or higher, with your bound Spell Book in the deck | Title "Spellwright" |
| 14 | Old Hand | Win 10 challenges of any kind or tier (profile counter) | 5 Standing |
| 15 | Good Company | Finish a Play with Friends match, any result | Title "Good Company" |
| 16 | Host of the Table | Host 3 Play with Friends matches to the end (profile counter) | Title "Host of the Table" |

All Standing [TUNE]. Total one-time Standing from achievements: 49.

**Counters the build needs:** per game: `seals_revealed`, Long Winter `max_stage`; read at the end:
`_razed` slots, `monster_states`, the boon monsters' state, scores, the finale clock, deck contents. Per profile:
`challenge_wins`, `net_matches_finished`, `net_matches_hosted`.

**Detection timing:** one `MetaProgress.check_achievements(end_state)` call at the end of a game, after the
challenge reward, from the same place the reward is paid. `end_state` is a plain dict the table builds from
`gs`. Networked ones (15, 16) are checked at `_on_net_match_ended`.

## 5. Records and data (so engineering does not guess)

- `data/challenges.json`: `modes[] = {id, mode, name, sub, tiers[]}`; each tier
  `{id, name, unlock_after, first, repeat, trophy, ticks_town, settings: {...knobs...}}`.
- Launch meta (set by the tier picker, read by the build's `_take_challenge_meta`):
  `{"id": "doom", "mode": "creeping_doom", "tier": "veteran", ...settings}`.
- Profile: `challenges = {doom: {veteran: {clears: 3, first: "2026-12-31"}}}`,
  `achievements = {silent_watch: "2026-12-31"}`, `title = "silent_watch"` (or ""), `counters = {...}`.
- One new MetaProgress call: `grant_challenge_clear(id, tier) -> {first, standing, opened_tier, trophy}`.
- Play Again replays the same tier (the build's comment already says the meta is re-set for it).
- **Town ticks:** a standalone win today also ticks the Aviary reply, Counting House ventures and Science Center
  studies (`table.gd`, after the reward). Keep that for every tier **except Apprentice repeats**
  (`ticks_town: false` after the first clear, via `counts_as_chapter()` reading the challenge). A 15-minute
  Apprentice win should not be the fastest way to age a venture. [TUNE]

## 6. Where it shows

### 6.1 The tier picker (click a challenge row)

An overlay like today's Duel setup:

```
CREEPING DOOM
Close the Seeping Portal before the guardians wake.        <- lore-keeper line per mode

 Apprentice   Your Deck . 3 guardians                       Cleared x4     First 5 . Again 1
 Journeyman   Your Deck . 4 guardians                       Cleared x1     First 8 . Again 3
 Veteran      Starter only . 4 guardians . powers           Open           First 12 . Again 5
 Champion     Your Deck . 5 guardians . powers . hidden     Locked: clear Veteran to open
 Legend       Starter only . 5 . powers . hidden            Locked: clear Champion to open
              Trophy: The Portal Keystone

                 [ Start Veteran ]        Back
```

- The highest open tier is preselected. Locked tiers are dimmed but readable: a player sees the whole ladder
  from day one (that is the pull).
- Each tier's rules are said in plain words. "Seals: all hidden" is printed on the picker, so the player knows
  the rule they signed up for (a challenge you can read is fair; one you cannot read is not).
- The Duel's picker adds the "Custom table" button (3.3).
- In game, the objective line or the threat header carries the tier: "Creeping Doom: Veteran".

### 6.2 The end card

Lines are added to the existing reward line, in this order. Use the existing Standing coin style.

- First clear: "First clear of Creeping Doom: Veteran. +12 Standing. Champion is open."
- Repeat: "Creeping Doom: Veteran, cleared again. +5 Standing."
- Trophy: "A trophy for the Hunter's Lodge: The Portal Keystone (draw 2 extra cards on your first turn)." Add "It
  waits for the Hunter's Lodge." if the Lodge is not open.
- Achievement: "Achievement: The Silent Watch. +5 Standing. Title earned: Who Kept the Watch."
- More than 3 achievement lines in one game: show 2, then "and 2 more. See Achievements."
- On a first clear that opens a tier, the forward door reads "Try Champion" (the `press_label` pattern) and
  launches the next tier. Play Again stays for the same tier.
- The Duel ends on a banner, not the framed card, today. Put the same lines in the banner's log entry and a
  flash. (Moving the Duel to the framed card is a nice later pass.)

### 6.3 The Achievements screen

Opened from the Campaign page's right column. One scrolling list in three groups: **Challenges** (1 to 5),
**Feats** (6 to 14), **With Friends** (15, 16).

- Each row: name, the condition in one line, the reward, and either the date earned (gold) or "Not yet" (dim).
  Hidden ones show "???" plus the hint.
- Top of the screen: "**Wear a title:**" with the earned titles as single-select chips, and "None". The worn
  title shows under the lord's name on the Profiles card and beside the Standing badge.
- **Later, needs engineering's call:** show the worn title beside your name in the Play with Friends lobby. It
  means sending one more string with the seat. That is where a title is most fun (Fellowship, Expression), so it
  is the first follow-up.

## 7. Fun lens

| Piece | Serves | Costs |
|---|---|---|
| Tier ladders | Challenge (a readable step up each time), Submission (a ladder you climb a rung at a time) | Narrative: challenges carry no story. Mitigated by a lore-keeper line per mode and per tier on the picker |
| Starter vs Your Deck tiers | Expression (Champion is won with the deck you built), Challenge (Legend is the purist proof) | None found |
| Monster powers at Veteran+ | Challenge, Discovery (the boon monsters create a "keep it alive?" choice) | Discovery, a little: in the solo set four monsters always roll the same power (3.1.1) |
| All seals hidden at Champion+ | Discovery (Seer and Seal-Sight earn their keep) | Challenge readability: mitigated by stating the rule on the picker |
| Repeat rewards | Submission (a small, steady payout) | None, if section 8 holds |
| Lodge trophies | Fantasy (the hunter's wall), Expression (which one you hang) | None: no power bump, never used in challenges |
| Achievements: clears | Challenge, Submission | None |
| Achievements: hidden feats | Discovery (the hint teaches you to look) | None |
| Titles | Expression (the thinnest dial: a mark that says who you are), Fellowship once shown in the lobby | None |
| Good Company, Host of the Table | Fellowship (the other thin dial: reasons to play together) | None |

**The whole blend:** this feature turns up Challenge and Submission, which were fine already, and gives Expression
and Fellowship a little (titles, trophy choice, two friends achievements). It does not touch Narrative or
Discovery, our strongest dials, except to lean on Discovery through hidden feats. The main risk is pull: if
challenges paid better than the campaign, players would grind them instead of reading the story. Section 8 keeps
the campaign ahead.

**Penalty check:** no new harm is invented. Harder tiers turn up harms the game already has: more guardians,
existing powers, existing hidden seals, the existing winter clock.

## 8. Economy check

Anchor: a campaign fight pays 6 Standing. Assuming about 20 minutes a fight, that is **about 18 Standing an
hour**, before area-clear bonuses. [TUNE: QA to time real fights and challenges.] Worst case below assumes a
skilled player who wins every time. Town ticks (ventures, about 5 Standing a chapter at most with two bonds) are
left out of both sides, since campaign fights tick too.

| Repeat | Pays | Assumed length | Worst case / hour |
|---|---|---|---|
| Campaign fight (anchor) | 6 | 20 min | 18 |
| Doom Apprentice | 1 | 15 min | 4 (and no town tick) |
| Doom Journeyman | 3 | 20 min | 9 |
| Doom Veteran | 5 | 25 min | 12 |
| Doom Champion | 6 | 30 min | 12 |
| Doom Legend | 8 | 30 min | 16 |
| Winter Journeyman | 6 + 1.2 spoils | 25 min | 17 |
| Winter Veteran | 7 + 1.2 | 30 min | 16 |
| Winter Legend | 8 + 1.2 | 30 min | 18 |
| Duel Legend | 7 | 40 min | 10 |
| **Today: Winter at 10** | 10 + 1.2 | 25 min | **27** |
| **Today: Duel half-VP** | about 13, win or lose | 15 min | **about 50** |

- Every repeat lands at or under the campaign fight. Only Legend touches it, and only for someone who never loses
  at Legend.
- The two lines in bold are today's build. Both are above the campaign. This spec fixes the first (Winter repeat
  to 6) and recommends a fix for the second (3.3). Both want Bryan's yes.
- One-time Standing: tier first clears total 148 (Doom 65, Winter 47, Duel 36), achievements 49. Large next to a
  16-Standing falcon letter, but earned once and mostly at hard tiers. economy-designer should weigh it against
  the Your Journey total.

## 9. Edge cases

- **Campaign Creeping Doom:** `campaign_area` set means no challenge, today's game, today's rewards.
- **Stale challenge meta:** a Play with Friends launch, tutorial or quest must never inherit a challenge. The
  build already drops it on a mode mismatch or quest launch; networked `new_net_match` must clear it too.
- **New lord with no custom deck:** "Your Deck" falls back to the starter (`_apply_profile_base_deck`). Champion
  and Legend then play the same; that is fine, both still need clearing in order.
- **Starter only with a bound Spell Book:** the Spell Book is not in the starter, so it is not in play.
- **Save and resume mid-challenge:** the challenge dict survives a save (built). The reward pays at the end as
  normal.
- **Profile switch mid-game:** the existing session-slot guard applies; the reward goes to the lord who started.
- **Old Long Winter wins:** there is no record of them, so Journeyman's first clear is still available. Good: a
  small welcome back.
- **Two achievements in one game, or a first clear plus achievements:** all pay; the end card trims at 3 lines.
- **Lodge full or a kind already hung:** the existing wall rules apply ("Take a trophy down first").
- **Duel tie at the top:** not a clear, no reward.

## 10. How QA tests it

| # | Check | Pass |
|---|---|---|
| C1 | Launch the Your Journey Creeping Doom boss with a challenge meta still set | 4 guardians, Ghoul's seal shown, Fifth Protector after 3, profile deck, 6 Standing quest payout; no challenge line |
| C2 | Doom Apprentice | 3 guardians, no Fifth Protector, Your Deck |
| C3 | Doom Veteran with a custom deck saved | Starter deck in hand; powers announced on unseal; only solo-set powers on monster cards |
| C4 | Doom Champion | 5 guardians; Ghoul's seal hidden; Fifth Protector wakes 2 turns after arriving |
| C5 | Winter Legend | Deepens every 3; riders 10/12/11/17 HP; War +3; Risen 7 HP; clock 4; up to 3 disabled a Risen turn |
| C6 | Duel Veteran | 2 Hard rivals, all on the starter |
| C7 | First clear then repeat of one tier | First amount once, repeat amount after; next tier opens on the first clear only |
| C8 | Lose any tier | No Standing, no unlock, no achievement |
| C9 | Duel challenge win and loss | Tier reward on a win; no half-VP payout (if Bryan agrees with 3.3) |
| C10 | Legend clear with the Lodge closed, then open it | Trophy listed and hangable; boon fires in a quest, not in a challenge |
| C11 | Apprentice repeat | No Aviary, venture or study tick; first clear does tick |
| C12 | Each achievement's condition, met and just missed | Earned once; hidden ones show "???" and the hint until earned |
| C13 | Wear a title | Shows on Profiles and the Standing badge; "None" clears it |
| C14 | Play with Friends | No tier picker, no challenge rewards, half-VP unchanged |

Fun checks for QA (not just broken ones): Is any tier's best deck choice obvious? Can a Veteran or Legend loss be
read afterward (which seal, which power)? Does a repeat reward feel worth noticing?

## 11. Open, for Bryan or a specialist

1. **Bryan:** the Duel's half-VP against AI (3.3), and the Long Winter repeat cut from 10 to 6 (3.2).
2. **Engineering:** confirm the solo-set powers fire in single-player (3.1.1).
3. **pve-pressure-designer:** the later pass that lets every monster power fire in the solo turn.
4. **economy-designer:** the one-time totals (section 8) and every [TUNE].
5. **lore-keeper:** one line per mode and per tier for the picker; lore lines for the three trophies.
6. **Parked from Bryan's note, not Creeping Doom:** "a cool monster power for hero monster fights is monster
   healing of other monsters." Logged for the boss and hero-monster fights; it belongs to pve-pressure-designer.
