# Does the Network Test lose a frame at an exact frame edge too? (NPUB90979, 24 Dec 2026)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

Desk study: code, animation data and logs already on disk. Nothing was run in the game for this note. It is the demo's
half of two retail notes: [how Agility becomes i-frames](../mechanics/agility-iframes.md) and
[what else loses a frame at an exact frame edge](../mechanics/frame-edge-rounding-survey.md).

## Short answer

**Yes, but it's smaller, and on the roll and normal backstep nobody could have seen it.**

- **The same edge rule is there.** A timed window switches off on the update that *reaches* its end, not the one after. So a
  window with an exactly whole length loses its last update, in the Network Test as in retail.
- **The rounding is finer.** Retail rounds animation time to 30 fps frames and always looks at least one whole frame ahead.
  The Network Test rounds to 1/60 s and doesn't look ahead. At 30 fps the two usually give the same count. At 60 fps
  the Network Test loses one update where retail's roll and backstep lose two or more.
- **No Agility level puts the roll, normal backstep or landing roll on an exact edge.** The best level (99) uses 40 % of the window,
  and none of the 99 levels gives a whole number of frames. In retail, 120 AGL uses all of it, which lands exactly on
  the edge. That is why the lost frame shows up there.
- **Parries aren't trimmed in the Network Test.** All 437 weapon rows keep the whole parry window, so retail's largest rounding
  effect (weapons that keep only part of it) has nothing to act on.

This looks like a side effect of how the game steps through an animation. Nothing we read says whether anyone meant it.

**What is confirmed in retail:** at 120 AGL, 60 fps, PC Scholar, the roll's 31 game frames and the backstep's 20 are confirmed both live and in
code. The 30 fps counts (roll 16 of 17) and the landing roll (23 game frames) follow from the rule and haven't been
measured. **Further testing is planned**, so please read all of this as the best current reading, not the last word.

Labels: **code** = read in the exe. **data** = counted in the files. **live** = seen in a running game. **rule** = worked
out by running the code's rule in a simulation. **inferred** = our reading, not checked. "Update" = one pass of the game loop.

## Network Test against retail

| | Network Test | Retail | Basis |
|---|---|---|---|
| Animation time is rounded to | 1/60 s | 30 fps frames | code, both |
| Smallest step looked at | none: two equal times touch windows but send no start or end signal | always one whole frame | code, both |
| Window is touched when | start < step end, and end > step start | same | code, both |
| End signal when | window end <= step end | same, and only if the frame moved on | code, both |
| Agility i-frames stay on while | progress at step end < ratio (strictly) | same | code, both |
| Stat that sets the ratio | Agility, through Evasion | ADP and ATN, through Agility (AGL) | code + the game's text |
| Highest ratio | 0.400 at Agility 99 | 1.0 at 120 AGL | data |
| Roll, best level, 30 / 60 fps | 8 / 17 updates | 16 / 31 | NT: rule. Retail: 60 fps live, 30 fps rule |
| Backstep, best level | 4 / 8 | 10 / 20 | same |
| Landing roll, best level | 5 / 10 | 12 / 23 | rule, both |
| Same roll if the ratio were 1.0 | 16 / 33 | 16 / 31 | NT: rule |
| Parry opens when | 1 - share <= progress at step start | same | code, both |
| Parry shares below 1.0 | none: all 437 `WeaponParam` rows are 1.0 | most (287 of 317 pairs in our parry table) | data |
| Part damage rate (111000) | written once, cleared at the end signal, so it can lose an update | written every update, no loss | code, both |
| Hyper armour (111900) | no handler and no event found | set every update, no loss | code and data searches, see Limits |
| Update rate | up to 60 a second, slower steps allowed down to 20 | same limits in PS3 v1.00 | code |
| A contact that has just ended | "still touching" is not sent | "still touching" is sent once more | code, both. See "Other factors" |

## 1. The frame step

A character's animation controller (`00627d60`) works out the clip time and hands it to `0088f9e8`. That function rounds the
old and new times, then passes them to `00890110` (one track) and `009b2458` (does this window overlap?). Rounding:

```
t * 60.0 + 0.5  ->  cut to a whole number  ->  * 0.0166666675      (constants read at 0x1a27e28)
```

The tests in `009b2458` (f1 = step start, f2 = step end, f0 = window start, f13 = window end):

```
009b24e0  fcmpu cr7,f2,f0      009b24e8  ble  skip     touched only if window start < step end
009b24ec  fcmpu cr7,f13,f1     009b24f0  bgt  take     ... and window end > step start
009b25bc  fcmpu cr7,f13,f2     cror eq = lt or eq      end signal if window end <= step end
```

So the answer to "does the end signal come when the step reaches the end exactly?" is yes, as in retail. The overlap
function is the same as PS3 v1.00's (`00bbb0a8`) apart from one address offset. The rounding above it is what differs: retail
(`1404e4e20` on PC, `00a9f918` on PS3) works in clip frames and covers `max(1, new - old)` of them.

What that does to an on/off window of N animation frames that opens on time (rule):

| | Network Test | Retail |
|---|---|---|
| 30 fps, updates landing on whole frames | N - 1 | N - 1 |
| 30 fps, updates landing half a frame off | N | N - 1 |
| 60 fps | 2N - 1 | 2N - 1 |
| 60 fps, Agility i-frames at ratio 1.0 | 2N - 1 | 2N - 2 |

The half-a-frame row needs a clip that starts part-way between frames. The code allows that, but we haven't seen how often it happens.

**Windows stored a hair early** exist here too. In the 35 `c*_pl.tae` files (5,815 clips, all 30 fps), every one of the 6,654 events
starts and ends on a 30 fps frame. 2,140 of them start a hair early and so open one update sooner. No end is stored late.

## 2. I-frames: Agility and Evasion

**Both names are right.** They are two steps of one chain:

| Source | What it says |
|---|---|
| Attribute you level: `iconHelp.fmg` 909013 | "Agility. Attribute governing swiftness of movement. Boosts speed of evasion, blocking, and other actions." (敏捷) |
| Stat it raises: `iconHelp.fmg` 909037 | "Evasion. The ability to adroitly evade attacks. Improves with agility." (回避力) |
| Label in the network upload (session 22) | `avert_invincible_time` |
| Code | Agility picks the row; its value (`PhysicalStatsPerLevelStatValuesParam` +0x64, landing +0x6c) is the ratio |

That the Evasion stat *is* column +0x64 is our match between the text, the upload label and the code. No label ties them directly.
Armour whose requirements you don't meet cuts the ratio by 20 to 50 %. The counts below assume you meet them.

The handler (`005bdba0`, event 110300) has retail's test. If progress is at or past the ratio, the i-frames go off:

```
005bdf88  lbz r0,0x1d(r31)     005bdf90  bne  off            end signal -> off
005bdf94  fcmpu cr7,f11,f10    cror eq = gt or eq            progress (f11) >= ratio (f10, S+0x90) -> off
```

**Counts (rule).** 30 fps with updates on whole frames, then 60 fps in brackets:

| Roll (120020) | Backstep (110011) | Landing roll (140020) |
|---|---|---|
| Agility 1: 5 (10) | 1: 1 (3) | 1: 1 (3) |
| 14: 5 (11) | 16: 2 (4) | 2: 2 (4) |
| 31: 6 (12) | 37: 2 (5) | 21: 2 (5) |
| 48: 6 (13) | 58: 3 (6) | 39: 3 (6) |
| 65: 7 (14) | 80: 3 (7) | 57: 3 (7) |
| 81: 7 (15) | 91: 4 (8) | 75: 4 (8) |
| 89: 8 (16) | | 87: 4 (9) |
| 98: 8 (17) | | 96: 5 (10) |

The 30 fps breakpoints match the duration sum we already had (roll 5, 6, 7, 8 from Agility 1, 31, 65, 89).

**Does any level land exactly on an edge?** Checked for all 99 levels, on both the 30 and 60 fps grids:

- **Roll, normal backstep, landing roll: no.** The closest are the landing roll at Agility 2 (2.002 frames) and the backstep at
  58 (3.003). Both are just past the edge, so they keep the frame.
- **Clip 110051: yes.** Its window is 10 frames, and Agility 24, 71 and 99 give 2, 3 and 4 frames exactly, so the last one is lost.
  At 60 fps Agility 1 lands on an edge as well (1.5 frames, which is 3 updates).
  In retail this clip is the backstep over 70 % load. Which input plays it in the Network Test hasn't been worked out.
- Ratios cut by unmet armour requirements weren't scanned. Some of those could land on an edge.

## 3. Parries

`003ae610` handles event 1220 the way retail does. A player's parry opens when `1 - WeaponParam +0x74` is at or below the
progress at the *start* of the step, and closes at the end signal. Enemies get a plain on/off window.

The row comes from `005f1aac`. We take it to be the `WeaponParam` row because retail's twin uses that param at the same offset;
we didn't trace the pointer back to the file (inferred).

Since every Network Test row holds 1.0, each parry opens at first touch and runs the whole window (rule):

| Window (30 fps frames) | Length | Network Test, 30 / 60 fps |
|---|---:|---|
| 5-10 (two clips) | 5 | 4 / 9 |
| 14-20 and 6-12 | 6 | 6 / 12 (stored early) |
| 10-16 | 6 | 5 / 11 |
| 6-15 | 9 | 9 / 18 (stored early) |
| 0-12 | 12 | 11 / 23 |

If a share below 1.0 were put in, the opening would be rounded to 1/60 s here, against a whole 30 fps frame in retail (code).

## 4. Every other window in the survey

n / early = events in the player file, then in the other 34 files.

| Element (event) | Network Test handler | Player | Others | Against retail |
|---|---|---|---|---|
| Fixed i-frames (110100) | on/off | 68 / 19 | 80 / 0 | same kind |
| Damage state by number (110000) | on/off | 0 | 261 / 95 | same kind |
| Super armour (110500 / 110600) | on/off | 54 / 20 | 37 / 28 (110600) | same kind |
| Weapon hitboxes (2200 / 2202) | made at first touch, removed at the end signal | 435 / 248 | 518 / 323 | same kind |
| Bullets (2300) | fired at first touch | 328 / 129 | 58 / 48 | same kind |
| Stamina regen block (101100) | on/off | 515 / 0 | not found | same kind |
| Parry (1220) | parry for players, on/off for others | 7 / 3 | 12 / 12 | same kind |
| Part damage rate (111000) | on/off | 4 / 0 | 40 / 40 | **different**: retail writes it every update |
| Hyper armour (111900) | not found | not found | not found | not present, as far as our searches show |
| Group 280000 (only 280100 found), ragdoll parts (270000), lock-on (2600) | on/off | 2 / 0 (280100 only) | 1,614 / 741, 32 / 6, 111 / 0 | same kind |
| Cancel gates and counter window | animation network, not TimeAct | - | - | same test, see below |
| Stamina pause (`005cf060`, read 26 Dec 2026) | three timers, each lowered by the frame's game time and stopped at zero; the first lowers the regen block counter +0x350 when it ends | - | - | same kind (PC `1403337e0`) |
| Falls (`0062f398`, partly read) | a timer raised by the frame's game time and compared with a limit | - | - | same kind |
| Buffs (`00482d28`, `0047f0b8`, read 26 Dec 2026) | time left goes down by game time, ends at 0 or less | - | - | same kind (PC `140220670`); see below |
| Guard up (`006255a8`, read 26 Dec 2026) | on/off, by animation network event 0x208; no timer | - | - | **different**: PC waits for a delay first, see below |
| Grab timer (`003a1438`, read 26 Dec 2026) | starts at 10.0 and goes down by game time; the grab ends at 0 or less | - | - | same clock, different limit, see below |

**Buffs** are counted down by the character's own time (code). `005a3c34` multiplies the time it is given by the number at +0x214,
and by the speed at +0xE8 while +0xEC is above 0. That goes to every list of running effects through `00393b10`, `0047bdac` and
`00482d28`. The bonus list that ring and buff amounts are read from takes it off the time left and ends the effect at 0 or less
(`0048d890`, `0047f0b8`). There is no rounding to frames in that code. Only bonus kinds 3, 5, 7, 8, 11, 12, 21 and 22 are timed in that
list. Not checked: who calls `005a3c34` (it's reached through a function table), which spell or item uses which kind, and
whether retail scales its buff time by the character's speed in the same way.

**Guard up** has no delay in the Network Test's code (code). Animation network event 0x208 adds 1 to S+0x344 when it starts and takes
it off when it ends. The hit check (`00378368`) asks the action controller's slot +0xCC, which reads that counter directly:
`0059dfc8` for characters in general, and `0063eb48` for the player, which also wants S+0x14 above 0. On PC the same event raises action state
+0x78, and `14030eb60` then adds up game time until it reaches the character param's float at +0x13C before it raises or lowers the
guard flag +0x54C. That float is 0 for the player (the one ChrParam row), so the player's guard has no delay on PC either. It's 0.5 s on 961
of the 976 EnemyParam rows, 0.2 on 10, 0.25 on 4 and 0 on one (PC Scholar regulation). Not checked: how the animation network samples event
0x208, or whether the Network Test's EnemyParam has such a column that nothing reads.

**Grabs** are kept in a list, as on PC (code). `003a0070` makes a record with 10.0 at +0xC. The update (`003a1438`) takes the frame's time off it and ends
the grab for both characters when it's 0 or less, whatever stage the grab is at. The time is the value the character update gets. PC counts up
instead, and its limit for a running grab is 30.0 s (`14015b340`). Not checked: whether anything else rewrites +0xC while a grab runs.

*Why these were missed at first:* Ghidra marks the small getter `005a1900` as never returning, so the C it shows for any function that calls
it stops there. The guard event handler `006255a8` wasn't disassembled at all. Read the raw code (`ppcdis.py`) past such a call.

**Cancel gates and counter windows** are sampled by the same kind of code in both builds (`0012aa34` and `00129ec8`; PC
`140601ce0`). A window counts if either end of the update lies within half its length of its centre. No rounding to frames is in
that code. We didn't check that the Network Test's clips carry a counter window event (code only).

## 5. Other factors: what could offset the loss, or add to it

**Order inside one update (code).** The Network Test's in-game step (`00406a50`) runs characters part 1, physics, characters part 2,
then the hit manager (`00691b60`). That is retail's order on PC. On PC, hits are judged with the current update's i-frame
counter (12 of 12 hits near an edge in the 6 Nov logs). We expect the same here from the order, but didn't trace the
Network Test's hits to the counter (inferred).

**Why a touch on the last protected frame can land on the next one, on PC Scholar.**

- Each hitbox keeps a list of what it is touching. The hit manager reads it once per update (`140bdd280`).
- The function reports each entry as "still touching" *first*, and only then checks whether the contact has ended.
- So a contact that ends is reported for one more update. By then the i-frames may be off, and it is judged with that update's
  counter. This only happens if the hitbox still exists.
- **Read in code:** the order, and that ordinary hitboxes have the "still touching" reports switched on (`1403b09d0` passes 1
  into the byte at +0xC8).
- **Fits the logs:** both late hits (0.55 m and 1.43 m clear when they landed), and five near-misses where the touch ended
  earlier or the hitbox was gone.
- **Live, 27 Dec 2026 (L109 run A1, PC Scholar, one attack):** with the i-frames ending right after the last touch, 10 of 10 hit; one game frame later, 0 of 10. The blade was at least
  48 cm clear and its contact entry already gone, which fits this code and rules out Havok still holding the contact. The Old Knight with the ultra greatsword gave the same (run K1: 10 of 10, 0 of 10).
- **The cause, shown live 28 Dec 2026 (L109 part E, PC Scholar, the Old Knight's move 13):** with the list changed so that no late report can be sent, 0 of 11 hit; unchanged, 25 of 25. Written up in [Late hits](../mechanics/late-hits-pc.md).
- **Inferred:** that this is also the cause of the two old hits.

This costs the defender. It doesn't give the lost frame back.

**The Network Test differs here.** Its version (`00aad420`) also checks that the contact is still live before saying "still
touching" (`00aad5a8`-`00aad5b4`). PS3 v1.00 (`00cbe910`) has no such check at that place, and nor does PC Scholar. So retail
may be slightly less forgiving on this point. One caution: all three also send a "stopped touching" report in the
same update. On PC that report alone is enough to hit: its hit manager drops the report's type before it builds a hit (code, 28 Dec 2026). The Network
Test's hit manager (`00691b60`) doesn't decompile past its first part, so we can't tell. Late hits may still be possible there.

**Overlapping windows (code).** The roll's fixed window (110100, to 0.133 s) and its Agility window (110300, from 0.1 s) raise the
same counter. The overlap leaves no gap and sets a floor of four frames at 30 fps. It doesn't cover the end of the Agility window, so it can't
restore the lost update.

**Fallback timers.** None in the 110300 handler. If a clip is cut short, the group's clean-up (`005bd218`) drops the counters it held.

**Update rate (code).** The timer (`00961650`) averages three frames and holds the step between 1/60 and 0.05 s. So the game isn't fixed at
30. Below 20 updates a second it slows down. RPCS3 has shown it at 60 (sessions 19 and 20). We have no
measurement of the rate on a real PS3.

**Early starts** give an update back at the front of about a third of windows, in both builds.

## 6. What the logs on disk show

Two roll recordings from session 18 hold the i-frame counter, one row per game update, at about 20 updates a second (interpreter boot):

| Log | Ratio | Updates with i-frames | Steady step that fits |
|---|---:|---:|---|
| `roll_r1` | 0.1297 | 2 | Network Test rule 0.053-0.060 s, retail rule 0.050-0.060 s |
| `roll_r2` | 0.7769 | 9 | Network Test rule 0.046-0.0555 s, retail rule 0.045-0.0545 s |

The scan stopped at 0.060 s, though the game holds its step to 0.05 s or less. `roll_r1` fits
shorter steps, from 0.0425 s, only if its first step was a longer one. **The logs fit the rule loosely and can't tell the two builds apart.** The step length and
clip time weren't recorded. We found no parry recording, though we didn't open every file.

## Limits

- **No Network Test count here is live.** They come from the code's rule, clip speed 1.0 and a steady update rate.
- "Not found" for hyper armour rests on a search of the exe for the number 111900 and of the 35 `timeact\chr\c*_pl.tae` files.
- The simulation matches three windows worked out by hand, and its retail mode matches five live PC roll counts.
- A second TimeAct class in the exe (vtable `0x19bd3c0`) doesn't round at all. The character controller uses the one described here.
- Whether the Network Test's clips play at exactly 1.0 speed isn't checked.

Tool: `tools\timeact_step_sim_nt.py` (`check`, `levels`, `whole`, `parry`, `logs`).

## Still needs a live test

Planned since 24 Dec 2026: 1-4 are test L110, 5 is L109 and 6 is L111.

1. **Network Test roll and backstep with the ratio held at 1.0**, at a steady 60 updates a second, logging the i-frame counter, clip
   time and step. The rule says 33 and 21; retail's step would give 31 and 20. This settles the main difference.
2. **The same at a steady 30.** 16 or 17 for the roll, depending on where the updates fall. The clip time shows which.
3. **Agility 13, 14, 97 and 98 at 60**, unforced: 10, 11, 16 and 17.
4. **A Network Test parry with +0x74 set to 0.5**, to check the trimmed opening.
5. **The late touch**, on both builds: hold i-frames on, release them on the update after a contact ends, and see if the hit lands.
6. **PC Scholar at a true 30 fps**, for the 16-of-17 count. L69 (parries) and L108 (i-frames on video) are already planned.
