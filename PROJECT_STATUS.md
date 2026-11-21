# Where everything stands — snapshot 2026-11-21

A single map of the repos, branches, QA, and docs so nothing gets lost. This is
a point-in-time snapshot; when it goes stale, trust the repos over this file.

## TL;DR

- **Two repos, two jobs.** `Connivances_Godot` is the game (the oracle).
  `Connivances_Visual_Studios` (this repo) is the design/QA/lore docs, the
  frozen HTML sim, and the websites.
- **The Godot game lives on the `onboarding` branch**, which is the live line of
  work and sits **37 commits ahead of `main`**. `main` is the safe checkpoint
  (tag `checkpoint-happy-2026-11-12`). Everything is pushed to GitHub.
- **Both websites are live:** connivances.com and bryan-langford.com.
- **Nothing is in a broken or conflicted state.** The branches are clean; the
  only housekeeping items are listed at the bottom.

---

## The two repositories

| | Connivances_Godot | Connivances_Visual_Studios (this repo) |
|---|---|---|
| GitHub | `bryanlangford-commits/connivances-godot` | `bryanlangford-commits/connivances-simulator` |
| What it is | The actual game client in Godot 4 | Design docs, QA docs, lore, the HTML sim, the websites |
| Role | **The oracle** (authoritative game) | The planning + publishing hub |
| Path | `C:\Work\claude code\Connivances_Godot\connivances` | `C:\Work\claude code\Connivances_Visual_Studios` |

> Other folders under `C:\Work\claude code\` (`Connivances Web`, `connivances-web`,
> `Unreal efforts`, `Claude+Code+Materials`) are older or experimental and are
> **not** the active repos. Ignore them unless you deliberately go back to one.

---

## Branch map

### Connivances_Godot (the game)
- **`onboarding` — the live branch. You work here.** Tip `3b6dbc1` (2026-11-20).
  37 commits ahead of `main`; `main` has nothing that `onboarding` lacks, so it
  fast-forward merges cleanly whenever you want to promote it.
- **`main` — the frozen "happy" checkpoint.** Tip `1b90899` (2026-11-09),
  tagged **`checkpoint-happy-2026-11-12`**. This is your known-good fallback.
- Both branches are fully pushed to `origin`. Nothing is stranded locally.
- Recent `onboarding` work past the checkpoint: Dojo rework, Sundering Stone
  enemy-phase narration, King's Note Legend cue, VP crown badge, buy-to-discard
  teaching, the UE5 handoff package, and a QA console for resetting tutorial cues.

**Mental model:** `main` = the last build you were happy to show; `onboarding` =
everything you've built since. When `onboarding` reaches a new "happy" state,
merge it to `main` and move the checkpoint tag.

### Connivances_Visual_Studios (this repo)
- **`main` — the only real branch.** All docs/sim/website work lives here.
- A leftover branch `claude/admiring-brahmagupta-801a91` exists but contains
  **zero commits that aren't already on `main`** — it's a no-op left by an agent
  run. Safe to delete whenever (I left it alone).
- `main` currently has **4 commits not yet pushed to GitHub** (tonight's website
  work). They're committed and safe locally; push when you're ready (see bottom).

---

## The oracle model (which build is the truth)

Since **2026-11-05**, the **Godot build is the oracle.** The HTML simulator is a
**frozen proof-of-concept** — still playable, good for quick what-ifs, but not
where new design goes. New modes and rules are built and tested in Godot; its
headless tests are the fast feedback loop.

The sim is now also **published** at **connivances.com/play/** (staged tonight,
goes live on your next deploy) so the public "Play the prototype" button works.
That published copy is a snapshot of `simulator/index.html` + `cards.js`; refresh
it from the simulator folder when the POC changes (see `website/UPDATE_MY_SITE.md`).

---

## QA — where the real tests are

- **Authoritative QA = the Godot test suite:** `Connivances_Godot/connivances/tests/`
  (~80 GUT tests, e.g. `test_auspice_effects_v14.gd`, `test_reseal_v27.gd`,
  `test_buy_to_discard_v79.gd`). Running these headless is the fast QA loop and
  the real regression guard. The version suffixes (`_v79`) track the growing suite.
- **The QA docs in this repo (`docs/qa/`)** — `TEST_PLAN.md`, `QA_FOUR_HORSEMEN.md`,
  `V10_LOCKDOWN_FIXES.md` — are **from the sim era (Sep 2026)**. They're useful
  history and still-valid rules intent, but they are **not** a current pass over
  the Godot build. Treat them as design/QA reference, not today's test status.
- **Takeaway:** for "does it work right now," run the Godot tests. For "what did
  we decide a rule should do," read the QA/design docs here.

---

## Doc freshness (what's current vs a snapshot)

- **`Connivances_Godot/docs/ROADMAP.md`** — the live thread-tracker. Most current
  view of what's done (engine complete + tested) and what remains (board/table
  UX, the shell + 7 modes, save/load, permanence, audio, web export, PvP). **Read
  this first on the game side.**
- **`Connivances_Godot/IMPLEMENTATION_STATUS.md`** (dated 2026-11-08) — a card-by-card
  "which abilities are wired" list. Mostly accurate, but it **predates the Dojo
  rework**: it lists `bg8` Dojo as not-implemented, whereas `onboarding` has since
  built it (3 Influence → +1 ATK to each Warrior played). Worth a refresh pass;
  otherwise reliable.
- **`deliverables/godot_handoff_pack/`** (this repo) — the CLAUDE.md "START HERE"
  pack. It's a **2026-10-02 snapshot** made to seed the Godot port. Good for
  canonical rules and faction intent, but it predates the oracle flip and the
  last six weeks of Godot work, so the Godot repo wins on anything current.
- **`docs/design/` (this repo)** — the design corpus (GDD, faction identities,
  mode specs, tutorial specs, creeping-doom briefs, narrative/lore). This is the
  design source of truth; it's where specs are written before Godot builds them.

---

## The "big change" thread: Godot → UE5

There's a live migration option already specced:
- `Connivances_Godot/docs/UE5_MIGRATION_SPEC.md` — a complete, engine-agnostic
  spec of the game logic derived from the Godot build, written to hand to an
  implementation agent to rebuild in **Unreal Engine 5.8.4** (C++ + Blueprints).
- `Connivances_Godot/UE_HANDOFF/` — the evidence-backed handoff package built
  from that spec. (There's also a stray `UE_HANDOFF.zip` sitting untracked in the
  working tree.)

This is the most likely candidate for "big changes coming." Nothing commits you
to it; the spec and handoff exist so the option is ready when you decide. Sleep
on it, as you said.

---

## Websites (both live)

- **connivances.com** — the game landing page. Dist `E2AZVCUXHXEUSZ`. Tonight:
  full-screen "peekaboo" hero + the playable prototype staged at `/play/`.
- **bryan-langford.com** — your portfolio. Dist `EUE5P893NAF3H`. Deployed today.
- Deploy details in `website/DEPLOY.md`; the plain-language update loop is in
  `website/UPDATE_MY_SITE.md`.

---

## Loose ends / housekeeping (nothing urgent)

1. **Deploy the `/play/` prototype + peekaboo href fix** to connivances.com — one
   sync + invalidation, waiting for you (I don't run AWS while you're out). The
   exact commands are in `website/UPDATE_MY_SITE.md` and in my last message.
2. **Push this repo's 4 commits** to GitHub when ready: `git push origin main`.
3. **Stray branch** `claude/admiring-brahmagupta-801a91` (this repo) is a no-op;
   delete with `git branch -D claude/admiring-brahmagupta-801a91` if you like.
4. **Godot working tree** has an uncommitted edit (`tests/test_buy_to_discard_v79.gd`)
   and an untracked `UE_HANDOFF.zip`. Left untouched — they're yours to resolve.
5. **`docs/design/WAR_CHESTS_SPEC.md`** (this repo) is a new, uncommitted design
   doc. Commit it when it's ready.
6. **Refresh `IMPLEMENTATION_STATUS.md`** for the Dojo (and sweep for any other
   post-Nov-8 builds) next time you're in that file.
