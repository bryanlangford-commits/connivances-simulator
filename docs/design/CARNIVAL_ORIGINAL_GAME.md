# The Turning Sky: an original Carnival booth (design spec)

Status: BUILT for testing 2027-01-01 (Godot `scripts/carnival/turning_sky.gd`, test `tests/test_carnival_sky_v152.gd`). Not built: the section 10 titles, flip tweens, booth art. Every number is first-pass; [TUNE] marks the ones that most need
playtest. Owner: design-lead. Keeper lines and riddles go to `lore-keeper` for a voice and canon pass before ship.
`economy-designer` should confirm the payout. Shared booth rules: `CARNIVAL_GAMES_v2.md` section 1 (Fair Purse,
best, one-time Lodge prize, slot 0, closing mid-session). Code pattern: Godot `scripts/carnival/augur_cups.gd`.

Bryan's ask (2026-12-31): "can our agents create a new game similar to tiles, dominoes, [Quoridor], othello, or a
crafty sphinx game that would be wildly fun and 90% unique?"

## 0. The pick in one breath

**Pitch:** Lay omen tiles on a small field while the sky turns after every tile. Whatever omen rises takes its
neighbors for whoever holds it at that moment. So the best move is often stealing a tile just before its omen wakes.

**Keeper:** Old Idra Fenn, who writes the farmers' almanac. Crafty, riddling, fond of you. She knows a secret about
every game and gives it away as a riddle.

**On screen (two lines):**
> Lay one omen tile a turn. Then the sky turns, and every tile of the rising omen takes its neighbors.
> Like is safe beside like. 👑 takes its neighbors at once. Most tiles after the Last Dawn wins; the star omen counts double.

**Build guess:** medium (a 5x5 grid of buttons, a preview, a small search AI). Design-side guess; engineering confirm.

## 1. Brainstorm: five ideas

| # | Idea | Core in one line | Nearest known game | Verdict |
|---|---|---|---|---|
| 1 | **The Turning Sky** | A public sky-clock turns after every tile; tiles of the rising omen take adjacent enemy tiles for whoever owns them then. | Othello (flip and count), but nothing flips on your placement: the clock does it. | **Picked.** |
| 2 | Lantern and Shadow | Each side has a lantern on its edge; placed blocks cast shadows; you score the cells your light reaches. | Laser-and-mirror games (the one with a sphinx piece). | Lovely, but shadow math is hard to read and preview on a grid. A good "crafty sphinx" nod for later. |
| 3 | River Lanterns | The whole board drifts one row toward the river each round; you place at the top; tiles that reach the bank score. | Sliding and pushing games (the cube-pushing one, the maze-shifting one). | Too close to push games; the drift makes placement feel like a conveyor, not a choice. |
| 4 | The Sphinx's Debt | Each tile you lay names the omen your opponent must lay next; trap them into forced moves. | The four-trait game where you hand the opponent their piece; nested tic-tac-toe. | Clever, but the "you choose their piece" hook is the famous part of an existing game. |
| 5 | The Giving Tree's Garden | Plant seeds that grow by fixed rules each turn; crowd out the other gardener. | Two-player versions of the Game of Life. | Beautiful, but growth is hard to predict: fails "readable board state". |

**Why #1:** it is the only idea that is short, fully readable (the whole future is printed on the wheel), has a
real "aha", has built-in comebacks, and is about our own signature mechanic. The Auspice changes and the board
obeys it: Falla's gift, played at a fair table. It is also cheap for an AI to search (25 cells, no hidden state
except one stated secret).

## 2. Originality check (honest)

This is a design-side check from knowledge and one light web search, not a prior-art or trademark search, and not
legal advice. No other game's names, art or rules text are used.

| Nearest game | What we borrow | What is different |
|---|---|---|
| Othello / Reversi | Tiles change owner; most tiles wins. | No bracketing lines. Your placement flips nothing (except the crown). Flips happen on a shared public schedule, by omen, for whoever owns the tile at that moment. |
| Adjacent-flip card minigames (the kind inside some console RPGs) | A placed piece can take orthogonal neighbors. | Those resolve instantly by comparing numbers. Here nothing has a number; every tile is a timed fuse, and the fuse goes with the tile when it changes hands. This is the closest cousin and I want to name it. |
| Go | Placement on an empty board; territory feel. | No surrounding, no liberties, no capture-by-enclosure. |
| Quoridor, Santorini, Hive, Onitama | Two-player, perfect information, small board. | Nothing moves after it is placed. Onitama's shared, rotating set of options is a cousin of our shared clock, but ours is fixed and printed from turn 1, not traded. |
| Blokus, Carcassonne, Azul, Tsuro | Tile placement. | No shapes, no edge matching, no drafting, no paths. |
| Hex, Connect Four | Small grid, placement. | No connection goal. |
| Nim, mancala | A cycle you can count ahead on. | Mancala cycles seeds around pits; we cycle time. No sowing, no solved trick. |
| Dominoes | Matching omens. | Inverted: matching is not how you play, it is how you defend ("like is safe beside like"). |
| Riddle / sphinx games | A keeper poses riddles. | The riddle is never a gate. Its answer is a hidden scoring omen, and you can also read it from how she plays. |
| Rondel board games; a piecepack game where tiles rotate on a schedule | A fixed cycle that decides what happens when. | No known game I found pairs a public action clock with ownership flips of adjacent tiles. |

**The hook nobody would mistake:** every tile is a fuse set to one omen's dawn, the whole sky calendar is public
from the first tile, and when a fuse burns it burns for its current owner. Stealing a tile one turn before its dawn
turns their attack into yours. That is not Othello with a skin: remove the clock and there is no game left.

**Borrowed vs new, roughly:** the parts (place, flip, count) are old; the engine that decides when and for whom
they fire is new. I would call the play 90% its own.

## 3. Rules

### 3.1 Board and pieces

- **Field:** 5x5 grid. Columns A to E (left to right), rows 1 to 5 (top to bottom).
- **Standing stones:** 3 cells are stone, not playable, never owned: **C3 (center) always**, plus one random
  point-symmetric pair (cell (c, r) and (4 - c, 4 - r)), so both sides face the same shape. 22 playable cells.
- **Racks:** each side has **11 tiles**, public: 2 each of 🌙 🏹 🌾 💀 ❄, and 1 👑. Both racks show at all times.
- A tile has an **owner** (you or Idra, shown by tile color) and an **omen** (the glyph).

### 3.2 The sky wheel

- **Dawn order:** 🌙 → 🏹 → 🌾 → 💀 → ❄ → 🌙 ... (the Auspice order from `CARNIVAL_GAMES_v2.md` section 1; 👑 is
  not on the wheel).
- **Start:** a random omen is the first dawn. Dawn after placement k (k = 1 to 22) is
  `ORDER[(start + k - 1) % 5]`.
- The **Last Dawn** (after placement 22) is known from the first tile and shown on the wheel in gold.
- Because 5 is odd and players alternate, each side sees every omen dawn on its own turns over a game.

### 3.3 Turn flow

1. **Place.** Pick one tile from your rack and lay it on an empty cell. There are always exactly as many tiles
   left as empty cells, so a legal move always exists and nobody ever passes.
2. **Usurp (👑 only).** If the tile is 👑, every orthogonally adjacent enemy tile flips to you at once, whatever
   its omen. Then continue.
3. **The rise.** The dawning omen R rises. Every tile of omen R, owned by either side, is **steady** this rise.
   Every **non-steady** tile that is orthogonally adjacent to at least one **enemy** tile of omen R flips to that
   enemy.
   - All flips are worked out from the board as it stood at the start of the rise, then applied together.
   - **No chains.** A tile flipped this rise does not act this rise.
   - Friendly neighbors do not guard. A tile next to an enemy R tile flips even if it has friends around it.
   - Crowns are never R, so crowns never rise and can always be flipped.
4. **Advance.** The wheel turns one step. Other side's turn.

Consequences players discover (never printed beyond the two lines):

- **Like is safe beside like.** Two adjacent tiles of the same omen rise together, so neither can ever flip the
  other.
- **The fuse goes with the tile.** Capture a tile whose omen dawns next, and it fires for you.
- **A tile laid on its own dawn strikes at once** (it rises right after you lay it), then sleeps 5 placements.
  A tile laid for the next dawn strikes after the opponent moves, and only a 👑 can stop it.

### 3.4 The star omen (the riddle)

- Each game has one **star omen**, picked at random from the five. At the final count, star tiles are worth **2**.
- **Game 1:** Idra tells you the star. It is marked on the wheel.
- **Games 2 and 3:** she keeps it secret and gives a riddle whose answer is the star (section 9.2). She plays
  knowing it, so she will fight for star tiles. A sharp player reads the star from her choices as well as from
  the riddle.
- **Name the Star:** once per game, in games 2 and 3, any time before your last tile, press "Name the Star" and pick
  an omen.
  - Right: +1 session score; the star is marked on the wheel for the rest of the game.
  - Wrong: that omen gets a faint cross on the wheel. No other cost (a penalty is not a kind of fun).

### 3.5 End and winner

- The game ends after the rise that follows placement 22 (the Last Dawn).
- **Count:** each owned tile is 1; a star-omen tile is 2; 👑 is 1; stones are 0. Max total 26.
- Higher count wins. **Tie:** more star tiles wins. Still tied: a **draw** ("a still sky").
- Live counter during play shows raw tiles only ("You 9, Idra 7") while the star is hidden; the final count
  reveals the star and recounts with a short tween.

### 3.6 Clean Sky (the named signature moment)

When an omen rises and one side owns **every** tile of that omen on the board, and there are **at least 3**
[TUNE], that side calls a **Clean Sky**: all those tiles flare gold, and Idra says a line. It changes no rules.
It is the thing players will brag about ("I held all four Harvests when the wheat rose"), and it feeds the
optional title in section 10.

## 4. Worked example (QA can replay this with a fixed seed)

Stones C3, A5, E1. First dawn 🌾, so dawns run 🌾 💀 ❄ 🌙 🏹 ... You move first.

| # | Who | Lays | Dawn | What happens | Board after |
|---|---|---|---|---|---|
| 1 | You | 🏹 at B2 | 🌾 | Nothing is adjacent. | You: B2🏹 |
| 2 | Idra | 💀 at C2 | 💀 | Her C2💀 rises; your B2🏹 is next to it and not 💀, so it flips. | Idra: B2🏹, C2💀 |
| 3 | You | ❄ at B3 | ❄ | Your B3❄ rises; Idra's B2🏹 flips to you. | You: B2🏹, B3❄. Idra: C2💀 |
| 4 | Idra | 🌙 at A2 | 🌙 | Her A2🌙 rises; your B2🏹 flips to her. | You: B3❄. Idra: A2🌙, B2🏹, C2💀 |
| 5 | You | 👑 at B1 | 🏹 | **Usurp:** B2🏹 flips to you at once. **Rise 🏹:** B2🏹 is now yours and steady; it takes A2🌙 and C2💀. | You: B1👑, B2🏹, B3❄, A2🌙, C2💀. Idra: none |

Turn 5 is the signature move: steal the fuse as it lights. A 1 to 3 deficit became 5 to 0 with one tile.

## 5. A session: three games, one new idea each

| Game | Name | Who lays first | Star | Idra plays |
|---|---|---|---|---|
| 1 | Plain Sky | You | Told to you | Level 1 (greedy, sometimes loose) |
| 2 | Riddled Sky | Idra | Hidden, easy riddle | Level 2 (greedy plus threat reading) |
| 3 | The Almanac's Secret | You | Hidden, hard riddle | Level 3 (looks two moves ahead) |

- All three games are always played (the ramp only shows if game 3 is seen), like Corran's three hands.
- About 90 to 150 seconds a game (11 of your tiles at about 6 seconds, 11 of hers at about 0.6 seconds, 22 rises
  at about 0.6 seconds); a session is about 5 to 8 minutes.
- Who moves first matters to parity (the second player lays the last tile). I cannot judge the size of that edge
  without simulation; see QA section 12 and the knob in section 11.

## 6. Idra's AI (exact enough to implement)

All of it is pure functions over a state (cells[25] with owner and omen, racks, dawn index, placements made, star).
She always knows the star, including in games 2 and 3.

**Definitions (values from Idra's side):**

- `v(tile)` = 2 if its omen is the star, else 1.
- `material(S)` = sum of v over her tiles minus sum of v over yours.
- `pending(S)` = run a rise of the **next** dawn on S with no placement; sum v of tiles that would flip to her minus
  sum v of tiles that would flip to you. (What the board already threatens for the coming dawn.)
- `crown_hold(S)` = `CROWN_HOLD` x (her 👑 in rack minus your 👑 in rack), only while more than 4 placements remain;
  else 0. This stops her spending her crown on one flip in turn 2.
- `after(S, m)` = place m, apply Usurp if 👑, apply the rise, advance the wheel.
- `legal(S, side)` = every (empty cell, omen with rack count > 0). At most 22 x 6 = 132.

**Evaluations:**

- `eval1(S) = material(S) + crown_hold(S)`
- `eval2(S) = material(S) + W_THREAT x pending(S) + crown_hold(S)`, with `W_THREAT` = 0.5.

**Levels:**

| Level | Rule |
|---|---|
| 1 | Score every legal m by `eval1(after(S, m))`. With chance `LOOSE` = 0.3 pick uniformly among the top 3; else the best. |
| 2 | Pick the m with the best `eval2(after(S, m))`. |
| 3 | Take the top `TOP_K` = 12 moves by level-2 score. For each, try every legal reply r of yours and take `min eval2(after(after(S, m), r))`. Pick the m with the best minimum. If no reply exists (her tile is the 22nd), use the level-2 score. |

- **Ties:** break by the level-2 score, then uniformly at random with the session's seeded RNG.
- **Cost:** level 3 is at most 12 x 132 = 1,584 simulated turns of a 25-cell board, each with one extra rise for
  `pending`. I expect that to be instant, but GDScript speed is engineering's call. If it is slow, drop `TOP_K`
  to 8 first.
- **Pacing:** show "Idra studies the wheel..." for at least 0.6 s before her tile lands, whatever the compute time.
- She never uses Name the Star; she never peeks at anything you do not also see, except the star.

## 7. Scoring, payout, prize

- **Score per game:** win 2, draw 1, loss 0. **+1** for each star named correctly (games 2 and 3). Max 8.
- Pays `min(score, fair purse left)` from the shared Fair Purse (4 Standing, refills per chapter won). Best saved as
  `sky_best`. Closing mid-session pays nothing, saves no best.
- **One-time prize** (`sky_prize`): win game 3 after naming its star correctly. You beat the riddler with her own
  secret. She gives you **Idra's brass sky-wheel**, a turning paper-and-brass almanac wheel. It hangs in the Lodge
  beside `cups_prize`, `dice_prize`, `bridge_prize`, `duel_prize`.
- Slot 0: plays, shows no purse, pays nothing (shared rule).

## 8. Edge cases

- **No legal move:** impossible by construction (tiles left always equals empty cells). Assert it in code.
- **👑 with no enemy neighbors:** legal; flips nothing; still a 1-point tile.
- **👑 next to a tile of the dawning omen:** Usurp flips it first, so it rises for you this turn (section 4, turn 5).
- **👑 is then flipped the same turn:** possible if it sits next to an enemy tile of the dawning omen. The preview
  shows it. Usurpers get usurped.
- **Two enemy tiles of the same omen touch:** both steady when it rises; neither flips. Ever.
- **A cell next to rising tiles of both sides:** it flips only if an enemy of its owner is among them.
- **A dawn with no tiles of that omen:** nothing happens; the wheel still turns ("a quiet dawn").
- **Clean Sky with 1 or 2 tiles:** does not count (min 3).
- **Star tie-break:** a 13 to 13 count goes to whoever holds more star tiles; if equal, a draw scoring 1.
- **Name the Star in game 1:** the button is hidden (the star is already told).
- **Name the Star after your last tile:** not allowed; the button greys out.
- **Stones:** never owned, never flip, never count; they only block adjacency.
- **Rack display:** an omen with 0 left greys out; if you have one omen type left, it auto-selects.

## 9. Readability and stage (must-haves, not polish)

The game is only fun if the future is readable. A churny board the player cannot read is a fairness bug, not a
hard game.

- **Stage:** the wheel across the top (five chips in dawn order, a pointer on "Rises after this tile", the next
  four dimmer, "Dawns left: 14", "Last Dawn: ❄" in gold). The 5x5 field in the middle (cells about 72 px, your
  tiles cream, hers indigo, stones grey). Your rack under the field, hers above it, smaller. Keeper line, then the
  action row: "Name the Star", "Back to the Carnival".
- **Idle preview (always on):** tiles of the dawning omen glow softly; tiles they would take get a red edge (yours,
  at risk) or green edge (hers, yours to gain) if no tile were laid.
- **Placement preview:** pick a rack omen, then tap an empty cell to preview. The preview shows the Usurp flips
  and the rise flips that tile would cause (green gain, red loss, net "+3 / -1"). Tap the same cell again to lay
  it. One method for mouse and touch, so Switch and phone work the same.
- **Sensation:** rising tiles pulse (0.25 s); flips turn over with a scale-x tween (0.2 s); the wheel clicks one
  step; Clean Sky flares gold; the Last Dawn sweeps a sunrise gradient across the field before the count.

## 10. The keeper: Old Idra Fenn

Writes the farmers' almanac that half of Theipeann plants by: when to sow, when to bring the sheep down. Crafty,
riddling, warm. She answers a question with a question because it keeps you at her booth. Not a cheat: she keeps
one secret a game and tells you, in riddle, exactly what it is. (The "crafty sphinx" lives here, in voice and in
the star, never as a gate.)

**Narrative seed:** a third booth where the crown is the exception. In the Cups and Liar's Omens the crown counts as
anything; here it does not wait for the sky. Never named or explained. `lore-keeper` to confirm.

**Optional Expression, cheap:** she remembers you. One flag sets her greeting title: "Stargazer" after 5 stars
named, "Usurper" after 5 crowns that stole a tile of the dawning omen, "Clean Sky" after 3 Clean Skies.

### 10.1 Idra's lines

1. Greeting: "Sit, my lord. Lay a tile and the sky turns. Whatever rises takes its neighbors. Simple, isn't it?"
2. First 👑 played by anyone: "The crown doesn't wait for its season. Never has. Ask anyone who's paid a tithe."
3. Game 1 opens: "This once I'll tell you the lucky star. Tonight it's [omen]. Those count twice."
4. Games 2 and 3 open: "Now the star stays in my almanac. Here's a riddle for it, if you want it."
5. You name the star right: "Well, well. You heard the riddle, or you watched my hands. Either way, it's yours."
6. You name it wrong: "No. But now you know one thing it isn't. That's how almanacs get written."
7. Clean Sky (yours): "A clean sky! Every one of them yours when it rose. I'll write that down."
8. Three dawns left: "Last Dawn's coming. It's been on the wheel since the first tile. Did you look?"
9. You win a game: "You read the sky better than my farmers. Don't tell them I said so."
10. She wins a game: "The sky was on my side. It usually is. I wrote the book."
11. Prize: "Take my brass wheel. Turn it, and the whole year turns with it. Mind the crown."
12. Purse dry: "The fair's box is dry till you've done another chapter's work. We'll play for the almanac's sake."

### 10.2 The riddles (answer is the star)

Game 2 draws from Easy, game 3 from Hard. `lore-keeper` should add a second set so regulars do not memorize them in
a week [TUNE].

| Star | Easy (game 2) | Hard (game 3) |
|---|---|---|
| 🌙 Mystic | "I'm round, then I'm not, then I'm round again. I light the road and warm nobody." | "I show a new face every week, and I'm still the oldest thing you know by night." |
| 🏹 Hunter | "I bend but don't break, and what I send away never comes home." | "I must be drawn before I speak, and I only ever say one word." |
| 🌾 Harvest | "Buried in spring, cut down in autumn, and everyone thanks the one who cut me." | "I bow to every wind, and I feed the hand that cuts me." |
| 💀 Famine | "I come when the barn is empty and leave when the pot is full." | "The more of me there is, the less there is of everything else." |
| ❄ Winter | "I turn the river into a road and put a white hat on every roof." | "I come in without a footstep and I leave as water." |

## 11. Fun lens

| Kind | Level | Why |
|---|---|---|
| Challenge | **High** | Every tile is a timing decision against a clock you can read. The Last Dawn is a goal you can plan toward from turn 1. |
| Discovery | **High** | The emergent rules (like beside like, the fuse goes with the tile) are found, not told. The star can be solved from the riddle or read from her play. |
| Fantasy | Med | Reading the sky and acting before it turns is Falla's gift in miniature, at a commoner's table. |
| Sensation | Med | Flips and the turning wheel look good even as shapes and glyphs; Clean Sky and the Last Dawn are set pieces. Low until sound and booth art land. |
| Fellowship | Med | Perfect information, two players, one board: natively a PvP lobby game later (star hidden from both, revealed at the end). Easy to watch over a shoulder. |
| Narrative | Low-Med | The crown seed; Idra's almanac ties the fair to the farms. Not a story booth. |
| Submission | Med | Two-minute games with a small, steady payout. It asks for more thought than Corran's calm bridge. |
| Expression | Low | Which omen you favor is style, not identity. The remembered title (section 10) is the cheap lift. |

**Costs:** the heaviest rules at the fair (three ideas: the rise, the crown, the star). It spends some Submission
for Challenge. If the board churns too much to read, Challenge turns into noise; the previews in section 9 are
the guard, and the churn knobs in section 11 are the fallback.

**Whole Carnival blend:** each booth now trains a different skill against a different person: eyes (the Cups,
a cheat), nerve (Liar's Omens, a bluffer), memory (the Bridge, a teacher), logic (the Duel, a rival), and now
**foresight** (the Turning Sky, a riddler). It is the fair's first board game and its first spatial one, so it
widens the blend rather than repeating it.

### 11.1 Tuning knobs

| Knob | Start | Notes |
|---|---|---|
| Board | 5x5 | 6x6 with 4 stones if games feel too short or too swingy |
| Stones | center + 1 symmetric pair | 1 stone (center only) gives 24 cells: racks of 12 |
| Rack | 2 per omen + 1 👑 | 0 crowns if Usurp feels like a cheat code |
| `STAR_MULT` | 2 | 1 turns the star off |
| `CLEAN_SKY_MIN` | 3 | 4 makes it rarer and more brag-worthy |
| Adjacency | orthogonal | Do not try 8-way first; it will churn |
| First player | You, Idra, You | Flip to Idra in game 3 if sims show the second player wins clearly more |
| Score | win 2, draw 1, star +1 | Star bonus 0 if players guess for points without reading |
| `LOOSE` / `W_THREAT` / `CROWN_HOLD` / `TOP_K` | 0.3 / 0.5 / 1.0 / 12 | Game 3 too hard: `TOP_K` 6. Too easy: `W_THREAT` 0.75 |
| Churn fallback 1 | off | A tile flips only if 2 or more rising enemy tiles touch it |
| Churn fallback 2 | off | A tile flipped this rise is "settled" until its own next dawn |

## 12. How QA tests it

Pure functions, headless, seeded RNG:

- `rise(S, R)`: steady tiles never flip; like-beside-like never flips; no chains; flips are simultaneous (a
  hand-built case where order would matter gives the same result both ways); crowns flip and never rise.
- `place(S, 👑)`: flips every adjacent enemy tile before the rise, including tiles of the dawning omen.
- Section 4 replays exactly from its seed (stones C3, A5, E1; first dawn 🌾).
- Dawn schedule: dawn k = `ORDER[(start + k - 1) % 5]`; the Last Dawn shown at turn 1 equals the actual 22nd dawn.
- Legal moves always exist; every game ends after exactly 22 placements; racks empty at the end.
- Count: star tiles 2, crown 1, stones 0; ties go to star tiles, then draw.
- AI: never an illegal move over 1,000 seeded games; level 3 beats level 1 in at least 75% of 500 AI-vs-AI games
  [TUNE]; level 3 stays under engineering's time budget per move.
- **Balance sims (needed before tuning):** first-mover vs second-mover win rate over 1,000 level-2 mirror games;
  average lead changes per game (target 2 or more, or there is no comeback); average flips per rise (if above
  about 3, try a churn fallback).
- Payout: `min(score, purse)`, shared Fair Purse; `sky_prize` only on a game 3 win with that game's star named.

Fun checks: does a new player lay a tile for the next dawn on purpose by game 2? Does anyone solve a star from her
play rather than the riddle? Does the Last Dawn feel planned or random? Is the preview read, or ignored?

## 13. Owed art and audio (nothing blocks play)

| Id | What |
|---|---|
| `town_sky_booth.png` | Idra's booth: a trestle table, a painted sky wheel on a pole, almanacs tied with string |
| `lodge_sky_wheel.png` | The Lodge prize: brass sky-wheel |

`audio-director`: a soft wooden tile clack (the Bridge's plank clack may serve), a wheel tick per dawn, a rising
chime for Clean Sky, a dawn swell for the Last Dawn.

## 14. Questions for Bryan

1. Is a thinking-heavy board game right for the fair, or should the fair stay lighter? (It is the heaviest booth.)
2. Star in game 1: told openly (my pick, it teaches the rule), or no star until game 2?
3. The crafty sphinx: riddles here hint at a hidden scoring omen. Is that the sphinx you meant, or did you mean the
   laser-and-mirror game (idea 2 is the nod to it)?
4. Idra Fenn, the farmers' almanac-maker: does she fit Theipeann? `lore-keeper` to pass. Note: "Almanac" also names
   a parked driver in `OMEN_LOCK_SPEC.md` section 8; the Lock is cut, so I think the word is free.
5. Prize condition: win game 3 with its star named. Too hard, or right for a one-time prize?
6. Originality here is a design judgment. Whether any of the Carnival games is clear of infringement is a question
   for a lawyer, not for me.
