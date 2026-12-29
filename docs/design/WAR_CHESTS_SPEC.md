# War Chests. Integrated Spec

**Status:** Design spec (not yet built). Assembled by the Design Lead. Re-frames the
tumbler/auspice device from `OMEN_LOCK_SPEC.md` into the campaign reward system Bryan
asked for, and wires its payouts into the meta-progression in
`PROFILES_INVENTORY_UNLOCKS.md`. Card-layer specifics (rarity tables, pull odds,
deck-slot rules) are flagged as `tcg-designer` follow-ups, not finalized here. Bryan
owns canon; the lore hook below is a pitch for the `lore-keeper` to draft, not a ruling.

**Cross-links:**
- `docs/design/OMEN_LOCK_SPEC.md`. The tumbler/auspice substrate this reuses.
- `docs/design/PROFILES_INVENTORY_UNLOCKS.md`. The inventory/unlock/deck layer rewards feed.
- `docs/design/ONBOARDING_ARC_VISION.md`. The campaign the chests are awarded within.
- `docs/design/FACTION_IDENTITIES.md`, `docs/design/WORLD_AND_LORE_REFERENCE.md`. Lore fit.

---

## 0. Why this instead of just renaming the Omen Lock (the critique)

The Omen Lock is an excellent **teaching device** and a poor **reward-opening device**,
because it was built for a different job. Repurposing it as-is fails three of Bryan's
goals:

1. **It is a gate, not a gradient.** `opened = tumblers.every(t => t.clicked)` is
   pass/open. Bryan wants performance to map to reward *quality* on a smooth curve with a
   guaranteed floor. A gate cannot express "you did 60% as well, here is a 60%-good haul."
2. **It has no luck, and no room for one.** The device is pure skill plus board-state
   prerequisites. Bryan wants a fun luck concept that fits the omen world and can only
   help, never sink you below the floor. The Lock has nowhere to put that.
3. **It is too heavy to repeat as a ceremony.** Six tumblers, three tiers, card-tool
   dependencies, 6-10 turns for the Vault. That is a great capstone exam. It is a terrible
   thing to sit through every time a chest drops.

**The fix is to split the two jobs the Lock was doing at once.** Keep the Lock as the
*performance engine you play through the unit*. Add a short, luck-flavored *open ceremony*
that happens after. Performance forges the chest's **grade** (a guaranteed floor). The
open is an **upward-only roll** that can beat the floor but never undercut it. That single
split gives us the gradient, the luck, the no-fail guarantee, and a short satisfying open,
without throwing away the teaching work the Lock already does.

So: **keep the tumbler mechanic, demote it from gate to grader, and bolt a new open
ceremony on top.** Nothing in `OMEN_LOCK_SPEC.md` is wasted; the tiers and the "cut a key"
spine are load-bearing here.

---

## 1. Lore framing (pitch, for Bryan + lore-keeper)

**A War Chest is a diviner-sealed campaign chest.** In the Japanese-key art world it reads
as a lacquered, iron-banded armor-and-supply chest a retinue hauls on campaign (a
yoroi-bitsu, not a European treasure hoard): dark lacquer, one vermilion cord, and an
**auspice seal disc** set into the lid where a European chest would have a padlock.

The fiction that earns it: after the King and the hidden order opened the Portal and
veil-magic began spreading (see `WORLD_AND_LORE_REFERENCE.md`), the Augury orders learned
to **ward valuables with the same craft they read the heavens with**. A War Chest is not
locked by a smith; it is sealed by a diviner. It opens only for someone who can **read and
produce the omens** the seal listens for. That is the exact lesson the Omen Lock already
teaches ("it listens for results, not choices"), now given a reason to exist in the world:
proving you can bend the Auspice is literally the key. This is Falla's canon gift
(reading and changing the Auspice to bend a moment to advantage) turned into a lock.

**The luck concept, in fiction:** when you open a chest you **cast the auspice over it** and
read whether the omen is favorable. A favorable reading coaxes the seal to give up more than
it had to. Mechanically this is the "Fortune" roll in section 3. In-world it is a good
augury. I am pitching the mechanical name **Fortune**; the `lore-keeper` may prefer an
in-world term (candidates: "the Favorable Omen," "Auspice's Favor," "a kind Augury"). **Do
not canonize this; it is a hook for Bryan to rule on.**

**Fit with the onboarding arc:** these are plausibly the King's campaign caches, or the
Augury order's sealed caches, handed over as you complete chapters. That could tie to the
King's Notes / King's forces thread in `ONBOARDING_ARC_VISION.md`, but I am flagging that
link as canon-level and leaving it to Bryan and the `lore-keeper` rather than asserting it.

---

## 2. The two-layer model (the core design)

Every chest resolves in two separated steps.

**Layer 1, Forge (skill, during the unit).** You play the campaign unit. The Omen Lock
runs underneath exactly as specified in `OMEN_LOCK_SPEC.md`, but it is no longer a gate.
Every tumbler you click, in whichever tier the unit uses, raises a **Seal Score**. When the
unit ends, the Seal Score is frozen and the chest is **forged at a Grade** (its guaranteed
floor). You cannot drop below that floor afterward.

**Layer 2, Open (luck, after the unit).** At the reward screen the chest shows you the
floor it guarantees *before you roll*, so the open can only ever feel like upside, never
like being robbed. You then **cast the Omen**: a short spin of the auspice reels that can
upgrade the haul. Casts are **upward-only**: a good cast improves a reward, a bad cast
still hands back a little Fortune. There is no bust and no dead-end.

This split is the whole design. It is what turns a pass/fail gate into
"performance -> loot tier," and it is where luck lives without threatening the floor.

> **Where the open happens.** The War Chest is *forged* during the unit and *opened* at a
> post-unit reward ceremony (reward screen / profile inventory flow). That keeps the heavy
> teaching (play) separate from the short satisfying open. The v1 slice (section 9) keeps
> the open in the existing post-win `mz` host for plumbing reasons, but the target is a
> dedicated ceremony surface.

---

## 3. The open ceremony and the "luck" concept, defined concretely

### 3.1 Fortune (the luck stat)

**Fortune is a per-profile banked currency.** It persists across matches and chests, lives
in the ProfileStore / MetaProgress autoload described in `PROFILES_INVENTORY_UNLOCKS.md`
(NOT in GameState), and a fresh campaign slot starts at 0 (new-game feel; see section 7).

Fortune is a blend of a persistent meta-stat and a per-open spend on purpose. That blend
is what lets luck reward mastery while protecting the floor:

- **You earn Fortune from mastery overflow.** Charges and tumblers beyond what the Grade
  needed do not inflate the Grade; they convert to Fortune. Playing well past "good enough"
  banks luck for later chests.
- **You earn Fortune from duplicate protection.** When an opened card is already unlocked,
  that reward slot converts to Fortune instead of a dead dupe (section 5).
- **You spend Fortune at opens** to buy extra Omen Casts, up to a per-chest cap.

### 3.2 The Omen Cast (the fun)

The open is a spin of the six auspice reels (Mystic, Harvest, Famine, Winter, Usurp,
Hunter). This is the luck: each cast lands the reels on **one auspice at random**.

Each chest has a hidden **Favored Omen**, revealed at open: it is the auspice whose tumbler
you charged *most* during the unit. This ties the luck target back to how you actually
played ("the omen you leaned into favors you"), so even the random roll feels personal.

A cast resolves:

| Cast lands on | Result (upward only) |
|---|---|
| The Favored Omen | **Boon.** Upgrade the brightest reward one rarity rung. If it is already at the chest's ceiling, add a bonus pull instead. |
| An auspice adjacent to the Favored Omen on the wheel | **Minor Boon.** Upgrade a lower slot one rung, or +2 Fortune if nothing to upgrade. |
| Anything else | **Favor Returned.** +1 Fortune to the bank. |

No outcome ever downgrades a reward or removes one. The worst possible cast still pays
Fortune, so no spin is ever dead.

### 3.3 The decision, with no bust

Every chest gives at least one **free cast** (more at higher chest types; section 4). After
the free casts, the player may spend 1 Fortune per extra cast, up to the per-chest cap.

Because there is no bust, the tension is not "do I risk it." It is **"do I spend finite
Fortune on this chest or save it for a better one later."** Fortune is shared across the
whole campaign, so spending here is spending that cannot help a future Gold chest. That is a
real decision with zero floor risk, which is exactly the shape Bryan asked for.

### 3.4 Player-facing copy (plain, no em dashes)

> This is a War Chest. Its seal already owes you what you earned; you can see it on the lid.
> Now cast the omen. A kind reading will coax out more than the seal promised. A poor one
> costs you nothing. Spend your Fortune when the chest is worth it, and save it when it is
> not.

---

## 4. Performance -> reward-quality curve (floor + no-fail)

Two knobs set the haul. They are independent on purpose.

**Knob 1: Chest type** sets the rarity ceiling, the slot count, and the free-cast count. It
is fixed by *where* the chest was awarded (section 6).

**Knob 2: Seal% (performance)** sets where between the chest's floor and ceiling you land.
It is your Omen Lock result, normalized so it works for any chest size.

### 4.1 Seal% (chest-size-agnostic)

```
Seal% = (points earned on this chest / points available on this chest) * 100
points per tumbler clicked to its need = 10
tier weight applied to the whole chest:  Tier A x1.0,  Tier B x1.3,  Tier C x1.6
par bonus: finishing at or under the unit's par turn count adds a flat +10% (capped at 100)
overflow (extra charges, extra tumblers) does NOT raise Seal%; it converts to Fortune
```

A 3-tumbler Tier A Field Chest and a 6-tumbler Tier C War Chest therefore both read on the
same 0-100 scale, but their *type* decides how good 100% actually is.

### 4.2 Grade bands (from Seal%)

| Seal% | Grade | UI stars |
|---|---|---|
| 0 - 20 | Tin | 1 |
| 21 - 40 | Iron | 2 |
| 41 - 60 | Bronze | 3 |
| 61 - 85 | Silver | 4 |
| 86 - 100 | Gold | 5 |

**No-fail guarantee:** Seal 0% (zero tumblers clicked, board-state locked you out, whatever)
still forges a **Tin** chest, which still has a non-empty floor and still gives one free
Omen Cast. There is no Grade below Tin and no empty chest. This is the hard floor.

### 4.3 Chest type -> floor/ceiling (placeholder rarities; see section 11)

Rarity names and exact contents below are **first-pass placeholders for `tcg-designer` to
finalize.** The *structure* (slots, floor-to-ceiling range, free casts) is the design; the
numbers are not.

| Chest type | Awarded at | Lock tier | Slots | Rarity range | Silver/Gold guarantee | Free casts | Cast cap |
|---|---|---|---|---|---|---|---|
| **Field Chest** | chapter complete | A | 1 - 2 | Common .. Uncommon | Gold: 1 Uncommon-floor slot | 1 | +1 |
| **War Chest** | module / act complete | B | 2 - 3 | Common .. Rare | Silver+: 1 Rare-eligible slot | 2 | +2 |
| **Grand War Chest (the Vault)** | capstone | C | 3 - 4 | Uncommon .. Epic | Gold: 1 Epic-eligible slot | 3 | +3 |

Within a type, Grade slides each slot's floor up the range: a Tin War Chest fills its slots
near Common; a Gold War Chest fills them near the top of its range before any casts. The
curve is smooth because Grade moves the *floor rarity per slot*, and Seal% moves Grade in
five bands rather than a single threshold.

### 4.4 Worked example

Silver War Chest (Seal 70%, Tier B, Favored Omen = Harvest), player has 4 Fortune banked:

1. Floor shown on the lid: 3 slots, two at Uncommon floor, one Rare-eligible (Silver
   guarantee). The player sees this before rolling.
2. Free cast 1 lands on Harvest (Favored): Boon, the Rare-eligible slot upgrades a rung.
3. Free cast 2 lands on Winter (not adjacent to Harvest): Favor Returned, +1 Fortune (now 5).
4. Player spends 2 Fortune for two extra casts (cap +2): one Minor Boon (bumps an Uncommon
   slot), one Favor Returned (+1). Ends at 4 Fortune.
5. Player stops with 4 Fortune banked for the next chest. Nothing was ever lost.

---

## 5. How rewards map to deck growth

Rewards are **card unlocks graded by rarity, plus Fortune, plus cosmetics. Never VP.** This
feeds the inventory/unlock/personalized-deck layer in `PROFILES_INVENTORY_UNLOCKS.md`
directly:

- Each reward slot resolves to a **card unlock** written to the profile inventory, keyed by
  stable card `id` (the id-stability rule in the Profiles doc is a hard dependency here).
- **Duplicate protection:** if the rolled card is already unlocked for this profile, the
  slot converts to **Fortune** (and optionally a small collection-dust currency if
  `tcg-designer` wants one). No dead dupes; dupes feed future luck. This closes a nice loop:
  collection completeness turns into open-power.
- **Cosmetics:** a per-chest **seal cosmetic** and, at the Vault, a master-key flourish,
  carried over from the Omen Lock reward philosophy. Cosmetic, not power.
- Unlocked cards become eligible for **personalized starting decks** per the Profiles doc,
  subject to the base-deck legality rules there. Tutorials keep their fixed scripted decks
  (the conflict already resolved in that doc); War Chest unlocks grow the *non-tutorial*
  collection and custom decks.

**Rarity tables, pull odds, which cards appear at which chest type, and deck-slot rules are
`tcg-designer` territory. Flagged in section 11.**

---

## 6. Award cadence: module vs chapter (trade-offs + recommendation)

Bryan was unsure whether the award unit is a module (mode) or a chapter. The honest answer
is they want different-sized rewards, and the Omen Lock already gives us two chest forms to
match.

**Chapter cadence (one tutorial/story beat):**
- Pro: frequent dopamine; paces card introduction tightly alongside the onboarding arc's
  "slow card drip"; aligns with the embedded post-boss chest and "each tutorial cuts a key."
- Con: frequent opens can dilute the ceremony; floods the early collection; ties reward
  pacing to story pacing, which is still in flux.

**Module cadence (a whole act / a mode like the Vault):**
- Pro: the chest feels like a capstone; the name "War Chest" keeps its weight; rarer, bigger
  ceremony.
- Con: long gaps between rewards; the open mechanic is taught rarely; weak early hook when
  the player most needs one.

**Recommendation: tier the reward, do not choose.** Mirror the Omen Lock's existing two
forms exactly:

- **Each chapter completion -> a Field Chest** (Tier A, small, Tin-Bronze reachable, 1 free
  cast). This is the frequent card-drip and the place the open mechanic is taught painlessly.
- **Each module / act completion -> a War Chest** (Tier B, Silver-Gold reachable, 2 free
  casts). This is the capstone the name deserves.
- **The campaign capstone -> the Grand War Chest / Vault** (Tier C, Epic-reachable).

If Bryan insists on a single unit, **pick module** so "War Chest" stays a meaningful
capstone, and demote the per-chapter reward to a smaller non-chest grant. But the tiered
model is strictly better and costs almost nothing extra, because both chest forms already
exist in the Omen Lock spec (embedded chest vs the Vault).

---

## 7. Where luck lives, and persistence

- **Fortune is per-profile and persistent.** It belongs in the ProfileStore / MetaProgress
  autoload, not GameState (GameState stays presentation-free and per-match, per the Profiles
  doc). At open time the ceremony reads and writes Fortune; GameState is not involved.
- **A fresh campaign slot starts at 0 Fortune.** Since a profile slot is a campaign save,
  restarting on a clean slot is a genuine fresh start, and a long-running slot accrues a
  Fortune bank that rewards investment. This reinforces the "profile slot = campaign save"
  direction already recorded.
- **Cap hoarding.** Cast caps per chest (section 4.3) stop a huge bank from trivializing a
  single open, so Fortune stays a steady tailwind rather than a win button. The bank itself
  may also want a soft cap; **tcg-designer to tune the Fortune economy** (earn rates, cap,
  cast cost).
- **Migration.** Fortune and unlocks are player collection state; the versioning, migration,
  and atomic-write rules in the Profiles doc apply to Fortune too. Add it to that schema from
  day one rather than retrofitting.

---

## 8. Composition with the Omen Lock tiers and the "cut a key" spine

Nothing in `OMEN_LOCK_SPEC.md` is discarded; it is slotted in as the Forge layer:

- **Tiers become the grader.** Tier A drives Field Chests, Tier B drives War Chests, Tier C
  drives the Vault. The tier weight in the Seal% formula (section 4.1) is why a harder tier
  is worth more at the same raw tumbler count.
- **"Cut a key" is preserved and strengthened.** Each guild tutorial still cuts a key (adds
  its tumbler to your ring) and now also hands you a Field Chest. The capstone still asks for
  the whole ring, and that ask is now the Grand War Chest.
- **The Almanac and Omen Wheel drivers (Lock spec section 8) still apply.** They are upstream
  ways to click tumblers, so they feed Seal% the same as raw play. "One reward mechanism,
  multiple drivers" holds; the War Chest is that one reward mechanism, now with a grade and
  an open.
- **The Seer still reveals hidden tumblers** in Tier C, so Seer play raises Seal% on Vault
  chests. Consistent with the Lock spec.

---

## 9. Failability and scoring

- **The open is unfailable.** Floor guaranteed, casts upward-only, no bust, no empty chest.
- **The forge is scored, not won/lost.** Seal% -> Grade -> stars, exactly the "scored not
  won/lost" stance of the Omen Lock. 5 stars = Gold, 1 star = Tin (still a reward).
- **Edge cases:**
  - **Zero tumblers clicked / board-state locked out** (no Farm for Harvest, empty recruit
    deck for Usurp, no augur reachable for Hunter/Famine): Seal 0%, Tin chest, 1 free cast.
    The reason must be logged (the Lock spec's legibility contract carries over: the player
    never sees a flat result with no printed cause).
  - **Already-complete collection:** every rolled card is a dupe, every slot converts to
    Fortune. Still worthwhile; still not empty.
  - **Zero banked Fortune and a poor player:** still gets the floor plus the one free cast.
    This is the thinnest legal outcome and it is still worthwhile. That is the no-fail line.
  - **Favored Omen tie** (two tumblers charged equally most): break toward the earlier one in
    the teaching order (Mystic first), or reveal both as favored and let either count as a
    Boon on that chest. Prefer the latter; it reads as generous. `tcg-designer` to confirm.

---

## 10. Feel and presentation (brief)

The open should be short and tactile, and it should reuse the Omen Lock's "satisfying click"
vocabulary. The chest lid carries the six auspice reels around the seal disc.

| Moment | Sight | Feel |
|---|---|---|
| Lid revealed | reels show the frozen Grade, floor contents glow dim on the lid | the chest "owes" you this |
| Favored Omen revealed | one reel ring lights vermilion | "the omen leans your way" |
| Cast spins | reels blur and settle on one auspice | the single luck beat |
| Boon | matched reel flares gold, a reward rung ticks up | firm CLACK + rising chime |
| Favor Returned | reels dim, a Fortune pip drops into the bank | soft, never a buzzer |
| Stop / claim | shackle springs, lid hinges, rewards rise | big CH-CLUNK |

There is deliberately **no losing sound.** The worst beat is a quiet Fortune pip, not a
buzzer. That is the emotional guarantee behind the mechanical floor.

Risk I am not qualified to size: the spin "feel" and audio are presentation work, and the
reward ceremony is a new UI surface (the Profiles doc already calls reward/unlock flow the
largest UI chunk). **Engineering should size the ceremony surface; I am flagging it, not
estimating it.**

---

## 11. Follow-ups for tcg-designer (do not finalize here)

- **Rarity ladder and names** (placeholders used: Common / Uncommon / Rare / Epic).
- **Exact slot counts and floor/ceiling contents per chest type and Grade.**
- **Pull odds** within a slot's rarity band, and how Grade shifts the per-slot floor.
- **The Fortune economy:** earn rates (overflow conversion, dupe conversion, any per-chapter
  grant), bank cap, cast cost, and the per-chest cast caps. Tune so Fortune is a tailwind,
  not a win button.
- **Which cards appear in which chest type / chapter**, honoring the onboarding arc's slow
  drip and the base-deck "Allowed?" grading in
  `deliverables/Connivances_Card_Catalog_for_Unlocks.xlsx`.
- **Deck-slot and legality rules** for turning unlocks into personalized decks (shared with
  the Profiles doc's legality checker).
- **Favored Omen tie-break ruling** (section 9).
- **Pity / bad-streak protection** across chests, if wanted on top of the per-chest floor.

---

## 12. Recommended v1 slice (build this first)

Mirror the Omen Lock's v1 so the two systems ship in step.

**Field Chest at the end of `tutorial_augury`, built on the Lock's own v1 (match-all, 3
tumblers Harvest 2 / Mystic 1 / Famine 1, embedded in the post-win `mz` host).** On top of
that, add only:

1. **Seal% -> Grade** from tumblers clicked (Tin / Iron / Bronze reachable with 3 Tier-A
   tumblers; Silver/Gold are out of range for a Field Chest, which is correct).
2. **Floor reveal:** show the guaranteed contents on the lid before any roll.
3. **One free Omen Cast,** upward-only, with the three outcomes in section 3.2, writing to a
   stub inventory record.
4. **No-fail check:** zero tumblers still forges Tin and still gives the one cast.

**Defer to later slices:** the Fortune bank and spend economy, multi-cast, War Chest and
Vault grades, Tier B/C grading, duplicate conversion, the dedicated ceremony surface, and
all `tcg-designer` rarity work.

Why: this validates the one genuinely new idea (grade-forged floor plus an upward-only
luck cast with no bust) on top of plumbing that already exists, with the least new rules,
before any of the heavier economy or capstone work is committed.
