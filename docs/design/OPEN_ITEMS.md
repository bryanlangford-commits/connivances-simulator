# Open Items & Triage

Living backlog for the Connivances Godot client. Updated 2026-11-28. Checked-off /
shipped work is listed at the bottom for reference so we don't re-raise it.

## Triage decisions (2026-11-28, Bryan)

- **Replayable taxonomy CONFIRMED:** LEFT = story quests, one-and-done, log onto the
  left as the player finishes them; RIGHT = bulletin board = the replayable exploration
  quests (difficulty tiers / better rewards), stay on the board.
- **A1 two-column polish** — APPROVED.
- **A2 test-harness fix** — SHIPPED 2026-11-29 (commit 3d9193b). game_state.gd now
  reaches MetaProgress by /root node lookup; the 7 broken engine tests (vp, repair,
  castle, treant x2, match_save_vp, pvp) pass headless again. Full suite 92/93; the
  one fail (test_card_fit_rules_v65) is an unrelated headless font-metric boundary.
- **A3 bulletin quests** — APPROVED: stub in up to 5, with **a lot of variance**.
- **B (all)** — directions approved; will comment after playing. Cave §9 (B2): go with
  the recommended defaults for now, correct after playing.
- **B3 Phase 4 leftovers** (fold Long Winter / Conjurer Duel) — leave as-is for now.
- **B4/B6 early-shop curation** — YES, build it (weight first rotations to simpler,
  starter-adjacent cards).
- **B5/B7 Standing emblem** — fine as-is, fix later.
- **C1 Phase 5 Cave** — APPROVED, on deck (next big build).
- **C2 Phase 6 War Chest** — APPROVED to try. NEW: add chest-like cards; explore a
  **trapster / trickster** mechanism for the chest minigame instead of forcing
  auspice-tumbler style minigames (they can break immersion — do not shoehorn them).
- **C3 PvP** — explore **couch co-op from localhost FIRST**, and prioritize it IF it
  makes the network + lobby code reusable for later online PvP.
- **D1 art** — Bryan's, will circle back. **D2 canon** — discuss later.
- **STILL OPEN:** mission-brief pacing refinement — current = empty board revealed +
  beat + cards float; option (b) = board visibly fades/loads in on Begin first. Bryan
  to pick.

## Campaign screen — agreed vision (2026-11-28)

Two-sided Campaign page over the living Theipeann map (BUILT). How it should grow:
- **RIGHT = Bulletin Board:** the quests available "from town," **up to 5 slots**.
  Currently 3 areas (Cave, Forest, Cliffs). Needs room/design to scale to 5.
- **LEFT = Your Journey:** story quests, **loading completed ones onto the left as
  the player finishes them**, EXCEPT the replayable ones. Plus The Town (Shoppes +
  Your Deck) and Game Modes.
- **TO DEFINE (gates both):** the **replayable taxonomy** — which quests are
  one-and-done *story* (logged on the left) vs **replayable** (difficulty challenges /
  better rewards), and the reward + anti-farm model. Same thread as the Phase 4 replay
  question below.

## A. Ready to build (no decision needed)
- **A1. Two-column polish:** title centering over the pair, left/right height balance,
  narrow-window stacking (mobile), confirm "Bulletin Board" header name.
- **A2. Test-harness fix:** DONE 2026-11-29 (commit 3d9193b). See the Triage block
  above and the `test-harness-autoload-debt` memory (now marked resolved).
- **A3. 4th/5th bulletin quest:** board should hold up to 5; we have 3. Filler or wait.

## B. Needs a decision from Bryan (gated)
- **B1. Replayable taxonomy** (see vision above) — the key one; unblocks the left-side
  journey log AND replay rewards.
- **B2. Cave of the Owlbear §9 questions** (`CAVE_OF_THE_OWLBEAR_PACK.md`): fork depth;
  trap = combat or puzzle; confirm free to open; confirm 18 + chest reward numbers;
  does the bold path pre-wound the boss.
- **B3. Phase 4 leftovers:** fold Long Winter / Conjurer Duel into the campaign?
- **B4. Early-shop curation:** weight the first rotations toward simpler, starter-adjacent
  cards so new players aren't disoriented? (Bryan was "playing with it.")
- **B5. Standing emblem:** bloom "reads well for now," will want new art later. Parked.

## C. Bigger features (sequenced, mostly gated on B)
- **C1. Phase 5 — real Cave of the Owlbear:** SHIPPED 2026-11-29 (commit e215237),
  built autonomously overnight on Bryan's "no approval boundaries" go. 4 stages +
  two-phase boss replace the placeholders; all three new seams in (pre-stage path
  choice via briefing-choices, ordered typed-trap disarm with quarter-rate mismatch,
  rising clocks). Chapter N naming in briefings. Full suite 95 pass, 1 unrelated.
  Built to the §9 defaults. **NEEDS BRYAN:** playtest for difficulty/feel; the
  numbers are first-pass. Tuning knobs (all one-liners): beast/boss HP, clock
  lengths (Gloom 4/8/12, Winding 6, Frenzy 4), Camp/Lantern/Waystation integrity,
  the bold-path gift (-4 wound + Camp 12). Art is Bryan's (named placeholders in
  place; absent art falls back to text tiles). Deeper per-stage encounter variance
  and a lore-keeper polish of the stage briefings are optional follow-ups.
- **C2. Phase 6 — War Chest** forge/open ceremony. **Spec drafted 2026-11-30:**
  `ITEMS_FORGE_AND_TROPHIES.md` folds Bryan's Q2 vision (boss-drop components + rarity model,
  a per-lord item inventory, a Blacksmith that forges Trophy cards from HIDDEN recipes, Trophies
  that feed the Trophy Room and still cost to deck) into this phase, with the War Chest as the
  drop source. Open decisions + phased, headless-testable build plan are in that doc.
- **C3. PvP networked match** — the stated "next big thing"; far future.
- **C4. Riddle / puzzle gate mini-game** (Bryan idea 2026-11-29): a pixel-image riddle
  with a text-entry field in a cave hallway. Pass = advance; fail = the hallway closes
  (detour / cost), NOT a run-ender. Fits the cave's puzzle vein (Fork choice, Snare
  disarm) as a change of pace from combat. **Design guidance (agreed):** keep it a SOFT
  gate so "the internet just has the answers" barely matters (googling saves nothing when
  failure only costs a detour). **v1:** hand-curated riddle bank (lore-keeper writes them
  in-voice, a seepage-sphinx asking its price), seeded per run so no repeat / no single
  pat answer; fuzzy text matching (lowercase, trim, synonym list). Offline, no backend.
  **v2 (optional, flagged):** AI-backed, a fresh riddle per encounter with semantic
  answer-judging, which actually kills the datamine problem; network dependency + API
  cost + latency, so it needs a feature flag and an offline fallback to the v1 bank.
  **OPEN:** confirm soft-gate failure cost (detour vs integrity vs skip-with-loss); is
  v1 enough to ship, with v2 as a later upgrade.

## D. Bryan's side (art / canon)
- **D1. Phase 5 art:** Owlbear (two states), Waystation / Lantern / beast cards, the
  Deadfall trap, cave interior states.
- **D2. Canon rulings pending:** antivenom; Falla vs Fallah (lore pipeline).

## FTUE pass (2026-12-02, Bryan during playtest)
Shipped (Godot, committed): **Profiles above Campaign** on the landing menu; **per-lord
onboarding** (teaching "seen" flags namespaced per profile, cleared on erase, so every new
lord is taught fresh); **Shoppes hidden until Welcome is finished** and the first Standing is
earned; a one-time **"what is Standing" intro** card after the reward, funneling to the
Shoppes; **Skip/Done redundancy** removed on single/last tour cards. Also fixed the
campaign-pointer leak (fresh lord no longer dumped into the cave) and the Waystation /
Trigger-Stone art swap.

Open from this pass:
- **FTUE-1. Deckbuilder gist card (pending Bryan's copy approval).** A one-time "what is a
  deckbuilder" explainer as the FIRST card of the first mission (just-in-time). The Legend
  lesson already exists and fires per-lord now; this is the higher-level framing above it.
- **FTUE-2. Dirty-word filter on profile names.** Only meaningful with online play (not
  started). Build alongside PvP, not now.
- **FTUE-3. Your Deck gating (decision).** The Shoppes now hides pre-Welcome; Your Deck still
  shows for a fresh lord. Keep it visible (inspect the starter) or hide both until Welcome?
- **FTUE-4. Legend copy nit.** `_show_legend_lesson` says "glowing green King's Note" but the
  affordance gleam is gold. Reconcile the word once the gleam/teaching-highlight colors are settled.

## Shipped 2026-11-30
- **Cave structure + trap art** placed: lantern, camp, flooded_gallery, waystation,
  deadfall_rope, deadfall_weight (plus all 8 monsters the day before). **Still need from
  Bryan:** `rope_bridge` and `deadfall_stone` art; a call on image 151 (a ruined-homestead
  mood piece, likely a loss screen / story beat, not a cave slot); and confirm the best-guess
  waystation (146) and deadfall_weight (147) mappings.
- **Shoppes Power-tiered pricing TURNED ON** (was built but fed an empty rating table, so every
  card sat at its rarity base). `card_cost` now nudges by Power and clamps into a per-tier band
  (common 6-10, uncommon 12-18, rare 24-40, signature 45-75). First-pass ratings generated from
  card stats (tools/gen_power_ratings.gd), then a **tcg-designer pass** (verdict: model right,
  ratings were inverted). Raised the payoff cores the stat-proxy under-rated (w11/w9/w8/b8/a8/a9,
  bg8 Dojo, falla), lowered vanilla food (f2/f3/f4, bg1). That farm fix also un-hid three basic
  Farmer cards from the new-player early shelf (it hides power>3). Commits 14ddcfe + the badge
  fix d777393. **Open (Bryan's call):** low-tier Power nudges (1-3 Standing) sit below the flat
  12 add-to-deck fee, so at common/uncommon Power reads as a quality pip more than a price lever;
  raise price_k 0.15 -> ~0.25 if you want low-tier prices to actually swing.
- **Shoppes Standing badge** now refreshes live on each buy (was stale until shop close).
- **Deck-not-reflecting diagnosis:** the deck builder enforces legality (min/max/dup caps), so an
  edited deck is always legal and IS applied when a chapter starts fresh (quest board / Press On).
  The symptom is the **Resume / Continue** buttons reloading the prior in-memory/saved game with
  its already-dealt deck. DECISION NEEDED: is that acceptable (resume = same game), or should
  leaving to town after a stage clear the live game so Resume can't dangle on a stale chapter?
- **Doc staleness (tcg-designer flagged):** `cards/SHOP_ECONOMY_PHASE3B.md` still cites the old
  **16** Welcome grant and **deck max 30**; live code is **30** and **50** per the 2026-11-27/28
  rulings. design-lead should sync the doc so QA doesn't build on the old numbers.

## Shipped 2026-11-29
Test-harness autoload fix (A2, commit 3d9193b). Two card-effect bugs from
playtest (commit a2f9bb3): **Expediter (b4)** now rushes a bought building into
play (choice: field or discard; -2 DEF + Expediter attached, net neutral), and
**Siegeman (w5)** now unlocks Siege buildings (Ballista etc.) its "You may buy
Siege this turn" promised. Both were flavor-text only before.
More playtest polish (commits b73b6c5, 7b1bd5a): **The Risen interlude** (a
reusable story-interlude pop-out; fires when Death falls and the Four rise;
lore-keeper copy); **Siegeman siege-repair hammer** cue (matches the Groundskeeper
farm hammer); **Long Winter win reward** = repeatable 10 Standing + a rare ~8%
spoils bonus (15), with a lore-keeper victory card that seeds replayability (the
Four return "without reasons").

More cave polish (2026-11-29, uncommitted pending playtest): **Marrow-Hound reskinned to the
Marrow-Stag** (a gaunt bone-pale stag; id/art_id stay `marrow_hound`). **Three quick cave wins:**
Walls + Trophy Room (bg5) dropped from the cave building market (new `market_filter` keys
`building_exclude_subtypes` / `building_exclude_ids`; a Wall already in the lord's own deck can
still be drawn, since routing the batter through walls was parked by design call); **per-chapter
Standing 2 -> 4** (cave `stage_reward`; the v90 test now derives the value from the data so tuning
it again won't break the test); and an end-card **"Press On" / "Return to Town"** choice after each
won chapter (Press On carries the area context forward so the next stage records and pays; a cleared
area shows only Return to Town). Monster art placed for all 8 beasts (see `art/_CAVE_ART_NEEDS.md`).
Still open on the cave: deadfall + structure art; the riddle gate (C4); the items/forge/trophy
system (the Q2 vision); the Waystation canon ruling (Theipeann-built waystation at the Weeping
Hollow, pending lore-keeper).

### Open from these (Bryan's call, not blocking)
- **Tumbler / War Chest ceremony (Phase 6):** the rare Long Winter "spoils" roll
  currently pays bonus Standing as a placeholder. Swap to the real chest/tumbler
  ceremony when Phase 6 lands. Reward hook (victory_bonus_*) already in place.
- **Replayability lock:** Long Winter is repeatable now (Play Again + pays every
  clear). When the bulletin-board taxonomy decides what's locked/unlocked, the
  mode-win reward plumbing (grant_mode_win repeatable vs one-time) is ready.
- **Lore-keeper parked rulings:** Risen window title ("The Four Rise as One" vs
  "The Risen"/"The Resurrection"); Long Winter scope (Theipeann the village vs the
  wider kingdom). See docs/design/narrative/risen_interstitial.md.

## Shipped this session (ref, 2026-11-27/28)
Two bug fixes (Welcome completion + reward; profile-delete resume); shop face
(faction tiles, art, cost, Power pips, hover preview) + rotating stock + card Power;
deck-edit costs both ways; Standing badge (Giving Tree emblem); living world map;
mission-brief beat; THE TOWN on the Campaign page; two-column Campaign split; Usurp
refresh fix; Groundskeeper hammer; forced Hwacha; Exorcist Dispel chip; Summoner's
Plight "A Reprieve" ending + end-card fit; Welcome reward 16 -> 30.

## Multiplayer: packet size and join messages (fixed overnight 2026-12-20, waiting for Bryan's OK)

Built in a separate copy, `Connivances_Godot/overnight_2026-12-20`, not committed. Network protocol 5.

- **Packet size.** The v4 build sends packets of up to 1392 bytes; Tailscale carries 1280. Windows normally splits
  them. Where the network drops them instead, the friend sits in the lobby and their table never opens (reproduced
  with a relay that drops oversized packets). The copy sends everything in pieces of 1192 bytes or less.
- **Failed join** no longer leaves the friend on an empty table screen.
- **Wrong version / seat closed** is now what the friend reads, instead of "The host left the table".
- Rivals' deck lists are no longer sent to every friend.
- Test: `tests/test_net_small_packets_v135.gd`.

## Conquest's tribute does nothing (proven 2026-12-20, needs Bryan)

In The Long Winter, Conquest takes 2 Influence at the end of your turn, and the next turn's income replaces it. Four
turns with and without him give identical Influence. Most Influence comes from cards you play, so taking it at the
start of a turn would often find nothing either. Options: he takes the first 2 Influence you earn each turn, or the
first card you buy each turn costs 2 more. Either makes the mode harder.

## Monster bonuses: BUILT 2026-12-20

Network protocol 4, so older friend zips are refused. See MONSTER_RUSH_AND_ABILITIES.md. The designer's caution, to
watch with real people: they change who gets killed first, but won't make anyone refuse a 4 VP kill they can afford.

## Fishing gear: QA pass and fixes (overnight 2026-12-20, waiting for Bryan's OK)

Built in a separate copy, `Connivances_Godot/overnight_fishing`, not committed. Test: `tests/test_fishing_gear_v136.gd`.

- **Fixed:** reels and tackle are one of each (seven Chum Bags used to tempt every fish in the lake and earn up to
  +10.7 Standing per worm); spares in old saves are paid back in full. Rods and boats stay yours and re-equip free.
  The strain warning comes much sooner on big fish. Text that misdescribed the gear.
- **Tables consolidated (note 8):** one Tackle Shop page for everything you buy, the Fishmonger for everything you sell.
- **QA verdict (simulated players):** boats matter most. Reels mostly save seconds until difficulty 11. Rods are
  overpriced and their aim bonus can't be felt. Lure matters at thresholds. Anchovy and Spring Frog are rarely worth it.

**Decisions for Bryan:**
1. Should fishing earn Standing? A full kit earns about +2.7 per worm, because Perfect strikes are nearly automatic and
   Prime fish sell double. Perfect share of the strike window, slower player, full kit: 40% (today) 96% Prime and +2.8;
   30% 50% and +1.4; 20% 14% and +0.6. Quick players still get 100% Prime at all three.
2. Give rods their own job (cast distance, as in the v3 spec)?
3. Cut Anchovy and Spring Frog?
4. The Drowned King: 0% for slower players with every kit, 16% at best for quick ones. Intended?
5. Leaving and re-entering rerolls the lake for free. Keep?

## Multiplayer round limit: probably not needed (measured 2026-12-20)

480 four-player matches with stand-in humans ended in 6 to 21 rounds, all by closing the Portal. 300 AI-only matches ended by
round 26, nearly all won by the monsters, because the AI plays poorly against the Portal. Nothing came near round 40.
