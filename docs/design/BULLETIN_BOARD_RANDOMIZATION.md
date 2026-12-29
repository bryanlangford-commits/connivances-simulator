# Bulletin Board Randomization. Spec + Phased Build Plan

**Status (2026-12-07):** Bryan signed off on the recommended defaults. **P1 (backend) + P2 (wiring) are
BUILT** in `scripts/meta_progress.gd` (`board()`, `reroll_board()`, `board_eligible()`, `area_started()`,
`_roll_board()`, `board_size()`), the `board` profile field (additive migration), and the reroll call beside
`reroll_shop_stock()` in `table.gd` `_end_result`. Cave carries `intro: true` + `press_on_label`. Headless
test: `tests/test_bulletin_board_v103.gd` (PASS). **Remaining: P3 (UI) + P4 (content).**

**Locked decisions (Bryan, 2026-12-07):** board size 6; cleared side quests are one-and-done (keeps the
6-per-fight economy farm-proof); intro quest guaranteed on the opening board; ship flat weights now,
tier-weighting later; under-full board shows "coming soon" teasers (P3); in-progress quests float to top (P3);
cleared quests go to an "Explored" log (P3).

Grounded in the live code
(`scripts/meta_progress.gd` areas system, `data/campaigns.json`,
`scripts/main_menu.gd` two-column Campaign page). Extends Phase 4 of
`META_PROGRESSION_AND_CAMPAIGNS.md`; nothing here reinvents the area/progress
model, it adds a selection layer on top. Dated 2026-12-07.

See `connivances-lexicon` and `connivances-standing-economy` for the agreed terms
and the Standing rules this plumbs into.

---

## 1. Goal (Bryan, 2026-12-07)

The **Bulletin Board** (right side of the Campaign page) is the home of **Side
Quests**. Today it shows a fixed, ordered list of 3 authored areas. The target:

- **~6 side quests posted at once**, drawn at random from a larger authored pool
  ("we'll make a whole lot of them").
- A **started-but-unfinished** quest **stays posted** (pinned), so a player can
  leave it, go to town or start a different quest, and come back to it.
- A **fresh random batch** rolls **only when the player completes a full quest
  line** (the same trigger that now rerolls the Shoppes). Simply returning to
  town mid-quest changes **nothing** on the board.
- Completing a side quest can **unlock new areas of the map** around Theipeann,
  which then become eligible for future boards.

Cave of the Owlbear remains the authored first side quest after the tutorials.

---

## 2. Model: Pool vs Board

Two concepts, cleanly separated:

- **The Pool** = every authored side quest. This is `data/campaigns.json`'s
  `areas` list (already the tuning surface). Each entry keeps its existing fields
  (`unlock_requires`, `unlock_cost`, `ready`, `stages`, `boss`, `stage_reward`,
  `clear_reward`). We add a little metadata (section 4).
- **The Board** = the ~6 side quests currently *posted*, stored per profile as an
  ordered list of area ids: `profile.board` (new field). This is the random
  selection the player sees on the right column.

The Pool is authored data shared by all lords. The Board is per-lord state that
persists and only changes on the reroll trigger.

---

## 3. The board algorithm

`BOARD_SIZE = 6` (dial in `shop_economy.json` or `campaigns.json` `_meta`).

**Eligibility.** An area is *board-eligible* when all are true:
- `area_requires_met(id)` (its `unlock_requires` are satisfied), AND
- `area(id).ready == true` (authored and buildable), AND
- NOT `area_complete(id)` (cleared quests leave the board; see section 6).

**Pinning.** An area is *pinned* when it is on the current board AND the lord has
**started** it (opened a paid area, or has any `stages_done` / `boss_done`) AND
it is not complete. Pinned quests always keep their slot across a reroll.

**reroll_board()** (runs on the completion trigger, section 5):
```
pinned      = current board entries that are started-and-unfinished
new_board   = pinned (in their existing order)
candidates  = board-eligible ids NOT already in new_board, shuffled
while new_board.size < BOARD_SIZE and candidates not empty:
    new_board.append(candidates.pop_back())
profile.board = new_board ; save
```
Because the just-completed quest is now `complete`, it is no longer eligible and
drops out, freeing a slot for a fresh draw. Pinned in-progress quests ride along
untouched.

**First access.** On first read with an empty `profile.board`, roll one (same as
`shop_stock_ids()` self-rolls on first access, so the board is never empty). The
authored **intro** quest (Cave of the Owlbear, `intro: true`) is guaranteed into
the opening board so the tutorial-to-cave bridge is deterministic; after it is
cleared it rerolls like anything else.

**Return to town mid-quest = no change.** Guaranteed for free: the board only
ever changes inside `reroll_board()`, which fires only on completion.

---

## 4. Data additions (all additive, safe migrations)

**`data/campaigns.json` per-area (optional fields, default shown):**
- `intro: false` — the guaranteed opening-board quest (Cave = true).
- `tier: 1` — difficulty/reward tier, for later tier-weighting + reward scaling.
- `weight: 1` — relative draw weight within the eligible pool (bigger = more
  often posted). Lets us make some quests rare/special.
- `repeatable: false` — see section 6.

**Profile schema (`meta_progress.gd` `default_profile`):**
- `"board": []` — the posted area ids, in draw order. Back-filled by `migrate()`
  (additive, never wipes), exactly like `shop_stock`.

No existing field changes meaning. A profile saved before this update simply
gets an empty `board` that rolls on first access.

---

## 5. Reroll trigger (wiring)

We already compute `completed_quest` in `table.gd` `_end_result` (the flag that
now gates the Shoppes reroll, commit 620df1c). Reuse it: when a **side quest line
is cleared** (`res.cleared`), call `MetaProgress.reroll_board()` right beside the
existing `reroll_shop_stock()`. A **story quest** completing (Welcome) should also
refill the board, since new areas may have unlocked.

So the Shoppes shelf and the Bulletin Board refresh **together**, on the same
"a whole quest finished" beat. Mid-quest town trips touch neither.

---

## 6. Cleared quests, replay, and anti-farm

A cleared side quest leaves the active board. Two open questions, with my
recommended defaults:

- **Where cleared quests go.** Recommend: a small **"Explored" / completed log**
  (collapsible, below the live board, or on the left "Your Journey" as the lore
  log). They are not clutter on the active board but the player sees their
  history. *(Alt: just drop them silently.)*
- **Are they replayable?** This is the farm risk, since every fight now pays 6
  Standing (`connivances-standing-economy`). Recommended v1: **cleared side
  quests are one-and-done** (not replayable), so completion can't be farmed. If
  we later want replay for challenge, gate it behind `repeatable: true` with
  **reduced or zero Standing** on replays (pay the fun, not the economy). This is
  the same thread as the OPEN_ITEMS "replayable taxonomy" decision.

---

## 7. UI (right column, `main_menu.gd`)

- Render `MetaProgress.board()` instead of the raw `areas()` list, up to 6 rows.
- Keep the existing `_area_row` visuals and `area_state` badges
  (locked/coming_soon/closed/in_progress/cleared) — an in-progress (pinned) row
  reads "Continue", a closed paid row reads its Standing cost, etc.
- If fewer than 6 eligible quests exist (early game), fill the remaining slots
  with **"coming soon" teasers** (non-playable) so the board always looks like a
  board. *(Open: teasers vs just fewer rows.)*
- Order: posted draw order, with pinned/in-progress quests floated to the top so
  "what I'm in the middle of" is always first. *(Open: float vs keep in place.)*

---

## 8. Phased, headless-testable build plan

**P1 — Backend (no UI).** Add `board` to the schema + migrate; `intro/tier/
weight/repeatable` reads on areas; `reroll_board()`, `board()`, and a
`board_eligible(id)` helper. Test `test_bulletin_board_vNN.gd`: first-access roll
fills to 6 (or all eligible if fewer); intro guaranteed; a started quest pins
across a reroll; a cleared quest drops and a new one is drawn; return-to-town (no
reroll call) leaves the board byte-identical; weights respected over many rolls.

**P2 — Wiring.** Call `reroll_board()` on `completed_quest` (area clear + Welcome
complete) beside the shop reroll. Headless: simulate a clear, assert board
changed; simulate a mid-quest stop, assert it did not.

**P3 — UI.** Swap the right column to `board()`, add teaser slots + pinned-first
ordering, completed log. Playtest for feel.

**P4 — Content.** Author more side quests into the pool (needs art/encounters;
pve-pressure-designer + lore-keeper). The engine scales with the pool for free.

---

## 9. Open decisions for Bryan

1. **BOARD_SIZE = 6** confirmed? (Easy dial.)
2. **Cleared quests:** show an "Explored" log, or drop silently? (Rec: log.)
3. **Replayable:** cleared side quests one-and-done (rec), or replayable with
   reduced/zero Standing?
4. **Under-full board:** "coming soon" teaser slots, or just fewer rows?
5. **Ordering:** float in-progress quests to the top (rec), or keep draw order?
6. **Weights/tiers:** ship v1 with flat weights and add tier-weighting later, or
   design tiers now?
