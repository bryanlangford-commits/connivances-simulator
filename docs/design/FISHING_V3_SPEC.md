# Fishing v3 Spec

Owner: Design Lead. Status: ready to build, first-pass numbers. Answers Bryan's ten playtest notes on Fishing v2 (built 2026-12-17, commit 3dcad37).
Grounded in: `scripts/fishing/fishing_hub.gd`, `fishing_logic.gd`, `fish_fight.gd`, `lake_view.gd`, `fish_art.gd`, `data/fishing.json` (Godot repo, `C:\Work\claude code\Connivances_Godot\connivances`).
Seams: prices and payouts are first-pass and need an `economy-designer` pass (marked ECON). Pirate crew name and encounter flavor are placeholders for `lore-keeper` (marked LORE).

---

## Summary

Fishing v3 makes every piece of gear do one thing you can see. Your **Rod** sets **Power** (how far you cast), your **Reel** sets **Strength** (how hard you fight), your **Lure** sets the size of a **circle** that pulses out from the bobber and calls fish in, your **Bait** sets which **size** of fish will bite, and your **Boat** sets your **Reach** (how far out you can row) and **Hull** (how much punishment it takes). You aim by pointing at the water and releasing when a ghost bobber slides onto your mark. The bobber now stays out until something takes it, and bait is only spent when a fish actually bites. You can troll the line home for a bigger circle and a self-setting hook. Big fish live far out, and a long line from the dock makes them fight harder, so a boat you actually sit in (and row around the lake) is the real upgrade. Out past the shallows, three rare encounters can find you: **Pirates** (a casting duel), the **Dragonfish** (a fight with fireballs), and the **Kraken** (five tentacles trying to eat your boat). Losing one sinks your boat and your unbanked catch, but repairs are cheap and the first one is free. The look moves from glossy app UI to ink wash on rice paper, framed like a hanging scroll, so it sits beside the card art and can later stand as one booth in a carnival of mini-games.

---

## The kit at a glance (what the player learns)

| Slot | Stat | One-line rule | Shows on screen as |
|---|---|---|---|
| Rod | Power | How far you can cast, in yards. | The cast lane's length and its yard ticks |
| Reel | Strength | How hard you fight a hooked fish. | Reel speed, how fast the fish tires, room before a snap |
| Lure | Lure | The circle that calls fish to your bobber. | A ring pulsing out from the bobber |
| Bait | Size | The biggest fish that will bite. Spent only when a fish takes it. | Gold ring vs grey ring on each shadow |
| Boat | Reach, Hull | Reach: how far out you can row. Hull: hits before you sink. | Your boat on the water, a dashed reach arc, hull pips |

Six numbers, one per slot (the boat has two). No stacking, no mixed-stat tackle, no hidden multipliers.

---

## Lake geometry (used by every section)

- The lake is measured in **yards**. Out from the dock: `Y` from 0 (dock) to 100 (far shore). Side to side: `X` from -80 to +80.
- Conversion to the existing normalized coordinates: `x_norm = 0.5 + X / 160`, `depth = Y / 100`. This matches v2's `dx * 1.6` distance scaling, so `dist_yards = 100 * sqrt(((x1 - x2) * 1.6)^2 + (d1 - d2)^2)`.
- Zones: **Shallows** Y 0-30, **Midwater** Y 30-65, **The Deep** Y 65-100. Draw zone names and yard ticks (every 10 yd, labelled at 20/40/60/80) down the left margin of the lake.
- The angler stands at the dock end (X 0, Y 0) or sits in the boat wherever it is. "Line out" always means the yards from the angler to the bobber or fish.
- Species keep their v2 `depth` field as their home: `home_Y = depth * 100` (Minnow 15, Trout 30, Perch 35, Carp 40, Bass 45, Pike 55, Falla's Koi 60, Catfish 70, Sturgeon 80, Eel 85, Lake Warden 90, Leviathan 97). Spawn at `home_Y +/- 12`.
- Shadows per outing: **8** (3 Shallows, 3 Midwater, 2 Deep), plus 1 glint at 45%. A zone only holds species that live there and are within the v2 tier cap. If nothing qualifies, that slot stays empty (early players see an empty Deep, which is honest: they cannot reach it yet). A landed fish is replaced by a new spawn in the same zone (v2 behaviour).

---

## 1. Lure is a circle (note 1)

**Decision.** Lure stops being a hidden gate number and becomes a visible radius around the bobber. Little lure, little circle; big lure, big circle. The "who will bite" job moves to Bait Size (section 8), so each stat has one meaning.

**What the player sees.**
- While aiming, a faint dotted circle rides on the ghost bobber at full Lure radius, so you see the water you will cover before you cast.
- Once the bobber lands, an ink ring **pulses** out from it every 2.0 s: it grows from 0 to the full radius over 1.2 s (ease-out) and fades from 50% to 0% alpha. A dotted boundary circle at the full radius stays at 25% alpha the whole time.
- Fish inside the circle that like your bait get a gold ring. Fish inside the circle that want bigger bait get a grey ring and a small label ("wants Large bait").

**Rules and numbers.**
- `Lure = lure_item.lure + (1 if trolling)`.
- `radius_yd = 6 + 2 * Lure`. Bare Hook (Lure 1) = 8 yd, Feather Spinner (3) = 12, Silver Spoon (5) = 16, Glimmer Fly (7) = 20, Glimmer Fly while trolling = 22.
- A fish is **in the circle** if `dist_yd(bobber, fish) <= radius_yd + 1.5 * fish.size` (bigger bodies poke into the circle sooner; v2 `size` runs about 0.6 to 2.1).
- On each pulse, eligible fish in the circle (bait Size big enough, not currently spooked) roll to **commit**, biggest first. First success commits; only one fish is committed at a time.
  - Commit chance per pulse by fish size class: Small 0.80, Medium 0.65, Large 0.50, Grand 0.35. Trolling adds +0.15.
- **Curiosity drift:** eligible fish between `radius` and `1.75 * radius` steer toward the bobber at 1.0 yd/s on top of their normal wander. Patience pays.
- A committed fish swims to the bobber at Small 5, Medium 4, Large 3.5, Grand 3 yd/s, then the bite sequence (section 2) starts.

**Edge cases.**
- Two fish in the circle: the biggest eligible one rolls first. A Grand bait in a circle holding a minnow and a sturgeon goes after the sturgeon first, but can still end up with the minnow.
- Glints (treasure snags) commit on the first pulse that reaches them, no bait check.
- Circle overlaps the shore or dock: fine, it just covers less water.
- Data: `loot.brackets[].min_lure` in `fishing.json` no longer means anything in v3. ECON to retire or re-key it to Bait Size.

**Tests:** Q1, Q3.

---

## 2. The bobber stays out (note 2)

**Decision.** The bobber sits until a fish takes it or you bring it in. Bait is only used up when a fish actually bites. Early clicks are never punished. The strike window and the fight's warning beats get longer.

**What the player sees.** Cast lands, the circle pulses, shadows drift, one turns and comes in. The bobber bobs once or twice (nibbles), then gets yanked under (the take). Click. If nothing is coming, you can wait, troll, or right-click to reel in and keep your bait.

**Rules and numbers.**

| Beat | v2 | v3 |
|---|---|---|
| Wait with nothing in range | 2.0 s, then bait lost | Up to 60 s. At 60 s the line auto-retrieves: "Nothing's biting here. Try another spot." Bait **kept**. |
| Reel in by choice | not possible | Right-click, or the "Reel in" button, any time before a take. Bait kept. 0.6 s retrieve. |
| Nibbles before the take | none | 1 (40%), 2 (40%), or 3 (20%) nibbles, 0.9 to 1.5 s apart. Small bob plus a small ring. No input needed. |
| Clicking during nibbles | spooked the fish | Starts trolling (section 3). No penalty. |
| Strike window (the take) | 0.85 s easy to 0.42 s hard | `window_s = lerp(1.30, 0.65, (difficulty - 1) / 12)` |
| Perfect strike | first 45% of window | first 40% of window |
| Missed the take (too slow) | fish spooked and gone | Fish steals the bait (**bait spent**), swims 10 yd off, and is eligible again after 5 s. "It stole the bait. It'll be back." |
| When bait is spent | on every cast | Only on a take (hooked or stolen) |

Fight timing tweaks (in `fight_tuning`, read by `FishFight.params_for`): `tele_easy 0.9`, `tele_hard 0.55` (was 0.7 / 0.4), `slack_easy 3.5`, `slack_hard 2.0` (was 2.8 / 1.5). Everything else in the fight is unchanged.

**Edge cases.**
- Out of all bait on entering Go Fishing: grant 5 Garden Worms once per entry, "You dig a few worms out of the bank." Nobody is ever locked out.
- Back to hub with the bobber out and no take: bait kept.
- Back to hub mid-fight: the fish escapes, bait already spent (v2 rule, unchanged).
- A take arrives at the same frame as a right-click reel-in: the take wins.

**Tests:** Q8, Q9.

---

## 3. Trolling (note 3)

**Decision.** Yes. Hold to troll the bait home. Fish are drawn to movement, so the circle grows by one Lure step and pulses faster, and a fish that takes a moving bait hooks itself. The trade: you give up the Perfect strike and your soak time shrinks as the bobber comes in.

**Input.** Hold left mouse button or Space while the bobber is out and no take is underway. Release to stop.

**Rules and numbers.**
- Bobber moves straight toward the angler at **4 yd/s**. Line drawn taut; the bobber leaves a small V-wake.
- Lure +1 (radius +2 yd). Pulse interval 2.0 s becomes **1.0 s**. Commit chance +0.15. A committed fish chases at +50% speed.
- **Auto-hook:** if a take happens while you are holding, it hooks with a normal strike (never Perfect).
- Trolling shortens the line, so the fight that follows is easier (see the long-line rule in section 5). That is an intended synergy.
- When the bobber gets within 3 yd of the rod tip it is retrieved with the bait kept.

**Edge cases.**
- Trolling during nibbles is fine; the fish keeps coming.
- Trolling through a glint: it commits as normal.
- Trolling never moves the boat.

**Tests:** Q2.

---

## 4. Cast accuracy: point, hold, release on your mark (note 4)

**What was wrong.** In v2 the landing X is the mouse X (read on press and while charging) and the landing depth is the power meter. The dashed aim line points from the rod tip to a spot that keeps moving as the power changes. So the line suggests one place and the bobber goes to another.

**Decision.** Direction comes from where you point. Distance comes from the power timing. Both are drawn on one line, and you see exactly where it will land before you let go.

**What the player sees and does.**
1. Move the pointer over the water: a small ink **X** (your mark) sits under the pointer, and a solid **cast lane** runs from your rod tip through the X out to your rod's full Power, with yard ticks every 10 yd.
2. **Press and hold:** the direction locks (moving the mouse now does nothing). A **ghost bobber** slides out along the lane from your feet to full range and back (ping-pong). It carries the faint Lure circle (section 1) and a **landing ring** that shows your scatter.
3. When the ghost is within 2 yd of your X, the X fills in with ink: that is the "now" cue.
4. **Release:** the bobber flies to the ghost's spot, plus scatter.

**Rules and numbers.**
- The mark is clamped to `Power` yards from the angler. If you point past it, the X sits at the end of the lane and turns grey ("out of reach").
- Ghost travel: 0 to full Power in **1.2 s**, then back.
- Scatter radius: `scatter_yd = 1.5 + 4.5 * (cast_dist / Power)^2`. The landing is a uniform random point in that disc. Casting at the edge of a rod's range is sloppy; a stronger rod is accurate at the same distance. That is how accuracy comes from Power without a second stat.
  - Example: a 30 yd cast with the Cane Pole (Power 30) scatters 6.0 yd; with the Rimesteel Rod (Power 65) it scatters 2.5 yd.
- Pointer to lake: `depth = (near_y - py) / (near_y - (horizon_y + 18))`, `x_norm = px / width`. `to_px` has no side-to-side squeeze, so this inverse is exact.
- Accessibility option "Steady cast" (settings): the ghost stops on your X automatically, scatter x1.5. Required for console and touch later.

**Edge cases.**
- Press and release instantly: casts at near-zero distance. Treat a release under 2 yd as a cancel (no cast, nothing spent).
- Pointer leaves the lake while holding: direction is already locked, release still casts.
- Casting toward the shore from a boat is allowed; the landing is clamped to the water (Y >= 2).
- Window resize mid-hold: the lane is recomputed from normalized coordinates; the locked direction holds.

**Tests:** Q4, Q10.

---

## 5. Distance, depth, and the long line (note 5)

**Decision.** Keep the power challenge. Bigger fish already live farther out (their home Y), and now a long line makes any fish fight harder. From the dock you can reach midwater fish with a good rod, but you fight them at the end of a lot of line. From a boat you row close and fight them on a short line. That is why boats matter.

**Rules and numbers.**
- `line_out_yd` = yards from angler to bobber at the moment of the hook.
- **Long-line penalty** added to the fish's difficulty for the fight only:

| Line out | Penalty |
|---|---|
| 0 to 30 yd | +0 |
| 30 to 45 yd | +1 |
| 45 to 60 yd | +2 |
| over 60 yd | +3 |

- `fight_difficulty = fish.difficulty + penalty` (FishFight already accepts up to 16).
- Fight starting distance: `start_distance = line_out_yd / 60` (replaces v2's depth-based start). The spool stays 1.35, which is 81 yd: a big fish hooked at 65 yd has very little spool left to run, which is the "fights off lines from the dock" feeling Bryan described.
- The fight HUD "Line out" readout uses `distance * 60` yards (was `* 40`).

**Who can reach what** (angler at the dock, full Power, before scatter):

| Rod (Power) | From the dock you reach | Typical penalty at that range |
|---|---|---|
| Cane Pole (30) | Minnow, Trout | +0 |
| Ash Rod (40) | + Perch, Carp | +1 |
| Fenwood Rod (52) | + Bass | +2 |
| Rimesteel Rod (65) | + Pike, Falla's Koi | +2 to +3 |
| any rod | Catfish, Sturgeon, Eel, Warden, Leviathan, all trophies | need a boat |

**Edge cases.** Trolling before the take shortens `line_out` and lowers the penalty. A spooked fish that comes back later uses the line length at its own take.

**Tests:** Q6, Q7.

---

## 6. A boat you sit in (note 6)

**Decision.** Owning a boat changes where you fish from. The angler sits in a drawn boat on the water, you row it around within your Reach, and your catch rides in a **creel** until you row home. The Dock is still free and still the safe place to fish.

**What the player sees.**
- Outings start with the boat tied at the dock (Y 3). The angler sits in it (seated silhouette, same straw hat).
- A dashed arc on the water marks your Reach from the dock.
- **Rowing:** drag the boat to a spot (the boat follows at **10 yd/s** with oar strokes), or use W/A/S/D. You can only row while your line is in.
- A small creel icon on the hull shows the count of fish aboard.
- "Row home" button: rows to the dock and banks the creel. "Back to the hub" does the same instantly.

**Boats** (full table in section 8):

| Boat | Reach | Hull | Look (procedural) |
|---|---|---|---|
| The Dock | 0 | none | plank pier, angler standing (v2) |
| Rowboat | 40 yd | 10 | short round hull, two oars |
| Skiff | 65 yd | 16 | longer hull, short mast with furled sail |
| Trawler | 90 yd | 24 | wide hull, small cabin, net boom |

**Rules.**
- **Creel:** fish landed on a boat outing go to the creel, not the Tacklebox. They bank to the Tacklebox when you reach the dock or leave Go Fishing. Logbook entries, first-catch bounties, and records are written at the moment of landing and are never lost.
- Dock outings bank straight to the Tacklebox (as v2).
- **Hull:** shown as pips. Damage only comes from encounters (section 7). Any damage short of sinking is repaired for free at the end of the outing.
- Draw scale: the boat and angler use `max(depth_scale, 0.7)` so they stay readable near the horizon. If that still reads too small at 80+ yards, see Open Question 7 (camera follow).

**Edge cases.**
- Dragging the boat past Reach: it stops on the arc.
- Dragging onto a shadow: fine, fish swim under boats. Rowing within 6 yd of an uncommitted fish spooks it 10 yd away (a light "don't row over your fish" lesson).
- Switching boats: buy or equip at the Boatwright between outings only.
- A wrecked boat cannot be equipped until repaired (section 7).

**Tests:** Q7, Q12, Q14.

---

## 7. Random encounters (note 7)

Three encounters, each built on one core skill so they feel different:

| Encounter | Core skill it tests | Main input |
|---|---|---|
| Pirates | the cast | aim and power-cast at their sails, click ropes |
| Dragonfish | the reel fight | hold Space to reel, click fireballs |
| Kraken | reflexes and reading telegraphs | click tentacles, hold to brace, click the eye |

### 7.0 Shared rules

**Gating and odds** (all in `fishing.json > encounters`, all tunable):

| Encounter | Requires | Rolled | Chance |
|---|---|---|---|
| Pirates | boat at least 25 yd from the dock, 4+ casts this outing, lifetime catches 10+ | each cast landing | 1.5%, +0.5% per Large, Grand, or Prime fish in the creel, cap 4% |
| Dragonfish | boat, bobber landed 50+ yd from the dock, lifetime 12+ | each hook | 2% (replaces the hooked fish) |
| Kraken | boat at least 65 yd out (Skiff or Trawler), bobber 70+ yd out, lifetime 24+ | each cast landing | 1.5% |

- Never from the Dock.
- At most **one encounter per outing**.
- **Grace:** none in your first 3 boat outings ever. None in the outing right after an encounter. None for 2 outings after a wreck.
- Roll order on a cast landing: Kraken, then Pirates. Dragonfish rolls on the hook.
- Target: an encounter in about 1 of every 4 or 5 boat outings that go past the shallows. QA verifies with a sim (Q11).
- QA/Town debug: a "Summon encounter" panel behind the existing town QA button, one button per encounter, ignores gating.

**Encounter stage.** Encounters play on a close-up stage drawn over the lake (a new `encounter_view.gd` Control): the boat side-on, low and centered, with water and sky behind. Same ink-wash style. Hull pips top-left, creel count top-right, a "Cut the line" or choice banner when relevant. The first time each encounter appears, its teaching beat (section 9) pauses the stage.

**Simulation.** Each encounter is a pure `RefCounted` sim like `fish_fight.gd`: `setup(params, rng)`, `step(delta, input)`, readable `state`. `input` = `{clicks: [Vector2], holding: bool, cast_landed: Vector2 or null}`. This lets headless bots play them for QA.

**Losing the boat (the fair sting).**
- **Wreck:** Hull reaches 0. The boat sinks, the angler swims to shore (a short comic beat), the outing ends, and the **creel is lost**. Bait in the Tacklebox, gear, Logbook, bounties, and Standing are untouched.
- The boat becomes **Wrecked**. The **Boatwright** repairs it for **40% of its price** (Rowboat 10, Skiff 24, Trawler 48 Standing). **Your first repair ever is free.**
- You keep every boat you have bought. While one is wrecked you can still use another, or the Dock.
- Considered and rejected: insurance (a recurring buy decision that is mostly bookkeeping) and "buy a whole new boat" (too harsh when Standing comes in 6 per fight). ECON to confirm the 40%.

**Rewards summary** (ECON to confirm; for scale, a campaign fight pays 6 Standing and the Skiff costs 60):

| Encounter | Win | First-ever win bonus | Partial loss | Full loss |
|---|---|---|---|---|
| Pirates | 10 Standing + 2 treasure rolls | "Pirate's Flag" trophy | Robbed: the 2 most valuable creel fish | Wreck |
| Dragonfish | the Dragonfish (sells 20, Prime 40) | Logbook page + 10 Standing bounty | It escapes (bait spent) | Wreck |
| Kraken | 12 Standing + 1 treasure roll | "Kraken's Beak" trophy and 20 Standing instead of 12 | Thief tentacle took creel fish; or it gives up at 120 s (no reward) | Wreck |

New trophies join the Trophy Room set (prestige: Flag 3, Beak 5).

---

### 7a. Pirates: "A sail on the water" (LORE: crew name placeholder "the Brackwater Crew")

**Fantasy.** Lake raiders spot a fat creel. Run, pay, or rip their sails out with your own fishing line.

**Phase 0: Approach (10 s).** A low black sail appears on the horizon, a horn sounds, and a banner offers three choices. No choice in 10 s means Fight.

| Choice | What happens |
|---|---|
| Row for the dock | Auto-row home at 10 yd/s. Pirates start 25 yd behind you at 16 yd/s. Reach within 10 yd of the dock first and you escape clean. Works from roughly 50 yd out or closer; from deeper water they catch you and it becomes a Fight. |
| Pay the toll | They take your single most valuable creel fish (or 2 of your best bait if the creel is empty) and sail off. Ends peacefully. |
| Stand and fight | Phase 1. |

**Phase 1: Fight.**
- Their longboat holds **25 to 35 yd** from you and slides side to side at 3 yd/s.
- **Your attack (the cast):** their boat has 3 rigging knots, each a 3 yd target ring. Use the normal cast (section 4): aim, hold, release. A landing within 3 yd of a knot hooks it and **rips that sail**. No bait is used. Your rod's scatter applies, so Power matters here.
- **Grapples:** every 5 s (first at 4 s) a grappling hook arcs over (1.2 s flight, visible) and catches your rail, leaving a rope between the boats. Each attached rope adds **+8% boarding per second**. **Click a rope twice** to cut it.
- **Cannon:** every 9 s their swivel gun fires for **2 Hull**. It cannot be dodged. Hull pips double as "shots you can take": Rowboat 5 shots (45 s), Skiff 8 (72 s), Trawler 12 (108 s). This is a clean race: rip three sails before they sink you.

**Outcomes.**
- **Win:** 3 sails ripped. They drift off; you pick up the chest they dump.
- **Robbed:** boarding meter hits 100%. They take the 2 most valuable creel fish (or 3 best bait) and leave. Boat intact.
- **Sunk:** Hull 0. Wreck.

**Telegraphs.** Grapple: a thin arc and a dark hook silhouette. Cannon: a puff of smoke and a 1 s fuse spark on their deck before each shot. Ripped sail: it tears and flaps.

**Edge cases.** Casting while a rope is attached is allowed (that is the juggle). If the creel is empty, Pay the toll takes bait; if you have no bait either, they laugh and leave (no loss). A cast that misses lands in the water and is reeled in automatically after 0.6 s.

---

### 7b. The Dragonfish: "That is no fish"

**Fantasy.** The koi that climbed the waterfall and became a dragon. You hooked it. It does not want to be hooked. (LORE: tie to Falla's Koi is an option for lore-keeper.)

**Reveal.** It starts as a normal hook from midwater or deeper. 1.5 s into the fight it breaches: a long whiskered koi-dragon, the line glows. Banner: "That is no fish." A **Cut the line** button (X key) is always available.

**The fight.** Runs on `FishFight` at difficulty **12** (no long-line penalty on top), tire rate x0.8, plus two overlays:

| Overlay | Telegraph | If ignored | Counter |
|---|---|---|---|
| Fireball | Every 5 to 7 s (not during a leap) it surfaces and spits an ember that arcs toward the boat over 1.6 s, with a target ring on the hull | 2 Hull, and the line is scorched: snap point drops by 0.05 (from 1.0, floor 0.85) | Click the ember (40 px tolerance) to douse it |
| The Leap | At 66% and 33% stamina it leaps clear of the water for 2.0 s | The line goes slack; tension falls twice as fast; if tension stays under 0.08 for 1.0 s it throws the hook | Keep reeling (hold) through the leap. When it lands, a surge follows after a 0.4 s "!" |

**Input.** Reel with **Space** (recommended) or by holding on the water. A left click on an ember always counts as a douse, never as reeling.

**Outcomes.**
- **Landed:** the Dragonfish goes in the creel (sells 20, Prime 40; Prime uses the v2 rule). First landing: Logbook page and 10 Standing bounty.
- **Escaped** (snap, throw, spool, or Cut the line): gone, bait spent.
- **Sunk:** Hull 0 from fireballs. Wreck. A Rowboat (10 Hull) sinks after 5 missed embers; a typical fight throws 6 to 9.

**Engineering note.** `FishFight` needs two small hooks: a `snap_at` parameter (default 1.0) and a `force_slack(seconds)` call for the leap.

---

### 7c. The Kraken: "Something huge is under you"

**Fantasy.** Your boat is the snack. Five tentacles, each with its own trick. Cut off three and its eye comes up to look at you: that is your chance.

**Telegraph (3 s).** Water around the boat goes black-indigo, bubbles rise, the boat rocks, low drum hits. If your line is out, it is cut (bait kept). No escape once it starts.

**Phase 1: Tentacles.** Five tentacles rise around the boat at fixed slots (far left, left, back, right, far right). A scheduler starts a new attack every **2.5 s**, at most 2 acting at once, never the same tentacle twice in a row. One click on a tentacle = one hit (0.15 s click cooldown so spam does not win).

| Tentacle | Telegraph | If ignored | Counter | HP |
|---|---|---|---|---|
| **Slammer** | Lifts high over 1.8 s, tip turns vermilion, its shadow grows on the deck | Slams: **3 Hull** | 2 hits during the lift cancel the slam (the hits count toward HP) | 3 hits |
| **Grabber** | Tip coils on the rail for 0.8 s | Wraps the hull: **1 Hull every 1.5 s** until removed | Press and hold on it for 1.2 s to pry (1 pry = 1 HP) | 2 pries |
| **Thief** | Crawls along a dotted path to the creel over 4.0 s | Steals your most valuable creel fish (or 2 best bait), retreats, tries again after 10 s | 3 hits before it arrives | 3 hits |
| **Inker** | Ink sac swells for 1.5 s | Sprays an ink blot over about 35% of the stage for 5 s (hides telegraphs) | 1 hit pops the sac harmlessly | 2 hits |
| **Sweeper** | Winds back for 1.2 s; a vermilion arc shows its path across the deck | **2 Hull** and you are stunned 0.8 s (clicks ignored) | **Hold the button at impact to brace**: 0 damage. It rests on the rail for 2 s after a sweep: only then can you hit it | 3 hits |

**Phase 2: The Maw.** When 3 tentacles are severed, the rest sink away and the eye and beak rise beside the boat. A vermilion ring closes around the boat over **8 s**. The eye shifts along the waterline every 1.5 s. **Click the eye 6 times** before the ring closes: the Kraken is driven off (Win). If the ring closes: it bites for **6 Hull**, sinks back, one severed tentacle regrows, and Phase 1 resumes with attacks every 2.0 s. Phase 2 returns at 3 severed again.

**Time limit.** At 120 s the Kraken loses interest and leaves. No reward; you keep your boat and creel. "It lets you go. This time."

**Damage budget** (design target, QA confirms with bots in Q12/Q13): a careful player takes about 4 to 8 Hull, a struggling one 10 to 16. Skiff (16) should survive most fights; the Trawler (24) is the comfortable boat for Kraken water.

---

## 8. Consolidated gear (note 8)

**What changes.** v2 had 6 categories, 23 items, stacking counts, and items that gave two stats (reels and tackle and rods all added "reel"; rods, tackle, boats, and bait all added "lure"). v3 has 5 slots, one stat per slot, one equipped item per slot, no stacking.

**Removed:** the Tackle category (Cork Bobber, Lead Sinker, Chum Bag), consumable prize fish (Glimmer Roe, Barrel of Chum, Lanternfish) and slotting, stacking multiple reels, the boat `casts` field, the card-hand draw (replaced by a bait tray; see Open Question 1), Anchovy and Portal Moth baits.

### The gear table (ECON: prices first-pass)

**Rods: Power (max cast range, yards)**

| Rod | Power | Buy |
|---|---|---|
| Cane Pole | 30 | starter |
| Ash Rod | 40 | 20 |
| Fenwood Rod | 52 | 45 |
| Rimesteel Rod | 65 | 90 |

**Reels: Strength (feeds `FishFight.params_for` as the `reel` argument)**

| Reel | Strength | Buy |
|---|---|---|
| Handline | 3 | starter |
| Clinker Reel | 6 | 14 |
| Brass Reel | 9 | 30 |
| Rimesteel Winch | 12 | 60 |

Existing per-point fight coefficients (`reel_gear_speed 0.035`, `reel_gear_strain 0.008`, `reel_gear_tire 0.02`) stay as a starting point. If Q5 shows a tier step is not felt, raise them; do not add a second stat.

**Lures: Lure (circle radius = 6 + 2 x Lure yards)**

| Lure | Lure | Radius | Buy |
|---|---|---|---|
| Bare Hook | 1 | 8 yd | starter |
| Feather Spinner | 3 | 12 yd | 12 |
| Silver Spoon | 5 | 16 yd | 30 |
| Glimmer Fly | 7 | 20 yd | 60 |

**Bait: Size (biggest fish that will bite; spent only on a take). Sold in bundles.**

| Bait | Size | Bites | Bundle | Buy |
|---|---|---|---|---|
| Garden Worm | Small (1) | common fish | x5 | 3 |
| Silver Shiner | Medium (2) | up to uncommon | x3 | 6 |
| Spring Frog | Large (3) | up to rare | x3 | 12 |
| Glowgrub | Grand (4) | everything, incl. signature and trophy fish | x2 | 18 |

Fish size class comes straight from rarity, so no new fish data: common = Small, uncommon = Medium, rare = Large, signature and trophy = Grand. Rule: `bait.size >= fish_class`. Junk and glints need no bait check.

**Boats: Reach and Hull**

| Boat | Reach | Hull | Buy | Repair after wreck |
|---|---|---|---|---|
| The Dock | 0 | none | free | n/a |
| Rowboat | 40 yd | 10 | 25 | 10 (first repair free) |
| Skiff | 65 yd | 16 | 60 | 24 |
| Trawler | 90 yd | 24 | 120 | 48 |

**Starter kit:** Cane Pole, Handline, Bare Hook, The Dock, 10 Garden Worms, 3 Silver Shiners.

**Shops.** "Bait Market" becomes the **Tackle Shop** (bait, lures, rods, reels). "Fishmonger" becomes **Fishmonger and Boatwright** (sell catch, buy and repair boats). One row per item, showing its single stat and what it unlocks in plain words ("Reach 65: the Deep is yours").

**Bait tray (replaces the hand).** Under the lake, one card per bait type you own, with a count badge, sorted Small to Grand. Click a card to put that bait on the hook (only while the line is in). The baited card lifts. Default: the biggest bait you own.

### Data shape (suggested)

```json
"gear": {
  "rod":  [{"id": "rod_cane", "name": "Cane Pole", "tier": 1, "power": 30, "buy": 0}],
  "reel": [{"id": "reel_handline", "name": "Handline", "tier": 1, "strength": 3, "buy": 0}],
  "lure": [{"id": "lure_bare", "name": "Bare Hook", "tier": 1, "lure": 1, "buy": 0}],
  "bait": [{"id": "bait_worm", "name": "Garden Worm", "size": 1, "bundle": 5, "buy": 3}],
  "boat": [{"id": "boat_rowboat", "name": "Rowboat", "tier": 2, "reach": 40, "hull": 10, "buy": 25, "repair": 10}]
}
```

Plus new blocks `cast`, `soak`, `troll`, `ring`, `long_line`, `encounters`, each holding the numbers in sections 1 to 7. Keep rod and boat ids from v2 so equipped items carry over.

### v2 to v3 save migration (run once, idempotent, flag `v3_migrated`)

| v2 holding | v3 result |
|---|---|
| Equipped rod / boat | Same id, now with v3 stats. Boat is "owned". |
| Reels (any counts) | Equip the best reel owned. Refund 50% of the buy price of every extra unit. |
| Cork Bobber | Becomes Feather Spinner (owned). |
| Chum Bag | Becomes Feather Spinner if not already owned, else refund 10. |
| Lead Sinker | Refund 12. |
| Consumables (Roe, Chum, Lanternfish) | Refund their v2 sell value (6 / 8 / 12). |
| Anchovy | Garden Worm 1:1. |
| Portal Moth | Glowgrub 1:1. |
| Worm, Shiner, Frog, Glowgrub | Unchanged counts. |
| Caught, log, trophies, lifetime | Unchanged. |

---

## 9. Teaching dialog (note 9)

Uses the existing purple developer-tip voice: `game_tour.gd` steps with `"dev": true`, a `target` spotlight, `placement`, and a one-time `mark_keys` flag. Short beats, second person, plain. A "How to fish" button on the lake re-runs the basics at any time.

### 9a. Basics (key `fish3_basics`): first time you open Go Fishing in v3

| # | Title | Target | Body |
|---|---|---|---|
| 1 | Your rod sets your Power | Power chip | Power is how far you can cast. The Cane Pole reaches 30 yards. Better rods reach farther, and they land truer too, because you are not straining at the edge of their range. |
| 2 | Point, hold, release | the lake | Point at the water where you want your bobber. Press and hold: a ghost bobber slides out along the line. Let go when it sits on your mark. The ring around it shows how close you will land. |
| 3 | Bait decides who bites | bait tray | Small bait for small fish, all the way up to Grand bait for the giants. A gold ring on a shadow means it will take your bait. Bait is only used up when a fish actually takes it. |
| 4 | Your lure is the circle | bobber ring | The circle pulsing out from your bobber is your Lure. Fish inside it come take a look. Bigger Lure, bigger circle. Fish near the edge get curious too, so a little patience pays. |
| 5 | Wait for the pull | bobber | A little bob is just a nibble. When the bobber gets yanked under, click. Click fast for a Perfect strike, your best shot at a Prime catch. Too slow and it steals the bait, but it will be back. |
| 6 | Troll it home | bobber | Hold the button while your bobber is out to troll it back. Fish love movement: your Lure grows while you troll, and a fish that takes a moving bait hooks itself. You give up the Perfect strike for it. |
| 7 | Your reel sets your Strength | Strength chip | Hold to reel. When the fish turns, ease off. More Strength reels faster, tires fish sooner, and gives you more room before the line snaps. The more line you have out, the harder it fights. |

### 9b. Boats (key `fish3_boat`): first outing in any boat

| # | Title | Target | Body |
|---|---|---|---|
| 8 | You are on the water | the boat | Drag your boat to row it. Reach is how far from the dock you can go. The big fish live out in the deep, and a short line makes them far easier to land. |
| 9 | The creel | creel icon | What you catch out here rides in your creel until you row home. Your Logbook counts it the moment it lands. |
| 10 | Mind your Hull | hull pips | Out past the shallows the lake is not always friendly. If your Hull hits zero, the boat sinks with the creel aboard. The Boatwright will patch it, and your first repair is free. |

### 9c. Encounters (one-time, pause the stage; keys `fish3_pirates`, `fish3_dragonfish`, `fish3_kraken`)

- **Pirates:** "Run, fight, or pay. To fight, cast at the knots on their sails: three rips and they are dead in the water. Click a grappling rope twice to cut it before they pull alongside. Their cannon will not stop, so be quick."
- **Dragonfish:** "Hold Space to reel and use the mouse to douse its fireballs. When it leaps, keep reeling or the line goes slack. You can always cut the line and live to fish another day."
- **Kraken:** "Click the tentacles to hack them off. Hit a rising one twice to stop the slam. Hold the button to brace when one sweeps. Cut off three and its eye comes up: strike the eye before the ring closes."

### 9d. Shop tooltips (static, not a tour)

- Rod: "Power: how far you can cast."
- Reel: "Strength: how hard you can fight."
- Lure: "Lure: the size of the circle that calls fish to your bobber."
- Bait: "Size: the biggest fish that will bite. Used up only when a fish takes it."
- Boat: "Reach: how far out you can row. Hull: how much it can take before it sinks."

---

## 10. Art and feel direction (note 10)

**What reads as AI-made today:** emoji icons on tiles and HUD (fishing hook, worm, scales, trophy), smooth glossy gradients, gold rings and outlines on everything, rounded dark-blue app panels with drop shadows, constant-speed drifting, white text with outlines laid over the scene, and green/red status colors. None of that exists in the card art.

**Direction:** ink wash on rice paper, framed like a hanging scroll. A little cute is welcome (round straw hat, a small cat in the boat), but the hand should show.

### Palette (replace `GOLD`, `GREEN`, `RED`, `BLUE` constants in the fishing scripts)

| Name | Hex | Use |
|---|---|---|
| Rice paper | #EDE4CF | panels, tags, result card, scroll margin |
| Paper shade | #D9CCAE | hover, pressed, dividers |
| Sumi ink | #1F1D1B | lines, text on paper, fish shadows (at low alpha) |
| Night indigo | #1E2A3F | the Deep, sky top |
| Indigo | #33476A | Midwater |
| Wash blue | #6F8198 | Shallows |
| Moss | #5E6B45 | reeds, far shore |
| Ochre | #B48A3C | dusk band, wood, success text (replaces bright gold) |
| Persimmon | #C66A3D | warm accents: lantern, Perfect strike flash |
| Charcoal | #3A3633 | dock, hulls |
| **Vermilion** | #C8322A | **the one accent**: bobber cap, danger telegraphs, hanko seal |

Vermilion rule: in calm play only the bobber cap is vermilion. Encounters may add telegraphs; nothing else ever uses it.

### Line and shape

- **Brush strokes:** one helper, `draw_brush(points, w_max)`, builds a polygon strip whose width tapers `w = w_max * pow(sin(PI * t), 0.6) + 0.4` along the stroke, with +/-0.3 px jitter from a fixed per-stroke seed (so it never shimmers). Use it for the shoreline, reeds, dock planks, hulls, fish outlines, tentacles, and UI dividers. The fishing line itself stays a plain 1 px ink line.
- **Ripples and the Lure circle:** broken rings, 3 arc segments with 20 to 40 degree gaps, tapered ends. Never a perfect closed circle.
- **Fish shadows:** ink blots. Draw the silhouette 3 times at +/-1.5 px offsets and 15% alpha, then the core at 35%. No eye on shadows.
- **Lit fish** (Logbook, result card, the fight): ink outline plus a flat color wash offset 2 px from the outline (woodblock misregistration). No belly gradient.
- **Water shader:** three flat tone bands by zone with soft 12 px edges, a paper-grain value noise multiplied at 6%, and faint horizontal brush streaks drifting at 0.5 px/s. Remove specular highlights and smooth vertical gradients.
- **Sky:** three flat wash bands (night indigo, indigo, ochre at the horizon), not a gradient.

### Motion

- Decorative motion on twos: reeds, shore, sky, idle fish wiggle, and the cat update at **12 fps** (`t_dec = floor(t * 12) / 12`). Gameplay motion (bobber, ghost bobber, power, fight, tentacle telegraphs) stays smooth at full frame rate so timing is fair.
- Fish move in slow arcs and **pause** for 1 to 3 s, then move again. No constant drift.
- No bouncy overshoot easing. Splashes are a broken ring plus 3 ink droplets, 0.6 s.

### Framing and UI

- **Hanging scroll frame** around the lake: 18 px rice-paper margin, 10 px ochre-brown silk border, wooden rollers top and bottom (charcoal, 14 px tall, extending 12 px past the sides). This is also the natural "booth" frame if fishing becomes one carnival game among many.
- **HUD chips** are paper tags (square corners, a punched hole and a string line): "Power 30", "Strength 3", "Lure 1", "Bait: Small", "Reach 40", "Hull 10". Ink text on paper. No text with outlines floating over the water.
- **Hub tiles:** remove all emoji. Paper tiles, square corners (radius 0 to 2), 1.5 px ink border, hover darkens to paper shade, no glow. A small ink glyph per tile is optional.
- **Result card:** paper with a vermilion hanko seal stamped in the corner ("Prime", "New", "Record"). Status lines in ink; success in ochre, danger in vermilion.
- **Fonts:** use the game's existing card-title serif for headings and the body font for text. Confirm with the ux-director which fonts those are.
- **Copy:** calm and short. Fewer exclamation marks. "It's spent. Bring it in." rather than "It's spent! Reel it in!"
- **Cute, optional:** a small cat sits in the boat (two triangle ears and an oval in ink). Ears go up on a nibble, it stands on a take, it hides during encounters.

### Sound (optional hooks, silent if a file is missing; folder `res://audio/fishing/`)

| Cue | Sound |
|---|---|
| Cast release | bamboo swish |
| Bobber lands | small water plip |
| Nibble | soft wood tok |
| Take | deeper wood block |
| Strike | taut line twang |
| Reeling | ratchet tick, rate follows reel speed, pitch rises over 0.8 tension |
| Snap | dull plucked string |
| Landed | splash and one soft bell |
| Prime | single temple bell |
| Ambience | quiet water lap, an occasional distant crane |
| Pirates | conch horn on approach |
| Dragonfish | koto glissando on the reveal |
| Kraken | low taiko hits on each telegraph |
| Wreck | hull creak and a big slosh |

Art hooks (optional, none required for v3): `art/fishing/boat_<id>.png`, `art/fishing/encounters/{kraken,dragonfish,pirates}_*.png`. The procedural versions are the shipping versions.

---

## QA: proving each stat is meaningful

Run headless with seeded RNG (seeds 1 to 500 unless noted) against the pure sims (`fishing_logic.gd`, `fish_fight.gd`, the three encounter sims). Bots:
- **CastBot:** aims at a target; release timing error is normal with sigma 80 ms (novice) or 40 ms (skilled).
- **FightBot:** holds to reel; eases off on the telegraph after a reaction delay of 0.35 s (novice) or 0.15 s (skilled); also eases if tension goes over 0.85.
- **EncounterBots:** click targets with the same reaction delays and a 90% (novice) or 98% (skilled) hit rate.

| ID | Proves | Setup | Pass if |
|---|---|---|---|
| Q1 | Lure matters | Fixed 8-shadow layout, bobber at a fixed spot, Medium bait, no trolling | Median time to first commit strictly falls from Lure 1 to 3 to 5 to 7; Lure 7 median is at most 50% of Lure 1; commits within 20 s at Lure 7 are at least 2x Lure 1 |
| Q2 | Trolling matters | Same layout, still vs trolled for 6 s | Radius is exactly +2 yd while trolling; commits in the first 6 s are at least 25% higher trolled; trolled takes produce 0 Perfect strikes |
| Q3 | Bait Size matters | 1000 takes per bait | Small bait never hooks a Medium or bigger fish; in a circle holding a minnow and a sturgeon, Grand bait commits the sturgeon first at least 45% of the time |
| Q4 | Power matters | Full power, zero scatter; then CastBot at a 30 yd mark | Max landing distance equals Power within 0.5 yd; mean landing error at 30 yd with the Cane Pole is at least 2x the Rimesteel Rod's |
| Q5 | Strength matters | FightBot (novice) vs difficulty 5, 9, 13 at Strength 3, 6, 9, 12 | Landing rate rises at every step; on difficulty 9, each +3 Strength adds at least 10 points somewhere in the range, and time-to-land falls at least 10% per tier |
| Q6 | Long line matters | FightBot vs a difficulty 7 fish at line 25 yd and 70 yd | Landing rate at 70 yd is at least 25 points lower; a boat 50 yd out hooking at 20 yd line matches the 25 yd rate within 5 points |
| Q7 | Reach and Power matter | Rod x boat matrix, list reachable species | Matches the section 5 table; every Large and Grand species needs a boat |
| Q8 | Bait is not wasted | 60 s soak with no take; then a take hooked; then a take missed | Bait count unchanged after the soak and after a manual reel-in; down exactly 1 after each take |
| Q9 | Strike window | Each difficulty 1 to 13 | Window equals the section 2 formula within 1 frame; striking during a nibble never spooks |
| Q10 | Aim is honest | 200 casts with random pointer moves during the hold | Every landing is within scatter of the point on the locked lane; mouse movement during the hold never changes the landing direction |
| Q11 | Encounter odds | 10,000 simulated boat outings, 10 casts each, scripted positions | Each encounter's rate is within 15% of the spec target; never on the Dock; never 2 per outing; grace and cooldown rules never broken |
| Q12 | Hull matters | Kraken, skilled bot, Skiff vs Trawler; Pirates on all three boats | Trawler wins at least 20 points more often than Skiff (or wrecks 20 points less); Pirates cannon shots to sink equals Hull / 2 |
| Q13 | Encounters are fair | Novice and skilled bots on the smallest legal boat for each encounter | Wreck rate at most 35% novice and 10% skilled; Kraken fights end by 120 s 100% of the time |
| Q14 | Wreck flow | Force a wreck twice | First repair costs 0, second costs 40%; creel lost, Logbook and bounties kept; Hull resets to full after a non-wreck outing |
| Q15 | Teaching fires once | Fresh profile | Each tour key fires once; "How to fish" replays basics; encounter beats pause the stage |
| Q16 | Migration | v2 save fixtures (starter, mid-game with stacked reels and consumables, late-game) | Matches the section 8 migration table; running it twice changes nothing; total Standing only goes up |
| Q17 | Art rules | Manual pass plus grep | No emoji characters in `scripts/fishing/`; only the bobber cap is vermilion in calm play; decorative layers update at 12 fps |

If Q1, Q2, Q5, or Q6 fails, tune the numbers in `fishing.json` before adding any new mechanic.

---

## Build order (smallest shippable slice first)

Each slice is playable and testable on its own.

1. **Cast and soak fixes** (notes 2, 4). Point/hold/release aiming with the ghost bobber and landing ring; bobber stays out; nibbles and take; bait spent only on a take; right-click reel-in; fight telegraph and slack tweaks. No data model change. Tests Q8, Q9, Q10.
2. **Lure circle and Bait Size** (note 1, part of 8). Pulsing ring, commit and curiosity logic, bait size from rarity, bait tray replaces the hand, bait migration. Tests Q1, Q3.
3. **Trolling** (note 3). Tests Q2.
4. **Gear consolidation, yards, long line** (notes 5, 8). New gear data, full migration, Tackle Shop and Boatwright screens, HUD chips. Tests Q4 to Q7, Q16.
5. **Teaching, basics** (note 9a, 9d).
6. **Boats on the water** (note 6, 9b). Drawn boats, rowing, reach arc, creel, Hull pips. Tests Q7, Q14 (partial).
7. **Art and feel pass** (note 10). Can start in parallel after slice 1: palette constants and emoji removal first, then brush helper, water shader, scroll frame, motion on twos, sounds last. Test Q17.
8. **Encounter framework plus Pirates** (note 7). Encounter stage, gating and odds, wreck and repair, QA summon panel, then Pirates (reuses the cast). Tests Q11 to Q14.
9. **Dragonfish** (reuses the fight; needs the two FishFight hooks).
10. **Kraken** (the only fully new interaction system; build last).

---

## Engineering risks I am not qualified to judge

- **Kraken effort.** Five tentacles with hit-testing on curved strokes, a scheduler, ink occlusion, and a second phase is the largest new piece. I cannot estimate it; engineering should size it before committing slice 10.
- **Input sharing.** Left mouse means troll, strike, reel, douse, and cut rope depending on state. The rules above keep each state unambiguous, but touch and controller mapping (planned platforms) needs an engineer's look.
- **Perspective readability.** A boat 80+ yards out may be too small in the fixed full-lake view. A camera that follows the boat is the likely fix but changes `to_px` everywhere.
- **Water shader** changes are a shader task; the band-plus-grain look is a guess at cost.

---

## Open questions for Bryan

1. **Hand vs tray.** v3 replaces the shuffled bait hand with a simple bait tray (you pick the bait you want). It is clearer, but it drops the deck-building flavor from fishing. Keep the tray, or bring the hand back later as an advanced option?
2. **Economy.** Should fishing stay slightly Standing-negative (v2 intent) or land near break-even now that bait lasts longer? economy-designer should price the gear table and encounter rewards either way.
3. **Wreck sting.** Is "creel lost plus a 40% repair, first one free" the right level, or do you want the literal "buy a new boat"?
4. **Encounter frequency.** Target is about 1 in 4 or 5 boat outings past the shallows. More for playtesting, less for release?
5. **Creel size.** Should boats carry a creel limit (for example Rowboat 6, Skiff 10, Trawler 16) as another reason to upgrade, or keep it unlimited for simplicity?
6. **Lore.** The pirate crew needs a name, and the Dragonfish could be tied to Falla's Koi. Send both to lore-keeper?
7. **Camera.** If boats read too small far out, approve a follow camera (bigger change) over the fixed view?
8. **Carnival framing.** Build the hanging-scroll frame now, or wait until the carnival hub exists so all the booths share one frame?
