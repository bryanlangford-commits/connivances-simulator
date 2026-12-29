# Puzzle & Riddle Layer. Design Draft (Exploring)

**Status:** Exploratory draft, owned by the Design Lead. This is a "let's see
what you come up with," not a build order. It explores how puzzle and riddle
moments fold into the living-world campaign vision
(`META_PROGRESSION_AND_CAMPAIGNS.md`, `PHASE4_CAMPAIGN_FRAMEWORK_SCOPE.md`,
`CAVE_OF_THE_OWLBEAR_PACK.md`). Card/economy specifics are a `tcg-designer`
handoff; threat/boss tuning is `pve-pressure-designer`; canon flavor is a
`lore-keeper` handoff. Nothing here is a rule until Bryan rules it.

**Hard rules honored:** no em dashes; canonical spelling Theipeann; concrete
numbers where I can give them; flag technical risk rather than guess at it.

**Bryan's headline ask:** design puzzles the internet cannot just spoil. That
is the spine of this doc. Every archetype is scored on how it resists a posted
"the answer is X," and section 6 gives the guardrails that keep spoiler
resistance from tipping into unfair randomness.

---

## 1. Where puzzles sit in a run

Bryan wants a cave run to feel like old Dungeons & Dragons: more than a fight,
then a fight, then a fight. The deck-building battle is the combat scenario. A
**puzzle is one kind of non-combat beat between or around battles**, alongside
diplomacy and event decisions. They are the breathing room and the brain work
that make a run a journey instead of a ladder of brawls.

The campaign framework already gives us the seam. A Campaign is an ordered list
of stage mode ids plus a boss (`PHASE4` section 3). Today every stage is a
battle launched through `GameState.new_game(mode)`. A puzzle beat is **a stage
that is not a battle**: an interstitial screen that resolves to a result, then
hands control back to the board. The Cave pack already wants this exact shape at
the Fork (stage 3, a pre-combat choice overlay) and the Snare (stage 4, a typed
disarm). This layer generalizes that into a reusable event type.

**What a puzzle can do (its hooks into the run):**

| Hook | Example | Ties to |
|---|---|---|
| **Pick a reward** | solve a riddle to choose which of three cards you take | War Chest / shop card drip |
| **Gate a path** | open a sealed passage, reopen a collapsed cave, choose a tunnel | Fork (stage 3), area unlock |
| **Improve a reward** | a clean solve raises the boss chest Grade or grants a run buff | War Chest Seal% (Cave pack section 5) |
| **Avoid a penalty** | defuse a trap, calm a crowd, dodge a Standing charge | diplomacy/event layer |
| **Reveal information** | scout the boss weakness, preview the next threat | Bone Stair boss-weakness reveal |
| **Grant Standing / Fortune** | an optional side-puzzle pays the meta currencies | the two-sink economy |

**Living-world tie.** Puzzles are the non-combat half of the event layer. The
same interstitial surface that shows a puzzle shows a diplomacy call (the shops
overrun by protestors; a lord asking tribute). Build them on one event seam so
the board can slot "battle / puzzle / event" in any order and a campaign reads
as a varied journey, not a fight queue. This doc focuses on the puzzle types;
diplomacy/event decisions are noted as the adjacent sibling, same plumbing.

**Fairness floor, stated once up front.** A puzzle never hard-blocks a run.
Failing a puzzle costs a reward tier, a retry, or a small penalty, never the
campaign. Combat is the test of the deck; puzzles are the test of attention and
wit, and attention and wit should pay off, not gate the gate.

---

## 2. Spoiler resistance: the four mechanisms

Bryan's strongest ask. A puzzle resists spoilers when a posted "the answer is X"
does not transfer to the next player's instance. Four mechanisms, strongest
last. Most archetypes in section 3 combine two or more.

1. **Large authored pool.** Hand-write so many variants that listing them all is
   impractical. Cheap resistance, finite: a determined wiki beats it eventually.
   Good as a top layer, never the only layer.
2. **Procedural variation.** The same puzzle regenerates its detail per seed:
   orientation, numbers, symbol set, ordering, count. The shape is known, the
   instance is not. A posted solution to one instance is noise for the next.
3. **Run-state-derived answers.** The correct answer is a function of this
   player's run: their deck, their Auspice, their Standing, what they did this
   campaign. There is no global answer to post, because the answer is different
   for every player and every run. Strongest single mechanism, and it doubles as
   a reason to care about your own choices.
4. **Method-not-fact logic.** A deduction puzzle where the skill is the solving
   procedure, not a memorizable value. The method is "spoilable" (it is just
   logic) but knowing the method is the intended skill, and the specific answer
   still has to be worked out from this instance's clues. You cannot shortcut it
   with a lookup.

**The seed.** Procedural puzzles key off a `variant_seed` derived from
`profile_id + campaign_id + stage_id` (stable for a given player's instance so a
retry is the same puzzle, but different across players and across a fresh
campaign). This is the knob that makes "post the answer" fail: your seed is not
my seed.

---

## 3. Puzzle archetype catalog

Seven archetypes. Each lists: what the player does, how it is presented, what it
rewards or locks, its difficulty knobs, and its spoiler-resistance (the
variation axis). A spoiler-resistance grade (A best, C weakest) is my read.

### 3.1 Riddle to Card Pick / Door Pick

- **Does:** reads a short riddle inscribed on a ward-stone or door, then picks
  one of several marked choices (a reward card, or which tunnel to enter).
- **Presented:** a stone face or doorway with 2 to 4 glyph-marked options and a
  couplet of riddle text. Pick an option; a correct read gives the better reward
  or the safe path, a wrong read gives the lesser one (not death).
- **Rewards/locks:** picks which reward card you take, or gates a path (and can
  carry a `path` flag into the boss, exactly like the Cave Fork).
- **Difficulty knobs:** number of options (2 to 4), how oblique the riddle is,
  whether a wrong pick costs nothing vs a small penalty, whether the key is
  stated plainly in the run or must be inferred.
- **Spoiler resistance (A, when the key is run-derived):** the riddle surface is
  authored from a large pool, but the thing it points at is **derived from the
  player's own run state**, not a fixed poetic answer. "Choose the season your
  enemy has not yet felt" resolves against the Auspice you have used this
  campaign, which differs per player. A plain poetic riddle with a fixed answer
  is only grade C (large pool helps, but a wiki beats it); the run-derived key is
  what lifts it to A. Worked example in section 4.1.

### 3.2 Memory / Combination Sequence

- **Does:** watches a sequence play out (the cave drips a rhythm of ward-glyphs),
  then repeats it back to open a sealed passage. Simon-style recall, escalating
  length.
- **Presented:** 3 to 6 glyphs or stones flash in order; the player taps them
  back. Each correct round adds one step; a miss restarts the current round.
- **Rewards/locks:** opens a sealed passage (a shortcut, a hidden cache), or
  "reopens a cave." Length reached can scale the reward (reach round 5, get the
  better cache).
- **Difficulty knobs:** sequence length, playback speed, size of the glyph set
  (3 symbols is easy, 6 is hard), whether the set is distinct shapes or
  near-identical (harder to tell apart), number of allowed misses.
- **Spoiler resistance (A, procedural):** the sequence is generated per seed, so
  there is no answer to post. The glyph set also rotates per seed (ward-runes one
  run, drip-patterns the next) so even a "watch for these shapes" tip does not
  transfer. Pure procedural variation; trivially spoiler-proof. Worked example in
  section 4.2.

### 3.3 Deduction / Logic Grid

- **Does:** reads a handful of clues from in-world sources (a farmer, a warrior,
  an augur) and deduces an answer: which tunnel is safe, which door hides the
  beast, which of the warped animals is the real threat. Cross-out logic.
- **Presented:** a small grid or a set of statements with a notepad affordance
  (mark cells yes/no). Submit the deduced answer.
- **Rewards/locks:** gates the safe path (wrong answer = the harder encounter,
  not death), reveals a boss weakness, or picks the best reward. Good fit for the
  Cave Fork as a "earn the safe route by thinking" beat.
- **Difficulty knobs:** number of entities (3x3 up to 5x5), number and
  directness of clues, whether a clue is a red herring, whether partial deduction
  still narrows to a safe guess.
- **Spoiler resistance (A, method-not-fact plus procedural):** the entities,
  their attributes, and the clue values are randomized per seed, so the specific
  answer changes every run. The **method** (cross-referencing clues) is the
  intended skill and cannot be shortcut by a lookup, because a posted "the owlbear
  is behind the left door" is false for the next seed. Constraint-checked to a
  single valid solution. Worked example in section 4.3.

### 3.4 Pattern / Sequence Completion

- **Does:** sees a short series (of glyphs, numbers, or arranged stones) built on
  a hidden rule, and supplies the next element or the missing one.
- **Presented:** a row of carved stones with one blank; a palette of candidates
  to place in the blank.
- **Rewards/locks:** small gate or reward improver; good as a quick optional
  side-beat for Standing/Fortune.
- **Difficulty knobs:** rule complexity (alternation, step, two interleaved
  rules), length of the shown series, number of plausible decoy candidates.
- **Spoiler resistance (B, procedural):** the rule and its parameters are
  generated per seed, so the completion differs each run. Weaker than the grid
  because a sufficiently simple rule space can be enumerated; keep the rule family
  broad and the parameters wide to hold the grade up. The skill (infer the rule)
  is method-not-fact, which helps.

### 3.5 Cipher / Symbol Translation

- **Does:** translates a warded inscription using a key they can recover in the
  run. The inscription names the safe door, the password, or the reward to pick.
- **Presented:** a line of cipher glyphs plus a small "Rosetta" clue elsewhere on
  screen (a partial key: three glyphs already matched to letters). The player
  works out the rest and reads the hidden word.
- **Rewards/locks:** gate (the deciphered word is the password/door) or reward
  pick (decipher to learn which chest is trapped).
- **Difficulty knobs:** how much of the key is given, length of the hidden word,
  size of the alphabet, whether the cipher is a straight substitution or shifts.
- **Spoiler resistance (A, procedural):** the cipher key is randomized per seed,
  so a posted translation is meaningless for the next player, and the key is
  always recoverable from the in-run Rosetta clue (fair). Strong, but slightly
  fiddly to present well on a controller/touch target (readability risk, flagged
  in section 6).

### 3.6 "Use Your Own Deck" Puzzle

- **Does:** answers a prompt whose solution is a fact about the player's own
  collection or run: "offer the card that has served you most," "name the order
  you have leaned on," "bring the attack the beast has never felt from you."
- **Presented:** the prompt plus the player's own deck/collection view (which the
  game already renders). The player selects from their own cards or run history.
- **Rewards/locks:** flavor-rich reward picks and buffs; can grant a boon tuned
  to the chosen card (a small synergy nudge into the next battle).
- **Difficulty knobs:** how specific the ask is, whether it rewards a correct
  "optimal" read or accepts any honest answer, whether it reads one card or a
  pattern across the deck.
- **Spoiler resistance (A+, run-state by definition):** there is no global answer
  because the answer is literally the player's own deck. A wiki cannot help you
  because your collection is yours. This is the purest expression of mechanism 3
  and the most on-theme for a deck-builder. The risk is the opposite of spoiling:
  it must be legible that the game is asking about YOUR cards (section 6).

### 3.7 Spatial / Routing Puzzle

- **Does:** rotates or places tile segments to connect a path (channel the veil
  seepage away from the farms; route the cave's dripwater; align the ward-lines).
- **Presented:** a small grid of rotatable pipe/ward segments; rotate to connect
  source to sink.
- **Rewards/locks:** reopen a passage, divert a hazard (reduce the next stage's
  clock), gate a shortcut.
- **Difficulty knobs:** grid size (3x3 to 5x5), number of fixed (unrotatable)
  tiles, number of valid solutions (one is hard, several is kind), a move limit.
- **Spoiler resistance (A, procedural):** the layout is generated per seed and
  constraint-checked solvable, so there is nothing to post. Highest build cost of
  the seven (a real little solver to guarantee fair generation), flagged in
  section 6 and section 7.

### Catalog at a glance

| # | Archetype | Spoiler grade | Primary mechanism | Build cost (my read, flag to eng) |
|---|---|---|---|---|
| 3.1 | Riddle to pick | A | run-derived key + pool | low |
| 3.2 | Memory sequence | A | procedural | low |
| 3.3 | Deduction grid | A | method + procedural | medium |
| 3.4 | Pattern completion | B | procedural | low-medium |
| 3.5 | Cipher translation | A | procedural | medium |
| 3.6 | Use your deck | A+ | run-state | low-medium |
| 3.7 | Spatial routing | A | procedural | high |

Build-cost reads are a designer's guess and need an engineering sanity check; I
am not qualified to size the generators (section 7).

---

## 4. Worked examples (one instance, and how a second differs)

Flavor is drafted to the key; `lore-keeper` owns the final prose, Bryan owns
canon. Each shows instance A and a differing instance B to prove the spoiler
resistance.

### 4.1 Riddle to Door Pick, run-derived (archetype 3.1)

Setting: a ward-stone seals the branch in the Weeping Hollow. Three doors, each
carved with an Auspice glyph. The stone speaks in portents (Falla's gift keyed).

**Instance A (seed keys the clue to the player's unused Auspice).**

> Carved above three doors: Harvest, Famine, Winter.
> The ward-stone reads:
> "The beast has tasted every turn of the year you have shown it. Open the door
> of the turn it has not yet felt, and pass unseen."

Correct door = the Auspice this player has **not** used this campaign. If the
run has leaned on Harvest and Famine, the safe door is **Winter**. A player who
rode Winter all run would instead find Winter is the wrong door here. The game
shows the player their Auspice history (it already tracks `auspice_changes`), so
the answer is fairly derivable from the player's own run.

- Correct door: the safe tunnel (lower clock, Camp arrives intact at the boss).
- Wrong door: the harder tunnel, no death. Costs tempo, not the run.

**Instance B (same archetype, different seed).** Different doors (Mystic,
Hunter, Usurp), a different authored couplet from the pool, and the key flips to
the **most-used** Auspice instead of the least:

> "Three roads mirror the seer who walks them. Take the road of the turn you have
> turned to most, for it knows your hand."

Now the safe door is whichever Auspice the player used most this campaign. A
player reading instance A's posted answer ("pick the season you have not used")
walks straight into the wrong door. The couplet pool, the door set, and the
run-state function all rotate, so no single posted answer transfers.

**Fairness guardrail:** the couplet always states plainly which direction it
wants (least-felt vs most-leaned), and the Auspice history is on screen. The
skill is reading carefully and knowing your own run, not guessing.

### 4.2 Memory Sequence, the dripping ward (archetype 3.2)

Setting: a sealed inner passage. Water drips from the roof and, where it strikes
carved ward-runes, each lights in turn. Repeat the drip-song to open the way.

**Instance A.** Glyph set = four ward-runes {leaf, flame, eye, stone}. The drip
lights: stone, eye, stone, leaf, flame (round 5). Player taps them back. Reach
round 5, the passage opens to the better cache; stop at round 3, a lesser one.

**Instance B.** Different seed: glyph set rotates to {drop, antler, spiral,
crescent, key} (five symbols, harder), and the generated sequence is entirely
different (crescent, drop, key, drop, antler, spiral at round 6). A posted "the
answer is stone-eye-stone-leaf-flame" is pure noise here: different symbols,
different order, different length.

**Fairness guardrail:** playback is always shown at least once per round and can
be replayed on request (a "watch again" affordance) so a memory miss is on
attention, not on a sequence shown too fast to see. Length and speed scale with
the difficulty knob, never spike randomly.

### 4.3 Deduction Grid, which tunnel is safe (archetype 3.3)

Setting: the Fork. Three scouts report; deduce which of three tunnels is safe to
take the Camp through. Fits the Cave Fork as the "earn the safe route by wits"
version of the choice.

**Instance A.** Tunnels: Left, Middle, Right. Hazards to place: Flood, Beast,
Safe (one each). Clues from the run's own characters:

- The farmer: "The Beast is not in the Left tunnel."
- The warrior: "The Flood is immediately to the left of the Safe path."
- The augur: "The Right tunnel is dry." (so Right is not Flood)

Deduction: Right is not Flood and (from the farmer) could hold Beast or Safe.
The Flood is left-of-Safe, so Safe is not Left (nothing is left of Left). Safe is
Middle or Right. If Safe = Middle, Flood = Left, Beast = Right (consistent with
all three). If Safe = Right, Flood = Middle, Beast = Left, but the farmer forbids
Beast in Left only, not here, yet the warrior needs Flood immediately left of
Safe: Middle is immediately left of Right, consistent too. Two candidates means
this instance would be rejected by the generator (see guardrail). A valid seed
yields exactly one solution; this is shown only to illustrate the clue style.

A properly generated instance resolves to one tunnel, e.g. **Safe = Middle**.
Pick Middle: safe path. Pick wrong: the harder encounter, no death.

**Instance B.** Different seed: four tunnels, attributes are {beast type: Boar /
Wolf / Lurker / none}, clues reworded from a different pool, and the thing you
are deducing is "which tunnel has no beast" rather than "which is safe from
flood." The method (cross-out) is identical; the answer is different and cannot
be looked up. A posted "take the Middle" from instance A is wrong here.

**Fairness guardrail:** the generator constraint-checks that the clue set yields
**exactly one** valid solution before serving (this is the single most important
build requirement for this archetype, section 6). A notepad/marking affordance is
provided so the player reasons on screen, not on paper.

---

## 5. The reusable "puzzle object" model

Conceptual, so these can later be data-driven in Godot alongside the campaign and
card records. Not code; the field list an engineer would turn into a resource.

A **Puzzle** record (authored, one per puzzle definition):

| Field | Meaning |
|---|---|
| `id` | stable id (keys any progress/one-time-reward bookkeeping, like card ids) |
| `archetype` | which of the seven (selects the generator + the UI surface) |
| `pool` | the authored content pool the generator draws from (couplets, glyph sets, clue templates) |
| `difficulty` | the knob values for this placement (length, option count, clue count) |
| `solution_source` | how the answer is defined: a generated value, a generated set, or a **derivation from run state** (which run field, which function) |
| `reward_hook` | what a solve grants: card pick, path flag, chest Seal% delta, run buff, Standing/Fortune |
| `lock` | what it gates until solved, and whether it is skippable (and at what cost) |
| `failure` | retry policy: attempts allowed, penalty per fail, whether it degrades to a lesser reward rather than blocking |
| `stakes` | the Standing / VP / Seal% consequences of solve vs fail vs skip |
| `telegraph` | what hint/affordance is always shown (the plain-stated key, the "watch again", the notepad) |
| `coop` | in co-op, who answers: shared board, one player drives, or a vote |

A **generated instance** (produced at runtime from the record + the seed):

| Field | Meaning |
|---|---|
| `variant_seed` | from `profile_id + campaign_id + stage_id`; stable per player+run, different across players |
| `prompt` | the generated payload to present (text, glyph sequence, grid, cipher line) |
| `valid_solution` | the concrete correct answer(s) for THIS instance (a value, a set, or resolved from run state at generation time) |
| `validator` | a pure function `input -> {correct | partial | wrong}` (headless-testable, no UI) |
| `state` | attempts used, solved/failed, reward granted (guards against re-farming) |

**Design rules baked into the model:**

- **Validator is pure and headless.** It takes an input and run-state snapshot
  and returns a verdict with no presentation. This mirrors how `GameState`'s
  logic is kept presentation-free, and it means QA can assert a generated
  instance is solvable from in-game information without clicking (section 6).
- **Generation is guarded.** For deduction/routing/pattern, generation loops
  until the instance passes a solvability + uniqueness check, then serves. An
  instance that cannot be fairly solved is never shown. This is the fairness side
  of the spoiler-resistance trade.
- **One generator per archetype, many records.** New puzzle content is a new
  record (pool + knobs + hooks) on an existing generator, the same "content on a
  proven seam" pattern the campaign framework uses. Building a puzzle archetype is
  the expensive part; placing one is cheap.
- **Reward hooks reuse existing seams.** `path` flag (Cave Fork), chest Seal%
  (War Chest forge), card pick (chest/shop drip), Standing/Fortune (profile). The
  puzzle layer adds no new reward systems; it feeds the ones that exist.

---

## 6. The trade-off, and the guardrails

Spoiler resistance and fairness pull against each other. A puzzle random enough
that no answer can be posted is also random enough to feel arbitrary and unfair.
The resolution is not "less random," it is **"always fairly solvable from
in-game information."** Randomize the instance freely, but guarantee the player
has, on screen, everything they need to solve it this run.

Guardrails, applied to every archetype:

1. **Solvable from in-game information only.** No puzzle ever requires outside
   knowledge. The cipher's key is recoverable from the run; the riddle's key is
   stated plainly and the run-state it points at is on screen; the sequence is
   shown; the grid's clues are complete. QA assertion: the validator plus the
   on-screen state is sufficient to reach the answer.
2. **Unique, checked solutions.** Deduction, routing, and pattern instances are
   constraint-checked to exactly one valid solution (or a known small set that
   the reward treats as all-correct) before serving. No "actually two answers
   worked" unfairness.
3. **A readability floor.** Symbols come from a legible canonical icon set, sized
   for controller and touch (the client's target formats). Length and complexity
   scale with the difficulty knob, never random spikes. The cipher and routing
   archetypes carry the most readability risk on a small screen; flag to
   ux-director before committing them.
4. **Replay / retry that teaches.** Memory replays the sequence; deduction keeps
   your notepad marks; a wrong riddle pick is survivable, not fatal. Failure costs
   a tier or a tougher fight, never the run (the section 1 fairness floor).
5. **Derived-answer transparency.** "Use your own deck" and run-derived riddles
   must make it obvious the game is asking about YOUR run, with the relevant state
   (deck, Auspice history) one tap away. The spoiler-proofing comes from the
   player knowing their own run; that only works if the run is legible.
6. **No skill-check paywall.** A player who hates puzzles can take the lesser
   reward or the harder fight and keep going. Puzzles enrich a run; they do not
   hold it hostage. (Confirm with Bryan whether a full skip is allowed, section 8
   Q4.)

---

## 7. Recommended short-list: prototype these first

Prioritizing cheapest to build, best feel, and strongest spoiler resistance, and
wanting to prove the shared event seam early:

**1. Riddle to Door/Card Pick, run-derived (3.1).** Prototype first. It is cheap
(a text pool plus a run-state function plus a pick UI), it directly fits a reward
the campaign already wants to grant (the Fork path flag, a chest card pick), and
the run-derived key gives grade-A spoiler resistance with very little tech. It is
also the beat most obviously "D&D between fights," which is the feel Bryan is
after. Best single proof of the whole layer.

**2. Memory / Combination Sequence (3.2).** Prototype second. It is the cheapest
to build (one generator, no solver), it is spoiler-proof by construction (nothing
to post), and it gives immediate tactile feel. It proves the procedural-seed
mechanism end to end with the least risk, and "reopen the sealed passage" maps
cleanly onto a gate reward.

**3. Deduction / Logic Grid (3.3).** Prototype third, as the flagship "thinking"
puzzle. Higher build cost (it needs the guarded generator with a uniqueness
check), but it is the archetype that best delivers method-not-fact spoiler
resistance and the one most worth getting right, because it is the template for
every future logic variant. Slot it at the Cave Fork so the "earn the safe route
by wits" version has a home.

**Why not the others first:** cipher (3.5) and routing (3.7) are strong on
spoiler resistance but carry the most readability and generator cost, so they are
better once the seam and the generator pattern are proven. "Use your deck" (3.6)
is the most on-theme and should be an early fast-follow, but it leans on the
collection/deck UI surface, so it reads best after the shop/deck-builder layer
(Phase 3) is solid. Pattern completion (3.4) is a fine quick side-beat but is the
weakest on spoiler resistance, so it is a filler type, not a showcase.

**Suggested first slice:** the single-event seam (an interstitial that presents a
generated puzzle and resolves to a reward hook) plus archetype 3.1, placed as an
optional beat in the Cave of the Owlbear. That proves the plumbing, the seed, the
run-derived answer, and a reward hook in one shippable, reversible piece, exactly
the way the meta phases are structured.

---

## 8. Open questions for Bryan

1. **How puzzle-heavy?** Is a puzzle beat occasional seasoning (one per area), or
   a regular rhythm (one between most fights)? This sets how many archetypes we
   need and how deep each pool must be.
2. **Reward weight.** Should a solved puzzle give a real mechanical edge (boss
   weakness, run buff, better chest Grade) or mostly flavor and a small Standing
   trickle? Bigger rewards raise the stakes but also the pressure to look up
   answers, which is the thing we are defending against.
3. **Co-op resolution.** In a co-op run, does one player drive the puzzle, do all
   players vote, or is it a shared board everyone touches? Affects the UI and the
   "use your own deck" archetype (whose deck?).
4. **Skip allowed?** Can a player who dislikes puzzles take a guaranteed lesser
   reward and skip the puzzle entirely, or is attempting it mandatory (with
   failure just costing a tier)? I lean skippable-for-a-cost, section 6 guardrail
   6, but it is your call.
5. **Run-derived vs authored riddles.** The run-derived key is the strongest
   spoiler defense but constrains the riddle writing (the couplet has to point at
   a run fact). Are you happy leaning hard on run-derived riddles, or do you want
   a mix with some purely authored (large-pool) riddles for flavor variety?
6. **Diplomacy/event siblings.** This doc focused on puzzles per your ask. Do you
   want the adjacent event/diplomacy decisions (the protestor-overrun shops, a
   lord's tribute demand) specced on the same event seam next, so the board can
   mix battle / puzzle / event freely?
