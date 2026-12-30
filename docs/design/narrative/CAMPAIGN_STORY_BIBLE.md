# Your Journey: Campaign Story Bible

_Written 2026-12-25 from Bryan's timeline brief and his source docs (`source_docs/`). Built and playable in the Godot client (`onboarding` branch, commit cd272fd). Every word of in-game text is in [JOURNEY_SCRIPT.md](JOURNEY_SCRIPT.md). Bryan owns canon: every name and choice marked **(proposed)** is mine and waits for his ruling._

## What this is

The campaign's story spine (the left column of the town page, "Your Journey") now runs from Welcome to Theipeann (Year 0) to Theipeann becoming a city (Year 17): **8 new arcs, 32 chapters**, 4 per arc, each ending in a boss chapter. The Bulletin Board stays the home of side quests and Standing farming. Story arcs never post on the board.

Each arc unlocks when the one before it is cleared. Every chapter pays the usual 6 Standing; clearing an arc pays 15 plus the War Chest marker. Thirty-one chapters run on one data-driven chassis (`story_chapter.gd`, story in `data/journey_chapters.json`). The Seeping Portal arc ends on the real Creeping Doom battle.

## Timeline

| Year | Arc | What happens |
|---|---|---|
| 0 | Welcome to Theipeann (built) | The lord founds Theipeann on the coast; farms, the Sundering Stone held against minotaurs, the Giving Tree, the castle, the conjurer's house. |
| 2 | **1. Dark Portents** | The King's congratulations (Bryan's deferred beat) and a favor: clear the east road. The birds will not fly east; a raven flight strips the terraces and leaves a warm, humming black pebble. The Sundering Stone weeps black water. Grey riders (Assessor Brann) take it downriver under the King's writ. |
| 2 to 3 | **2. Raising Theipeann** | The King's silver builds the town square and Town Hall, then halls for every order (and the Conjurers' house with a cellar no one may visit). Jaord opens Better Than Goods (oranges for every child). The third winter: the Antler Wraith. **Falla and Laere are born the same longest night.** |
| 7 | **3. Two Apprentices** | First Choosing Day (the first fair: seeds the Carnival). Laere, five, stalls a loosed summoning with a word from a book; Falla moved her father's stall before it fell. Rose takes Falla to the High Aerie. Kelvan drowns saving a child; the town names his bridge for him. Laere opens a forbidden page in the Conjurers' library and is the only one who can close it; Keeper Amsel: "too far ahead of where he should be." |
| 7 to 15 | **4. Sails North and West** | The first ship (the First Light), the keeper of the Northern Reach, the misted western isles (crates of wonders, Thessaly Bourne asks for a hall of natural science), the Harbor Leviathan. Theipeann becomes a bustling port town. |
| 15 | **5. The Grace Master's Pupil** | Falla (13) foresees the Harvest Fair attack to the bell; Grace Master Oduin is overjoyed, Order Master Varro keeps her letter. Tobin Reed, a too-neat stablehand, befriends her and writes her visions down. The lord finds Austis, Laere's secret Minikowa, and keeps the secret; touching the bird, Falla speaks: "before she sees." The fall at Echec: Varro's draught, Tobin's saddle. The search party finds her alive. Her vision (Bryan's outline text, near verbatim). The order "releases" her; Tobin vanishes. |
| 15 to 16 | **6. The Stones of Old** | The King blesses the Conjurers' "heartstones." Grand Conjurer Corvane visits; Falla shakes at his voice and knows his scar. Stones raised from the drowned country and the high moor ("Two," says Corvane). Keeper Amsel warns "Five stones make a door," hounds are set on his cottage, and he vanishes, leaving a ledger page sealed with **a closed hand over a coin**. The fifth stone is the Sundering Stone. The waking: the sky bruises; every bird leaves Theipeann. |
| 16 | **7. The Seeping Portal** | The wound opens. Ancil evacuated before the cliff falls (the Great Portent of canon). Falla, released and unbound, out-reads the order's augurs. Laere pries four stones from the ring; the Sundering Stone, the keystone, will not come. Finale: the Creeping Doom battle. |
| 16 to 17 | **8. Piecing It Together** | The seal turns up in the crater's wax. The Storytellers' play (heroes who know their place; no lords, no conjurers, no ring) sparks a riot; their patron from "the counting houses" wears a signet. The grey riders' waystation: a half-burned writ with the royal seal and, beside it, the hand-and-coin. Theipeann is raised to the Pearl of the Coast; the herald wears the ring; Falla watches. "The story so far is told." |
| 18+ | (later) | Creators and gods: expansion work, per Bryan. |

**Ages** (derived from Bryan's dates): Falla and Laere born Year 2 to 3; Choosing Day at five; Falla's fall at 13; the portal at 14; the city at 15.

## The secret: implied, never stated

Bryan's rule: the King's hand in the portal is only ever implied. The player-lord is loyal and never told. So the campaign plants a **clue trail** the player can assemble, and nobody in the game says it out loud:

| Arc | Clue |
|---|---|
| 1 | The King's writ takes the Sundering Stone "for study." A young grey rider watches the river behind the ferry. |
| 1 | The humming black pebble goes into a jar in the counting room. |
| 5 | Order Master Varro keeps Falla's prophecy letter. Tobin Reed's handwriting is too neat for a stablehand. Varro's "draught for her nerves." The saddle. |
| 6 | The Grand Conjurer is the man in Falla's vision (the scar). "Five make a door." The ledger page with the hand-and-coin seal. |
| 7 | The order's augurs are wrong, and the girl the order released is right. |
| 8 | The seal in the crater wax. The Storytellers' patron "in the counting houses" ("people need heroes they can be"). The half-burned writ: royal seal beside the hand-and-coin. The herald's ring. |

The **steward's voice** ("my lord") does the noticing and the not-saying: "There are some things a lord loyal to his King does not say out loud, even to himself. Not yet."

## Cast

| Name | Role | Status |
|---|---|---|
| The King | Unnamed, would-be benevolent, secretly behind the portal | Canon |
| Falla | Augury prodigy; sabotaged, released; "the Unbound" | Canon (spelled Falla everywhere) |
| Laere | Conjurer savant; summoned Austis; unmakes the stones | Canon |
| Austis | Laere's Minikowa | Canon |
| Jaord | Falla's father; Better Than Goods | Canon |
| Kelvan | Laere's father; made a **bridge-wright** who drowns in Year 7 | Canon name, profession approved for try-out |
| Rose | Augur who recruits Falla | Canon |
| Mira | Jaord's wife | Approved for try-out |
| Grace Master Oduin | Grace Master of Divination; Falla's champion; knows nothing | Role canon, name approved for try-out |
| Order Master Hesketh Varro | Head of the Augury order; in the conspiracy | Role canon, name approved for try-out |
| Tobin Reed | The patsy friend; saddles the bird; vanishes | Role canon, name approved for try-out |
| Grand Conjurer Mareth Corvane | Leads the stone work; the man in the vision | Name approved for try-out |
| Keeper Amsel | Keeper of secrets / the poison room; warns, vanishes | Role canon, name approved for try-out |
| Assessor Brann and the grey riders | Take the Stone under the King's writ | Approved for try-out |
| Thessaly Bourne | Naturalist; asks for the hall of science | Approved for try-out |
| Mother Sedge | Village rook-reader | Approved for try-out |
| **The hand-and-coin seal** | The unnamed order's mark (bankers, storytellers, royalty). Never named in game. Bryan asked to "name the unarmed order": my proposal is **the Quiet Hand** for the design docs only. | Approved for try-out |

## Places used

Theipeann (village, then town, then the Pearl of the Coast), the east road and waystation, the rice terraces, the Sundering Stone in the eastern hills, Saltmarsh ferry **(proposed)**, the drystone fold, the muster ground, the marsh road, the High Aerie and the Gull Cut **(proposed)**, Kelvan's Bridge, the Conjurers' house and its poison room (canon), the Northern Reach and the western isles **(proposed)**, the crags of Echec (canon), the drowned country and the high moor (from the board quests), Ancil and the Great Portent (canon).

## Town buildings by arc

The design lead's full plan is [../TOWN_GROWTH_BUILDINGS.md](../TOWN_GROWTH_BUILDINGS.md). The story now gives each building a birth scene:

| Building | Born in the story | Story beat |
|---|---|---|
| Counting House (early bank) | Arc 1 | The counting room where the steward keeps the pebble jar; the King's purse of Standing. |
| Town Center / Town Hall | Arc 2 ch 1 | Stone for the Square. |
| Order Halls (Builders' Hall: Hunter's Lodge / Trophy Wall) | Arc 2 ch 2 | Halls of the Orders. |
| Better Than Goods (shop face) | Arc 2 ch 3 | Jaord's shop. |
| Carnival | Arc 3 ch 1 | Choosing Day is the first fair. |
| Scriptorium / Religious Center | Arc 3 | The Conjurers' library and the keepers; the Chronicle idea fits the Storytellers' later spin. |
| Harbor | Arc 4 | The First Light and the fleet. |
| Science Center | Arc 4 ch 3 to 4 | Thessaly Bourne's hall of natural science. |

None of the buildings is built yet. They are **designed, held for Bryan's approval** where they touch the economy or in-match power (see the design lead's MAJOR list).

## Choices I made (liberties to rule on)

1. **Dark Portents is about the Stone being taken.** The portents point east without naming a portal (Bryan's continuity rule). The Stone's removal under a royal writ is the conspiracy's first move, hidden in plain sight.
2. **The Sundering Stone is the fifth stone and the keystone.** It ties Welcome (the minotaurs wanted to drag it home) to the portal: it belongs to the other side.
3. **Kelvan dies saving a child, not by accident.** It gives Laere a reason to read the books that could have saved him, and it is the "sad soon, near the water" prophecy of five-year-old Falla.
4. **The lord keeps Austis a secret.** A small act of trust that pays off when Laere unmakes the stones.
5. **Falla, "the Unbound."** Her expulsion becomes her strength in arc 7. This is the story half of the tcg-designer's "Clear Sight" proposal ([../cards/FALLA_THE_UNBOUND.md](../cards/FALLA_THE_UNBOUND.md)).
6. **The Storytellers' play.** Heroes who glorify staying in your station, with no lords, no conjurers and no ring: Bryan's source docs' thesis, played as a riot the lord must calm with Morale, not steel.
7. **The ending stays quiet.** Falla sees the ring and says nothing yet. That leaves room for the conspiracy reveal and the Creators/gods expansion.

## Rulings from Bryan (2026-12-26)

1. **Spelling: Falla, everywhere.** No final h. Both repos were swept; Bryan's own source docs are left as he wrote them.
2. **Names approved for try-out:** Grand Conjurer Mareth Corvane, Order Master Hesketh Varro, Grace Master Oduin, Tobin Reed, Keeper Amsel, Assessor Brann, Mira, and the rest of the cast table. "The Quiet Hand" stays the design-doc name for the secret order; in game it is still only the hand-and-coin seal.
3. **The Sundering Stone is the fifth stone. Canon.** It is one of the stones that were sundered long ago, and the first lord of Theipeann mistook it for a border marker and set the border by it. That is why the minotaurs attacked it: their shamans believe the stone is a demon portal. No one in Theipeann can know what the minotaurs think, so the game only ever hints at it (the Fifth Stone chapter now says "Nobody in Theipeann ever asked what the minotaurs thought it was").
4. **The Seeping Portal keeps the Creeping Doom as its finale.** Bryan: the Creeping Doom is a three-quarters fake end game. It feels like the end, then the conspiracy comes into play in Piecing It Together.
5. Still open: Theipeann growing village, town, city (assumed yes), and whether arc clears unlock the town buildings (the buildings are now approved for testing; see TOWN_GROWTH_BUILDINGS.md).

## Art the story would love

Everything runs on existing art today (wolves, boars, ravens, wisps, the portal monsters, camps, banners). New pieces that would lift it most: the Antler Wraith, the Mire Hart, the First Light ship, the Harbor Leviathan, the Arm of the Reach, the Ring of Stones, the hand-and-coin seal (as a story-card insert), Austis, the High Aerie, the Players' Stage. The prompts can use Bryan's "acrylics" suffix verbatim.
