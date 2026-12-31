# Town Growth: Theipeann's New Buildings (design spec)

> **2026-12-29:** The Augur's Cups now pays Standing: your score, from Barker Pell's purse of 4 Standing, which refills each won chapter (Bryan: rewards "capped, like fishing"). The booth backdrop is owed art (`town_cups_booth.png`). The Omen Lock stays parked, tagged "needs improvement".

> Status: **BUILT FOR TESTING, 2026-12-26** (Godot `onboarding` branch). Bryan approved the four MAJOR buildings "through testing" on 2026-12-26.
> Built: Counting House (bonds, 2nd ledger page, the Renewal Works trap), Hunter's Lodge (hooks, one boon per kind, campaign quests only),
> Scriptorium (one personal Spell Book: Empowered Spell Book base + up to 2 inscriptions, Influence cap 9), Science Center (study a beaten boss
> for 12 Standing, Bestiary entry + Lodge trophy + Forge components after the next won chapter), and the Carnival with the Augur's Cups
> (Omen Lock removed). Data: `data/town_buildings.json`. Test: `tests/test_town_v141.gd`. Numbers are first-pass.
> **Deviation:** conjurations cannot be owned today (the Aviary only sends recruits), so the scribes also sell any inscription for 10 Standing.
> Not built: Town Center, Harbor, puppet booth, Higher or Lower, the Chronicle.
>
> Original draft header (2026-12-25): Design-lead. Nothing here was built at the time.
> Every item is tagged **MINOR** (UI/data, buildable now) or **MAJOR** (held for Bryan's approval:
> changes in-match power, adds a Standing faucet/sink, or adds a persistent progression system).
> Card-layer numbers are examples for `tcg-designer`; Standing numbers are first-pass for
> `economy-designer`; all copy and lore beats are pitches for `lore-keeper`. Bryan owns canon.

## 1. The idea in one breath

Theipeann grows from village to pearl city one Journey arc at a time, and each arc leaves a
building behind. Every building reuses a system we already have (the Aviary's "reply after the
next won chapter" timer, the Collection binder, the Forge/Trophy plan, Fishing, the Lore reader)
instead of inventing a new one.

The narrative spine: **the three secret orders each get a friendly face in your own town.** The
Royalty already writes to you through the Aviary. The **Bankers** open the Counting House. The
**Storytellers** run the Scriptorium's Chronicle and the Carnival's puppet booth. The player
builds, uses and likes all three. Nothing is ever stated. In arc 8, the lord can look back and
see their own town was part of the machine.

## 2. Current economy context (why sinks matter)

- **Faucets:** 6 Standing per won chapter (boss included), one-time quest-line clear rewards,
  30 for Welcome, Fishing sales (QA measured up to about +2.7 per worm with a full kit).
- **Sinks today:** Aviary letter 16, second falcon 60 (one-time), fishing bait and gear. Deck
  add/trim is free and the Shoppes are retired, so **Standing has few places to go.** New
  buildings should mostly be sinks. Any new faucet is MAJOR.
- Note for `economy-designer`: `economy/FISHING_LOOT_AND_ACQUISITION.md` still cites the old
  12-Standing deck fee and Shoppes tier costs as anchors. Both are stale.

## 3. Unlock map

| Arc completed | Year | Buildings that come online | Story hook |
|---|---|---|---|
| 0 Welcome to Theipeann (built) | 0 | Aviary, Fishing, Your Deck, Collection (all exist) | The village holds |
| 1 Dark Portents | 2 | **Counting House** (early bank) | The Crown charters a bank "to secure the lords' holdings in uncertain times." The bank arrives with the fear. |
| 2 Raising Theipeann | 2-4 | **Town Center**, **Order Halls** (Builders Hall holds the **Hunter's Lodge**), Better Than Goods sign on the market | Leadership installed; Jaord opens his shop |
| 3 Two Apprentices | 7 | **Carnival** (Fishing moves in), **Sanctum + Scriptorium** | Choosing Day fair never really leaves; Laere's scribe family |
| 4 Sails North and West | 7-15 | **Harbor**, **Science Center** | The fleet brings specimens home |
| 5 The Grace Master's Pupil | ~15 | Upgrades only (Lodge hook 4, a second bond slot) | |
| 6 The Stones of Old | 15-16 | The Counting House posts its best-paying venture | See section 4.1 |
| 7 The Seeping Portal | 16 | No new building; the town is damaged (cosmetic) | |
| 8 Piecing It Together | 16-17 | **Pearl City**: map repaint, Lodge hook 5 | The lord reads their own ledger and Chronicle |

Buildings delivered by the story are **free to raise**. Optional upgrades cost Standing (the sinks).

## 4. The buildings

### 4.1 Counting House (early bank). Arc 1.

**Fantasy:** a narrow stone counting house with a royal charter on the wall and a polite clerk who
knows your name before you give it.

**Mechanic, recommended: Crown Ventures (bonds).** The ledger posts 3 ventures. You lock Standing
into one; it matures after N won chapters and pays back more. Locked Standing cannot be spent,
so the real cost is not sending an Aviary letter this week.

| Venture (example) | Posted | Lock | Term (won chapters) | Returns | Per-chapter gain |
|---|---|---|---|---|---|
| Harbor Pilings | arc 1+ | 20 | 2 | 23 | 1.5 |
| Northern Fleet Provisions | arc 3+ | 30 | 4 | 36 | 1.5 |
| The Renewal Works (Conjurer order: "to energize the earth") | arcs 5-6 only | 40 | 4 | 52 | 3.0 |

Rules:
- One bond at a time; a second slot opens at arc 5 (costs 40 Standing to open).
- Withdraw early any time for the principal only (no penalty, no gain). Friendly, no debt.
- Ventures rotate on quest-line completion, like the Bulletin Board reroll.
- Matures on the same tick as `aviary_tick_chapter()`. Non-chapters (Omen Lock, carnival) do not tick.
- Max gain is 3 Standing per chapter on a 6-Standing chapter. That is a **+25% faucet at peak**,
  which is why this is MAJOR.

**Foreshadowing (implied only):** the Renewal Works venture quotes the conjurer order master's
own pitch from Bryan's source doc. It pays the best rate in the book. After the portal falls in
arc 7, the Works are rubble, yet the bond still **pays in full, "underwritten by the Crown."** No one
explains why the Crown insured a project before it failed. In arc 8 the lord can open the
ledger and see their own name among the Works' backers.

**Rejected alternatives:** *Vault (safe from loss):* nothing in the game loses Standing, so
"safe" means nothing unless we add a loss system. *Interest on balance:* an uncapped faucet that
rewards hoarding. *Loans:* the theme fits well (debt binds you to the system), but debt feels
bad in a cozy single-player loop. Keep loans as a possible arc 8 story beat, not a mechanic.

### 4.2 Town Center. Arc 2.

**Fantasy:** a square, a well, a notice post, a hall where the town's new leaders sit.

**Job: this is the UI fix.** When it opens, the TOWN rows on the left column collapse into
**one row, "Walk Theipeann,"** plus the existing Your Deck / Collection pair. That row opens a
**district map overlay** with each building as a hotspot. Locked buildings show as scaffolding
silhouettes with a one-line tease, the same convention as the Collection's "Undiscovered" cards.

| District | Buildings |
|---|---|
| Market Quarter | Aviary, Counting House, Better Than Goods |
| Order Row | Five Order Halls, Hunter's Lodge (in the Builders Hall) |
| Entertainers Quarter | Carnival (Fishing, booths, puppet booth) |
| Sanctum | Scriptorium |
| Waterfront | Harbor, Science Center |

Also the Town Center's **Lord's Ledger**, a read-only stats page: chapters won, Standing earned
and spent, Collection %, Lodge renown, Carnival bests. MINOR. Layout belongs to `ux-director`.

### 4.3 Order Halls and the Hunter's Lodge. Arc 2.

**Order Halls (MINOR):** one panel, five halls. Each hall shows the order's lore line, a jump
to that order's Collection page, and a "write to the King for this order" shortcut into the
existing Aviary. No new mechanics. One narrative touch: after arc 5, the Augury hall's lamp is
unlit on Falla's portrait (a pitch for lore-keeper).

**Hunter's Lodge (inside the Builders Hall):** a timber lodge with a **Trophy Wall** of hooks.

- **Naming rule:** the town feature is the **Hunter's Lodge / Trophy Wall**, never "Trophy
  Room," because bg5 Trophy Room is an in-match card that counts **Active Trophies**. Wall mounts
  are not Active Trophies.
- **What hangs:** fishing prestige trophies (the five in the loot spec, if built), a beast mount
  from each Science Center study (4.6), and Carnival prizes (display only).
- **Hooks:** 2 at arc 2. Hook 3 costs 20 Standing (arc 3+), hook 4 costs 30 (arc 5+), hook 5
  costs 40 (arc 8). Hooks are the sink.

**Two phases:**
1. **MINOR, build first: display + renown.** Mounting a trophy adds its prestige to a Lodge
   renown number shown on the Lord's Ledger and as a profile title ("Lord of the Long Line").
   No power.
2. **MAJOR, held: Boons.** Each mounted trophy grants one small chapter-start boon:

| Mount (example) | Boon (fires once per chapter) |
|---|---|
| Owlbear Pelt | +1 Food on turn 1 |
| Stoneroc Talon | Draw 1 extra card on turn 1 |
| Moonlit Koi | Begin the chapter in Mystic |
| The Drowned King | Your first Legend send each chapter draws 1 |

Boon guardrails: once per chapter, never per turn. No two boons of the same kind. Active only in
Your Journey and Bulletin Board chapters, never in PvP, tutorials or Game Modes. `pve-pressure-
designer` must tune arcs 5-8 assuming a full wall.

### 4.4 Carnival. Arc 3.

**Fantasy:** the Choosing Day fair from arc 3 never quite packs up. Lanterns, paper booths and a
barker in the **Entertainers Quarter** (from Bryan's Quarters doc). This also gives Fishing a home.
Its booth frame is the hanging-scroll frame already specced in `FISHING_V3_SPEC.md` §8.

**Rules for every booth:** free to play, no Standing in or out (Fishing keeps its existing
payouts), no in-match effect. Each booth saves a **personal best**. Hitting a target score once
grants a **one-time display prize** for the Lodge wall (a paper Austis kite, the barker's cup).
No new currency. All MINOR.

**Proposed booths, ranked by fun per build cost** (the build sizes are my design-side guess, not
an engineering estimate; engineering should confirm):

| Rank | Booth | Play | Why it fits | Build guess |
|---|---|---|---|---|
| 1 | **The Augur's Cups** | Three cups, one Auspice token. Five rounds; swaps go from 4 to 12, swap speed from 0.45s to 0.2s. Pick the cup. | Auspice glyphs. **The barker cheats:** from round 4, a 10% chance the token is palmed and under no cup. A 0.15s glint gives it away. Press "Call the cheat" for a bonus. Seeing through a rigged game is the whole theme. | Small (tweens) |
| 2 | **Higher or Lower, My Lord?** | The barker flips cards from the full card universe. Guess whether the next card's Influence cost is higher or lower. A tie is a push. Score is your streak. | Reuses CardView; quietly teaches card costs; shows undiscovered cards as a tease. | Small |
| 3 | **Beast Toss** | Ring toss at wooden effigies of bosses you have beaten. Small effigies score more. Three rings a throw. | Reuses the Fishing aim/power meter; effigies unlock from the Bestiary (4.6). | Medium |
| 4 | **Ring the Bell** | Warrior's mallet, one timing meter. | Cheapest, but shallow on repeat play. Build only as filler. | Small |
| Extra | **The Storytellers' Puppet Booth** | Not a game. A short puppet retelling of your last finished arc, a little grander each time. | A Storytellers seed (section 1). Text only, through the Lore reader. | Small (copy) |

Recommendation: build Cups + Higher or Lower + the Puppet Booth first.

**2026-12-31: three new booths BUILT for testing from `CARNIVAL_GAMES_v2.md`** (Liar's Omens, Corran's Bridge,
the Augur's Duel, paid from one shared Fair Purse). That doc supersedes this table's ranks 2 to 4.

**Omen Lock verdict: cut it from the town. Do not rework it into a booth.** It is a 6-10 turn
match, not a two-minute game. Your 2026-11-28 triage already said not to force tumbler minigames.
Remove the Town row (one line). Keep the `omen_lock` mode code parked in the repo as the
candidate grader for War Chests (`WAR_CHESTS_SPEC.md`) or an Augury capstone. That costs nothing.

### 4.5 Sanctum and Scriptorium. Arc 3.

**Fantasy:** a quiet house of record and contemplation, its Scriptorium a full seat in the city.
Pitch: founded in Year 7, the year Laere's father (a scribe) dies, by his family's guild of
scribes.

**Canon caution:** you reserved Creators and gods for later expansion work. The Sanctum should
stay lore-neutral (record, contemplation, no named faith) until that canon exists. Lore-keeper
owns this.

**Interaction 1, MINOR: The Chronicle.** The scribes write an illuminated page for each finished
arc. Pages are read in the existing Lore reader (`res://lore/library.json`). From arc 5 on, the
pages start to **drift** from what the player played: the danger grows, a humble farmer becomes
the hero, the lord's part shrinks. That is the Storytellers' work, shown and never named. In
arc 8 the scribes can offer an "uncorrected draft" next to the published page.

**Interaction 2, MAJOR: Bind Your Spell Book.** This is your "draw-card spell books of their own."
The lord authors **one personal Spell card** with a point budget. **You choose the shape, not the
size.**

- Base: the Empowered Spell Book line (6 Influence, 1 Food, Draw 2, 2 VP).
- You learn an inscription by **owning** the spell it comes from (ties to the Collection). Owning
  Dark Magic teaches "Change Auspice to Famine." Owning Amelioration teaches "+1 draw."
- Each inscription raises the card's Influence cost, so its Power stays inside one rarity band.
  `tcg-designer` sets the budget and the inscription list.
- Max 1 copy in a deck. Binding costs 30 Standing; re-inscribing costs 10 (sinks).
- **Combo flag for tcg-designer:** it counts as a Spell, so the in-match bg12 Scriptorium
  ("Spells cost 2 less") discounts it.

**Rejected: "improve spells" (upgraded copies of existing spells).** It is a power ratchet on every
copy. The Spell Book limits personal power to one card.

### 4.6 Science Center. Arc 4.

**Fantasy:** a waterfront hall of jars, ink sketches and a slate dissection table. The natural
philosophers who sailed with the fleet now study the beasts the portents keep sending. It quietly
explains the world without omens, a counterweight to the Augury order. (Pitch: after her fall,
Falla could find a place here. That links to tcg-designer's "Falla is not an Augur" mechanic.
Bryan and lore-keeper to rule.)

**Option A, recommended: Bestiary and Dissection.**
1. Every boss first-clear grants a **Specimen**. This is retroactive: bosses beaten before
   arc 4 (Owlbear, Stoneroc, the Treant and others) wait in the ice house.
2. **Commission a Study** costs 12 Standing. One study at a time. Findings return after the next
   won chapter, using the Aviary's falcon timer (the same tick, a different payload).
3. Findings:
   - (a) a **Bestiary entry**: art, lore, and the beast's weakness, shown in the briefing from then
     on wherever that beast appears. Information only. **MINOR.**
   - (b) a **beast mount** for the Hunter's Lodge (4.3). **MINOR** while the Lodge is display-only.
   - (c) **1-2 Forge components** into the inventory. **MAJOR**, and it belongs to the Phase 6
     approval (`ITEMS_FORGE_AND_TROPHIES.md`).

Why I recommend it: "dissecting the Owlbear" gives the fiction for how a boss turns into
components. It routes the Forge's input through a town visit rather than a raw boss drop, and
the study timer paces components, which helps the Forge's anti-brute-force problem. **Decision:**
this changes the Forge spec from "bosses drop components" to "bosses drop a specimen, study yields
components."

**Option B: Field Research (a perk tree).** Spend Standing on permanent town perks ("Ichthyology:
+1 lure," "Ornithology: Aviary offers 6 recruits"). MAJOR. It is a new progression system that
runs parallel to everything else. Not now. It could work as a pearl-city capstone.

**Option C: Bestiary only.** A "Bestiary" tab in the existing Collection binder, filled from
beasts already defeated, with silhouettes for unmet ones. MINOR and the cheapest.

**Recommendation:** build **C now** (so the Bestiary exists before the Science Center does), then
**A(a)+(b)** when arc 4 ships, then **A(c)** with the Phase 6 Forge if approved. Skip B.

### 4.7 Harbor. Arc 4.

Story-delivered and free. At launch it is a **district hotspot only:** the fleet's moorings, the
Science Center's front door, and a Fishing deep-water entry if the existing boat gear supports
one. Ship expeditions (send a ship, it returns with loot) would be a new faucet that copies the
Aviary. Parked. **MINOR** as scoped.

## 5. MINOR vs MAJOR

| Item | Class | Why |
|---|---|---|
| Remove Omen Lock town row (park code) | MINOR | One line |
| Town Center map overlay, district hotspots, locked silhouettes, Lord's Ledger | MINOR | UI/data; needs ux-director + art |
| Order Halls panel | MINOR | Lore + shortcuts |
| Hunter's Lodge display + renown, hook purchases | MINOR* | *Hook costs are a new sink: economy-designer sign-off, low risk |
| Carnival hub + Cups, Higher or Lower, Beast Toss, Bell, Puppet Booth | MINOR | No Standing, no power |
| Scriptorium Chronicle (with drift) | MINOR | Copy through the existing Lore reader |
| Bestiary tab in Collection; Science Center study for Bestiary + mounts | MINOR* | *Study fee is a sink |
| Harbor hotspot | MINOR | |
| **Counting House Crown Ventures** | **MAJOR** | New faucet, up to +25% per chapter |
| **Lodge Boons** | **MAJOR** | In-match power |
| **Bind Your Spell Book** | **MAJOR** | New authored card; in-match power |
| **Science Center components** | **MAJOR** | Part of the Phase 6 Forge; persistent inventory |
| Field Research tree; ship expeditions; loans | **MAJOR, not recommended now** | Parallel systems |

## 6. Recommended build order

1. Cut the Omen Lock row. (MINOR)
2. Town Center map overlay with silhouettes for everything not yet built. Do this **before**
   adding any building, or the left column breaks. (MINOR)
3. Bestiary tab in the Collection. (MINOR)
4. Hunter's Lodge, display-only, with fishing trophies. (MINOR)
5. Carnival: hub, Cups, Higher or Lower, Puppet Booth; Fishing moves in when arc 3 completes. (MINOR)
6. Scriptorium Chronicle. (MINOR; needs lore-keeper pages per arc)
7. Science Center study for Bestiary + mounts. (MINOR)
8. After Bryan approves: Counting House → Lodge Boons → Spell Book → components with Phase 6.

The Counting House is the arc 1 unlock, but its mechanic is MAJOR. If it is not approved in
time, ship it as a **story-only hotspot** (the clerk and the charter on the wall, ledger "opening
soon"). That keeps the foreshadow on schedule.

## 7. Risks

- **UI sprawl (highest).** The left column already holds Your Journey (growing to 9 arcs), 3
  town rows, the deck pair and QA. The town page must never scroll to reach Back. Two fixes:
  the Town Center collapses all buildings into one "Walk Theipeann" row (4.2), and finished
  Journey arcs fold into a single line, "The Chronicle: 4 arcs written," that opens the Scriptorium.
- **Economy inflation.** Ventures plus Fishing's measured +2.7 per worm together could out-earn
  chapters. Budget rule for economy-designer: all non-chapter faucets together stay at or under
  25% of chapter income for a typical lord.
- **Power creep.** Boons, the Spell Book and forged Trophies all add power, and they stack. Bosses
  are tuned at zero today. Cap and tune together (pve-pressure-designer), and keep every boon to
  once per chapter.
- **Lexicon collisions.** Trophy Room (bg5) vs the Trophy Wall; the in-match Scriptorium (bg12) vs
  the town Scriptorium. Keep the town names distinct, or accept the overlap on purpose.
- **Canon.** Religion is reserved for the gods expansion. The conspiracy must only be implied:
  lore-keeper reviews every clerk, Chronicle and puppet line.
- **Art load.** Six buildings, a district map and booth art are all Bryan's pipeline. Silhouettes
  and placeholders must read fine on their own.

## 8. Questions for Bryan

1. Approve the **Counting House Crown Ventures** (a capped faucet), or keep the bank story-only?
2. Approve **Lodge Boons** (in-match power), or keep the Trophy Wall display-only?
3. Approve **Bind Your Spell Book** for tcg-designer to budget?
4. Science Center: OK to change the Forge input to "specimen, then study, then components"
   (Option A)?
5. Omen Lock: OK to cut the town row and park the code?
6. Should **Better Than Goods** (Jaord's shop) become the new face of the existing Tackle Shop /
   Fishmonger pages (a reskin), or stay a sign on the map for now?
7. "Installing leadership" in arc 2: flavor only (named leaders in the Order Halls), or do you
   want a choice system (appoint a steward with a perk)? A choice system would be MAJOR.
8. Sanctum: keep it lore-neutral until the gods canon, or do you already have a faith in mind?
