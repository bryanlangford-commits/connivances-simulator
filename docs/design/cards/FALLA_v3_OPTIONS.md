# Falla, third pass: three ways to be spared

Owner: tcg-designer. Status: **Option A (Unheard) CHOSEN by Bryan and BUILT 2026-12-26** (Godot `onboarding` 4b91834, test `test_falla_unheard_v144`). B and C not built. Date: 2026-12-26.
Built note: her printed text spells out Unheard in the rules box ("Unheard: monsters draw no strength from a season she sets, and seals do not count her change."), since the game has no keyword glossary yet. The auspice4 seal bug flagged below was fixed in the same commit (highest seat counts).
Follows `FALLA_THE_UNBOUND.md` (v1, Clear Sight, rejected) and `FALLA_AND_SPELL_BOOK_v2.md` (v2, The Order's
Tithe, rejected). Read against the live Godot data and engine (`connivances/data/cards.json`,
`data/journey_chapters.json`, `scripts/game_state.gd`, `scripts/antagonists/portal_guardians.gd`,
`monster_abilities.gd`, `four_horsemen.gd`, `story_chapter.gd`), not memory.

## The brief, and why the first two missed

Bryan: "I am looking for 'Oh, Falla wasn't hurt by that thing because she wasn't an augury mage'. I know
that's a tough read, but looking for something rewarding in the absence of something else."

- **v1 (Clear Sight)** was a mirror. It took the Mage Caller and flipped the test. That makes her the
  order's opposite, not someone standing outside it. Nothing was hurting anyone, so nothing could spare her.
- **v2 (The Order's Tithe)** invented a new cost on the player's own Channeler and Witchdoctor so Falla
  could skip it. The harm doesn't exist anywhere in the world. It's a rule written to be dodged, and it
  punishes you for playing the order.

The lesson I'm taking: **the harm has to already exist, either in the engine or in Bryan's story, and
the order's mages have to be exposed to it because of what they are.** Then Falla's exemption is a
consequence, not a new rule.

## What actually exists today (the inventory)

Nothing in the engine harms a card *for* being an Augury Mage. Every subtype check
(`subtype == "Augury Mage"`) is a reward: Mage Caller (`game_state.gd:1205`), Herbalist (`:1237`),
Doomsayer (`:1249`), Necromancer (`:1444`), the Sleep Spell gate (`:1967`, `:2053`). Falla's subtype is
null and her guild is Factionless (`cards.json:1950`), so she's already outside all of it. Today she's a
Channeler with one more VP: 3 Influence, 1 Food, 2 VP, +2 Influence, "MAY change the Auspice freely,"
in the same `AUSPICE_ANY_IDS` bucket as `a3` and `a7` (`game_state.gd:94`).

But three harms do exist that are **tied to the order's work**, even though no subtype check touches them.
Each option below rides one of them:

| Existing harm | Where | Tied to the order how |
|---|---|---|
| Monsters and possessions grow +1 HP while the Auspice matches their tag | `_monster_eff_hp` `game_state.gd:2811`, `banish_cost` `:3315`, shown as "⚡ +1 HP (Mystic)" at `portal_guardians.gd:88-95`. Tags in `cards.json` (Ghoul Shaman Mystic `:3151`; 4 of the 7 tagged monsters are Mystic) | The order is who sets the season. Turning the Auspice feeds whatever is tagged to it. |
| The `auspice4` seal: "Unseals after 4 Auspice changes" | `portal_guardians.gd:31`, `:334`, `:937`; counter `game_state.gd:2823` | Every turn of the season moves the doom clock. |
| The augurs' sight lives in their birds, and the birds fail | `journey_chapters.json:1072` ("If the rookery falls, the augurs lose their birds, and their sight with them"), `:52`, `:58` (the birds will not fly), story bible arc 6 ("every bird leaves Theipeann"), `jsp_falla_unbound` `:1597` (six augurs with caged rooks, all wrong) | Canon: augurs read birds. Falla's foresight is innate (`WORLD_AND_LORE_REFERENCE.md`). |
| What an augur sees, the whole table sees | Seer reveal is shared state, `portal_guardians.gd:345-346`, `:389` | Canon: the order collects what its sworn see. Varro "asked a great many questions about exactly what Falla had written, and when, and to whom. Then he asked to keep her letter" (`journey_chapters.json:1064`). Tobin wrote her visions down. |

There's also a precedent that matters for Option A: the engine already has an Auspice change that
"never counts as one of the table's Auspice changes," the Noxious Beast's Breath of Famine
(`portal_guardians.gd:890`).

One more piece of lore that's already in the code: the seals over the Portal are Augury work. A Seer reads
them (`a10`, `reveal_seal`), and resealing a monster needs an Augury Mage played (`requiresAugury`, Sleep
Spell, `game_state.gd:1967`). Option A builds on that.

---

## Option A: Unheard (the Portal doesn't hear her)

**The idea:** the things behind the seals feed on the order's seasons, because the seals and the season
are the same craft. Falla's gift was never the order's craft. When she turns the season, nothing on the
other side feels it.

**Card text**

```
Falla                                         3 Influence · 1 Food
Recruit · Unsworn                             VP 2 · +2 Influence
-------------------------------------------------------------------
MAY change the Auspice freely. Unheard.
```

Glossary (never printed in the rules box):

> **Unheard.** While the Auspice is a season this card set, monsters and possessions gain no strength from
> it, and the change doesn't count toward monster seals. It still counts as an Auspice change for your own
> cards.

**The moment:** Creeping Doom, any game, because the Ghoul Shaman is always the first guardian
(`portal_guardians.gd:129`) and he's tagged Mystic. Your Initiate turns the season to Mystic and the Ghoul's
line changes to "⚡ +1 HP (Mystic)." A turn later Falla turns it to Mystic and his line reads
"Mystic · unheard," and his HP stays where it was. Log: "Falla turns the season. The Portal does not stir."
The player sees it directly: the beasts grow on the order's seasons, not on hers.
The second moment is rarer and bigger. A Seer has shown you "Unseals after 4 Auspice changes," you're on
3, you need Harvest, and a Channeler would wake the guardian. Falla turns it and the count stays at 3.

**What it rides on:** the `auspiceTag` / `auspiceBuffHP` buff (`game_state.gd:2811-2815`, `:3317-3319`)
and the `auspice4` seal counter (`game_state.gd:2823`, `portal_guardians.gd:334`, `:937`). Both are live
and both are tied to the act of changing the season. The Breath of Famine precedent
(`portal_guardians.gd:890`) shows the engine already accepts a change the Portal doesn't count.

**Other cards changed:** none. Channeler, Witchdoctor and Initiate keep exactly what they do today.
No new cost appears anywhere. The harm was always there, and Falla is the one card that avoids it.

**Rulings**

- Necromancer (`a8`) and the Nightmare's Omens still count her change. The season really did turn for the
  table. Only the Portal's count (`auspice_changes_total`) skips it. The irony stays: every augur gains
  from her change and she gains nothing.
- Your own Trophies keep their tag DEF bonus (`game_state.gd:2770`). They're yours now. Unheard only
  denies strength to monsters and possessions you face.
- Any other change or forced swing ends Unheard: a Channeler, the Ghoul trophy, Dark Magic, Breath of
  Famine, the Famine Horseman (`four_horsemen.gd:212`), a chapter's opening season.
- If you hold both a Falla use and an augur use, spend Falla's first by default. It's almost always the
  better one. The exception is a player who wants to wake a guardian on purpose, and they can play the
  Channeler's change instead. Open point: whether the Auspice picker should let you choose the source.

**Power and cost:** keep her at **3 Influence, 1 Food, 2 VP, +2 Influence**. That's a Channeler plus a VP
(her signature premium, already priced in) plus a small, steady defensive edge: 1 HP less to break on
Mystic-tagged foes for as long as her season holds, and some slack on the doom clock in the games that
roll `auspice4` (3 of 8 seals in single player, so about 37 percent of games; 5 of 8 in PvP, about 62
percent). Shop service rating stays **4**. Keep the 2-copy cap.

**Complexity budget:** one keyword, one shared flag, one tagged use string. UI: a variant of the monster
line, a small closed-eye glyph on the Auspice banner while the season is hers, and one log line.
**The UI is mandatory, not polish.** Players don't notice things that fail to happen, so the game has to
show the missing +1.

**Engine hooks (plain words)**

1. In `play()`, `falla` appends `"any:unheard"` instead of `"any"` (`game_state.gd:1255`).
   `_find_auspice_use` treats it as "any" and prefers it.
2. In `change_auspice`, if the use consumed is unheard, set a shared `auspice_unheard = true` and skip
   `auspice_changes_total += 1`, but still do `auspice_changes_this_turn += 1`. Any other change clears
   the flag.
3. Every other write to `auspice` clears the flag: `_apply_auspice` (`:2859`), `_force_auspice`
   (`portal_guardians.gd:891`), the Famine Horseman, `story_chapter.setup` (`:94`). The safest way is a
   setter on `auspice`.
4. `_monster_eff_hp` and `banish_cost` skip `auspiceBuffHP` while the flag is set.
5. `auspice_unheard` is shared, like `auspice`. Keep it out of `PLAYER_FIELDS`, but put it in save and
   network snapshots.
6. Tests: Falla to Mystic leaves the Ghoul at base HP. Channeler to Mystic gives base + 1. Falla doesn't
   move `auspice_changes_total`. The Necromancer still gets +1 per Falla change.

**In the story:** arc 5 breaks her (Varro's draught, Tobin's saddle, the order "releases" her). Arc 7 is
where she lands: "Falla, released and unbound, out-reads the order's augurs" (story bible), and arc 7's
finale *is* the Creeping Doom battle, the mode where Unheard is live every game. Arc 8 (Piecing It Together)
then pays off the lore: the seals and the season are the order's craft, and the order's head is in the
Connivance. The door was built to hear the order, and it can't hear the one augur they threw out.
Lore proposal for Bryan and lore-keeper: *the things behind the Portal seals were bound with the order's
craft, so they grow on the seasons the order reads.*

**Weakness:** it's invisible in story chapters. `story_chapter.gd` has no seals and its beasts carry no
season tags. It shows up in Creeping Doom (solo and PvP) and in modes with possessions.

---

## Option B: The Silent Sky (her sight was never in the birds)

**The idea:** this harm is already in Bryan's story, word for word. The augurs read the future in their
birds. When the birds go, the augurs go blind. Falla's foresight is her own.

**Card text:** unchanged.

```
Falla                                         3 Influence · 1 Food
Recruit · Unsworn                             VP 2 · +2 Influence
-------------------------------------------------------------------
MAY change the Auspice freely.
```

The work goes into a chapter condition, not into a card:

> **Silent Sky** (chapter rule). The birds will not fly. Augury Mages cannot change the Auspice.

Only the season turn is blocked. Augury Mages keep their Influence and every other line. Falla isn't an
Augury Mage, so she still turns the season, and so do the Ghoul Shaman trophy and Dark Magic.

**The moment:** every lord owns an Augury Initiate, the first advisor kept for good (`first_steps.gd:17`).
In a Silent Sky chapter you play it and the season picker stays shut, with a grey feather and "The birds
will not fly." Next turn you play Falla and the Auspice banner opens. Log: "Falla does not need the birds."
That is Bryan's sentence exactly: the thing that blinded every augur on your table didn't touch her,
because she isn't one of them.

**What it rides on:** canon text already in the data. The rookery chapter `jgm_the_friend`'s lose line,
"the augurs lose their birds, and their sight with them" (`journey_chapters.json:1072`). Dark Portents ch. 2,
"The Birds Will Not Fly" (`:58`). The Waking at the end of arc 6, "every bird leaves Theipeann." The Falla
Unbound briefing, where six augurs with caged rooks read the omens wrong and Falla says "the Auspice will
turn just before it does ... the order cannot see it because the order is not looking" (`:1597`).

**Other cards changed:** none. One chapter data key.

**Where it goes (setup, then payoff):**

1. **Dark Portents ch. 2, "The Birds Will Not Fly"** (`jdp_silent_birds`). This is the setup, years before
   Falla exists. It opens on Harvest, the season you want anyway, so the lock costs almost nothing. It just
   teaches that birds are the order's eyes.
2. **The Waking** (end of arc 6, the stones). Every bird leaves.
3. **Seeping Portal ch. 2, "Falla Unbound"** (`jsp_falla_unbound`). This is the payoff. The chapter should
   deal Falla into your hand on turn 2 ("Falla came into the council tent an hour ago"). Castle Siege
   already appends cards to the hand (`castle_siege.gd:127`), so it's a known pattern.

**Power and cost:** no change outside these chapters. She stays at **3 / 1 / 2 VP / +2**, rating **4**.
Inside them she's the best card in your deck, and a Necromancer can only grow off her changes (and the
Ghoul trophy's and Dark Magic's). That's a nice puzzle to find.

**Complexity budget:** tiny. In `play()`, skip appending an Auspice use when the card is an Augury Mage
and the chapter is Silent Sky. Add a greyed state on the picker, one log line, and one briefing line.
It's a new chapter-condition field (e.g. `silent_sky: true` or `{from_turn, to_turn}`) read through the
antagonist. Chapter placement and frequency belong to **pve-pressure-designer**. This is a hand-off.

**Weakness:** it's rare by design (three chapters), and it does nothing in free play or PvP unless the
threat side adds a recurring trigger (for example, while a flying monster is awake). That trigger would
be pve's decision, and it would be a new harm, so I don't recommend it. The bigger risk: for those few
chapters it *does* switch off the player's own augurs. That's the smell Bryan disliked in the tithe. The
differences are that the world does it, the briefing says so, it ends with the chapter, and it's his
canon. Still, it's his call whether that's different enough.

---

## Option C: Off the Rolls (nobody reads her letters anymore)

**The idea:** the order collects what its sworn see. That's how the conspiracy found Falla in the first
place: Tobin wrote her visions down, and Varro took her letter. Released, she reports to no one. Her sight
is hers.

**Card text**

```
Falla                                         4 Influence · 1 Food
Recruit · Unsworn                             VP 2 · +2 Influence
-------------------------------------------------------------------
MAY change the Auspice freely.
Reveal one hidden monster seal condition. Only you see it.
```

**The moment:** PvP Creeping Doom. Your Seer (`a10`) reveals "Unseals after 4 Auspice changes." The seal
flips face up on every screen and your rival plays around it at once, because a Seer's reveal is shared
state (`portal_guardians.gd:389`). Later Falla reveals a seal, and only your screen shows it. Theirs still
says "? sealed." "Everything the order sees goes to the whole table. Nobody is reading Falla's letters
anymore."

**What it rides on:** the existing shared-reveal rule (`portal_guardians.gd:345-346`, `:389-406`) and the
existing reveal routine. The harm (what your augurs learn, your rivals learn) is live today in every PvP
game with hidden seals.

**Other cards changed:** none. The Seer keeps its public reveal. That reveal is the contrast.

**Power and cost:** this is a Channeler plus a Seer plus a VP, so **4 Influence** (the Witchdoctor's
slot), 1 Food, 2 VP, +2 Influence. Rating **4**, 2-copy cap. In single player it plays as a plain Seer
reveal: useful, with no contrast.

**Complexity budget:** medium to high. Seal knowledge becomes per player (`known_by` beside
`seal_visible`). `monster_seal_hint` checks the viewing seat. The networked push has to redact by seat.
The reveal targets the first seal hidden *from you*. Also add an overlay caption and a "you alone know"
marker on the guardian.

**In the story:** this one fits the ending best. Story bible: "Falla sees the ring and says nothing yet"
and "Falla watches." Arc 8's whole premise is that the conspiracy has been reading the order. A private
reveal is Falla watching back.

**Weakness:** no seals exist in story chapters, so the reveal line does nothing in most of the campaign
(the `has_method` guard makes it a quiet no-op). The contrast only shows in PvP. It also adds the most
text and the most engine work of the three.

---

## Recommendation: Option A, Unheard

- **It's the only one that's live every game in its mode, using a harm that's already in the code and
  already visible.** The "⚡ +1 HP (Mystic)" line is on screen today. Unheard takes it away, and the
  player sees exactly what she was spared.
- **It touches no other card and adds no penalty anywhere.** The augurs aren't made worse. They stay
  exposed to something that was already happening, and only she isn't.
- **It's small.** One keyword, a shared flag, no new numbers, and her cost doesn't move.
- **It matches the story.** Arc 7's finale is a Creeping Doom battle, and arc 8 explains why the door
  can't hear her.

**B goes alongside it, not instead of it.** B needs no card text, so it's free to add later as chapter
data if pve-pressure-designer and Bryan want the Falla Unbound chapter to land Bryan's sentence word for
word. A is the card. B is the story's set-piece that teaches the same truth from another side. I'd hold
C unless PvP becomes the main mode. It's the most expensive, and it's blank in the campaign.

## Ideas I looked at and dropped

- **Falla costs no Food under Famine.** Famine hurts everyone, so the read becomes "she's tough," not
  "she isn't an augur."
- **Her season can't be forced** (immune to Breath of Famine and the Famine Horseman). It's the same
  family as A, but it guts the Famine Horseman's whole threat in Long Winter (`four_horsemen.gd:211`).
  It's too strong, and it's pve's lever.
- **v2's Hungry Season** (Famine docks augurs 1 Influence). It's a new harm on your own cards, the same
  problem as the tithe.
- **The Aviary** (the King can't send her). It's a meta-layer absence with no in-match moment.

## Found while reading (for qa-lead, not balance)

1. **Possible PvP seal defect.** `_seal_met_shared` checks `auspice4` against `gs.auspice_changes_total`
   (`portal_guardians.gd:936-937`), but that field is per player (`PLAYER_FIELDS`, `game_state.gd:339`).
   Every other per-player seal loops over the players and takes the max. As written, `auspice4` in PvP
   seems to read only whichever seat is loaded during the monster turn. Please confirm.
2. **Stale comments.** `game_state.gd:221` says "[placeholder] no auspice system yet," and
   `portal_guardians.gd:25` says `auspice4` and `conj` "faithfully never fire." Both seals are wired
   (`:334-336`).
3. **Omen Lock text.** Its goal reads "Change the Auspice with an Augury card" (`omen_lock.gd:68`).
   Falla's change works in code but the wording leaves her out. Reword it to "Change the Auspice" (also
   noted in v1).
