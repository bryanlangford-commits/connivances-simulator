# Fishing: "Feed the People" (first-pass concept spec)

Owner: Design Lead (game director). Card/economy numbers (fish stats, bait
stats, prices, Standing payouts) are owned by `tcg-designer` and deliberately
left as `TBD` here. This doc owns FEEL and FLOW: the catch loop, the reel
minigame, the screen flow, the narrative framing, and the back-out plan.

Status: concept, implementable now. Lightweight, Godot 4.x, built on the
existing menu/overlay patterns (`scripts/shop_menu.gd`, `scripts/main_menu.gd`).

Scope guardrail: this is an opt-in side diversion behind ONE button. It must be
removable with near-zero trace (see Back-Out Plan). Do not let it reach into the
match engine or MetaProgress core; it rides on top, the way the Shoppes does.

---

## 1. The catch loop (step by step)

One "cast" is one short round. Target 20-40 seconds start to finish. A session
is just repeated casts until the player backs out.

1. CAST. Player is on the Go Fishing screen with a slotted lure/bait (from the
   Tacklebox). One button: "Cast". Optional: a half-second aim/power tap, but
   first pass can skip this and just cast.
2. BITE. After a short wait (0.8-2.0s, slightly randomized so it is not
   metronomic), a fish bites. The fish is drawn from a difficulty-weighted
   random table influenced by the slotted lure (better/rarer bait shifts the
   table toward rarer, harder fish). The fish's `difficulty` (1..10) is the one
   number that drives the reel minigame. The player sees a brief "Something's
   biting!" tell (rod dips, splash, SFX) but NOT the fish identity yet.
3. REEL. The reel minigame runs (Section 2). This is the whole skill moment.
4. RESOLVE.
   - SUCCESS: fish is caught, a reveal card flips up (art + name + rarity),
     fish is added to the Tacklebox inventory. Short payoff beat.
   - FAILURE: "It got away." Line goes slack, fish escapes. Bait may be
     consumed (tcg-designer's call); no fish added.
5. CONTINUE. Player taps "Cast again" to loop, or "Done" to return to the
   Fishing hub. Nothing is auto-spent on exit; a session has no lose-state.

Design intent: minimal steps, no turn structure, no deck draw per cast. The
"deck" (Tacklebox) is configured BETWEEN casts in the hub, not mid-cast. Casting
is instant to re-enter so the loop stays tight.

Difficulty-over-time: the bite table escalates within a single session. Early
casts in a session pull from the easy end; each successful catch nudges the
table toward harder fish (a soft "the easy fish have been pulled from this spot"
ramp). Backing out and re-entering resets the ramp. This gives Bryan's "easy
early, hard later" with zero persistent state. Exact ramp curve is a tuning knob
(see Section 2) but the structure lives here; the fish table itself is
tcg-designer's.

---

## 2. The reel minigame (primary design: Tension Band)

A single, lightweight, fully implementable mechanic. One moving marker, one
safe band, one input. No physics, no multi-key combos.

### The picture

A vertical (or horizontal) TENSION track. On it:
- A SAFE BAND (a colored zone) that drifts up and down the track.
- A TENSION MARKER (the "line stress" indicator) the player controls.
- A CATCH METER that fills while the marker is inside the band and drains (or
  stalls) while it is outside.

```
  TENSION TRACK            CATCH METER
  +---+                    +--------------------+
  |   |  <- snap (too high)|##########          |  <- fill to 100% = caught
  |===|  <- SAFE BAND      +--------------------+
  |===|     (drifts)
  | o |  <- marker (player)
  |   |  <- slack (too low)
  +---+
```

### Player input (one button / one touch)

- HOLD reel (mouse down / touch down / hold a key): marker rises.
- RELEASE: marker falls (gravity).
That is it. The player feathers hold-and-release to keep the marker inside the
drifting band, like the classic "keep the bar in the zone" tension game. Works
identically with mouse, touch (phone target), and a single controller button
(Switch/PS5 targets). No drag-to-target needed here.

### Win / lose conditions

- WIN: Catch Meter reaches 100%. Fish caught.
- LOSE: either
  - Catch Meter hits 0% after having started (optional; first pass can make the
    meter only stall at 0, never auto-fail), OR
  - A LINE-TENSION FAIL: a separate "line integrity" value that drops while the
    marker is pinned hard against the top (over-reeling) or bottom (slack) ends
    of the track. Hit 0 line integrity and the line snaps, fish escapes.
- TIMEOUT (optional): a soft cap (e.g. 30s) so a stalemate ends as an escape.

First-pass simplest viable version: ONLY Catch Meter + Line Integrity. Marker
in band fills Catch Meter; marker jammed at an extreme drains Line Integrity.
Whichever hits its end first decides the outcome. This is two bars and one
button, and it already "works in harmony with how hard the fish is."

### How fish difficulty maps to parameters

`difficulty` (1..10) scales the band's behavior. All values are starting
suggestions; every one is a tuning knob.

| Parameter | Easy (d=1) | Hard (d=10) | Effect of raising it |
|---|---|---|---|
| Band height (% of track) | 40% | 14% | smaller target = harder |
| Band drift speed | slow | fast | zone harder to track |
| Band drift pattern | gentle sine | erratic/jittery, direction flips | unpredictable |
| Catch Meter fill rate (in band) | fast | slow | longer in-band time needed |
| Line Integrity drain (at extremes) | forgiving | punishing | less room for error |
| Marker gravity / rise accel | gentle | twitchy | harder to feather |

Map linearly or with a mild curve from d. Example (per-frame, 60fps, 0..1
normalized track), tunable:
- band_height = lerp(0.40, 0.14, (d-1)/9)
- drift_speed = lerp(0.15, 0.55, (d-1)/9)  (track units/sec)
- fill_rate   = lerp(0.9, 0.35, (d-1)/9)   (meter/sec while in band)
- integrity_drain = lerp(0.25, 0.7, (d-1)/9) (per sec while pinned at an extreme)
- erratic_factor = lerp(0.0, 1.0, (d-1)/9)  (0 = pure sine, 1 = random reversals)

### How Tacklebox reel/rod power helps (player counterplay)

The player's gear turns these knobs back in their favor. This is the "harmony"
Bryan wants: a strong enough reel/rod makes a hard fish feel fair. Gear effects
are the levers; the magnitudes are tcg-designer's to balance.

- REEL POWER: widens the effective safe band (band_height += reel_bonus) and/or
  raises Catch Meter fill rate. The core counter to small/fast bands.
- ROD: slows band drift (drift_speed -= rod_bonus) and/or raises Line Integrity
  ceiling so you can over-reel longer without snapping. The core counter to
  erratic/fast fish.
- LINE/REEL QUALITY: softens Line Integrity drain at the extremes (more
  forgiving edges).
- BOAT UPGRADE (meta, not per-cast skill): improves the BITE table (access to
  better spots / rarer fish) and/or grants a small flat band bonus. Think of it
  as the "where you fish" upgrade vs. the rod/reel "how you fish" upgrades.
- CONSUMABLE FISH (slotted from the Tacklebox): one-shot buffs for the next
  cast, e.g. "+band height this cast" or "re-cast if the line snaps." Keeps the
  caught-fish economy feeding back into the loop. Effects are tcg-designer's.

Net effect to implement: compute effective parameters as
`fish_param adjusted by gear_bonuses`, clamped to sane floors/ceilings (band
never larger than ~60% of track, never smaller than ~8%). The reel scene reads
one `difficulty` int and one `gear_bonuses` dictionary; it needs nothing else.

### Rough tuning knobs (one place to balance feel)

Expose as exported vars on the reel scene so feel can be tuned without touching
fish data:
- `track_length`, `band_height_easy/hard`, `drift_speed_easy/hard`,
  `fill_rate_easy/hard`, `integrity_max`, `integrity_drain_easy/hard`,
  `marker_rise_accel`, `marker_gravity`, `erratic_easy/hard`, `timeout_secs`.

### Edge cases (so QA has something concrete)

- Instant bail: player backs out mid-reel -> treated as fish escaped, nothing
  gained, bait handling per tcg-designer. No crash, no half-caught fish.
- d clamps: difficulty below 1 or above 10 clamps; band never degenerates to 0
  height or >60%.
- No bait slotted: either block Cast with a prompt ("Slot a lure first") or
  allow a bare-hook cast that only bites the easiest fish. Pick one; first pass =
  allow bare hook, easiest table only.
- Window resize mid-reel: track is a ratio of its container, so resize rescales
  cleanly; marker/band positions are normalized 0..1, not pixels.
- reduce_motion setting: drift still happens (it is the game) but disable
  decorative splash/shake; honor `Settings.reduce_motion` like the menus do.
- Rapid double-tap Cast: debounce; one bite per cast.

### Testability

- Headless/sim harness can drive the reel with a scripted input trace and assert
  outcome given (difficulty, gear_bonuses, input pattern). Deterministic if the
  drift RNG is seedable (add a `seed` param to the reel scene for tests).
- QA cases: d=1 with no gear should be winnable by a casual player in <15s; d=10
  with no gear should be near-unwinnable; d=10 with max reel+rod should be
  roughly as winnable as d=4 bare. Those three assertions define "harmony."

---

## 3. Screen flow / hub

Entry: a single "Fishing" entry point under the Shoppes/Town. It reads as a
Your Journey quest called "Feed the People." Implement as a CanvasLayer overlay
hub (same pattern as `shop_menu.gd`), with sub-screens swapped in place OR as
sibling overlays. Backing out of the hub returns to the Shoppes/Town, exactly
like the Shoppes' `closed` signal returns to the menu.

### Hub wireframe

```
+--------------------------------------------------------------+
|  [coin] 240 Standing            FISHING: Feed the People      |
|                                                              |
|   The people of Theipeann are hungry. Fill the nets.         |
|                                                              |
|     +----------------+   +----------------+                  |
|     |   GO FISHING   |   |   TACKLEBOX    |                  |
|     |  cast & reel   |   | fish, slot bait|                  |
|     +----------------+   +----------------+                  |
|     +----------------+   +----------------+                  |
|     |  BAIT MARKET   |   |  FISHMONGER    |                  |
|     | buy bait/rods  |   | sell fish/+++  |                  |
|     +----------------+   +----------------+                  |
|     +----------------+                                       |
|     | POLE & BOAT    |   (upgrades: can fold into Bait       |
|     |   upgrades     |    Market if we want fewer screens)   |
|     +----------------+                                       |
|                                                              |
|   < Back to the Shoppes                                       |
+--------------------------------------------------------------+
```

### Sub-screens

- GO FISHING: the catch screen (below). Shows the currently slotted lure and a
  big "Cast" button. "Done" returns to the hub.
- TACKLEBOX (your "deck"): view caught fish and owned gear; SLOT a consumable
  fish or a lure for the next cast; SELL fish for Standing (quick-sell lives
  here too, or defer selling entirely to the Fishmonger, designer's call).
- BAIT MARKET: buy baits/lures and rods with Standing. Tile grid, same tile
  pattern as the Shoppes (`_card_tile`). Prices TBD (tcg-designer).
- FISHMONGER: sell caught fish for Standing; sell/trade-in upgrades. The "cash
  out your haul" screen that closes the economy loop.
- POLE & BOAT UPGRADES: buy the per-cast power (reel/rod) and the meta power
  (boat -> better bite table). Can be a tab of the Bait Market to cut a screen.

### Catch screen wireframe

```
+--------------------------------------------------------------+
|  Lure: Glimmerworm        Rod: Oak Pole      [coin] 240      |
|                                                              |
|            ~~~~~~~  water / scene art  ~~~~~~~               |
|                                                              |
|      (during reel)        TENSION      CATCH                 |
|                            +---+     +-----------+           |
|                            |   |     |#######    |           |
|                            |===| <-- |           | LINE      |
|                            | o |     +-----------+ [|||| ]    |
|                            +---+                             |
|                                                              |
|   [ idle: CAST ]   /   [ reeling: HOLD to reel ]             |
|                                                              |
|   < Done (back to hub)                                        |
+--------------------------------------------------------------+
```

### Back-out behavior

- Every sub-screen has a Back that returns to the hub.
- The hub's Back emits `closed` and returns to whatever opened it (the Shoppes
  or the Town page), matching `shop_menu.gd`'s `closed.emit()` pattern. The
  caller just re-shows its page.
- Nothing is spent or lost by backing out at any depth. There is no commit on
  exit.

---

## 4. "Feed the People" framing (Your Journey glue)

Keep it light; lore-keeper can enrich later. One beat: Theipeann's larder is
thin, and a lord provides. Rather than marching to war, you walk down to the
water and fill the nets so your people eat through the season. Each haul is the
lord quietly doing the unglamorous work of keeping a village alive, the same
Giving-Tree spirit that earns Standing everywhere else in the game. Framed as a
Your Journey quest, it reads as "a peaceful chapter between the battles," which
gives the whole diversion a reason to exist without needing a villain. Suggested
copy for the hub subtitle: "The people of Theipeann are hungry. Fill the nets."
Rewards pay out in Standing so it ties cleanly into the existing currency and the
lord's reputation, no new resource needed. (Narrative canon and any tie to the
portal story: defer to lore-keeper / Bryan.)

---

## 5. Back-out plan (how to cut this with minimal trace)

Design the feature so deleting it is a near-no-op. Requirements for engineering:

1. ONE entry point. A single "Fishing" button, added in exactly one place
   (the Town/Shoppes page in `main_menu.gd`, guarded by a feature flag, e.g.
   `MetaProgress.feature_enabled("fishing")`). Removing the feature = flip the
   flag off; deleting it = remove that one button block.
2. SELF-CONTAINED SCENES/SCRIPTS. All fishing code lives under its own folder
   (e.g. `scripts/fishing/` and `scenes/fishing/`): the hub overlay, the catch
   screen, the reel widget, the three shop sub-screens. Nothing outside that
   folder should `import`/reference fishing types. The hub is instanced the same
   way `_shop_menu` is (one `preload().new()` + `add_child` + a `closed`
   connect). Cutting the feature = delete the folder + remove the one instancing
   block.
3. ONE PROFILE DATA KEY. All persistent fishing state (owned bait/rods, caught
   fish, boat level, slotted lure) lives under a SINGLE key in the profile save,
   e.g. `profile["fishing"] = { ... }`. No fishing fields scattered across the
   meta save. Removing the feature leaves one orphan key that is simply ignored;
   a cleanup pass can drop it. It must NOT touch the deck, card catalog, or
   match state.
4. STANDING IS THE ONLY SHARED CURRENCY. Fishing reads `MetaProgress.standing()`
   and spends/earns via the same grant/spend calls the Shoppes use. It
   introduces NO new currency and NO new match-engine hooks. This keeps the
   blast radius to "a button, a folder, and one save key."
5. NO ENGINE COUPLING. Fishing never changes a card, never enters the table
   scene, never alters a match. Like the Shoppes, it is pure UI over the meta
   layer. If fishing is deleted, a running game is bit-identical.

Acceptance for "removable": with the flag off, the build is indistinguishable
from today's. Deleting `scripts/fishing/`, `scenes/fishing/`, the one button
block, the one instancing block, and the `profile["fishing"]` key leaves no
dangling references and no QA regressions elsewhere.

---

## Open questions for Bryan / other designers

- tcg-designer: fish table + rarity, bait/rod/boat stats and prices, Standing
  payouts per fish, whether bait is consumed on a failed cast, and the magnitude
  of each gear bonus (band widen, drift slow, integrity).
- Does the session-ramp reset on exit (proposed) or persist per day/profile?
  (Proposed: reset on exit, zero persistent state, keeps it lightweight.)
- Fold Pole & Boat upgrades into the Bait Market (4 sub-screens) or keep them
  separate (5)? Proposed: fold, to cut a screen for the prototype.
- Horizontal vs vertical tension track: pick for the target devices (phone
  portrait may prefer vertical). Engineering/ux call.
