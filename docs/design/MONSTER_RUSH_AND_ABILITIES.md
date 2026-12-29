# Monsters on a shared board: the rush, the call, and their powers

> **2026-12-29 rulings (built in Godot):** the Portal cannot be attacked while ANY monster still guards it (multiplayer used to open at 2 guards left); the host picks the monster count (players + 1 by default, or 4, 5, 6) instead of a fixed 6; ties for most VP go in turn order; each monster shows its motive; the Fifth Protector arrives sealed ("wakes 3 turns after it takes up the guard") and acts like the rest. See `docs/SOURCE_OF_TRUTH.md`.

Built 2026-12-20 for shared Creeping Doom (2 to 5 players, and the AI rival match). Single-player is unchanged.
Bryan's rulings, worked through separately by design-lead and tcg-designer; both agreed, with changes.
Replaces sections A, D, E and G of `SHARED_THREAT_TARGETING.md`.
Code: `scripts/antagonists/portal_guardians.gd` (from "The shared board") and `monster_abilities.gd` in the Godot repo.
Test: `tests/test_monster_rush_v131.gd`.

## One monster round, in order

1. Every seal whose condition is met breaks, and the waking monster's power is announced.
2. Players are ranked by VP, most first. Ties: more standing permanents, then chance.
3. Down that order, each board is hit until nothing more on it can be. Each monster acts once.
   - **Walls first.** The fewest ground monsters that can break the softest Taunt Wall do it, alone or together.
     There can be several rushes in a round. Fliers never join; they go over.
   - **Then strikes.** The rest hit what they can beat alone. Caravans draw everyone; the Minotaur takes the
     toughest, Gargantuan the softest, others the most VP. The Ghoul takes only Farms, and lends its strength to
     a rush only when there is no Farm in reach.
   - **Then they gang up** on any other permanent too tough for one. Creature-types never count toward a Portcullis.
4. If every board is knocked out, each monster left over razes a market slot (never the Ghoul).
5. **The call.** If the top player's board was not touched at all, the Portal answers with one of these:
   an unused monster; then a slain one, which returns once and gives no second prize; then a surge, +1 ATK to
   every monster for good. Arrivals are unsealed and act from the next round. One monster alone waits a round
   before calling. The Ghoul alone never calls.
6. Unsealed monsters hold the field. They no longer go back to guarding, which let a wall cover the Portal too.

## The powers, monster by monster

One of the three is picked at random each game. It is on only while that monster is unsealed and alive. Putting
it back to sleep switches it off. It never carries onto the card you win.

| Monster | Power | What the player reads |
|---|---|---|
| **Minotaur** | Red Mist | Each permanent the Minotaur disables on its own gives it +1 ATK, up to +3. |
| | Bellow | A player the Minotaur strikes draws 1 fewer card next turn. |
| | Through the Gates | Walls cannot stop the Minotaur. |
| **Silent Stalker** | Unseen Blade | What the Stalker disables cannot be repaired or healed until the monsters act again. |
| | Ambush | The Stalker strikes twice on the turn it wakes. |
| | Shadow Veil | The Stalker has +2 HP while another monster is unsealed. |
| **Gargantuan** | Wallbreaker (Bryan's) | Unsealed monsters deal double damage to Walls. |
| | Thunderous Tread | All other unsealed monsters have +1 ATK. |
| | Underfoot | When Gargantuan strikes, it also crushes one permanent of DEF 3 or less on that board. |
| **Dank Beast** | Festering Wounds | Each player may repair or heal only once per turn. |
| | Swamp Fog | Every player draws 1 fewer card at the start of their turn. |
| | Rotting Hide | Dank Beast has +2 HP while the last permanent it struck stays disabled. |
| **Dragon** | Hoard Tax | The first card each player buys each turn costs 1 more Influence. |
| | Wildfire | When the Dragon wakes, each player's weakest permanent is disabled. A player's last one is spared. |
| | Take Wing | On even rounds the Dragon flies over Walls. |
| **Noxious Beast** | Breath of Famine | On even rounds, after the monsters act, the Auspice becomes Famine. |
| | Poisoned Wells | Every player starts their turn with 1 less Food. |
| | Contagion | When the Noxious Beast strikes, one permanent of DEF 3 or less on the next player's board is disabled too. |

### The ones some players want alive (Bryan, 2026-12-20)

Green ribbon. One of three per game, on for **every** player while that monster is unsealed. Numbers checked by
tcg-designer. Test: `tests/test_monster_boons_v134.gd`.

| Monster | Bonus | What the player reads |
|---|---|---|
| **Nightmare** (7 ATK, flies) | Lucid Dreams | While unsealed, every player starts each turn with 1 more card. |
| | Omens | While unsealed, each player's first Auspice change each turn draws a card. |
| | Sleepless Fields | While unsealed, each player's first working Farm makes 1 more Food each turn. |
| **Fiend** (9 ATK on a shared board) | Bloodlust | While unsealed, each player's first Warrior each turn gives +1 ATK. |
| | Dark Bargain | While unsealed, conjurations cost 1 less Influence. |
| | Hellforge | While unsealed, each player's first active Siege gives +1 Siege ATK each turn. |

- **The Fiend** threatens nothing but its fists, so it hits for 9 here (7 printed, 7 in single-player, 7 HP).
- **Ghoul Shaman: Grave Tax**, always on, even sealed, in single-player too. Conjurations cost 1 more Influence. The
  rule is old; the ribbon is new. Dark Bargain cancels it.
- Each bonus pays once a turn and is never taken back. Dark Bargain never makes a conjuration free. Lucid Dreams and
  a lost-card power cancel out.
- **The Portal** has none.

**Limits that keep games fair**
- A game rolls at most two powers that get through defences (Red Mist, Through the Gates, Wallbreaker, Thunderous
  Tread, Take Wing), two that shrink turns (Bellow, Swamp Fog, Hoard Tax, Poisoned Wells) and one that slows
  repairs (Unseen Blade, Festering Wounds).
- No one loses more than 1 card and 1 Food a turn to powers. Food never drops below 1 this way.
- Hoard Tax skips free cards, and conjurations while the Ghoul is already taxing them.
- Forced Famine does not count toward the "4 Auspice changes" seal.
- A rush never sets off a "when it strikes" power. The surge is on top of the +3 ATK cap.

## What the bulk matches showed (2026-12-20)

- Old rules: 3 of 240 bot matches never finished in 60 rounds. New rules: 0 of 240, similar length. Boards of up to
  three DEF 40 Walls with no repairs all fall.
- With stand-in players who build and repair: the leader's board is 16 to 68% down after a monster round, against 2
  to 32% for the others (old rules: about equal). The leader at round 8 still wins 43 to 85% of games. Stand-ins do
  not model income lost from a disabled card, so real leaders will feel it more than this.
- A cap on hits per player (both reviewers asked for one) made almost no difference at 2 or 3, so it is off.
  It is one number if friends find leading miserable: `board_cap`.

## Open for Bryan

- **Round limit.** If players keep repairing everything, a match can still run on. Both reviewers want a hard stop
  (for example, most VP wins at the end of round 40). Not built; it is a new ending.
- **Single-player.** Should it get the new rush, the call and the powers too?
