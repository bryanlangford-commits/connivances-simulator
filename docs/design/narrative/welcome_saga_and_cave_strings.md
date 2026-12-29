# Welcome Saga closer + Cave of the Owlbear briefing (user-facing strings)

Drafted by lore-keeper for Bryan. Canon voice (warm, grounded, second-person "my lord"),
no em dashes, canonical spelling **Theipeann**. These are the finished, paste-ready
strings. Bryan owns canon; anything provisional is flagged at the bottom.

Source reads: `treant_siege.gd` (The Summoner's Plight), `first_steps.gd` (briefing shape),
`CAVE_OF_THE_OWLBEAR_PACK.md`, `WORLD_AND_LORE_REFERENCE.md`, `FACTION_IDENTITIES.md`.

---

## Piece 1. The Summoner's Plight, victory ending

Lives in `scripts/antagonists/treant_siege.gd`. NOTE: the mode had no `victory_title()` /
`victory_text()` overrides before this, so it was showing the base-class defaults
("You have won" / "The realm holds. The threat is broken."). Overrides have been added.

Beat: a reprieve, not a final win. The forest's encroaching magic is beaten back FOR NOW,
and the player's eye is pulled north toward the next explorable area (the Magic Forest,
North). Conjurer key honored (young, barely-leashed deep magic; "what a Conjurer opens, a
Conjurer can close"). The corruption's true source stays buried (serves the betrayal arc).

**victory_title()**

> A Reprieve

**victory_text()**

> The Treant groans, splinters, and topples, and the town at the forest's edge still
> stands. You summoned a force out of the dark, led it home, and sent the rot back into
> the trees. That is a Conjurer's art: what wild magic opens, a steady hand can close. But
> the quiet does not feel like an ending. Whatever corruption turned the Treant did not
> rise from nothing, and when you look to the northern pines there are lights moving among
> them, slow and cold and patient, where no lantern has any business burning. You have
> pushed the forest back for now. Something older is stirring in the north, and it is in no
> hurry at all.

---

## Piece 2. The Cave of the Owlbear, mission briefing

A `briefing()` dict matching `first_steps.gd` (title / story / goal / lose / tip). No "art"
value (Bryan sets that). Opens the first exploration beyond the Welcome saga: Theipeann is
now fully entrenched, and the people start noticing upheaval in the realms just next door.

**title**

> The Cave of the Owlbear

**story** (two short paragraphs)

> The work is done, my lord. Theipeann is no longer a foothold but a home: the fields are
> sown, the roads are laid, and the banner over the hall is yours beyond dispute. With the
> hearth secure, your people have begun to lift their eyes past their own fences, and what
> they see out there unsettles them. The lands just beyond your borders are not as quiet
> as they were.
>
> Something is running west down the dirt roads, slow as groundwater and just as hard to
> turn back. Where it pools among the old trees it warps what it touches, and the beasts
> of the western farms have gone heavy and hungry and wrong in the eye. The worst of them
> has denned in a cliffside cave the locals call the Weeping Hollow, for the dark water
> that is always dripping from its roof. An owlbear, a thing caught half between two
> natures to begin with, drank deep of the seepage and became something that drags farmers
> off in broad daylight. The farms are calling for a lord. You are the nearest one.

**goal** (one line)

> Press west along the dirt road, reach the Weeping Hollow, and put the owlbear down before
> it empties the farms.

**lose** (one line)

> Falter, and the western farms fall one by one, and whatever is seeping through the wood
> spreads with no one left to stand against it.

**tip** (one short line)

> These beasts do not all yield to the same kind of blow. Bring more than one attack type,
> and keep a way to mend what they break.

---

## Continuity set up for later (flag for Bryan)

- **North hook (provisional).** Piece 1 now points at "the Magic Forest, North" as the next
  looming area (strange cold lights in the northern pines, something old stirring). The area
  title is Bryan's to settle; the ending only gestures north, it does not name it, so this is
  safe either way.
- **Weeping Hollow** reused as the cave's local name (from the Cave pack). Canon-reinforcing.
- **Veil-magic seeping west** = the same young, barely-controlled deep magic as the Seeping
  Portal (WORLD_AND_LORE "young magic" key). The briefing deliberately does NOT name the
  Portal or the conspiracy; the player should not know the source yet. Keeps the betrayal
  throughline buried.
- **Owlbear "half between two natures"** matches the Cave pack's framing.
- Kingdom still unnamed (honored; no name invented). "My lord" address matches the Welcome
  saga voice.
