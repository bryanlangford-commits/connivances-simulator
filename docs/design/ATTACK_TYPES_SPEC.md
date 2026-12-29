# Attack Types: One Symbol, Contextual Effectiveness (design pass)

Owner: Design Lead. Status: recommendation for review. Numbers / combo safety to
`tcg-designer`; new keyed-target plumbing flagged to engineering.

> **REVISION (supersedes the prior draft).** The earlier version of this doc
> proposed keeping three colors and adding a colored chip behind the number. That
> is NOT the model. Bryan's call: **one attack symbol everywhere (⚔)**. The three
> pools still exist under the hood and decide effectiveness, but the player never
> sees three symbols or three colors competing for the eye. All type intelligence
> surfaces **contextually, at the moment of attack**, as plain effective ⚔ plus a
> one-line explanation of the best tool for this target. Everything about colored
> dots and restoring three colors is dropped.

## Rulings (Bryan, 2026-11-24) — CANON

These settle wall-doubling vs creature-immunity. They override any earlier text in
this doc where it conflicts (the Portcullis section below is reconciled to match).

1. **Walls stay Weak-to-siege, full stop.** One promise: siege is the fast way
   down, but anything chips a wall and nothing is hard-stopped. Do NOT build a
   "wall immune to creature." Doubling (an incentive) and immunity (a gate) are
   distinct jobs and must not share the wall identity; stacking both would
   double-punish creature decks and blur what "wall" means.
2. **Creature-immunity lives on the ENEMY ITSELF, never on a wall.** It belongs on
   a foe whose fiction sells it: a thing with no flesh to claw (iron construct /
   golem, wraith / incorporeal, carrion swarm). Its PURPOSE is a deliberate, rare
   check on the Conjurer / Brood creature-flood archetype, forcing those decks to
   splash siege or morale. It stays **named boss spice**, not a base-loop tax,
   consistent with the keying-is-boss-spice rule.
3. **Creature-immunity is EXCLUDED, not halved.** Creature counts 0; siege and
   morale count full. Effective ⚔ = s + m. "Wasted, bring another tool" reads
   instantly; "halved" makes the player do arithmetic and still rewards the wrong
   tool. (Supersedes the earlier "excluded vs halved, left to playtest" note.)
4. **Retire the Portcullis (bg6) as the testbed.** Do not ship a creature-immune
   wall subtype. If a DEFENSIVE player-side card that blocks enemy creature attacks
   is ever wanted (the original portcullis role), that is a separate thing on a
   different axis (protecting YOUR Kingdom), not an attackable creature-immune
   wall. Out of scope here.

Already built, for alignment: the engine resolves effective ⚔ per target and the
aim line is warm copy (one ⚔ everywhere; ⚪ is Morale). A creature-immune MONSTER
plugs straight into the existing effective-⚔ path (creature -> 0, siege + morale
full). So these rulings are flavor / placement guidance for future cards, not new
plumbing beyond making such a foe a target.

## The model in one line

The player thinks **"I have ⚔ N."** When they aim at a target, the game does the
type math for them and tells them, in words, the **effective ⚔** against THIS
target and which of their attack helped or was wasted.

## What the code does today (verified)

- Three pools exist and sum to the total: `atk_creature`, `atk_siege`,
  `atk_generic`, `total_atk()` (`scripts/game_state.gd` ~L160, L2428).
- HUD arsenal currently shows a breakdown: `⚔ N (🟡a 🔴s ⚪g)`
  (`scripts/table.gd` ~L1730). **This breakdown parenthetical is removed** under
  this model (see §3).
- Card pips already use ONE sword shape plus a type word; the dormant per-type
  shapes `_burst`/`_claw`/`_ram` stay retired (`scripts/card_view.gd` ~L911).
- Keying is live in two modes only: Horsemen Ward (War 🟡-only, Famine 🔴-only,
  Conquest/Death any) and Castle "siege doubles vs the Wall." Creeping Doom and
  the Sundering Stone use `total_atk()` vs HP. Keying stays **named boss spice**;
  this is confirmed, not under review.
- Generic is renamed **Morale** for the player (confirmed). Keep the internal keys
  `generic` / `atk_generic` unchanged; this is a label swap only.
- **Creature-immunity is a MONSTER trait, not a wall** (per Ruling 2). It plugs
  into the effective-⚔ path on a foe whose fiction sells it (golem, wraith,
  carrion swarm): creature -> 0, siege + morale full. The old `bg6` Portcullis is
  retired as the testbed (Ruling 4); walls keep only siege-doubling (Ruling 1).

---

## 1. The single symbol: ⚔ everywhere

- **Cards:** the attack pip is `⚔ N`, one symbol, always. No colored dots, no
  per-type glyph, no colored chip.
- **Arsenal / HUD:** `⚔ N`, resting. No breakdown parenthetical.
- **Every target** (walls, horsemen, portal, raiders, a creature-immune foe): one ⚔ in its
  readout. A keyed target does not get its own weird symbol; it gets an
  explanation when you aim (§3).

The three pools are a hidden mechanical layer. They never appear as competing
symbols. They only ever appear as a single resolved number (effective ⚔) plus
prose, and only at the moment it matters.

---

## 2. How a CARD conveys the KIND of attack it makes (using only ⚔)

The player still needs to know what they are building, so they can pick the right
card for a keyed fight. Carry the kind as a **quiet word qualifier beside the
single ⚔**, never as a second symbol or a color.

### Card stat pip template

`⚔ N Creature` / `⚔ N Siege` / `⚔ N Morale`

- One sword, one number, one lowercase-weight type word. The word is secondary
  typography (smaller, muted), not a competing mark. It answers "what kind" without
  adding a symbol.
- A card that makes plain untyped attack (rare) shows just `⚔ N`.
- This is barely a change from today's pip (sword + word "Creature/Siege/
  Generic"); the real changes are: rename Generic -> Morale, demote the word to a
  quiet qualifier, and never add color.

### Body / rules-text convention

The card data currently hand-types colored dots in rules text (for example
`+2 🔴`, `+1 ⚪`, `Wounded only by 🟡 Creature ATK`). **Replace every inline
colored dot with the single ⚔ and a type word:**

| Today (colored dot) | Becomes |
|---|---|
| `+2 🔴` | `+2 ⚔ Siege` |
| `+1 ⚪` | `+1 ⚔ Morale` |
| `+1 🟡 per creature` | `+1 ⚔ Creature per creature` |
| `Wounded only by 🟡 Creature ATK.` | `Wounded only by Creature attack. (⚔)` |
| `🔴 Siege deals DOUBLE to the Wall` | `Siege attack counts double against the Wall. (⚔)` |

Rule of thumb: one ⚔ per attack reference; the type is always a WORD
(Creature / Siege / Morale), never a dot or a color. Strip 🟡 / 🔴 / ⚪ from all
card body text and antagonist effect strings.

### Do we show the word on every card, or only where type matters?

Show it on **every card that produces attack.** The player cannot plan for a keyed
boss if the composition of their own board is hidden. The word is cheap (it is not
a symbol and not a color), so there is no clutter cost that justifies hiding it.
What we are removing is the three-symbol / three-color PRESENTATION, not the
information that an attack has a kind.

---

## 3. Contextual effectiveness at the moment of attack

This is the heart of the model. When the player aims the Arsenal at a target, the
game reconciles their pool composition against that target and shows **effective
⚔** (green if it fells the target, red if short) plus one warm line explaining the
math and the best tool. The resting Arsenal stays `⚔ N`; this reconciliation only
appears while aiming.

### Effective ⚔ math per target

Let c = creature pool, s = siege pool, m = morale pool.

| Target | Effective ⚔ | Why |
|---|---|---|
| **Unkeyed** (raiders, Portal, Stone, Golem, Keep) | c + s + m (plain total) | color does not matter |
| **Wall (Weak to siege)** | 2s + c + m | siege counts double; others count once |
| **Creature-immune monster** (golem / wraith / swarm) | s + m (creature contributes 0) | no flesh to claw; rams and morale still land |
| **Ward: Creature-only** (War) | c | only living attack bleeds it; siege and morale are wasted |
| **Ward: Siege-only** (Famine) | s | only engines crack it |
| **Ward: any** (Conquest, Death, Risen) | c + s + m | takes anything |

Notes:
- **Wall math is already in code** (`castle_siege.gd`: `siege*mult + generic +
  creature`, mult 2 on the wall). Keep it; just change what the aim line SAYS
  (§ copy below).
- **Creature-immunity is EXCLUDED, not halved (Ruling 3):** creature counts 0,
  siege and morale count full. This lives on the monster, never on a wall
  (Rulings 1, 2). No playtest toggle to "halved"; the ruling is final.
- **Ward is a lock (wrong type does nothing); Wall-doubling is a soft incentive**
  (favored, never a hard zero on the whole pool); creature-immunity zeroes one
  pool but leaves the other two full. All resolve to a single effective ⚔; the
  player never counts types themselves.

### Exact Arsenal / aim-line copy (Bryan's voice: plain, warm, no em dashes)

One line, shown under the big effective `⚔ {N}`. Green when effective ⚔ fells the
target, red when short. When short, the second half names the tool to bring.

**Unkeyed, enough:**
> ⚔ 9. Enough to fell it.

**Unkeyed, short:**
> ⚔ 7, and it needs 10. Three short.

**Wall (Weak to siege), enough:**
> ⚔ 12 here. Your siege counts double against the wall.

**Wall, short:**
> ⚔ 8 here, and the wall needs 14. Your siege counts double, so more siege is the
> fast way down.

**Creature-immune monster, enough:**
> ⚔ 5 here. Beasts find nothing to claw, so your creature attack sits this one out.

**Creature-immune monster, short (and the shortfall is creature-heavy):**
> ⚔ 3 here, and it needs 7. Claws and fangs find nothing to bite. Bring siege or
> rally morale.

**Ward, Creature-only (War), enough:**
> ⚔ 4 here. War only bleeds to the living, so your summoned creatures are what
> land.

**Ward, Creature-only, short (player has siege/morale but little creature):**
> ⚔ 1 here, and War needs 10. He shrugs off engines and morale. Summon beasts or
> send warriors, then strike.

**Ward, Siege-only (Famine), short:**
> ⚔ 2 here, and Famine needs 9. Only the engines crack him. Raise your siege, then
> strike.

**Ward, any (Death / Conquest / Risen):**
> ⚔ 9. Enough to fell it.  *(same as unkeyed; any attack counts)*

Copy rules: always lead with the resolved `⚔ {effective}` so the player reads one
number, not a breakdown. Never print c/s/m as three numbers. Name the right tool
only when the player is short, so the help appears exactly when wanted.

---

## 4. Concrete build

### Design decisions (mine)

1. One symbol ⚔ on cards, Arsenal, and every target. Kill the three-symbol /
   three-color presentation.
2. Card attack kind = a quiet word qualifier beside ⚔ (`⚔ 2 Siege`), on every
   attack-producing card. Strip 🟡/🔴/⚪ from all body and antagonist text; use
   `⚔` + the word.
3. Rename Generic -> Morale (player-facing label only; keys unchanged).
4. Effective-⚔ table in §3 is the combat contract. A creature-immune MONSTER
   excludes creature (contributes 0); Wall doubles siege; Ward counts only its
   type; unkeyed is the plain total.
5. The reconciliation + explanation appears only while aiming. The resting Arsenal
   is `⚔ N` with no breakdown.

### Build items to call out

- `scripts/table.gd` ~L1730: change the resting label from `⚔ N (🟡a 🔴s ⚪g)` to
  `⚔ N`. Remove the dot breakdown.
- Aim system: compute effective ⚔ per the §3 table (the data is already exposed by
  `can_attack` / `attack_read`, including the Castle's doubled `power_text`), show
  it as the headline number, color green/red on effective-vs-HP, and print the
  matching §3 copy line. This is the main new UI work.
- `scripts/card_view.gd`: keep the single `_swords`; demote the type word to a
  quiet qualifier; rename the "Generic" label to "Morale"
  (`_YIELD_LABELS`). Keep `_burst`/`_claw`/`_ram` retired.
- `data/cards.json` and antagonist effect strings: strip 🟡/🔴/⚪ inline dots;
  rewrite as `⚔ + word` per the §2 table. Rename "Generic ATK" to "Morale attack."
- `four_horsemen.gd` `_atk_name` and the objective/line strings: drop the colored
  dots, name the type in words, feed the §3 Ward copy.
- `scripts/game_state.gd` ~L159: fix the stale "Typed weaknesses/wall-doubling
  deferred" comment while in there.

### Canon calls (Bryan's) — settled

- Final word for ⚪ is **Morale** (confirmed).
- Walls are Weak-to-siege only; creature-immunity is a monster trait, excluded not
  halved; old Portcullis testbed retired (Rulings 1 to 4). No open questions here.

### Technical risk / scope (not my call)

- **No new wall subtype.** Creature-immunity rides the EXISTING effective-⚔ path on
  a monster (creature -> 0, siege + morale full), so making such a foe a target is
  the only plumbing: it needs to expose a `creature_immune` flag the aim layer can
  read, the same way the Horsemen expose `woundedBy` and the Castle exposes its
  wall-double. Near-zero conceptual lift; confirm the flag hooks in cleanly.
- A defensive player-side "block enemy creature attacks" card (the old portcullis
  role) is a DIFFERENT axis (protecting your Kingdom) and is out of scope here; do
  not conflate it with a creature-immune attackable foe.

### Handoff to `tcg-designer`

- Keep every Ward satisfiable in its mode's market (the right guild is reachable).
- **Which future monsters get creature-immunity**, and how rare. It is the
  deliberate check on the Conjurer / Brood creature-flood (Ruling 2), so place it
  where that archetype would otherwise run away, and keep it named boss spice, not
  a base-loop tax.
- **Guarantee a creature deck always has a siege or morale out** in any mode that
  fields a creature-immune foe, so the check teaches a splash rather than hard-
  walling the archetype.
- Confirm the `⚔ + word` body-text convention across the card set so no card still
  prints a colored dot.
