# Source of Truth

Started 2026-12-29, after Bryan asked to "clean it all up and forge the source of truth so we can start
building better". This page says which file wins for each topic, which docs are history, and where new
rulings get written down. When two docs disagree, this page decides which one to trust.

## 1. The order of authority

1. **Bryan's rulings, dated.** Logged in section 4 below the day they are made. A ruling beats every doc.
2. **The Godot build** (`Connivances_Godot/connivances`, branch `onboarding`). It is the oracle (flipped
   2026-11-05). What the code and its headless tests do is what the game is, unless a ruling says it is a bug.
   - Card data: `data/cards.json` (the only card file the game loads).
   - Campaign and chapters: `data/campaigns.json`, `data/journey_chapters.json`.
   - Economy dials: `data/shop_economy.json`. Town: `data/town_buildings.json`.
3. **The live spec for the topic** (section 2). Specs describe intent; where a spec and the build differ, the
   spec gets a dated note, not a silent edit.
4. **Everything else is history** (section 3). Useful for the why, never for the what.

The HTML simulator is a frozen proof of concept. It is not a reference for current rules.

## 2. Live specs by topic

| Topic | Live doc | Notes |
|---|---|---|
| Rules overview | `design/CONNIVANCES_Project_Master_Instructions_v2_2.md` | Mixes live rules with old scaffolding. Check the build before trusting a number. |
| Faction spirit | `design/FACTION_IDENTITIES.md` | Bryan's words per faction. Card proposals get checked against it. |
| Monster turn, rush, abilities | `design/MONSTER_RUSH_AND_ABILITIES.md` | Replaces sections A, D, E, G of `SHARED_THREAT_TARGETING.md`. See the 2026-12-29 rulings below. |
| Attack types | `design/ATTACK_TYPES_SPEC.md` | One ⚔ symbol; type is a word. |
| Market mix | `design/MARKET_ATTACK_MIX_REVIEW.md` | Option B (silent Building floor) built 2026-12-29, single-player only. |
| Possessions | `design/cards/MARKET_POSSESSIONS_BY_ROW.md` | Row homes and caps still hold; WHERE they live changed 2026-12-29 (section 4). |
| Meta progression | `design/META_PROGRESSION_AND_CAMPAIGNS.md` | Master spec for profiles, Standing, campaigns. |
| Campaign story | `design/narrative/CAMPAIGN_STORY_BIBLE.md`, `design/narrative/JOURNEY_SCRIPT.md` | Bryan owns canon; lore-keeper guards it. |
| World and lore | `design/WORLD_AND_LORE_REFERENCE.md` | |
| Town buildings and Carnival | `design/TOWN_GROWTH_BUILDINGS.md` | Augur's Cups now pays capped Standing (section 4). Three new booths BUILT for testing 2026-12-31 from `design/CARNIVAL_GAMES_v2.md`; The Turning Sky BUILT 2027-01-01 from `design/CARNIVAL_ORIGINAL_GAME.md`. |
| Bulletin Board | `design/BULLETIN_BOARD_RANDOMIZATION.md` | |
| Fishing | `design/FISHING_V3_SPEC.md` | Earlier fishing docs are history. |
| Economy (meta) | `design/economy/` | economy-designer's folder. The Shoppes are gone (section 4). |
| Forge and trophies | `design/ITEMS_FORGE_AND_TROPHIES.md` | Draft, not built. |
| War Chests | `design/WAR_CHESTS_SPEC.md` | Not built. |
| Open items | `design/OPEN_ITEMS.md` | The running to-do list. |
| QA findings | `qa/TEST_PLAN.md` (this repo) and the Godot repo's `tests/` | The Godot tests are the real regression net. |

## 3. History (read for the why, not the what)

These describe earlier states of the game. Leave them in place, since commit messages and code comments
point at them, but do not build from them.

- **Replaced by a later doc:** `SHARED_THREAT_TARGETING.md` (sections A, D, E, G), `SEER_SECOND_SKILL_OPTIONS.md`
  (Seer is now Foresee), `cards/FALLA_THE_UNBOUND.md` and `cards/FALLA_AND_SPELL_BOOK_v2.md` (Falla is Unheard,
  `cards/FALLA_v3_OPTIONS.md`), `FISHING_FEED_THE_PEOPLE.md` and `FISHING_DECKBUILD_AND_TROPHY.md` (see V3),
  `MD_UPDATE_QUEUE_v2_3.md` (a queue, mostly applied), `cards/SHOP_ECONOMY_PHASE3B.md` and
  `cards/SHOP_ROTATION_AND_POWER.md` (the Shoppes were removed 2026-12-29).
- **Simulator era (before the oracle flip, 2026-11-05):** `V11_CREEPING_DOOM_BRIEF.md`, `V11_CREEPING_DOOM_REVIEW.md`,
  `V11_MONSTER_PRESSURE_BASELINE.md`, `AI_MIRROR_MATCH_BRIEF.md`, `PVP_MODE_BRIEF.md`, `GIVING_TREE_FINALE_SPEC.md`,
  `LONG_WINTER_FINALE_SPEC.md`, the `CONJURER_*` specs, `ONBOARDING_COMBAT_TUTORIAL.md`, `TUTORIAL_CAPTAIN_PRESSURE.md`,
  `BUILDER_*` and `WARRIOR_SWARM_AND_BUILDER_MORALE.md` (and their `cards/` companions), `GDD.md`.
- **Parked ideas:** `EVIL_IDEAS_BANK.md`, `SUNDERING_STONE_HIDDEN_PHASE.md`, `MODE_AND_EXPANSION_IDEAS.md`,
  `PUZZLE_AND_RIDDLE_LAYER.md`, `OMEN_LOCK_SPEC.md` (parked, needs improvement), `CONJURER_DUEL_SPEC.md`.

**Proposed next step (needs Bryan's yes):** move the history docs into `docs/design/archive/` with a one-line
pointer left at each old path, and add a dated status line to the top of every live spec. That is a big
reshuffle of paths that code comments cite, so it waits for approval.

## 4. Rulings ledger

Newest first. Each line: the ruling, then where it lives in the build.

### 2026-12-29 (Bryan's "12-29 large update" notes)

- **Walls** carry a keyword: **Bulwark** ("monsters must break this first; fliers pass over"). Walls (`bg3`)
  only for now; Portcullis and Fortress ideas are open (see the 12-29 summary). Built in `data/cards.json`.
- **Wall Set** (+2 DEF to Creatures and Siege while a pair of Walls stands) is built, plus the Fortress's printed
  +2 DEF passive. `game_state.gd` `_wall_set_def_bonus`, `effective_def`.
- **Golem Defender** defends the others, not itself. Built.
- **Dark Magic:** the Auspice becomes Famine first, then draw 3. Text matches the code.
- **Siegeman** keeps what it gave when it returns to the deck top (it may be replayed in one turn). No change.
- **Sacrificer** may send a card played this turn OR a Kingdom permanent to Legend. Built (`sacrifice_to_legend`).
- **Cleric:** each Cleric played makes a Possession 3 cheaper to banish (was a flat 2). Built.
- **Armory:** any two active Armories exchange at 2-for-1 (was 3-for-1). Built; "test it out".
- **Dojo:** no cap.
- **Set bonuses:** if both pieces of a set are active at any point in a turn, the set pays that turn (once).
  Built (`_pay_set_on_restore`). Plain Farms with no bonus no longer link.
- **Possessions** all live in the Conjuration deck and are loosed only when a conjuration is bought; each then
  seizes a slot in its home row. Built (`_refill_market`, `_possession_finds_home`).
- **Monsters:** sealed monsters guard the Portal; unsealed ones leave to attack; the Portal cannot be attacked
  while any monster still guards it (multiplayer used to open at 2 left). Targets are telegraphed on each
  monster ("motive" line). Ties for "most VP" go in turn order. Built.
- **Fifth Protector** is a real monster: it arrives sealed ("wakes 3 turns after it takes up the guard") and acts
  like the rest once awake. Built.
- **Monster abilities switch** for early games: no. Keep QA cheat tools.
- **Monster count** in multiplayer: host picks players + 1 (default), 4, 5 or 6. Built (lobby).
- **Multiplayer Standing:** every player earns half their final VP (rounded up). Built; to be tested.
- **The Hiring Fair:** the in-match market's name (was "Mercenary Market"). Hires last the chapter; only the
  Aviary changes the permanent deck. Built.
- **Market balance:** silent, single-player only, random type. Built as a floor of one Siege or Morale building
  in the Building row. Goal: a player can act within 3 or 4 turns.
- **Your Journey losses** hint, subtly, at the Bulletin Board. Built (loss card, and the retry's briefing).
- **Omen Lock:** parked, tagged "needs improvement".
- **The Shoppes:** code removed. Unreal should skip it.
- **Seer:** also reveals the Owlbear's hidden weakness. Built.
- **Possession art** p8 to p10: logged on the owed-art sheet.
- **Augur's Cups:** pays Standing from a capped purse (4 per won chapter). Built. Art owed (booth backdrop).

### 2026-12-30
- **Swordsman (w2):** Warriors bought AFTER a Swordsman is played may go on top of the deck (a choice, the card says
  "may"). Playing it too late is the player's mistake; the game does not reach back. Built.
- **Trainer (w3) order matters the same way:** Farmers count as Warriors only once a Trainer is played. Trainer, then
  Swordsman, then buy Farmers and put them on top, then a Pikeman reveals and draws one: the full combo. The Pikeman
  now draws a Farmer under a Trainer (it used to leave it on top). Built.
- **Fishing is a Standing ladder, not a loss:** a landed fish beats the bait that caught it; Worm earns about +1 a
  take on starter gear; each gear step makes the next bait pay; the top earns enough to fund falcon letters. Glints
  always give something (the Boot pays 1). Prices in `data/fishing.json`. Built, first pass for playtest.
- **The King's letter (Dark Portents ch. 2):** "a purse of Standing", not silver. Built.
- **Counting House ventures can fail** (built): the pitch names its own threat; a subtle omen during
  the term lets an alert lord withdraw; the Crown's own ventures never fail (the conspiracy tell).
- **Venture odds confirmed:** Harbor Pilings 25% and Northern Fleet 20% to fail; omens right 85% of the time, false
  15%; a failure returns half the lock. (UE handoff question V1.)
- **Venture fate is seeded:** the roll comes from the lord's profile, the venture, chapters won and how often that
  venture has been backed, so reloading a save and backing it again gives the same fate. Built. (UE question V2.)
- **No bare attack orbs on cards:** a lone 🟡/🔴/⚪ in rules text (War Drums, the walls' Siege damage, Siegeman,
  Granary, the soldiers' camp) now renders as ⚔ plus the type word (Creature / Siege / Morale), the same as
  "⚪ ATK" already did. Players can't read a colored dot. Renderer only (Godot `card_view.gd`); `cards.json` unchanged.

### 2026-12-31
- **Unlock notes say where to go:** "Opens once you finish the "X" story in Your Journey" (or "quest on the
  Bulletin Board"), never a bare chapter title.
- **Choosing Day line:** "Every child in town is in their best clothes, hair combed flat, too nervous to eat."
  (replaces "scrubbed raw and terrified").
- **Rose is now Airy:** the augur who recruits Falla. Chapter title "Airy of the Augurs" (was "Rose of the Aerie").
  Bryan's original outline in `source_docs/` is left as written.
- **Carnival: three new booths built for testing** (Bryan's overnight ask, "2-3" mind games): Liar's Omens (liar's
  dice vs Nan Gorse), Corran's Bridge (draw dominoes vs Master Corran; he names Kelvan only after the Kelvan's
  Bridge chapter), The Augur's Duel (two-sided Bulls and Cows vs Mistress Vey, with the Shift). All three pay from
  ONE shared Fair Purse of 4 Standing that refills each won chapter, keep a best score, and give a one-time Lodge
  prize. Spec `design/CARNIVAL_GAMES_v2.md`. Open for Bryan: keep all three or two; shared purse vs one each;
  is the Kelvan line too tender; open all at once or one at a time. Godot `83a708c`.
- **Challenges built (first pass):** "GAME MODES" is now "CHALLENGES" (Play with Friends under "WITH FRIENDS").
  Each mode is a tier ladder (Apprentice, Journeyman, Veteran, Champion, Legend), each tier opened by clearing the
  one below; first clear pays more than repeats; Legend pays a Hunter's Lodge trophy; 13 achievements with wearable
  titles. Today's standalone Creeping Doom = Journeyman; the Your Journey Creeping Doom is untouched. Solo monster
  powers roll only from the powers that already work solo. Spec `design/CHALLENGES_AND_ACHIEVEMENTS.md` (data
  in Godot `data/challenges.json`). Godot `5be5789`.
- **Held for Bryan (not changed):** the vs-AI Duel still pays half your VP every game (the design lead calls it
  the best farm in the game and suggests half-VP for Play with Friends only); The Long Winter Journeyman still
  pays 10 a win (the spec suggests 6 for repeats).
- **Monster healing power (idea logged, not built):** Bryan's "monsters heal other monsters" for hero fights.
  pve-pressure-designer's spec `design/MONSTER_HEALER_POWER.md` (a telegraphed helper beast; name clash with
  "Hedge-Mender" goes to lore-keeper).

### 2027-01-01
- **The Turning Sky built for testing** (Bryan: an original game "90% unique", in the spirit of tiles, dominoes,
  Quoridor, Othello or a crafty sphinx). design-lead's pick from five ideas: lay omen tiles on a 5x5 field; a
  public sky wheel turns after every tile, and the rising omen's tiles take their enemy neighbors for whoever owns
  them then. Keeper Old Idra Fenn (almanac-maker, riddles hint at a hidden double-value star omen). Pays from the
  shared Fair Purse; prize `sky_prize` (Idra's Brass Sky-Wheel) for winning game 3 with its star named. Spec
  `design/CARNIVAL_ORIGINAL_GAME.md`. Not built yet: the "she remembers you" titles, flip tweens, booth art.
  Sims (Godot AI mirrors): first vs second player about 48 to 52, about 2.2 flips per rise, about 6.7 lead changes
  a game. Open for Bryan: spec section 14 (heaviest booth at the fair? star told in game 1? sphinx = riddles? Idra
  Fenn for lore-keeper; prize too hard?).
- **Necromancer (`a8`) gives +3 Influence, up from +2** (Bryan). Its Augury anthem is unchanged. Cost stays 5 Influence + 1 Food.
- **Keep Airy** as the augur's name (Bryan, 2027-01-01); no second rename.
- **Quest foe types** (Bryan): MINION = one strike, use it or lose it; BOSS = carry-over damage. Each foe is tagged. Creeping
  Doom and PvP portal monsters are one strike too, but "minion" does not fit them; naming is open. First clears stay
  fixed and authored; replays scale (linear progression floor, player-chosen tier, small capped deck nudge); monster
  damage to objectives is unchanged by tier. Later: a quest area as a container of random fights and treasure. Spec in
  progress: `design/QUEST_COMBAT_AND_REPLAY_SPEC.md` (pve-pressure-designer).
- **Deck power = the average Card Power** (sum / card count), starter cards at 0 (Bryan). Companion spec in progress:
  `design/cards/DECK_STRENGTH_MEASURE.md` (tcg-designer).
- **Owl Familiar (`j11`) rated like Familiar (`j3`)**: rare, Power 4 (Bryan). It is a regular conjuration.
- **Quest combat spec rulings** (Bryan, on `design/QUEST_COMBAT_AND_REPLAY_SPEC.md` section 11): keyword **Enduring**;
  set pieces Enduring; tiers Journeyman / Veteran / Champion; returns on the Bulletin Board (max 2, unlock after one
  more quest line); no Journey replays yet; a return is a bespoke chapter in the area as a container, not a rerun of
  the line; living foes deal the damage and arrivals show a turn early; blows may vary by creature and show on the
  card; extra strikers count as damage unchanged; nudge reads Strike, upward only, built but off; Long Winter
  unchanged for now. Not built.
- **Card Power rulings** (Bryan): Deck Power stays hidden (not on Your Deck); 0 is a legal rating, starters 0 by
  rule; Your Spell Book 4, or 5 with Deeper Reading or an ATK inscription; Brood j1 and Armored Hound j2 5 to 3.
  BUILT (Godot `card_power`, `spellbook_power`, `deck_power` average, `test_deck_power_v153`).
- **Early-ATK gap: no freebies** (Bryan, on `design/ATK_GAP_BOT_RESULTS_2027-01-01.md`): no lent allies and no free
  card per chapter (maybe one per finished quest line). The Aviary is how a lord grows the deck: raise rewards or cut
  the Aviary cost if needed, but players buy their cards. Fishing stays for now. Warriors keep their rally design
  (Footman x3, Vanguard, War-Captain); Bryan will play it as is before any warrior change. The direction stays HP
  reduction scaled toward the mid game.

### 2027-01-02

- **Sundering Stone: the Minotaur Captain is Enduring** (Bryan): he keeps his wounds between turns, so the first
  combat lesson teaches both foe types side by side (raiders one strike, the boss Enduring). The tutorial text now
  names and explains Enduring, and the Castle primer calls its fortress Enduring "like the Minotaur Captain"
  instead of "only hero quests carry damage". BUILT (Godot `ward_stone.gd`, `table.gd` primers).
- **Sundering Stone: three raiders, not four** (Bryan: "a tough fight for a new player"). Purple developer notes on
  the board now teach "one strike" on a raider's tile and "Enduring" on the Captain's. BUILT.
- **Enduring shown everywhere it applies** (Bryan): the Castle's Wall Line, Golem and Keep and the Treant carry the
  keyword on their tiles and cards; Enduring foes read "any ATK wounds it" instead of "need N ATK". The Castle
  briefing and primer no longer call it a "hero quest". BUILT.
- **Ravens (Dark Portents ch. 2) are one strike** (Bryan): use it or lose it, three ravens instead of four, each
  living raven hits the terraces for 1. Built as a per-beast `one_strike` flag in `cave_base.gd`. Raven HP
  dropped to 3 and the Matriarch to 5, each +/- 1 (Bryan; bot: 13% win at the old 4/7, 36 to 42% at 3/5). BUILT.
- **Names** (Bryan): "Bulletin Board" is now **Side Quests** in every player-facing line; the Summoner's Plight's
  defended card is **Theipeann**, not "Town", and the Treant "marches toward Theipeann"; the first chapter's coach
  says "Hiring Fair", not "Market". The Treant's battering now shows in the game log. BUILT.
- **Text fixes** (Bryan): the Giving Tree is "the living symbol of your people's vitality"; Dark Portents ch. 1's
  letter is shortened to "a note from the King ... thanks for your efforts in settling the wilds of Theipeann." BUILT.
- **Hunter send cue** (Bryan): while a Hunter send is unspent, every played card wears a bow badge, and the
  "This turn" label reads "Send to Legend". BUILT.
- **Oracle art**: the Oracle (a1) and Soothsayer (a4) have always shared one painting; the Oracle is owed new art
  (owed-art sheet Batch H).
- **Open, later:** Falla's Unheard reads confusing for new players; revisit her secondary ability under the same
  rules (ride existing harms, never invent penalties). Not now.
- **Open, for Bryan:** DEF cards in quests. design-lead's options and recommendation:
  `design/DEF_CARDS_IN_QUESTS_OPTIONS.md` (a per-foe "Grip" for harassers plus filtering DEF cards out of fairs
  where nothing strikes permanents). Nothing built.

