# Falla, the Unsworn: a mechanic for the augur who was cast out

Owner: tcg-designer. Status: PROPOSAL, nothing built. Date: 2026-12-25.
Source request: Bryan wants Falla, the only failed augur, to have a mechanic that makes it matter that she
is *not* an Augury Mage. The order's rules are a cage. Outside the cage she sees what its members can't.

## Where she stands today (read from `connivances/data/cards.json`)

- `falla`: guild Factionless, `subtype` null, cost 3 Influence + 1 Food, 2 VP, +2 Influence, "MAY change
  the Auspice freely." Signature, 2 copies, shop rating 4.
- So today she is a Channeler (`a3`) with +1 VP. Nothing about her plays differently from an augur.
- Every Augury check in the engine reads `subtype == "Augury Mage"` (Mage Caller scry, Herbalist,
  Doomsayer, Necromancer, the `requiresAugury` gate on Sleep Spell). Her null subtype already means she
  never counts. The contrast exists in the code. It just isn't *on the card*, and she gets nothing for it.
- Design constraint from Bryan's "Game changes" notes: slow the pace of Auspice changes and make them more
  prudent. So the answer is not "Falla swings the season more often."

## Three options

### Option A: Clear Sight (the reversed scry), RECOMMENDED

**Text:** `Clear Sight: Reveal the top card of your deck. If it is not an Augury Mage, draw it. If it is,
put it on the bottom.` (Keeps her existing "MAY change the Auspice freely.")

**How it reads her status:** it flips the Mage Caller (`a2`). The order's call ("if Augury Mage, draw it")
reaches only its own and can never pull Falla. Her sight works the other way round: she draws everyone
the order would pass over and sends the order's members to the bottom of the deck.

**Fantasy:** the order looks inward. Falla, cast out, sees the whole field and sees through the
robes. Putting augurs on the bottom is her refusing to be fooled by them a second time.

**Power notes:** in a Warrior, Builder or Farmer deck with an Auspice splash, this is a cantrip that hits
about 75 to 90 percent of the time. In a heavy Augury deck it's a filter that buries your own mages, a
small real cost. That's the build-around: she's best in decks that don't depend on the order. Augury decks
can still run her for the Auspice change, but she's not an auto-include there.

**Abuse risks:** low. It's a one-card reveal with no loop. It can draw the second Falla (also not an
augur), which is fine with the 2-copy cap. It adds no Auspice changes beyond what she already grants.
Bottoming an augur doesn't cycle into anything.

**Engine complexity:** small. The Mage Caller's reveal routine with the test reversed, plus "move to
bottom" on a miss. It reuses the existing reveal overlay, and there's no player choice to prompt.

### Option B: Her Own Season (a private Auspice)

**Text:** `Choose an Auspice other than the current one. Until end of turn, it applies to you instead.`
(Replaces "MAY change the Auspice freely.")

**How it reads her status:** the order's doctrine is one season read for everyone. Augury Mages change
the shared Auspice. Falla is outside the doctrine, so her reading is hers alone.

**Fantasy:** the strongest one. Everyone else lives under the kingdom's season while she lives under her
own.

**Power notes:** single player: you get a season's benefit while the shared season (which drives monster
`auspiceTag` HP buffs) stays where it is. That's quiet but real value. Multiplayer: she can't be starved
by a rival's Famine, and her Harvest doesn't feed rivals. That's a big defensive swing in PvP.

**Abuse risks:** medium. Necromancer counts Auspice changes, so I'd rule that a private season doesn't
count as a change. Questions follow fast: which season do the Mystic-gated cards (`a4`, `a5`, `c1`) read
for you? What about the turn-start draw and the Winter hand freeze? Each one needs a ruling.

**Engine complexity:** high. Every place the engine reads "the" Auspice (farm food, Mystic draw, Hunter
legend sends, Usurp, Winter freeze, Mystic-gated text, monster HP) would have to become "the Auspice for
this player," and the networked view would have to show two seasons at once. Big UI and QA cost. Park it
for a later expansion, maybe as a Creators-era card.

### Option C: Defiance (the seal against the order)

**Text:** `Until your next turn, Augury Mages cannot change the Auspice.` (Keeps her own change.)

**How it reads her status:** the lock binds the order and nobody else. Her own change, the Ghoul Shaman
trophy and Dark Magic aren't Augury Mages, so they still work. The more your deck relies on augurs, the
more the lock hurts you. That's exactly the "better off not being one of them" pressure.

**Fantasy:** she freezes the season on the order that betrayed her. It also fits Bryan's wish to slow
Auspice changes.

**Power notes:** multiplayer: strong hate against Augury opponents and a direct answer to Famine-starve
plans. Single player: almost blank, or a drawback, because no rival augurs exist there and the season
persists anyway. Since the campaign is the main thrust right now, that rules it out as her headline.

**Abuse risks:** a lock-out play pattern in PvP if two Fallas chain every turn. It needs a "not on
consecutive turns" rider or a one-turn duration.

**Engine complexity:** medium. Auspice uses are plain strings today ("any" / "mystic-harvest"). They'd
need to carry their source so the lock can tell an Augury use from a non-Augury one, plus a shared lock
flag with an expiry.

## Recommendation: Option A, with an "Unsworn" keyword

### Final card

```
Falla                                          4 Influence · 1 Food
Recruit · Unsworn                              VP 2 · +2 Influence
-------------------------------------------------------------------
MAY change the Auspice freely.
Clear Sight: Reveal the top card of your deck. If it is not an
Augury Mage, draw it. If it is, put it on the bottom.
```

- **Cost 3 -> 4 Influence.** Channeler-plus-a-VP plus a near-cantrip is above rate at 3. At 4 she sits
  beside the Witchdoctor (`a7`): one less Influence in exchange for card flow and a VP. Signature budget,
  not a bomb. Economy-designer owns the Standing price. My service rating stays **4**.
- Keep the 2-copy signature cap.
- Data shape: `subtype: "Unsworn"`, guild stays `Factionless`.

### Supporting keyword: Unsworn (glossary entry, never printed in the rules box)

> **Unsworn.** Belongs to no order. Never counts as a member of any guild: not for counts, gates,
> reveals, or "counts as" effects.

Why a keyword and not just "Factionless": it turns the absence into something the player can read on the
type line. When a Mage Caller misses on her, the reveal reads "Falla, Unsworn," which tells the story by
itself. It also gives later banished figures a shared home. One open lexicon point for Bryan: the
Collection and Shoppes UI group Factionless cards under **"Unaligned."** I recommend renaming that group
to **"Unsworn"** so there's one word for one idea. Bryan's call.

No second card is needed now. If a payoff is ever wanted, it should count Unsworn cards rather than
punish Augury, so the order stays playable.

## Interactions to check

| Card | Interaction | Ruling |
|---|---|---|
| `a2` Mage Caller | Its reveal never pulls Falla. Her reveal bottoms the Caller. | Intended. This is the mirror. |
| `a6` Herbalist | Falla yields no Food. | Intended. |
| `a9` Doomsayer | Falla gains no ATK and isn't counted. | Intended. |
| `a8` Necromancer | Her change raises the per-change count, so every *augur* gets +1, Falla gets 0. | Intended irony: the order profits from her gift and gives her nothing. No new risk vs Channeler. |
| `j_sleep` Sleep Spell (`requiresAugury`) | Falla doesn't open the gate. | Intended. Confirm with Bryan. |
| `a4` Soothsayer, `a5` Scribe, `c1` | Season-gated, not guild-gated. Her change to Mystic enables them. | Fine. |
| `ai`, `a3`, `a7`, `mn_ghoul`, `j5` | The other season sources. | No change. |
| `w1` Pikeman | Both reveal. In a Warrior deck, Falla's reveal hits almost always. | This is the deck she wants. |
| `w3` Trainer | A precedent for "counts as". | Unsworn overrides any future "counts as" on her. |
| Omen Lock | Its goal text says "Change the Auspice with an Augury card." Falla's change works in code (any change is noted), but the text excludes her. | Reword to "Change the Auspice" if the Lock survives. |

**Single-player chapters:** Clear Sight is steady card flow in the non-Augury decks most chapters push
(Warriors in the border fights, Builders and Farmers in Theipeann). Her season change helps solve the
chapter puzzles (Harvest for food, Hunter for Legend). Story beat: unlock her after the chapter where her
fall is revealed. Her type line then becomes the payoff for that chapter.

**Multiplayer:** the season stays shared, so her change helps or hurts rivals exactly as a Channeler does.
Clear Sight is private card flow, so it adds nothing new to PvP threats.

## Engine hooks (plain words, for the build estimate)

1. **Clear Sight:** call the existing top-of-deck reveal with the test flipped (subtype is not Augury
   Mage). On a miss, move the card to the bottom instead of leaving it on top. That's one new branch in
   the reveal helper and one new overlay caption ("sent to the bottom"). Small.
2. **Unsworn:** a data change (`subtype: "Unsworn"`) plus a type-line label. No logic is needed today,
   because every check already compares against "Augury Mage" by name. Add one regression test: Falla is
   never counted by `a2`/`a6`/`a8`/`a9` or the `requiresAugury` gate. Tiny.
3. **Cost and text:** `cost_inf` 3 -> 4. `effect2` becomes the Clear Sight line. `effect1` holds the Auspice
   change, and the +2 Influence moves to the stat row only (keyword-first: don't restate stats).
4. **Spelling:** code comments and the MD still say "Fallah". Canon is **Falla**. Clean them up on the
   same pass.

**Existing text changes to land the contrast:** none are needed on the Augury cards. They already say
"Augury Mage" by name, so she never counts. Keep that phrasing strict going forward: never "mages" or
"seers" in lowercase, which a reader might take to include her. The Omen Lock goal text above is the only
rewrite.
