# Meta-Progression & Campaigns. Master Design + Phased Build Plan

**Status:** Master spec. Design Lead owns the frame; this binds three existing
captured visions into ONE buildable plan and fills the gaps between them. Card
costs/rarity are a `tcg-designer` handoff; chest pressure/odds are a
`pve-pressure-designer` handoff (both flagged in section F). Bryan owns canon and
the design budget; nothing here spends either without his sign-off (section E).

**What this reconciles (do not reinvent these; this plan assumes them):**
- `docs/design/PROFILES_INVENTORY_UNLOCKS.md`. Profile / inventory / unlock /
  personalized-deck vision + the challenge assessment. This is the A/B substrate.
- `docs/design/ONBOARDING_ARC_VISION.md`. The four-tutorial story thread that
  becomes "Welcome to Theipeann." This is the C substrate.
- `docs/design/WAR_CHESTS_SPEC.md` + `docs/design/OMEN_LOCK_SPEC.md`. The
  forge-and-open reward chest. This IS the "tumbler" Bryan means in D.
- `deliverables/Connivances_Card_Catalog_for_Unlocks.xlsx` (Godot repo working
  dir). The 88-card "Player Cards" sheet with Allowed?/Rarity/Unlock-tier. The
  shop economy keys off THIS sheet, not a parallel invention.

**Engine facts this plan is built on (verified in the Godot repo, `onboarding`
branch):**
- Godot 4.7.2. Autoloads today: `GameState`, `AudioDirector`, `Settings`. No
  profile/currency/campaign-progress persistence exists yet. Greenfield.
- Modes are selected by a mode-id string: `GameState.new_game(mode)`
  (`scripts/game_state.gd:368`).
- Chapters already chain: each antagonist exposes `next_chapter() -> String`
  returning the next mode id; `table.gd:3695` reads it after a win and launches
  the next mode. Chain today: `first_steps -> warrior_stone -> tutorial_augury
  -> builder_castle -> conjurer_house -> ""` (end).
- `user://` is used for settings + tour progress. Card data is `data/cards.json`
  via `card_catalog.gd`.

---

## 0. The one-paragraph shape

A **Profile** is a save slot that holds everything that outlives a match: your
unlocked card collection, your custom base deck, your campaign progress, and two
persistent currencies. You earn **Standing** (the shop currency, section A) by
completing campaign content, and spend it only at the **Shoppes at Theipeann** to
permanently add cards to your base deck. The onboarding tutorials become one
campaign, **Welcome to Theipeann** (section C); finishing it grants the first 16
Standing. From the town you open a **map / bulletin board** onto surrounding
areas; each area is a **campaign of four staged missions plus a boss** (section
D), and clearing a boss forges a **War Chest** (the tumbler) whose contents feed
the same collection. Standing buys what you choose; War Chests roll what you earn.

---

## A. Persistent profile + currency

### A.1 The currency name: **Standing** (recommended)

Bryan's working term "player influence" collides head-on with the in-match blue
**Influence** resource. That collision is not survivable in UI or in a spec, so
it must be renamed. Evaluated against Bryan's own framing ("entrenching into
Theipeann"):

| Candidate | Read | Verdict |
|---|---|---|
| **Standing** | your standing in the town; earned by putting down roots | **Recommended.** Matches "entrenching," civic not martial, zero collision with Influence, short, works as "You earned 16 Standing." |
| Patronage | you patronize the shoppes | Strong runner-up; slightly clunky as a counted noun ("16 Patronage"). |
| Renown | fame / glory | Reads as combat reputation, not civic rootedness; off-theme. |
| Crowns | coins | Generic RPG money; loses the "entrenching" meaning entirely. |

**Recommendation: Standing.** Fallback: Patronage. This is a player-facing naming
call, so Bryan should confirm the word before any UI string ships (section E
gates it).

> **Two meta-currencies, kept distinct.** `WAR_CHESTS_SPEC.md` already defines
> **Fortune**, a per-profile luck currency spent to re-roll chest opens. Standing
> and Fortune are different things and must never share an icon or a counter:
> **Standing = what you spend by choice at the shop; Fortune = what you spend on
> chance at a chest.** Both live in the same profile save.

### A.2 Data model

One autoload, **`MetaProgress`** (a.k.a. ProfileStore), added alongside
GameState/AudioDirector/Settings. It is the ONLY thing that touches profile
saves. GameState stays presentation-free and per-match; at `new_game` time
GameState merely *reads* "which deck / which unlocks" from the active profile. No
profile state ever leaks into GameState. (This is the clean-separation rule from
`PROFILES_INVENTORY_UNLOCKS.md`, now mandatory.)

Profile record (one file per slot):

```
{
  "version": 1,                 // migration key; bump + migrate, never wipe
  "profile_id": "profile_1",
  "display_name": "Bryan",
  "created_utc": "...",
  "currencies": {
    "standing": 0,              // section A, shop currency
    "fortune": 0               // WAR_CHESTS_SPEC.md, chest luck
  },
  "unlocks": ["kn", "ws3", ...],// card ids owned; keyed to cards.json id (stable)
  "decks": {
    "base": { "name": "My Deck", "cards": ["kn","kn","ws3", ...] }
  },
  "campaign_progress": {
    "welcome_to_theipeann": { "chapters_done": ["first_steps", ...],
                               "complete": true, "reward_claimed": true },
    "cave_of_the_owlbear":  { "stages_done": ["stage_1"], "boss_done": false }
  },
  "flags": {}                  // feature-flag + one-time-reward bookkeeping
}
```

### A.3 Save format, location, safety

- **Location:** `user://profiles/profile_1.json` ... `profile_3.json`. 3 slots
  (per the Profiles doc), each an independent campaign save.
- **Atomic writes:** write to `profile_N.json.tmp`, then rename over the real
  file. Never partial-write a collection. (The Profiles doc flags real NUL-byte
  corruption from an interrupted write; this is the fix.)
- **Versioned + migration-safe:** every load runs `migrate(data)` from
  `data.version` up to current. A schema change adds a migration step; it never
  wipes. This is the single most important rule once a real player owns a
  collection. Build the version field and an (initially no-op) migrate function
  in the very first phase, before any reward is earnable.
- **Card-id stability is a hard rule.** Unlocks key off `cards.json` ids.
  Renaming/removing a card orphans saves; set the id-stability + retired-card
  policy (grandfather / convert / hide) before the shop can grant anything.
- **Easy reset:** a per-slot "Erase profile" on the Profiles screen deletes the
  file (with confirm). A dev `MetaProgress.reset_slot(n)` for QA. Because a slot
  is self-contained, reset is just a delete.

### A.4 Earning + spending Standing

- **Earn:** 16 Standing on first completion of Welcome to Theipeann (section C).
  Future: a fixed Standing grant per area-campaign cleared, plus smaller per-stage
  grants (amounts are a `tcg-designer` economy call; section F).
- **Spend:** at the Shoppes only (section B). **Standing is never usable inside a
  match** and is never a per-turn resource. This is the hard wall that keeps it
  from being confused with Influence.

---

## B. Town shop + persistent deck

Frame only; exact costs/rarity are a `tcg-designer` handoff (section F). The
system:

- **The Shoppes at Theipeann** is a town screen reached from the main hub. It
  lists cards the active profile can buy, drawn from the **"Player Cards" sheet**
  in `Connivances_Card_Catalog_for_Unlocks.xlsx` where `Allowed? = yes`.
- **Pricing is a function of the sheet's Rarity/Unlock-tier column**, not a new
  scale. One mapping table (Rarity -> Standing cost) owned by tcg-designer. This
  guarantees the shop economy and the catalog stay one source of truth.
- **Buying a "constituent"** (Bryan's term for a shop card) writes the card id to
  `unlocks`, spends the Standing, and makes the card legal for the base deck.
- **Base deck:** every profile starts with a fixed **starter base deck** (the
  non-tutorial default; proposed: the current creeping-doom starting deck, so a
  fresh profile can immediately play a non-tutorial mode). The player grows it by
  buying cards and editing the deck in a builder.
- **Limits (frame; tcg-designer sets the numbers):** a deck size band (min/max),
  a per-card duplicate cap, and optional rarity caps. One shared **legality
  checker** validates the deck in BOTH the builder UI and at `new_game`, and
  flags (never crashes on) a deck made illegal by a later patch. (Profiles doc.)
- **Tutorials keep their fixed scripted decks.** Welcome to Theipeann and any
  future scripted tutorial force their own decks regardless of the profile's base
  deck. Customization applies to non-tutorial modes only. (Conflict already
  resolved in the Profiles doc; restated here because the shop makes it live.)

War Chest unlocks (section D) and shop purchases both write to the same `unlocks`
list; the shop is the *chosen* path, chests are the *earned/luck* path. A card
already unlocked by one is simply owned for the other.

---

## C. Onboarding wrap: "Welcome to Theipeann"

**Goal:** present the existing tutorial chain as ONE named campaign with the arc
story, and fire the 16-Standing reward once at the end.

- **No new rules engine work.** The chapters already chain via `next_chapter()`
  (`first_steps -> warrior_stone -> tutorial_augury -> builder_castle ->
  conjurer_house -> ""`). "Welcome to Theipeann" is the *wrapper*: a campaign
  record that knows this ordered chapter list, tracks which are done in
  `campaign_progress.welcome_to_theipeann`, and shows the arc framing.
- **Story spine** is `ONBOARDING_ARC_VISION.md` unchanged: cold open -> Sundering
  Stone (framed) -> Giving Tree is the kingdom's sickness -> King roused, issues
  King's Notes -> Storming the Castle quells uprisings -> uprisings trace to the
  portal stones -> Summoner's Plight teaches conjurations. The per-chapter
  briefing pop-out already built on the `onboarding` branch is the delivery
  surface.
- **Where the 16 fires:** on the win of the FINAL chapter (`conjurer_house`,
  `next_chapter() == ""`), the campaign is marked `complete`. `MetaProgress`
  grants 16 Standing **once**, guarded by `reward_claimed` so replaying the
  finale cannot farm it. Player-facing copy (plain, no em dashes):

  > You have entrenched yourself in Theipeann. The town knows your name now. Take
  > this Standing to the shoppes and start building the deck that is yours.

- **Edge cases:** a profile created before this phase existed gets
  `campaign_progress` back-filled by migration (treat prior completion as
  unknown -> not yet claimed, so returning players can still earn the 16 by
  replaying the finale; acceptable for a pre-release build). Interrupting the
  finale mid-match grants nothing until a real win.
- **Testable:** finishing `conjurer_house` with a fresh profile sets
  `standing = 16` and `reward_claimed = true`; a second finale win leaves Standing
  unchanged. QA can assert this headless by driving the chain and reading the
  profile file.

---

## D. Campaign / module framework (an area = 4 staged missions + a boss)

### D.1 The reusable structure

A **Campaign** is a data record (not code per campaign):

```
{
  "id": "cave_of_the_owlbear",
  "title": "Cave of the Owlbear",
  "unlock_requires": ["welcome_to_theipeann"],  // gating, section D.3
  "map_direction": "east",                       // where it sits on the map
  "stages": [ "owlbear_1", "owlbear_2", "owlbear_3", "owlbear_4" ],
  "boss": "owlbear_boss",
  "stage_reward": { "standing": N },             // per-stage grant (tcg)
  "clear_reward": { "chest": "war_chest" }       // boss -> forge a War Chest
}
```

Each `stages[i]` and `boss` is **a mode id** passed to the existing
`GameState.new_game(mode)` seam, exactly like today's tutorials. So "build several
new missions" = author new mode configs/antagonists on the engine that already
exists; it is content on a proven seam, not new systems. Stage N's win advances
`campaign_progress.<id>.stages_done`; the boss win sets `boss_done` and triggers
the chest.

**Cave of the Owlbear (worked example):** four stages of rising
`pve-pressure-designer` pressure (escalation curve is their handoff), then the
**Owlbear boss**. Clearing the boss forges a **War Chest** per
`WAR_CHESTS_SPEC.md` (this is Bryan's "tumbler"): the chest is forged to a Grade
by in-mission performance, then opened with the upward-only Omen Cast. Its
card/Fortune payout writes to the same profile `unlocks`/`fortune`.

> **The tumbler is already specced.** Bryan's "combination-lock / slot reward"
> chest is the forge-and-open War Chest in `WAR_CHESTS_SPEC.md`. Do not design a
> second chest. The odds/fairness/floor model lives there; this doc only wires
> *where* chests are awarded (boss clear) and *where* payouts land (profile).

### D.2 Selection UI: map + bulletin board

- **Town hub** has two ways into content: a **bulletin board** (a flat, reliable
  list of available campaigns + their state: locked / available / in-progress /
  cleared) and a **map** (the flavorful view: areas sit to the east/north and
  visibly open as they unlock). Build the bulletin board FIRST as the functional
  spine; the map is a presentation layer over the same campaign records and can
  follow without blocking content. Both read `campaign_progress`.
- Selecting an available campaign launches its first unfinished stage via
  `new_game(mode)`. An in-progress campaign resumes at the next unfinished stage.

### D.3 Unlocking areas + progress persistence

- A campaign is **available** when every id in its `unlock_requires` is complete.
  Welcome to Theipeann unlocks the first ring (e.g. Cave of the Owlbear to the
  east); clearing that can open the next (e.g. north). This is a simple directed
  graph in the campaign records, read by the map/board.
- All progress lives in `campaign_progress` in the profile save (section A.2),
  so it is per-profile and migration-safe. "Continue Campaign" resolves to the
  active profile's furthest unfinished stage. (Today "Continue Campaign" loads
  the single per-match save; replacing that with per-profile progress is part of
  Phase 3.)

---

## E. Phased, reversible build order (feature-flagged)

**Non-negotiable constraint:** we just tagged `checkpoint-good-build-2026-11-25`.
Every phase below is independently shippable, hidden behind a feature flag, and
walk-back-able by flipping the flag off without touching the known-good match
engine. Flags live in a tiny `MetaProgress.features` map (dev-set), not in the
save schema, so turning a feature off never corrupts a profile.

| Phase | Builds | Flag | Reversible because | Needs Bryan sign-off FIRST? |
|---|---|---|---|---|
| **0. MetaProgress foundation** | the `MetaProgress` autoload, the versioned profile file, atomic write, migrate() (no-op), reset. No gameplay hooks yet. | `meta_profiles` | Nothing reads it yet; deleting the autoload reverts cleanly. | **YES. This defines the save format.** Freeze the schema (section A.2) with Bryan before writing it. |
| **1. Profiles screen + slots** | the Profiles menu, create/select/erase a slot, display name. Still no currency/unlock behavior. | `meta_profiles` | Pure additive UI gated by the flag; engine untouched. | No (UI only), but the slot model is the schema from Phase 0. |
| **2. Welcome to Theipeann wrapper + 16 Standing** | wrap the existing tutorial chain as a campaign record, track chapters, grant 16 Standing once on finale win. | `campaign_welcome` | Only adds a campaign record + a one-time grant guarded by `reward_claimed`; tutorials themselves unchanged. | **YES for the number 16 and the currency NAME** (Standing). The wrapper itself is safe to build. |
| **3. Shoppes + base deck + legality checker** | the shop (reads the Unlocks sheet), buy-with-Standing, base-deck builder, one shared legality checker, read deck at `new_game`. | `town_shop` | Non-tutorial `new_game` reads the active deck only when the flag is on; off = current fixed decks. | **YES. This spends the design budget (costs/rarity) and defines deck legality.** Needs the tcg-designer handoff resolved. |
| **4. Campaign framework + bulletin board** | the Campaign record format, stage/boss progression, bulletin-board selection, area-unlock graph, progress persistence. NO new content yet. | `campaigns` | Framework reads data records; with no new campaigns authored it changes nothing live. | Framework: no. Authoring real missions + their rewards: yes (content/budget). |
| **5. Cave of the Owlbear content** | 4 owlbear stages + boss as mode configs, escalation curve, hook the boss to forge a War Chest. | `campaign_owlbear` | New mode ids only; not in any chain the known-good build depends on. | **YES. New content + pve pressure tuning** (pve-pressure-designer handoff). |
| **6. War Chest forge + open ceremony** | implement `WAR_CHESTS_SPEC.md` v1 slice: Seal% -> Grade, floor reveal, one free Omen Cast, write to inventory. | `war_chests` | Isolated reward surface post-win; off = boss grants a flat unlock instead. | **YES. Spends design budget** (rarity tables, Fortune economy, odds). |
| **7. Map view** | the flavorful east/north map over the same campaign records. | `campaign_map` | Pure presentation over Phase 4 data. | No. |

### Build FIRST: Phase 0, the MetaProgress foundation.

Everything else hangs off the profile save: Standing, unlocks, decks, campaign
progress, and War Chest payouts all read and write it. Getting the versioned,
atomic, migration-safe save format right BEFORE anything depends on it is the one
decision that is expensive to change later and cheap to get right now. It is also
the lowest-risk thing to build (no gameplay hooks, fully reversible).

**Safe to build before Bryan reviews** (reversible, no budget/canon spend): the
Phase 1 Profiles UI, the Phase 2 wrapper plumbing (minus the literal 16/name),
the Phase 4 framework and bulletin board (minus authored content). **Needs his
sign-off first:** anything that (a) defines the save schema (Phase 0), (b) names
a player-facing term or sets a currency amount (Standing, the 16), (c) spends the
design budget on card costs/rarity/odds (Phases 3, 5, 6), or (d) authors new
canon missions. These are the gates marked YES above.

### Director's sequencing recommendation: foundation (A) before onboarding wrap (C).

Bryan may instinctively want to wrap onboarding first because it is visible and
nearly free. I recommend **A (the MetaProgress foundation) first, then C**, for
three concrete reasons:

1. **The 16 Standing has nowhere to land without A.** The whole point of wrapping
   onboarding is the reward at the end; that reward is a write to a persistent
   profile. Build C first and you either throw away a stub or bake the reward into
   a save format you have not frozen yet, which is exactly the migration debt we
   are trying to avoid.
2. **A is the reversible, low-risk, high-leverage block.** It is the one piece
   with no gameplay coupling and the one piece everything else needs. It is the
   cheapest thing to get right and the most expensive thing to get wrong.
3. **C is tiny once A exists.** The chapters already chain; the wrapper is a
   record plus a one-time guarded grant. Done right after A, C becomes the first
   satisfying end-to-end proof (play the campaign, see Standing appear in your
   profile), which is the ideal thing to demo before committing to the shop.

So: **Phase 0 (A) -> Phase 1 (Profiles) -> Phase 2 (C, the wrap) is the opening
sequence.** That order yields a visible win early AND lays the foundation
correctly, instead of trading one for the other.

---

## F. Handoffs

### To `tcg-designer`
- **Standing economy:** the Rarity/Unlock-tier -> Standing-cost mapping, keyed to
  the "Player Cards" sheet in `Connivances_Card_Catalog_for_Unlocks.xlsx`.
- **Earn rates:** per-stage and per-campaign Standing grants (the 16 onboarding
  grant is set by Bryan; the rest is tuning).
- **Base deck rules:** starter deck contents, deck size band, duplicate cap, any
  rarity caps, and the shared legality rules the checker enforces.
- **Which cards sit in the shop vs. in chests**, honoring the onboarding arc's
  slow card drip.
- **War Chest card layer:** rarity tables, pull odds, per-chest-type contents,
  and the Fortune economy (all already enumerated in `WAR_CHESTS_SPEC.md` 11).

### To `pve-pressure-designer`
- **Cave of the Owlbear escalation curve:** the 4-stage pressure ramp and the
  Owlbear boss victory/loss conditions, on the existing threat model.
- **Chest forge difficulty:** how in-mission performance maps to Seal% / Grade
  for boss chests (the forge side of `WAR_CHESTS_SPEC.md`), and any pity/floor
  tuning so a boss clear never feels empty.
- **Area-unlock pacing:** how hard each successive area (east, then north) should
  hit relative to the player's likely deck size at that point.

### Canon / naming (Bryan rules; `lore-keeper` drafts)
- Currency name **Standing** chosen by Bryan 2026-11-25 ("for now"). Build against
  it; revisit only if it stops reading well in the UI.
- The onboarding-arc portal-stone reveals and any new-area lore (the Owlbear's
  cave, why it threatens Theipeann) are canon; lore-keeper drafts, Bryan rules.

---

## Open risks I am flagging, not resolving
- **Reward ceremony is a new UI surface.** The Profiles doc already calls
  reward/unlock flow the largest UI chunk, and `WAR_CHESTS_SPEC.md` flags the open
  ceremony as engineering-sized work. I am not qualified to size it; engineering
  should, before Phase 6 is scheduled.
- **"Continue Campaign" currently loads the single per-match save.** Phase 4 has
  to repoint it at per-profile progress without breaking resume for in-flight
  matches. That interaction is a real engineering risk; flag it for the build.
- **Migration policy for pre-existing profiles** (back-filling campaign progress)
  is acceptable for a pre-release build but must be revisited before real players
  own collections.

---

## Backlog ideas (captured, not yet specced)
- **Standing as a second sink: campaign-track access.** Bryan (2026-11-25): the
  reward currency should also buy campaign tracks themselves, old-school guild
  bulletin-board style, not only cards at the town shop. So Standing unlocks or
  purchases access to missions / area tracks on the bulletin board as well as
  deck cards. When we spec the shop and the bulletin board, design both sinks
  together so they are balanced and do not compete: decide what Standing buys
  where, whether track-access and card-buying draw from the same pool or separate
  grants, and how pricing keeps either sink from starving the other. Hand the
  economy split to `tcg-designer` once the shop MVP is scoped.

- **Area / mode seeds around Theipeann (Bryan, 2026-11-27).** Preliminary, pre-spec.
  These are candidate areas for the section D campaign framework (each an area = staged
  missions + a payoff). Every one needs its own feature design doc before build; noted
  here only so we come back to *how each generates Standing and grows the personal deck*.
  - **Explore West.**
    - *Sinister Cave.* Rising reports of odd beasts attacking lands around Theipeann;
      explore the cave system to find what looms inside. Rewards: **Standing** (reputation)
      and possibly a **boss drop via the War Chest tumbler** (section D), feeding later
      card upgrades. Natural first "danger" area off the onboarding ring.
    - *Build a small outcrop.* Establish a road system and new farmland to the north-west;
      beware road robbers, thugs, and thieves. Rewards: forest lumber and a **town
      granary** (an economy/infrastructure reward, distinct from a card drop). Flags a
      possible reward *type* beyond cards/Standing: town infrastructure.
  - **Town: Pirates from the south.** Pirates attack by sea; your siege weapons can't reach
    the ships, so you must advance into early **artillery**. Staged: (1) beat back pirates
    who've snuck into the city, (2) secure the docks, (3) assault the ship. A clean worked
    example of a multi-stage, in-town campaign with a tech-progression spine (siege ->
    artillery).
  - **Open questions for the eventual spec:** do infrastructure rewards (granary, roads)
    live in the profile like cards/Standing, or in a separate town-state? How does each
    area's Standing grant slot into the tcg-designer earn-rate table? Which new cards does
    each area drip, honoring section B's slow card unlock?
