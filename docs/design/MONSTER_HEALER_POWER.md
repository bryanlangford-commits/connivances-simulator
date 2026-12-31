# Monster Power: Mending (a healer for boss and quest fights)

Design note, 2026-12-31. Owner: pve-pressure-designer. Status: **captured, not built.**
Source: Bryan, 2026-12-30: "a cool monster power for hero monster fights is monster healing of other monsters...
not that that is in the creeping doom."

**Scope.** Your Journey bosses, Bulletin Board quest stages, and the tiered Challenge modes. **Not** Creeping Doom /
Seeping Portal, and not `monster_abilities.gd` (the PvP / Creeping Doom roll table). No change to any built fight
until Bryan picks a home for it (see "Where it fits").

## How it rides what we already have

- Boss HP already persists between turns (chip damage in `cave_base.gd`, the Stoneroc, the Horsemen). Mending
  works only because of that, and it adds **no new harm**. It never strikes the player. Its only cost is extra
  turns of the boss's existing batter and disables, under the fight's existing loss clock. (Falla lesson: ride the
  harms we have.)
- Precedent: War, the second Horseman, already grows +2 HP each turn unless he is struck that turn ("warded"). The
  Mender's stagger variant copies that rule exactly, so players meet one idea, not two.
- Raising the dead already belongs to the Captain's **Muster** (Sundering Stone tutorial). Mending stays separate.

## The base rule: the Mender

A **Mender** is an attendant beast in the fight's `beasts` row: low HP (first pass **6**), takes **any ATK**, and
does no damage.

| Question | Rule |
|---|---|
| Who it heals | One other living monster: the one **missing the most HP**. Ties go to the boss, then left to right. |
| How much | **2 HP**, never above that monster's max HP. |
| When | At dusk, at the **start** of the monster turn, before the batter. |
| Cap | **One mend per Mender per monster turn.** Two Menders in one fight is not allowed. |
| Self | It **cannot** heal itself. |
| The dead | **Cannot raise the dead.** A felled monster stays felled. |
| Enraged | It **cannot** heal a phase-2 (enraged) boss. The frenzy will not be tended. It still has one target to work on in phase 1. |
| Nothing to heal | Every ally at full HP: it idles, and its line says so. |
| Kill guarantee | Damage that drops a target to 0 resolves on the player's turn (death or enrage happens at once), so a Mender can **never** steal a kill. It can only undo chip damage on a monster that is still standing. |

**Arrival (avoids the obvious answer).** If the Mender starts on the board, "kill it on turn 1" is always right, and
that is a fun bug. So by default the Mender **waits** (the existing `waits` flag) and arrives on turn 3, telegraphed
from turn 1: "A Sap-Wisp drifts down in 2 turns." When it arrives, the player has a real choice: spend about one
turn of ATK to kill it, or race the boss into phase 2, which switches the Mender off.

## Telegraph (it must be readable before it happens)

1. **The Mender's own line** (`_beast_line`): `mends The Stoneroc +2 at dusk · any ATK`. If nothing is wounded:
   `nothing to mend`. While waiting: `arrives in 2`.
2. **A pip on the target it will heal**: a small `+2` beside the HP bar, in the **monster warning colour** (the
   purple used for Muster). It must not use the green or gold of the player's Heal "+" affordance, which means
   "you can click this."
3. **One-time briefing warning** the first time a lord meets a Mender (same pattern as the Muster warning):
   "It closes its master's wounds every dusk. Fell it, or finish the phase before it matters."
4. **Log line after it acts**: `The Sap-Wisp closes 2 of the Stoneroc's wounds (12 -> 14).`
5. Ask **ux-director** for a faint "ghost" segment on the HP bar showing what dusk will undo.

## Counterplay, and what it costs

- **Focus the healer.** 6 HP, any ATK. Cost: about one turn of output that is not hitting the boss, while the boss's
  batter keeps ticking.
- **Burst through it.** The boss's phase 1 ends the moment its HP reaches 0, and the Mender is switched off in
  phase 2. A big turn makes the Mender irrelevant. Cost: you must have built for burst.
- **Off-type weakness (optional dial).** The Mender takes any ATK, so it can always be answered. It may also be
  weak (double damage) to a type the boss is NOT weak to. Example: Stoneroc weak to Siege, its Mender weak to
  Creature. That makes the player choose: Siege on the boss (doubled), or Creature on the Mender. Never make a
  Mender wounded *only* by one type. A deck without that type would face a threat it cannot switch off.
- **Morale and Siege.** No special rules beyond the weakness dial. Morale (Generic) is the easiest answer because
  every ATK spend already draws on Generic first.
- **What does not help:** Walls (excluded from cave stages), and turtling. The Mender never targets your board, so
  it does not reward building nothing.

## Variants

1. **Stagger** (difficulty dial, copies War's ward): a Mender struck at all this turn does not mend at dusk. With
   the current spend rule (`spend = min(pool, hp)`), even a small leftover strike is never wasted. Easier tier.
2. **Hymn** (aura, for multi-foe fights): while it lives, **every** other living monster mends **1** at dusk,
   instead of one ally mending 2. It is weak when one target is being focused, and strong against spread damage.
   Counter: kill the singer, or fell targets one at a time, since the dead are not mended. Pip shows `+1` on each.
3. **Last Rites** (hardest Challenge tier only; the one exception to "no raising the dead"): once per fight, when a
   monster falls while the Mender lives, the Mender spends its next dusk raising it at **half** max HP. It is
   telegraphed for a full player turn: `Last Rites: Conquest rises at dusk`. Counter: kill the Mender in that
   window. If it dies, the rite fails, and the board says so.

## Where it fits

| Fight | Fit | Notes |
|---|---|---|
| **Teaching stage**: a two-foe short side-quest stage (the Blackfallow / Orchard / Mill template) | **First meet** | Low stakes, so the player learns "kill the healer" before any boss uses it. Matches the boss-weakness foreshadow pattern. |
| **The Hollow Warden** (Magic Forest boss) + a Sap-Wisp | **Best boss fit** | A wood that heals itself is on theme: the bark regrows. Its weakness is Creature, so the Wisp's off-type could be Morale. The Wisp-Ring stage can foreshadow it. Put it in a Challenge tier or a new chapter; the built fight stays as it is. |
| **Long Winter, The Risen finale** | **Hymn, Challenge tier only** | Four 6-HP foes at once, any ATK, a 5-turn clock. Hymn makes spreading damage worse and focusing better. The base Long Winter is untouched. |
| Owlbear | No | First boss, and the Bone Stair "opening wound" gift would just be healed away. |
| Sundering Stone tutorial | No | All-or-nothing DEF, so chip healing means nothing there. Muster already covers revival. |

Bryan's tiered Challenge modes (2026-12-30) are a good home: "+ Mender" is a clean, readable difficulty step.
Rewards for those tiers belong to **economy-designer**.

## Fun lens

- **Serves:** **Challenge** (a target-priority choice every turn after it arrives), **Discovery** (met in a quest
  stage, recognised at the boss), **Narrative** (a monster that tends another has a motive; a loss tells its own
  story: "the Wisp kept closing its wounds"), **Fantasy** (the classic "drop the healer first" fight).
- **Costs:** pace. An HP bar going backward can feel like a grind. The 2-HP cap, the late arrival and the phase-2
  shut-off are all there to keep it short. **Fellowship** gets nothing in single-player, but this is a strong co-op
  hook later (one lord takes the Mender, the other bursts the boss). **Expression** gains a little if the off-type
  dial is used, because broad decks get rewarded.

## Readability check

Before dusk, can the player answer all five? **Who** gets healed (pip). **How much** (number). **When** (dusk,
stated on the line). **How to stop it** (kill it, or end the phase). **When it arrives** (countdown). If any of these
is missing on the board, the power is not ready to ship.

## Open, and what needs measuring

- **Measure first:** average ATK per turn and median phase-1 length at each boss, from bot runs. The target is that
  killing the Mender costs about **one turn** of output. Mend 2 / HP 6 is a placeholder until then.
- **Name:** "Hedge-Mender" is already a reserve Farmer card (f10, a player Repair card). Use a creature name for the
  monster (Sap-Wisp, Knitter, Tender) and "Mending" as the power word. Over to **lore-keeper**.
- **Multiplayer:** none of these fights are networked today. If a hero fight ever goes co-op, should "missing the
  most HP" ignore which player did the damage? (Assumed yes.)
