# Phase 4 Scope: Campaign Framework + Bulletin Board

**Status:** Build scoping. Engineering-grounded plan for Phase 4 of
`META_PROGRESSION_AND_CAMPAIGNS.md` (section D + the phase table in E). Framework
only: NO new mission content is authored here (that is Phase 5). This doc defines
the data model, the bulletin board, the mission-path Standing sink Bryan added, the
area-unlock graph, progress persistence, and the "Continue Campaign" repoint, plus
where the later chests/content/pacing handoffs plug in.

**Hard rules honored:** no em dashes; canonical spelling Theipeann; flag-gated and
reversible like every meta phase; nothing changes live play with the flag off.

---

> ## Bryan's answers, 2026-11-27 (from the "going to bed" message) + build status
> - **Q1 sink shape:** one-time Standing cost to OPEN an area. CONFIRMED.
> - **Q2 board vs page:** the campaign page BECOMES the quest board. CONFIRMED.
> - **Q3 first area:** west, the Cave of the Owlbear. CONFIRMED.
> - **New hard rule:** the FIRST exploration area is FREE to open, so a player can
>   never spend their first Standing into a corner and be unable to progress.
> - **~4 quests on the board.**
> - Q4 (replay rewards) and Q5 (fold Long Winter / Conjurer Duel in) still open.
>
> **BUILT (commit fa1d04e, Godot `onboarding`):** the framework + board + sink per
> this doc, seeded with The Cave of the Owlbear (free), The Magic Forest North
> (paid 10), and the Northeast Cliffs (coming soon). The cave/wood use existing
> modes (creeping_doom/long_winter) as PLACEHOLDER stages so the loop is playable
> now; the real Owlbear pack (CAVE_OF_THE_OWLBEAR_PACK.md) swaps in at Phase 5.
> Welcome to Theipeann stayed code-driven and untouched (the generic area layer is
> separate; unifying them is deferred tech debt).

## 0. One-paragraph shape

A **Campaign** is a data record describing an area: an ordered list of stage mode
ids, a boss mode id, what it costs in Standing to open, what completing it grants,
and which other campaigns must be done first. The **bulletin board** is the town
screen that lists every campaign with its state (locked / available / in-progress /
cleared), lets the lord spend Standing to open a locked-but-affordable area, and
launches the next unfinished stage through the existing `GameState.new_game(mode)`
seam. All progress lives in the active profile's `campaign_progress`, so it is
per-lord and migration-safe. **Welcome to Theipeann becomes campaign #1 on the
board** (free, always open), which proves the framework on content that already
ships before any new mission exists.

---

## 1. What already exists to build on (verified, onboarding branch)

- **Mode seam:** `GameState.new_game(mode_id)` picks an antagonist from the
  `ANTAGONISTS` map and runs the match. A mission = a mode id + an antagonist class.
  Adding a mission is additive; the framework needs no new match-engine code.
- **Chapter chaining:** each antagonist exposes `next_chapter() -> String`;
  `table.gd` launches it after a win. Welcome to Theipeann already chains
  first_steps -> warrior_stone -> tutorial_augury -> builder_castle ->
  conjurer_house. A campaign's stages can either chain this way or be launched one
  at a time by the board; see 4.4.
- **Per-profile progress (Phase 2):** `MetaProgress.campaign_progress` already holds
  one campaign record (`welcome_to_theipeann` = {chapters_done, complete,
  reward_claimed}). Phase 4 generalizes this to any campaign.
- **Completion + reward hook:** `table.gd:_end_card_show` already records a Welcome
  chapter win and pays the one-time Standing reward on the finale, revealing it on
  the victory card. Phase 4 generalizes that hook to "record a stage/boss win for
  whatever campaign this mode belongs to."
- **Standing + shop (Phase 3):** `MetaProgress` can read/spend Standing
  (`standing()`, `buy_card`, `remove_from_deck`). The mission-path sink is a third
  spend path on the same currency, so earn rates must budget all of it (section 7).
- **Two separate saves:** profile saves at `user://profiles/profile_N.json`
  (MetaProgress); mid-match saves at `user://saves/slot_N.save`
  (`GameState.save_game`/`load_game`). "Continue Campaign" today opens the
  slot_picker over the mid-match saves. This split is the core repoint risk (4.5).

---

## 2. Scope boundaries

**In Phase 4 (the `campaigns` flag):**
1. The Campaign record format + loader (data-driven, one file).
2. Generalizing `campaign_progress` and the win hook from welcome-specific to any
   campaign.
3. The bulletin board town screen: list, state, open-with-Standing, launch next stage.
4. The area-unlock graph (unlock_requires) + the mission-path Standing sink
   (unlock_cost + purchased record).
5. Repointing "Continue Campaign" at per-profile furthest-unfinished-stage, without
   breaking mid-match resume.
6. Retrofitting Welcome to Theipeann as campaign #1 on the board.

**NOT in Phase 4 (later phases, noted so the framework leaves the right seams):**
- Authoring the Owlbear or any new mission (Phase 5 content; needs
  pve-pressure-designer + lore-keeper).
- The War Chest forge/open ceremony (Phase 6). Phase 4 only marks `boss_done` and
  fires a placeholder clear-reward (a flat Standing grant) where the chest will later
  hook in.
- The flavorful map view (Phase 7); the board is the functional spine first.

---

## 3. Data model

### 3.1 Campaign record (data, not code per campaign)

A new data file, `data/campaigns.json` (Godot repo), loaded by MetaProgress like
`shop_economy.json`, with a safe fallback. One record per area:

```
{
  "id": "cave_of_the_owlbear",
  "title": "Cave of the Owlbear",
  "blurb": "Odd beasts trouble the western wood. Find what looms in the cave.",
  "order": 20,                         // sort position on the board
  "unlock_requires": ["welcome_to_theipeann"],  // campaign ids that must be complete
  "unlock_cost": 6,                    // Standing to OPEN this area (the mission-path sink); 0 = free
  "stages": ["owlbear_1","owlbear_2","owlbear_3","owlbear_4"],  // mode ids, in order
  "boss": "owlbear_boss",              // mode id, or "" for a stage-only campaign
  "stage_reward": {"standing": 2},     // per-stage Standing grant (tcg handoff)
  "clear_reward": {"standing": 8, "chest": "war_chest"}  // boss/last-stage grant; chest is Phase 6
}
```

Welcome to Theipeann is expressed the same way (stages = its five chapters, boss =
"", unlock_cost = 0, unlock_requires = []), so the framework has zero special cases.

### 3.2 Generalized profile progress

`campaign_progress[<id>]` becomes a uniform record for every campaign:

```
{
  "stages_done": ["owlbear_1","owlbear_2"],  // mode ids cleared, arc order
  "boss_done": false,
  "complete": false,         // all stages + boss (if any) done
  "opened": true,            // the unlock_cost has been paid (or it was free)
  "clear_reward_claimed": false  // guards the one-time clear grant / chest
}
```

Migration: the existing `welcome_to_theipeann` record ({chapters_done, complete,
reward_claimed}) is migrated in place to this shape (chapters_done -> stages_done,
reward_claimed -> clear_reward_claimed, opened = true). Non-destructive, versioned,
per the Phase 0 migrate rule. The Phase 2 `welcome_*` MetaProgress methods become
thin wrappers over the generic campaign API (or are replaced and their call sites
updated), so nothing regresses.

### 3.3 Generic MetaProgress campaign API (replaces welcome-specific calls)

- `campaign(id) -> Dictionary` (the record from campaigns.json)
- `campaign_state(id) -> String` : "locked" | "available" | "in_progress" | "cleared"
- `campaign_open(id) -> bool` : unlock_requires all complete
- `is_opened(id)` / `open_campaign(id) -> {ok,reason}` : pay unlock_cost (the sink)
- `next_stage(id) -> String` : next unfinished stage/boss mode id, "" if cleared
- `mark_stage_done(campaign_id, mode_id)` : idempotent; sets complete when all done
- `grant_clear_reward(id) -> int` : one-time, guarded by clear_reward_claimed
- `campaign_of_mode(mode_id) -> String` : reverse lookup so the win hook knows which
  campaign a finished mode belongs to (replaces `is_welcome_chapter`)

---

## 4. The pieces

### 4.1 Framework + generalized hook (sub-phase 4a, backend + tests, no UI)

Generalize `campaign_progress`, migrate the welcome record, load `campaigns.json`,
and rewrite the `table.gd` win hook to: look up `campaign_of_mode(GameState.mode_id)`,
`mark_stage_done`, and on completion `grant_clear_reward`. Welcome keeps paying its
16 exactly as today because it is now just campaign #1's clear reward. Headless
tests cover the generic API and the welcome migration. Reversible: flag off = the
Phase 2 behavior.

### 4.2 Bulletin board UI (sub-phase 4b)

A town screen (CanvasLayer overlay, same pattern as shop_menu / profiles_menu, or
the existing Campaign page generalized). Each campaign is a row showing title, blurb,
a progress read ("Stage 2 of 4", "Cleared", "Locked: finish Welcome to Theipeann",
"Opens for 6 Standing"), and an action chip:
- **locked** (requires unmet): greyed, shows the requirement.
- **available but not opened** (requires met, unlock_cost > 0, not paid): "Open (6)"
  spends Standing via `open_campaign`.
- **available/in_progress**: "Begin" / "Continue" launches `next_stage` through
  `new_game`.
- **cleared**: "Replay" (see open question Q4 on replay rewards).

The current "Campaign" landing entry points here; Welcome to Theipeann is the first
row. The flavorful east/north map is Phase 7 over this same data.

### 4.3 Mission-path Standing sink (folded into 4b)

`unlock_cost` on the record + `opened` in the profile + `open_campaign` spend. This
is Bryan's second sink: Standing buys area access as well as cards. Costs and the
earn/sink balance are a tcg handoff (section 7). First ring (Welcome) is free; later
areas cost, so a lord chooses between widening the deck and opening new ground.

### 4.4 Stage launching: chain vs board-driven

Two options, pick per campaign:
- **Board-driven (recommended for new areas):** each stage's win returns to the board
  (or auto-advances via the same hook), the board launches the next unfinished stage.
  Clean resume, clean per-stage rewards, no antagonist coupling.
- **Chained (how Welcome works today):** antagonist `next_chapter()` auto-launches the
  next stage in one sitting. Keep for Welcome; new areas can use board-driven so a
  player can stop between stages and the board reflects it.

The record's `stages` list is the source of order either way; `next_chapter()` stays
as an optional fast-path.

### 4.5 "Continue Campaign" repoint (the flagged risk)

Today "Continue Campaign" = load a mid-match `user://saves` slot. Two distinct ideas
must not be conflated:
- **Resume a match in progress** (mid-mission save) stays as-is (slot_picker over
  `user://saves`). It is about an unfinished single match.
- **Continue the campaign** (new) resolves to the active profile's furthest
  unfinished stage across campaigns and launches it fresh via `new_game`.

Plan: with the flag on and an active lord, "Continue Campaign" resolves to
`next_stage` of the most-advanced in-progress campaign (or opens the board if
ambiguous). Mid-match resume keeps its own entry ("Resume", already present for a
live in-memory game). Keep the two saves separate; never make campaign progress
depend on a mid-match slot. This is the one place to write a careful test and get a
human pass, because it touches the existing resume path.

### 4.6 Boss clear -> reward hook (seam for Phase 6)

On a boss `mark_stage_done` that completes the campaign, `grant_clear_reward` pays
`clear_reward.standing` now and, when `clear_reward.chest` is set, will forge a War
Chest (Phase 6). Until Phase 6, a cleared boss just grants the flat Standing (and
logs that a chest is owed), so Phase 4 is shippable and satisfying without the
ceremony.

---

## 5. Sub-phase build order (each flag-gated on `campaigns`, each reversible)

| Sub | Builds | Test | Human pass |
|---|---|---|---|
| 4a | campaigns.json + loader, generic campaign_progress + migration of the welcome record, generic MetaProgress campaign API, generalized table.gd win hook | headless: generic API, welcome migration, clear-reward one-time guard | none (backend) |
| 4b | bulletin board overlay + mission-path sink (open_campaign), landing entry repointed, Welcome retrofit as campaign #1 | headless: state machine (locked/available/opened/cleared), open_campaign spend/guard | click-through the board |
| 4c | "Continue Campaign" repoint to furthest unfinished stage, kept separate from mid-match resume | headless: next_stage resolution; manual resume regression | resume + continue both by hand |

No new mission content ships in any of these. With no new campaign authored beyond
Welcome, 4a-4c change nothing a player can see except that the Campaign page is now
the board with Welcome on it. That is the safe, reversible proof.

---

## 6. Test plan (headless, same harness as v86-v89)

- Campaign record load + fallback (missing/malformed campaigns.json = empty board,
  no crash).
- Generic progress: mark_stage_done idempotent, complete when all stages+boss done,
  clear reward one-time.
- State machine: locked until requires complete; available vs opened; cleared.
- Sink: open_campaign spends unlock_cost, refused without enough Standing, idempotent
  once opened.
- Welcome migration: an existing welcome_to_theipeann record maps to the new shape
  with no loss and still reports complete/claimed correctly.
- next_stage resolution for Continue Campaign.

UI (board overlay, Continue repoint) gets the compile + boot smoke test plus a human
click-through, as in Phase 3b.

---

## 7. Handoffs

- **tcg-designer:** unlock_cost per area, per-stage and clear Standing grants, and
  the two-sink balance (cards vs mission paths) so neither starves. Anti-farm on
  replays (Q4). Keyed to the same Common..Signature ladder and the slow pace Bryan
  set (roughly one card per run).
- **pve-pressure-designer:** the Owlbear 4-stage escalation curve + boss win/loss
  (Phase 5), and the chest forge difficulty (Phase 6). Not needed for the framework.
- **design-lead:** the area-unlock graph for the first real ring (which areas, in
  what order, east/north), and which existing modes (Long Winter, Conjurer Duel)
  might become board campaigns vs standalone modes.
- **lore-keeper:** area canon (why the Owlbear threatens Theipeann, the western
  wood), drafted for Bryan to rule. The three seeds already captured
  (Sinister Cave, the north-west outcrop, Pirates from the south) are candidate
  areas, all pre-spec.

---

## 8. Open questions for Bryan

1. **Sink shape:** is opening an area a one-time Standing cost (recommended), or paid
   per attempt? (I read your note as one-time unlock per area.)
2. **Board vs Campaign page:** should the bulletin board replace the current Campaign
   page (Welcome becomes row #1), or sit as a separate "Town" entry? (Recommended:
   it replaces the Campaign page, so there is one journey hub.)
3. **First real area:** is Cave of the Owlbear the first area after Welcome, to the
   west (matching your Sinister Cave seed), or do you want a different first ring?
4. **Replay rewards:** cleared campaigns replay on the base deck for "better rewards"
   (your words). Do replays grant reduced Standing (anti-farm), or only chests, or
   full rewards every time? This drives the earn-rate math.
5. **Long Winter / Conjurer Duel:** stay as standalone Game Modes, or fold into the
   board as campaigns/areas?
6. **Chest-owed interim:** OK for a boss clear to pay flat Standing until the Phase 6
   chest ceremony exists, then switch to forging a chest?
