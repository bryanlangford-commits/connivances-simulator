# Carnival Games v2: three new booths (design spec)

Status: proposal for Bryan, 2026-12-31. Not built. Every number is first-pass and marked [TUNE] where it most
needs playtest. Owner: design-lead. Booth lines go to `lore-keeper` for a voice and canon pass before ship.
Parent spec: `TOWN_GROWTH_BUILDINGS.md` section 4.4 (the Carnival, the Augur's Cups). Pattern to copy in code:
Godot `scripts/carnival/augur_cups.gd`.

Bryan's ask (2026-12-31): "Lets add two more games to the carnival ... Perhaps a domino like game or a riddle or
something akin. Look for uncommon but fun mind games... perhaps like Mastermind? Or come up with one of our very
own? Would like 2-3."

## 0. The picks, ranked

| Rank | Booth | Real game it grows from | Keeper | The twist in one line | Build guess |
|---|---|---|---|---|---|
| 1 | **Liar's Omens** | Liar's dice (Perudo) | Nan Gorse, a fisherman's widow | She bluffs, and she has a tell. Learn it, and she changes it once she knows you have. | Small to medium |
| 2 | **Corran's Bridge** | Draw dominoes | Master Corran, a Builder mason | A teacher who says aloud what he lacks, then stops saying it on the last hand. | Medium (the chain row) |
| 3 | **The Augur's Duel** | Bulls and Cows, two-sided | Mistress Vey, turned away by the Aerie | Not a lock: a race. She hunts your hidden omens while you hunt hers, and either of you may Shift one omen once. | Small |

If only two are built tonight: **Liar's Omens and Corran's Bridge.** They are the least like the Omen Lock and
cover the most different kinds of fun. The Duel is the cheapest to build, but it is Mastermind-family, the
closest cousin to what we cut, so it carries the most risk of feeling dry. Build size is my design-side guess;
engineering should confirm.

Every booth also has to be explainable in two lines on screen. Those lines are given in each section.

## 1. Rules shared by all three booths

- **Free to play.** No Standing goes in. No in-match effect anywhere.
- **Auspice glyphs, one fixed order** (same as the Cups' `TOKENS`): 🌙 Mystic, 🏹 Hunter, 🌾 Harvest,
  💀 Famine, ❄ Winter, 👑 Usurp. Where a booth needs a ranking, it is that order, low to high, with 👑 left out.
- **One overlay each,** a CanvasLayer like `augur_cups.gd`: title, a score row (score, your best, purse), the
  keeper's line (two lines tall), a stage, an action row ending in "Back to the Carnival". Shapes, Labels and
  emoji only. No new art is needed to play.
- **The Fair Purse (new, shared).** The three new booths pay from ONE common purse, not three.
  - Holds **4 Standing** [TUNE], refills when `chapters_won` changes (same logic as the Cups' `_purse_left()`).
  - Flags: `fair_purse_paid`, `fair_purse_ch`. Payout at the end of a session is `min(score, purse_left)`.
  - The Cups keep their own 4-Standing purse (a 12-29 ruling; I am not reopening it).
  - Why shared: a chapter pays 6 Standing and the Counting House adds at most 3. Three separate purses of 4
    would let the Carnival pay 16 a chapter, more than the campaign. Worse for fun, separate purses make the
    best play "grind every booth every chapter", which turns a pastime into a chore. A shared purse says "play
    the booth you like; the fair pays about the same." Carnival total: at most 8 a chapter (Cups 4 + Fair 4).
  - `economy-designer` should confirm the 4.
- **Personal best** per booth, saved as a flag. **One one-time prize** per booth, saved as a flag, hung in the
  Hunter's Lodge (engineering adds each to the Lodge wall list beside `cups_prize`).
- **No profile (slot 0):** the booth plays, shows no purse, pays nothing. Same as the Cups.
- **Closing mid-session:** nothing is paid, no best is saved, the next open starts fresh. Same as the Cups.
- **Purse empty:** the session still plays and the best and prize still save. The keeper says the box is dry
  until the next won chapter.
- **Keep the rules as pure functions** (scoring, legality, AI choice) with no node access, so `qa-lead` can test
  them headless (`--script`), the fast loop we already use.
- **Built general, not single-player only.** Liar's Omens and the Duel are natively 2+ player games. Write the
  rules so a second human could take the keeper's seat later (a PvP lobby game). That is a Fellowship seed at no
  extra cost tonight.

## 2. Rank 1: Liar's Omens

**Keeper: Nan Gorse.** A fisherman's widow who has played the docks for forty years. Salty, warm, needling, never
cruel. She smokes a clay pipe she never lights.

**On screen (two lines):**
> We each roll four omen dice in secret. Bid how many of one omen are on the whole table, raise her, or call "Liar!"
> 👑 counts as every omen. Lose a call, lose a die. Last one holding dice wins.

### 2.1 Pieces and board

- Each side has a cup and **4 dice** [TUNE]. Each die has six faces, one per Auspice, equally likely.
- 👑 is **wild**: it counts toward any bid. You cannot bid on 👑 itself.
- Stage: Nan's cup and dice (hidden, shown as face-down squares) at top; your dice (face up, only to you) at
  bottom; the current bid in the middle in large type ("3 × 🌾"); a "bid history" strip of the last 4 bids.

### 2.2 Turn flow

1. **Roll.** Both sides roll all their remaining dice. You see yours.
2. **Open.** You open round 1. After that, whoever lost the last call opens.
3. **Bid or call.** On your turn you either bid or call.
   - A **bid** is (quantity, face). It means "on the whole table, counting 👑, at least this many of this face."
   - A bid must **beat** the last bid: a higher quantity (any face), or the same quantity and a higher face in
     the order 🌙 < 🏹 < 🌾 < 💀 < ❄. Quantity runs 1 to the total dice on the table.
   - **Liar!** is not allowed on the opening bid.
4. **Reveal.** On a call, both cups lift. Matching dice (the face plus every 👑) glow. Count line, for example:
   "There are 4 🌾, crowns included. Nan's bid stands."
   - Count >= bid: the bid was true, the **caller** loses one die.
   - Count < bid: the bid was false, the **bidder** loses one die.
5. **Repeat** until a side has 0 dice. At most 7 rounds from 4 dice each; expect 5 or 6, about 2 minutes.

UI: a quantity stepper (shows the lowest legal value first), five face buttons, then "Bid 3 × 🌾" and "Liar!".
If no legal raise exists (bid is total dice × ❄), "Bid" is disabled and only "Liar!" is offered.

### 2.3 Nan's AI

Let U = the number of your dice (unknown to her), K_f = her dice showing face f or 👑, p = 1/3 (face or crown).
`p_true(Q, f) = P(Binomial(U, 1/3) >= Q - K_f)` (1 if Q - K_f <= 0, 0 if Q - K_f > U).

- **Opening bid:** her face g with the highest K_g (ties random), quantity `max(1, K_g + floor(U / 3))`.
- **Facing your bid B:**
  - Candidate raises: every legal (q, g) with q from B.q to B.q + 2 and q <= total dice. Best raise r* = highest
    `p_true`; ties go to the lower q, then her higher K_g.
  - **Call** if `(1 - p_true(B)) > p_true(r*) + CALL_BIAS`. Else bid r*.
  - `CALL_BIAS` = 0.0; it drops to -0.1 (she calls more) once she has caught you in 2 false bids this visit.
- **Bluffing:** whenever she would bid, with `BLUFF_CHANCE` = 0.25 [TUNE] she instead bids the minimum legal
  raise on the face where her K is lowest.
- A bid of hers is a **false bid** for scoring and tells if `p_true` of that bid, from her own view, is below 0.5.

### 2.4 The twist: Nan has a tell, and she learns

Every bid Nan makes shows exactly one **action line** under her words, in grey italics:

| Action | When |
|---|---|
| "taps her pipe on the table" | On a false bid with `TELL_CHANCE`; on a true bid with `FALSE_TELL` |
| "sips her cider" / "squints at the lanterns" / "rattles her cup" / "hums a sea song" | Every other bid, picked at random |

- `TELL_CHANCE` starts at **0.8**. Each time you call "Liar!" on a false bid of hers, it drops by 0.25, to a floor
  of 0.3. ("She's noticed you watching.")
- `FALSE_TELL` starts at **0.05**. After you have caught her twice in one visit it rises to **0.25**: she starts
  tapping the pipe on true bids to bait you.
- Both reset when the booth is reopened. The tell is never explained in rules text; it is there to be found.
- This is the difficulty curve. The dice shrink over a game, and Nan gets harder to read the better you read her.
  It is a person learning you back, not a number going up.

### 2.5 Scoring and payout

- **Score** = your dice left if you win (1 to 4), plus 1 for each false bid of hers you called (counts up to 2).
  A lost game still scores its catches, so the ritual always gives a little. Max 6.
- Pays `min(score, fair purse left)`. Best saved as `dice_best`.
- **One-time prize** (`dice_prize`): win a game in which you caught her in at least 2 false bids. She gives you
  **Nan Gorse's Crown Die**, a die with a crown on every face. It hangs in the Lodge.

### 2.6 Edge cases

- Bid at the table maximum (total × ❄): the only legal reply is "Liar!". The AI must call; test it.
- One die each: the game is a pure guess plus the tell. Fine, short, tense.
- You call on your own last die and lose: the game ends at once. Score still pays catches.
- The reveal counts 👑 every time; the count line must say "crowns included" so the wild rule teaches itself.
- Nan never peeks. She plays only on her own dice and the bids.

### 2.7 Fun lens

- **Serves:** Challenge (risk judgment every bid), Discovery (finding the tell, then noticing it change),
  Fellowship in spirit (the whole game is reading a person; and the rules carry to a real 2 to 5 player table),
  Submission (two-minute rounds, always a small payout), Narrative (the crown is wild: see section 5).
- **Costs:** Sensation is thin (squares and glyphs until the booth art lands). Some luck: a bad roll loses a
  round no matter how well you read her. That is the genre and it keeps losses from feeling personal.
- **Why it beats the Omen Lock:** the Lock was you against a mechanism. Here every decision is about Nan, what
  she said, what her hand did, whether she knows you know. The puzzle is a person.

### 2.8 Nan's lines

1. "Sit, my lord. Dice don't care who your father was."
2. "Four bones each. Lie well, or lie down."
3. "Crown counts as anything. Always has. Ask anyone who pays taxes."
4. "Liar, is it? Lift the cups, and let's see who blushes."
5. "Ha! You caught old Nan with her sails up. Fair's fair."
6. "Called me wrong, my lord. That die's mine now."
7. "You watch my hands too much. Watch my mouth." (she says this after you catch her; it is misdirection)
8. "My Harl lost a boat at this game once. Won it back on two crowns."
9. Prize: "Take it. Every face a crown. Now you know how the great houses roll."
10. Purse dry: "Common box is dry till you've done another chapter's work. We play for pride now."

## 3. Rank 2: Corran's Bridge

**Keeper: Master Corran.** A Builder mason, slow and plain, kind, few words. He worked on Kelvan's bridge. At a fair
full of cheats, he is the honest booth, and he is teaching you.

**On screen (two lines):**
> Lay a plank whose omen matches an open end of the bridge. Can't? You fetch stone from the quarry.
> 👑 fits anything. A double is a keystone: lay again. Empty your hand first to win the hand.

### 3.1 Pieces and board

- **The set: 21 planks,** every pair of the six Auspices including doubles (like a double-five set). Each omen
  appears on 6 planks, 7 ends.
- **Deal:** 5 planks each [TUNE], 11 face-down in the **quarry**.
- **Stage:** river across the middle; the bridge is a horizontal row of planks (each about 64 x 32 px, two glyph
  halves). Doubles get a gold border (keystones). If the row is longer than 10 planks, show the 4 at each end with
  a "~" plank between; only the two open ends matter. Your hand along the bottom, Corran's hand as face-down
  planks at top, quarry count beside the river.

### 3.2 Turn flow

1. A session is **3 hands.** You lead hands 1 and 3; Corran leads hand 2. The lead lays any plank.
2. On your turn, lay one plank so one of its ends matches an open end of the bridge. The new open end is the
   plank's other half.
   - **👑 matches anything,** both ways [TUNE]: a 👑 open end takes any plank, and a 👑 half fits any open end.
   - Click a plank. If it fits only one end, it goes there. If it fits both, the two ends light up; click one.
     Orientation is automatic.
3. **Keystone:** after you lay a double, take another turn at once if you have a legal plank. A keystone turn
   never fetches stone; if you cannot play, your turn just ends.
4. **Fetch stone:** if you have no legal plank, the game draws for you, one plank every 0.3 s, until you can play
   or the quarry is empty. Then you play, or pass. (Classic draw rules: you never choose to draw.)
5. **Hand ends** when one side empties their hand (they win it), or when both sides cannot play and the quarry is
   empty (**blocked**: fewer planks in hand wins; a tie is a **washout**, no one wins).
6. About 45 to 60 seconds a hand; about 3 minutes a session.

### 3.3 Corran's AI, and how difficulty rises

He tracks what you lack: whenever you fetch stone, he notes both open ends as "you lack these" until you later lay
a plank showing one of them.

| Hand | Name | Corran plays | Corran says when he fetches stone |
|---|---|---|---|
| 1 | The lesson | A random legal plank, doubles first | "Nothing for 🌙 or ❄ in my hand. I'll fetch stone." (the two open ends, truthfully) |
| 2 | The practice | The legal plank that keeps the most of his own planks playable next turn; +1 weight if it leaves an end you are known to lack | Same as hand 1 |
| 3 | No more lessons | As hand 2, and he holds his 👑 planks until they are his only play | Silence. Only the grey line "(Corran fetches stone.)" |

### 3.4 The twist: the teacher steps back

Hands 1 and 2 teach the counting skill out loud: when Corran draws, he tells you exactly which omens he lacks.
In hand 3 he stops. But the information was always on the table: the open ends were visible when he drew. He
says so: "You've seen what I lack. You didn't need me saying it." Difficulty rises by taking the help away, not by
making him cheat or making numbers bigger. A player who listened in hands 1 and 2 will catch themselves counting in
hand 3, and that click is the reward.

Story: Corran built Kelvan's bridge, the one the town named for Laere's father after he drowned saving a child.
The booth is a mason passing the craft on. **Gate:** Corran names Kelvan only once the chapter where Kelvan dies
is won. If the Carnival can open before that chapter, use his no-name lines until then.

### 3.5 Scoring and payout

- **Score** = hands won (0 to 3), +1 if you won hand 3. Max 4. A washout scores nothing for either side.
- Pays `min(score, fair purse left)`. Best saved as `bridge_best`.
- **One-time prize** (`bridge_prize`): win hand 3 by emptying your hand (not on a block). He gives you **a peg
  from Kelvan's bridge**, left over from the build. Lodge.

### 3.6 Edge cases

- The lead plank is a double: it is a keystone; the leader lays again if able.
- Chained keystones (double, then double): each grants another turn. Allowed.
- A plank fits both ends with the same result: place it on the right end, skip the choice.
- Quarry empty, you cannot play, Corran can: you pass, he plays. Only when both cannot play is it blocked.
- 👑 everywhere may make blocks rare and counting weak. If hand 3 feels like luck in playtest, the first knob is
  `CROWN_WILD = false` (👑 then matches only 👑), the second is a 6-plank deal.

### 3.7 Fun lens

- **Serves:** Challenge (which end to feed, what to hold back), Discovery (counting omens, reading what he lacks),
  Narrative (Kelvan's bridge, a mason's apprenticeship that plays out across three hands), Submission (a calm,
  tactile, rhythmic game; the honest booth).
- **Costs:** Sensation, until real tile art and a click sound land. Some luck of the deal.
- **Why it beats the Omen Lock:** the Lock was a solo puzzle with no one in it. This is a game against a person
  whose behavior changes in a way that means something: he is letting go of your hand. Bryan named dominoes
  first, and this keeps them recognizable.

### 3.8 Corran's lines

1. "Sit. A bridge is just one plank that agrees with the last one."
2. "Match an end. If you can't, fetch stone. No shame in fetching stone."
3. "That double's a keystone. Set it and go again."
4. Hand 1 and 2 draw: "Nothing for [end] or [end] in my hand. I'll fetch stone."
5. "The crown fits anywhere. Never liked that about it."
6. Hand 3 opens: "No more lessons, my lord. You've seen what I lack. You didn't need me saying it."
7. "Kelvan's bridge took us a season. This one takes a minute. Both have to hold." (gated, see 3.4)
8. You win a hand: "That'll hold a cart. Good work."
9. You lose a hand: "Washed out. Happens to good stone. Again?"
10. Prize: "A peg from Kelvan's bridge. Left over. He'd want it walked on, but a wall will do."

## 4. Rank 3: The Augur's Duel

**Keeper: Mistress Vey.** Turned away by the High Aerie at fifteen; she has read fortunes at fairs ever since.
Theatrical, wry, fond of the lord, a little bitter about the Aerie. Not a cheat: a rival.

**On screen (two lines):**
> Hide three omens. You guess hers; she guesses yours. True = right omen, right place. Wandering = right omen, wrong place.
> Once a duel, you may Shift one hidden omen instead of guessing, and her old clues blow away.

### 4.1 Pieces and board

- A **code** is 3 different Auspices in order (from all six, 👑 included): 120 possible codes.
- Before each duel you set yours: click 3 of the 6 glyphs into 3 slots, or "Let fate choose".
- Stage: two columns. Left, your guesses at Vey's code with feedback. Right, Vey's guesses at yours, with
  feedback, so you watch her close in. Your hidden code shows at the bottom, only to you.
- Feedback shown as words and marks: "● True" and "○ Wandering" per hit, for example "●● ○" = 2 true, 1 wandering.

### 4.2 Turn flow

1. You go first. Each turn: guess (3 different omens) or, once per duel, **Shift**.
2. Feedback: True = positions that match; Wandering = shared omens minus True.
3. **Win** on 3 True. **Last word:** if you crack hers, Vey gets one more turn if she has had fewer turns than you;
   if she also cracks yours on it, the duel is a draw. If Vey cracks yours first, she wins.
4. **Turn limit:** 8 turns each [TUNE]. Neither cracked by then: a draw.
5. A session is **3 duels,** about 40 to 60 seconds each.

### 4.3 The twist: the Shift

- On your turn, instead of guessing, swap ONE of your hidden omens for an omen not already in your code.
  A gust of wind crosses the stage. Every row in Vey's column greys out and is labeled "before the Shift"; she
  throws all of it away and starts over from guesses made after.
- Vey has a Shift too. When she uses it, your old rows grey out the same way. But you keep them readable, and a
  sharp player notices the old clues are still two-thirds right, because only one omen moved. Vey does not reason
  that way; you can. That asymmetry is deliberate: it rewards the player who thinks about the Shift, not just uses it.
- Shifting costs you that turn's guess. When to spend it (as she nears 3 True) is the mind game.
- This is also our Fantasy: Falla's gift is reading and changing the Auspice. The Shift is that gift, small, at a
  fair booth.

### 4.4 Vey's AI, and how difficulty rises

She keeps S, the set of codes consistent with all her feedback since the last Shift (yours or hers resets it to
all 120, filtered only by later rows).

| Duel | How she guesses | When she Shifts |
|---|---|---|
| 1 | A random code from S | Never |
| 2 | A random code from S | When your last feedback had 2+ True, 60% chance [TUNE] |
| 3 | The code in S whose worst-case feedback leaves the fewest codes (a minimax pick; 120 x 120 checks, trivial) | When your last feedback had 2+ True, always |

Random-consistent guessing solves 3-of-6 in about 4 to 5 guesses, so the race is close. Duel 3 is a little sharper.

### 4.5 Scoring and payout

- **Score** per duel: win 2, draw 1, loss 0. Max 6.
- Pays `min(score, fair purse left)`. Best saved as `duel_best`.
- **One-time prize** (`duel_prize`): win duel 3. She gives you **Vey's Aerie blindfold**, from the trials. Lodge.

### 4.6 Edge cases

- You Shift on turn 1: legal, pointless, allowed. Her S is already 120.
- She Shifts right after your row showed 2 True: guesses built on that row may now score only 1 True. The greyed
  "before the Shift" label explains why, so it reads as her move, not a bug.
- A guess with a repeated omen: the UI does not allow it (each glyph button disables once placed).
- Both crack on the last word: draw, score 1.
- Shift replacement: Vey picks a random position and a random omen not in her code; she never swaps two positions.

### 4.7 Fun lens

- **Serves:** Challenge (deduction under a clock you can see), Fantasy (the Shift is Falla's gift), Expression in a
  small way (you choose your code, and when to Shift), Fellowship in spirit (it is a duel, and a natural 2-player
  game later).
- **Costs:** the most "puzzle" of the three, so the least Narrative and Sensation. Players who disliked the Omen
  Lock may bounce; watch for that in playtest first.
- **Why it beats the Omen Lock:** the Lock waited for you. Vey does not: her column fills up as you think, and her
  feedback on your code is a threat you can watch. You also have something to protect, not just something to open.
  It is 1 minute a duel, not 6 to 10 turns.

### 4.8 Vey's lines

1. "Hide three omens, my lord. I will find them. I always do, eventually."
2. "Wandering. Close. Your omens are restless tonight."
3. "Two true. I can almost hear you thinking."
4. She Shifts: "Did the wind change? How careless of the wind."
5. You Shift: "You turned an omen. Rude. Brilliant, but rude."
6. "The Aerie turned me away at fifteen. Their loss. My booth."
7. You win: "Cracked. I'll say the stars were cloudy. You'll say you're clever. We'll both be right."
8. She wins: "Found you. Don't take it hard. The sky is very talkative."
9. Draw: "Both found at once! The crowd calls it a marriage. I call it a draw."
10. Prize: "My old blindfold, from the Aerie trials. I peeked. That's why they sent me home."

## 5. The whole Carnival, through the eight dials

| Kind | Cups (built) | Liar's Omens | Corran's Bridge | Augur's Duel |
|---|---|---|---|---|
| Sensation | Med (tweens, glint) | Low until art | Low until art | Low |
| Fantasy | Low | Low | Low | **Med** (the Shift) |
| Narrative | Low | **Med** (crown motif) | **High** (Kelvan) | Low |
| Challenge | Med (eye speed) | **High** (risk) | Med (counting) | **High** (deduction) |
| Fellowship | Low | **Med** (reading a person; PvP-ready) | Low | Med (PvP-ready) |
| Discovery | Med (the glint) | **High** (the tell) | Med (count what he lacks) | Med (old rows still 2/3 true) |
| Expression | Low | Low | Low | Low-Med (your code, your timing) |
| Submission | High | High | **High** (calm) | Med |

Read across: each booth is about a different person (a cheat, a bluffer, a teacher, a rival) and a different
skill (eyes, nerve, memory, logic). The fair gets wider, not more of the same.

**Narrative seed across booths (needs lore-keeper):** in two booths the crown is wild. "The crown counts as
anything. Always has." In the Counting House the Crown's ventures never fail. A player who notices the crown is
always the exception has found a thread of the conspiracy at a fair stall. Never named, never explained.

**Honest gap: Expression stays thin.** None of these lets you leave much of a mark. One cheap option, not needed
tonight: **keepers remember you.** One flag per keeper sets the title they greet you with, from how you play:
Nan calls you "Pipe-watcher" once you have caught 5 false bids, or "the Honest Lord" if you never bluffed in 3
games; Corran calls you "Keystone" after 10 doubles laid; Vey calls you "Weathervane" if you Shift every duel.
That marks your style in the world, and costs a few flags and lines.

## 6. Considered and set aside

| Game | Why not tonight |
|---|---|
| Solo Mastermind | That is the Omen Lock. Only the two-sided duel form survives. |
| Nim (take 1 to 3) | Solved once the player finds the trick, then it stops being a game. Good as a one-time puzzle later, not a booth. |
| Kalah (mancala) | Deep and uncommon, but 4 to 6 minutes and abstract. A good future "Harvest pits" booth. |
| Black Box | Too many ray rules for two lines on screen. |
| Sprouts | Needs freehand curve drawing and judging; costly to build. |
| Concentration | Memory with few decisions. Fine, but thin. |
| Riddles | One and done: once you know the answer, there is nothing left. Better folded into the Storytellers' Puppet Booth later, with a twist from canon: each riddle has the crowd's answer (the Storytellers' version) and the true one from your Journey. That is lore-keeper's to write. |
| Higher or Lower | Still the cheapest good filler (reuses CardView, teaches costs). Kept on the backlog. |

## 7. How QA tests it

Pure functions first (headless, seeded RNG):

- **Liar's Omens:** `bid_beats` ordering (quantity first, then face order); 👑 counts in `count_face`; `p_true`
  matches the binomial for U = 1 to 4; over 1,000 seeded AI turns Nan never makes an illegal bid and always calls
  facing a table-maximum bid; tell rates land near their settings (0.8, then lower after catches); score = dice
  left + catches (cap 2); prize only with a win and 2+ catches.
- **Corran's Bridge:** the set has 21 unique planks, each omen on 7 ends; `fits` with 👑 wild both ways; keystone
  grants an extra turn and never fetches stone; auto-draw stops as soon as a plank fits; blocked hand resolves by
  fewer planks, ties are washouts; hand 3 shows no "Nothing for..." lines; Kelvan line hidden before his chapter.
- **Augur's Duel:** 120 codes; `feedback` is correct on hand-checked cases (●●● on a match, 0 on disjoint, swaps
  give Wandering); S never empties without a Shift; with no Shifts Vey cracks a random code within 8 turns in
  1,000 of 1,000 seeded trials; a Shift resets S and greys the other side's rows; last-word draws score 1.
- **Fair Purse (all three):** one shared pool; pay = min(score, left); refills only when `chapters_won` changes;
  slot 0 pays nothing; closing mid-session pays nothing and saves no best; the Cups' purse is untouched.

Fun checks (the qa-lead angle): does a new player find Nan's tell within about 3 games? Does hand 3 of the Bridge
feel like "I learned this" or like luck? Does anyone use the Shift in duel 1 without being told? Is 4 Standing
noticeable as a reward?

## 8. Owed art (nothing blocks play)

| Id | What |
|---|---|
| `town_dice_booth.png` | Nan's booth: barrel table, lantern, clay pipe |
| `town_bridge_booth.png` | Corran's booth: a model river in a trough, stacked planks |
| `town_duel_booth.png` | Vey's booth: star-cloth tent, two stools facing |
| `lodge_crown_die.png`, `lodge_kelvan_peg.png`, `lodge_vey_blindfold.png` | Lodge prizes |

Plus `audio-director`: dice rattle, plank clack, wind gust for the Shift.

## 9. Questions for Bryan

1. Build Liar's Omens and Corran's Bridge tonight, the Duel next? Or all three?
2. One shared Fair Purse of 4 for the new booths (my pick), or a purse each?
3. Corran and Kelvan's bridge: is that a story you want at a fair booth, or too tender? lore-keeper should check.
4. Should new booths open with the Carnival, or open one at a time as later arcs finish (a small Discovery beat)?
   For tonight's testing I would open all of them.
