# The Risen: mid-game interstitial (user-facing strings)

Drafted by lore-keeper for Bryan. Fires in **Riders of the Frozen Gate** (a.k.a.
**The Long Winter**), at the Phase 2 transition: the strike that fells Death (the
fourth and final Horseman) does NOT win. All four rise together as one wraith-host,
"The Risen," now wounded by any attack (typed weaknesses dropped), clawing the
player's holdings disabled, with the short "Long Night" clock running to defeat.

Canon voice: warm, grounded, second-person "my lord." No em dashes. Canonical
spelling **Theipeann** (a village; the home the Four Horsemen ride on). Emotional
arc: earned triumph, then the floor drops out. Pop-out length (~106 words).

Source reads: `LONG_WINTER_FINALE_SPEC.md` (Phase 2 "The Resurrection"; "THE LONG
NIGHT" clock; all four rise as one field wave, `woundedBy='any'`, disable the board),
`WORLD_AND_LORE_REFERENCE.md` (Theipeann the village, "my lord" address, Long Winter
rides on Theipeann), `welcome_saga_and_cave_strings.md` (established advisor voice).

---

## TITLE

The Four Rise as One

## STORY (two short paragraphs)

Death falls from the saddle, my lord, and the last of the Four is down. For one
breath the wind drops. You turn from the frozen gate toward Theipeann, toward warm
hearths and a people who will sleep safe behind walls that held. The long ride is
over.

Then the snow stirs where the four lay. Wait. They rise as one, Conquest and War and
Famine and Death woven into a single wraith, and no edge bites it deeper than another
now. They claw at your walls as they come, and the dark drops fast behind them. The
Long Night is falling. Undo them all again, before it does.

## BUTTON

Break them again

---

## Victory card (shown after The Risen are broken and the mode is won)

Replaces the generic "You have won" result screen for this mode. Earned relief with a
cold undertow: the gate is shut for now, but the Four come back without cause, so a
replay reads as canon rather than a reset (per Bryan: seed replayability, the horsemen
"return without rhyme or reason"). Same voice, same mode as the interstitial above.

## VICTORY_TITLE

The Gate Holds, For Now

## VICTORY_TEXT (one paragraph)

The Risen come apart like frost in sun, my lord, and the frozen gate swings shut on a
quiet that is almost spring. Theipeann holds. Your people breathe. But the Four keep no
reasons and no season of their own. They came without cause, and they will come again,
cold and patient, when some winter you cannot yet name turns hard. Rest while the fire
lasts. Watch the gate.

---

## Continuity notes (for Bryan)

- **"My lord" address** and **Theipeann as the village** match the Welcome saga and
  the lore bible. The lore bible flags an open question (does Long Winter fall on
  Theipeann specifically or the wider kingdom?); the current game text says Theipeann,
  so this copy names Theipeann to stay consistent. Easy to swap if Bryan rules otherwise.
- **"no edge bites it deeper than another now"** is the prose version of the mechanic
  in the finale spec: typed weaknesses are dropped (`woundedBy='any'`), so any attack
  wounds The Risen. Beat named in fiction; mechanic owned by pve-pressure-designer.
- **"They claw at your walls"** gestures at the finale's board-disable step without
  specifying numbers (that is the finale spec's job).
- **"The Long Night is falling"** reuses the spec's clock label (`stageNames[3]`,
  "THE LONG NIGHT") so the fiction and the UI counter line up.
- The spec calls the risen wave "The Risen" and the phase "The Resurrection." Title
  chosen as "The Four Rise as One" for the pop-out; "The Risen" / "The Resurrection"
  remain available if Bryan prefers one of those on the window instead.
