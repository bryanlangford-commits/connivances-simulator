# Fishing: Deck-Build, Drag-to-Cast, and Trophy Room (first-pass spec)

Owner: Design Lead (UX / flow). Loot odds, per-fish difficulty/rarity, bait
stats, Standing values, tome/trophy economy, and which fish are "trophies" are
owned by `economy-designer` and left as seams here (marked ECON). This doc owns
FLOW and FEEL for three new pieces bolted onto the existing fishing feature.

Status: implementable now, Godot 4.7, lightweight. Built on the current
`scripts/fishing/fishing_hub.gd` (CanvasLayer hub) + `fishing_logic.gd` (systems)
+ `data/fishing.json`. The Tension-Band reel minigame already exists and is
UNCHANGED; everything below feeds it the same two numbers it already consumes
(`fish.difficulty` + `reel_total`).

What changes vs today:
- The "auto-use best bait" step (`best_bait()` in `_begin_bite`) is replaced by a
  card-hand draw + play-one-card model.
- The single "Cast the line" button is replaced by a bespoke drag-to-cast gesture
  over a lake scene (the reel handoff is identical).
- A new Trophy Room screen is added to the hub.

Back-out discipline is preserved: still one folder (`scripts/fishing/`), one
entry button, one profile key (`profile["fishing"]`), Standing as the only
currency, no match-engine coupling. New state (deck/hand runtime is transient;
trophies persist under the SAME `fishing` key).

---

## 1. Card-hand draw model (replaces auto-use best bait)

### 1.1 Mental model

The tacklebox is now a DECK. At the start of an outing you shuffle your bait into
a deck and DRAW A HAND. Each cast you PLAY ONE bait card from hand; it sets the
Lure for that cast and is spent. Permanent gear (rod, reels, tackle) is your
PASSIVE stat line, applied to every cast, never drawn. The outing ends when you
run out of cards (or you choose to stop).

### 1.2 What is a card vs what is passive

| Thing | In the deck? | On play | Role |
|---|---|---|---|
| BAIT (bait_worm ... bait_portalmoth) | YES, 1 card per owned unit | consumed permanently (spent from inventory) | sets this cast's Lure |
| CONSUMABLE prize-fish (Glimmer Roe, etc.) | YES, 1 card per owned unit | consumed permanently | one-shot big Lure/Reel buff card |
| ROD (equipped, one) | NO | n/a | passive Lure + Reel every cast |
| REEL gear (Handline, Clinker, Brass) | NO | n/a | passive Reel every cast |
| TACKLE (bobber, sinker, chum bag) | NO (first pass) | n/a | passive Lure/Reel every cast |
| BOAT (equipped, one) | NO | n/a | scales hand size (see 1.5) + passive Lure |

Ruling: only consumable gear (bait + prize-fish) are cards. Permanent gear stays
exactly the passive line the current `passive_lure()` / `reel_total()` already
compute. This keeps the consumable/permanent split clean and matches the existing
economy (bait is rebought at the Bait Market).

Optional later variant (DO NOT build first pass, flagged for deckbuild depth):
promote high-end TACKLE into reusable "trick" cards that ARE drawn and played but
RESHUFFLE instead of being consumed (e.g. "this cast: +Lure, draw a card"). Keep
tackle passive for now to hold scope.

### 1.3 Consumed vs reshuffled (the ruling)

- Bait and prize-fish cards are CONSUMED PERMANENTLY when PLAYED. On play, decrement
  the owned count (same `consume_bait()` path today). They do not return to the
  deck or inventory.
- Cards still in HAND or DECK at outing end are NOT consumed; they stay owned. The
  "deck" is just a shuffled view of inventory for this outing; only played cards
  are spent. (Inventory is only decremented on play, so this falls out for free.)
- No in-outing reshuffle of played cards. Bait is a true consumable.

### 1.4 Deck build (step list for the programmer)

On entering Go Fishing (replaces `_enter_fishing()` cast-count setup):

1. Read the fishing blob.
2. Build `deck: Array[String]` = one entry per owned unit:
   - for each bait id with count N, append the id N times
   - for each consumable id with count N, append the id N times
3. Shuffle `deck` (seedable RNG so headless tests are deterministic, like
   `roll_fish`).
4. `hand: Array[String] = []`; draw up to HAND_SIZE (1.5) from the top of `deck`.
5. If the whole inventory is empty (no bait, no prize-fish): allow a BARE-HOOK
   outing of a fixed small number of casts (suggest 3) with Lure from passive gear
   only, so a broke player is never locked out. (Matches today's "bare hook =
   easiest table" edge case.)

### 1.5 Hand size and boat scaling

HAND_SIZE is UX/flow (owned here), derived from the equipped boat. Reuse the
existing `boat.casts` field as the hand-size lever (rename the concept, not the
JSON key, to avoid data churn):

| Boat | boat.casts (today) | Hand size (new meaning) |
|---|---|---|
| The Dock | 1 | 3 |
| Rowboat | 2 | 4 |
| Skiff | 3 | 5 |
| Trawler | 4 | 6 |

First-pass mapping `hand_size = boat.casts + 2`. Numbers are tunable; the lever
(bigger boat = bigger hand = more choice per cast) is the design. Bigger boats
also keep their existing passive Lure bonus. ECON may re-tune the exact hand
sizes; the +2 offset and monotonic-increase are the flow guarantees.

Why hand size and not a cast cap: more cards in hand = more baits to choose among
each cast = better ability to match bait to the water. That is the boat upgrade
fantasy ("a bigger boat lets you work more lines"). The outing LENGTH is bounded
naturally by how much bait you brought, not a separate counter.

### 1.6 The cast loop (step list)

1. Hand shows up to HAND_SIZE bait/prize cards. Player SELECTS one card.
2. Player casts it (Section 2 drag gesture). The selected card is the one PLAYED.
3. On splashdown, the played card is consumed and its Lure/Reel is added to passive
   gear for THIS cast: `lure = passive_lure + played_card.lure`,
   `reel = reel_total + played_card.reel`. (Prize-fish cards carry a Reel bonus;
   bait carries Lure.)
4. `roll_fish(blob, lure, depth, rng)` picks the fish (depth from drop location,
   Section 2; ECON owns how depth skews the table). Reveal "something's biting".
5. The existing Tension-Band reel runs on `fish.difficulty` + `reel`. UNCHANGED.
6. Resolve (caught / escaped). Caught fish goes to the tacklebox; trophies also
   mount (Section 3).
7. DRAW BACK UP: draw 1 from `deck` into `hand` if `deck` is non-empty (refill
   toward HAND_SIZE).
8. If `hand` is empty AND `deck` is empty, the outing ENDS (show a "the fish have
   stopped biting, head back" beat). Otherwise loop to step 1.
9. Player may hit "Done" to end the outing early at any idle moment. Unplayed cards
   stay owned.

### 1.7 Edge cases

- Empty inventory: bare-hook outing, fixed 3 casts, passive Lure only (1.4 step 5).
- Single card in hand: selectable and castable normally; after play, refill from
  deck if any.
- Prize-fish card played: consumed like bait; its one-shot Reel/Lure applies to
  that cast only. (Replaces today's "slot a consumable" flow; slotting is gone,
  you just play it as a card.)
- Back out mid-cast (before splashdown): card returns to hand, not consumed.
- Back out mid-reel: fish escapes, card already consumed (it was played at
  splashdown), nothing gained. No half-states.
- Deck larger than hand: normal; you simply have a long outing.
- Window resize / re-entry: hand/deck are runtime-only; re-entering reshuffles a
  fresh deck from current inventory.

### 1.8 Testability (QA hooks)

- Deterministic deck with a seeded shuffle: given inventory + seed, assert draw
  order.
- Play a card: assert inventory count decremented by exactly 1 and the cast Lure =
  passive + card.
- Outing end: assert outing ends exactly when hand and deck are both empty; assert
  unplayed cards are NOT decremented.
- Bare-hook: empty inventory yields exactly 3 casts with passive-only Lure.

---

## 2. Drag-to-cast UX (bespoke, not the combat drag)

Reuse the drag-to-attack FEEL thematically, but DO NOT touch the match scene's
drag code. Build a self-contained gesture inside the fishing overlay with a
dedicated Control + `_gui_input`/`_input`. No match/table dependency.

### 2.1 The lake scene (Go Fishing screen, re-skinned)

```
+----------------------------------------------------------------+
|  Lure 7   Reel 4        FISHING: Feed the People     [coin] 240 |
|                                                                |
|   ~~~~~~~~~~~~~~~~~~  DEEP  (harder / rarer)  ~~~~~~~~~~~~~~~~   |
|   ~~~~~~~~~~~~~~~~~~~~~~~~~~ LAKE ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~   |
|   ~~~~~~~~~~~~~~~~  (drag line here, release = splash) ~~~~~~   |
|   ~~~~~~~~~~~~~~~  SHALLOWS  (easier / common)  ~~~~~~~~~~~~~~   |
|   ============================  shore  ======================= |
|                       \                                        |
|                        \  <- line follows pointer while held   |
|                      [POLE]                                     |
|   +------+ +------+ +------+ +------+ +------+                  |
|   | Worm | |Anchvy| | Frog | |G.grub| | Roe* |   <- HAND        |
|   +------+ +------+ +------+ +------+ +------+                  |
|            (selected card lifts)        *prize-fish card        |
|                                                                |
|   < Done (back to hub)                                         |
+----------------------------------------------------------------+
```

- The LAKE is the big central area (the thematic analog of the combat board).
- A shallow->deep gradient runs shore (bottom, near pole) to far (top): bottom =
  SHALLOWS, top = DEEP.
- The POLE sits at the bottom center, where the combat attack icon would live.
- The HAND of bait/prize cards fans along the bottom, like the combat hand.

### 2.2 The gesture (step list)

1. SELECT: player taps a card in hand. It lifts/highlights and becomes the "nocked"
   bait. (A cast cannot start with no card selected, unless bare-hook outing, which
   auto-nocks an empty hook.)
2. PRESS: player presses and holds on the POLE (or on the lifted card). Drag begins.
3. DRAG: a line (a simple `Line2D` from the pole tip to the pointer) follows the
   pointer across the lake. The zone under the pointer highlights (SHALLOWS or
   DEEP) with a one-line preview tag ("Shallows: calmer, common catch" /
   "Deep: rough water, rarer catch"). The nocked card rides the pointer as a hook.
4. RELEASE over the lake = SPLASHDOWN at that point: play a splash FX, CONSUME the
   nocked card, record `depth` = normalized 0..1 from the splash Y (shore=0 shallow,
   far=1 deep), and hand off to the reel (2.4).
5. RELEASE outside the lake (on shore, on the hand, off-screen) = CANCEL: no cast,
   card returns to hand un-consumed, drag line clears.

Debounce: one bite per cast; ignore a second press while a reel is active.

### 2.3 Drop-location effect (optional, recommended, cheap)

- `depth` (0..1) is passed into `roll_fish` as a bias parameter alongside `lure`.
- SHALLOWS (low depth): skew toward lower difficulty / commoner fish; safer, faster
  bite. DEEP (high depth): skew toward higher difficulty / rarer fish; riskier.
- SEAM: the MAGNITUDE of the skew (how much depth shifts the bite table and rarity)
  is ECON's. This doc only defines that depth exists, is 0..1, and that deeper =
  harder+rarer. First-pass fallback: if ECON hasn't tuned it, `depth` is ignored
  and every drop behaves identically; the gesture still works.
- Keep it to two readable zones for the prototype (shallows/deep) even though depth
  is continuous under the hood.

### 2.4 Handoff to the existing reel (unchanged)

On splashdown, call the existing path with the chosen card and depth:
`lure/reel` computed per 1.6 step 3 -> `roll_fish(blob, lure, depth, rng)` ->
reveal bite -> existing `reel_params(fish.difficulty, reel)` -> the current
Tension-Band `_process` loop. The reel widget, its tuning, and its win/lose logic
are untouched. The drag only replaces the "Cast the line" button press and adds
the card-play + depth inputs.

### 2.5 Input backends (targets: PC / Switch / PS5 / iPhone)

- Mouse: button-down on pole, move, button-up. (`InputEventMouseButton` +
  `InputEventMouseMotion`.)
- Touch: identical with `InputEventScreenTouch` + `InputEventScreenDrag`.
- Controller / accessibility fallback (two-tap, no drag): select card with the
  d-pad; press A to nock; a reticle appears on the lake; move it with the stick;
  press A to splashdown. Same outcome, no drag required. Needed because console
  targets have no pointer and some players cannot drag.
- Honor `Settings.reduce_motion`: keep the functional line/reticle, drop decorative
  splash/shake.

### 2.6 Edge cases

- Release on the shore line / hand / outside window: cancel, card un-consumed.
- Lightning taps (press+release instantly on the pole): treat as a cancel, not a
  zero-distance cast (require the pointer to be over the lake at release).
- No card selected: pressing the pole does nothing (or nocks the bare hook in a
  bare-hook outing).
- Resize mid-drag: lake zones are container-relative Rects; depth is normalized, so
  it rescales cleanly.

### 2.7 Testability

- Simulate press(pole) -> move(x,y) -> release and assert: over-lake release
  consumes the card and starts a reel with the expected depth; off-lake release
  cancels and leaves the card in hand.
- Assert depth mapping: release at the shore edge -> depth ~0; far edge -> depth ~1.

---

## 3. Trophy Room

A prestige/cosmetic display of TROPHY fish the player has landed. Which fish are
trophies and any value/record stat are ECON's; this doc owns the flow and layout.

### 3.1 Entry

- Add a tile to the Fishing hub: "Trophy Room - your mounted catches." (Later,
  optionally a Town entry; same overlay.)
- It is a hub sub-screen like Tacklebox/Market, with a Back to the hub.

### 3.2 Data (one key, back-out clean)

- Trophy state lives under the SAME `profile["fishing"]` blob, new sub-key
  `trophies: { fish_id: {count, best, first_caught} }` (shape is a suggestion;
  `best`/record stat is ECON's call, may be omitted first pass).
- SEAM: whether a given fish is trophy-eligible is an ECON flag (e.g. `trophy:true`
  on the fish entry, or a separate id list in `fishing.json`). The room reads that
  flag; this doc does NOT enumerate trophy fish.

### 3.3 Mount flow (step list)

1. On a successful reel resolve, if the caught fish is trophy-flagged:
   - if first catch of that species (or a new `best` record, ECON's rule): show a
     brief "New Trophy mounted!" beat on the result screen.
   - write/update `trophies[fish_id]`.
2. The fish now appears LIT in the Trophy Room grid.
3. Non-trophy fish behave exactly as today (tacklebox, sellable at the Fishmonger).
   A trophy fish may also be sellable as a duplicate (ECON's call); the mounted
   record persists regardless of selling spares.

### 3.4 Layout (wireframe)

```
+----------------------------------------------------------------+
|  TROPHY ROOM                 7 / 13 mounted        [coin] 240   |
|  The hall of your greatest catches.                            |
|                                                                |
|   +--------+  +--------+  +--------+  +--------+                |
|   | [FISH] |  | [FISH] |  | shadow |  | [FISH] |               |
|   | Trout  |  | Pike   |  |  ???   |  | Carp   |               |
|   | x3     |  | best 8 |  |        |  | x1     |               |
|   +--------+  +--------+  +--------+  +--------+                |
|   +--------+  +--------+  +--------+  +--------+                |
|   | shadow |  | [FISH] |  | shadow |  | shadow |               |
|   |  ???   |  | Warden |  |  ???   |  |  ???   |               |
|   +--------+  +--------+  +--------+  +--------+                |
|                                                                |
|   < Back to the hub                                            |
+----------------------------------------------------------------+
```

- One PLAQUE slot per trophy-eligible species (count from the ECON flag/list).
- MOUNTED: fish art + name + optional record (best size / count), rarity-colored
  frame, lit. UNCAUGHT: a shadow/silhouette with "???" as a collection goad.
- Header: "N / TOTAL mounted" progress. Optionally a prestige sum later.
- Tapping a mounted plaque opens a detail popover: large art, name, flavor
  (lore-keeper later), record stat, first-caught marker. Display only.

### 3.5 Rules

- Trophy Room is DISPLAY ONLY. No selling here (prestige, not economy). Selling of
  spare/duplicate fish stays at the Fishmonger.
- A fish can be both a sellable catch AND a trophy (sell spares, keep the mount) if
  ECON flags it so; the mount is independent of inventory count.
- Empty state: if no trophies yet, show all shadows + "No trophies yet. The biggest
  fish are still out there."

### 3.6 Edge cases / testability

- Catch a trophy twice: `count` increments, `best` updates per ECON rule, only one
  plaque.
- Non-trophy fish never create a plaque.
- Delete/back-out: `trophies` is one sub-key under `fishing`; removing the feature
  orphans it with everything else. No external references.
- QA: assert catching a trophy-flagged fish writes the plaque and bumps the N/TOTAL
  header; assert a non-flagged fish does not.

---

## 4. Seams summary (who owns what)

Design Lead (this doc): hand size + boat->hand mapping, consumed-vs-reshuffled
ruling, the cast loop, the drag gesture + cancel/handoff, input backends, Trophy
Room flow and layout.

economy-designer (ECON): bait/fish/prize numbers, depth-to-table skew magnitude,
which fish are trophy-flagged and any record/value stat, Standing payouts, tome
economy. All marked ECON above.

Unchanged: the Tension-Band reel widget and its tuning (`reel_params`,
`fishing.json > reel_tuning`), the back-out discipline (one folder, one button,
one `fishing` profile key, Standing-only, no match coupling).
