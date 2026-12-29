# First remote multiplayer playtest (2026-12-20)

Bryan hosting over Tailscale with friends, v4 friends build (protocol 4).

## Connection notes (resolved)

- Host's Windows firewall allowed Godot only on the Public profile; Tailscale is a Private network. Fixed with
  an inbound rule for UDP 24680 on the Tailscale interface (needed an elevated window).
- Friends had joined the tailnet as users but their devices were not online in it. Fixed on their side.
- Neither problem showed up in the single-PC test. The friends README should cover both.

## QA log

| # | Report | Status | Notes |
|---|--------|--------|-------|
| 1 | Contractor "Repair 2" only repairs one disabled building | Cause confirmed: Dank Beast was unsealed (Festering Wounds). Working as designed; fix the missing explanation after the session | Engine is correct: headless test plays Contractor with two disabled buildings and repairs both, in single-player, in a match, and through a host to client view. Most likely a monster ability blocked the second repair: Festering Wounds (Dank Beast unsealed: one repair or heal per player per round) or Unseen Blade (Stalker: what it disabled can't be restored until the monsters act again). Real bug either way: clicking a disabled building that can't be repaired shows only the card, with no reason. Fix: show why (the block reason, or "no repair uses left"). UI only, no protocol change. |
| 2 | Noxious Beast ability text cut off on the monster card (reported as "Kraken") | Open, confirmed Noxious Beast | Its texts are the longest in the set ("Contagion" 107 chars, "Breath of Famine" 81). Check every monster's longest ability on the card, not just this one. Longest ability texts: Noxious Beast "Contagion", Gargantuan "Underfoot", Dragon "Wildfire". Fix is likely a smaller font or a taller text box on the monster card when an ability is shown. |
| 3 | Are monsters respecting "Walls must be attacked first"? | Answered, ruling may be needed | A monster's main strike obeys Walls: ground monsters must break every standing Wall first, alone or in a rush. Wall-passers by design: Stalker (flies), Minotaur with Through the Gates, Dragon with Take Wing on even rounds. Ability side-blows ignore Walls: Noxious Beast Contagion (next player's DEF 3 or less), Gargantuan Underfoot, Dragon Wildfire (weakest on every board). A disabled Wall no longer protects. Rival conniving also respects Walls. Open: should Contagion and Underfoot respect Walls? |
| 4 | Walls no longer say "must be attacked first", and other cards were hit while a Wall stood | Open, needs ruling | Text: commit f6c5162 (2026-12-17, keyword-first pass) removed "Must be attacked first (Wall Row)." from Walls (bg3) as a rule reminder, but no keyword replaced it, so the card now says nothing about it. Behaviour: only Walls (bg3, isTaunt) forces attacks onto itself. Portcullis (bg6) and Fortress (bg7) are subtype Wall but do NOT protect other cards. Exceptions that hit past a standing Walls: Stalker (flies), Minotaur Through the Gates, Dragon Take Wing (even rounds), and the ability side-blows (Contagion, Underfoot, Wildfire); a disabled Walls protects nothing. Fix: restore the line (or a keyword such as Guard), and rule whether Portcullis/Fortress should also protect. |

### Batch 2 (Bryan's pasted notes after the session)

Type: BUG = something broken; FEAT = new feature or change; RULE = needs a design ruling.

| # | Report | Type | What the code does today |
|---|--------|------|--------------------------|
| 5 | The log doesn't update on other players' turns | BUG | Rivals' plays and buys do reach the log through the network feed, but the log is kept only on each screen, built from local signals. Other kinds of events on a rival's turn (attacks, repairs, monster turn) likely never reach a friend's log. Needs a check of which events are missing. |
| 6 | Within a turn, players should be newest first (later player on top), like the turns are | FEAT | Turns are shown newest first; entries inside a turn run oldest first. Reverse the player blocks inside each turn. |
| 7 | The log is empty after a disconnect and rejoin | BUG | Confirmed cause: the log lives only on each screen, so a rejoin starts empty. Fix: the host keeps the log and sends it with the table. Pairs with #5. |
| 8 | Rename the Market to "The Bazaar" | FEAT | Text change across the table and tips. |
| 9 | Rivals' Influence isn't shown during their turn | FEAT | Confirmed: a rival's panel shows only VP, permanent count, and deck/discard/Legend counts. No Influence, Food or ATK. |
| 10 | Log when someone ends their turn | FEAT | |
| 11 | Log players joining and leaving | FEAT | |
| 12 | Contractor: the repair cue still shows a repair available, but it won't repair (Festering Wounds) | BUG | Confirmed: the hammer cue checks only "repair use held + a disabled building", not Festering Wounds or Unseen Blade. Fix the cue, and say why when a repair is blocked (#1). |
| 13 | Other players' Food and Influence don't change on screen as they play | FEAT | Same as #9. |
| 14 | Supplier wouldn't allow a draw with 3 Food available | BUG? | Code path looks right (Supplier in play this turn and Food at least 1, works through the network too). Possible: draw pile and discard both empty, or the button was missed. Needs a repro. |
| 15 | Other players' attack pool isn't shown during their turn | FEAT | Same as #9. |
| 16 | Golem Defender should read "All other Creatures", not "All your Creatures" | RULE/TEXT | Current text: "+2 Creature ATK. All your creatures: +2 DEF while Active." Check whether the code includes the Golem itself and whether "other" also means rivals' creatures. |
| 17 | Walls must be attacked first on the monsters' turn, before any other card, whoever's board it is | RULE | Ties to #3 and #4. To settle: do Contagion, Underfoot and Wildfire obey Walls; do fliers (Stalker) still pass; do Portcullis and Fortress also protect. |
| 18 | Drag-and-drop doesn't repair a rival's permanent (clicking it and choosing Aid: Repair works) | BUG | Confirmed: the drag targets only scan your own board for repair and heal. Add rivals' boards. |
| 19 | Unsealed monsters should be in the Portal Protector row; they aren't | RULE? | Needs clarifying: which row they should sit in, and what moves them today. |
| 20 | Can't drag-and-drop repair onto a rival's or ally's permanent | BUG | Same as #18. |
| 21 | Multiplayer Standing: the winner gets half their VP as Standing | FEAT | Needs: rounding, whether losers get anything, and whether it applies against AI rivals. |
| 22 | Starter-deck games: host button to turn off the monsters' extra abilities (on by default). Custom decks: always on | FEAT | |
| 23 | Possessions should live only in the Conjurations deck and be played across the board when they come out (a product of magic being tinkered with). Right now they appear seemingly at random | RULE/FEAT | Needs a design pass: what triggers one, and which board(s) it lands on. |
| 24 | Host option for the number of monsters: players + 1 (default), 4, 5 or 6 | FEAT | |

### Fix status (2026-12-21, Godot project folder, uncommitted)

Overnight fishing and network fixes merged in first (network is now protocol 5; the v4 friends zip can't join a v5 host).

| # | Status |
|---|--------|
| 1, 12 | FIXED. The repair hammer stays dark while Festering Wounds or Unseen Blade blocks the repair, and clicking a stuck card says why (or "No Repair uses this turn"). Same for Siegeman and Groundskeeper cues, and dragged Heal targets. |
| 2 | LIKELY FIXED. The card view already fits the full Contagion text at 1280x720 to 1920x1080 (checked by screenshot). The top-of-screen announcement ran under the Auspice thumbnails; it now shrinks to fit and wraps if needed. Confirm with Bryan which one he saw. |
| 4 (text) | FIXED. Walls says "Must be attacked first." again. Portcullis/Fortress question still open. |
| 5, 6, 7, 10, 11 | FIXED. The host keeps one shared log that travels with every view: every player's plays, buys, repairs, heals, kills and banishes, Auspice changes, the monsters' round, "X ended their turn", the turn order at the start, players leaving and rejoining, and the result. A rejoining friend gets the whole log. Inside a turn the player who went last is on top. |
| 9, 13, 15 | FIXED. The scoreboard shows the playing rival's Influence, Food and ATK, live as they play. |
| 18, 20 | FIXED. A dragged Repair or Heal lights up a rival's disabled card when their board is shown in the carousel. |
| 14 | Needs a repro. |
| 8, 16, 17, 19, 21-24 | Not started (features and rulings). |

Tests: full suite 140 of 140 (new: test_playtest_fixes_v137.gd). Three deliberate breaks all caught.
