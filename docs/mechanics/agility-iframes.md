# Retail roll i-frames: how derived Agility becomes invincibility (2026-10-16)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

**Updated 24 Dec 2026: at 120 AGL the game gives one i-frame fewer than the community table.** A roll gets 16 frames at 30 fps,
not 17, and 31 game frames at 60 fps. Section 4b explains why, 4c lists the breakpoints, and 4d says what is proven, what
isn't, and what could still change the picture. The numbers in sections 1-3 follow the community table's way of counting.

Question (from the Network Test's i-frame work, `..\..\DS2 Network Test\Ghidra Project\export\win\s18\findings.md`
sections 2-3b): the demo's roll i-frames are `3 + 14 x ratio` frames with the ratio taken from
PhysicalStatsPerLevelStatValuesParam column +0x64. Retail's community table (6 -> 17 frames over AGL 85-120) fits the
same window with a ratio of 3/14 -> 1.0. Where does retail's ratio come from? Static work only (Ghidra DS2V headless,
the shared `tools`, params); the live evidence is the community's measured table.

**Answer.** Retail kept the demo's mechanism (same TAE windows, same 110300 handler, same "value x (1 - penalty)"
builder) and changed the three things below. It also steps through the window differently: the demo rounds time to 1/60 s, retail to
whole 30 fps frames ([the Network Test and exact frame edges](../network-test/frame-edge-rounding-nt.md), 24 Dec 2026).

1. **The row.** [Agility is no longer an attribute](agility-timeline.md). The derived-stat builder picks the PhysicalStats row
   `level = (3 x ADP + ATN) / 4` (integer, rounded down; any result outside 1-99 uses row 1) from the *effective*
   attributes (base + equipment bonus, each clamped to 1-99). This is exactly the wiki's "investment".
2. **The columns.** The demo's three Agility percentages (+0x64 / +0x68 / +0x6c) moved to +0x68 / +0x6c / +0x70
   (one resistance column was inserted before them) and were retuned to 20 -> 100 / 25 -> 100 / 25 -> 100. The demo used
   the first for both rolls and backsteps and never read the second; retail gives each evasion its own column:
   **backstep = +0x68, roll = +0x6c, landing roll = +0x70.**
3. **The penalty.** [PlayerLackOfStatsParam row 18](armour-requirement-penalties.md) grew from (20, 50) to (30, 50, 0, 50): the armour-requirement term is
   now 30-50 % (demo 20-50 %), and a new **insufficient-stamina** term takes off up to 50 % more.

```
retail, 30 fps:
  level = floor((3 x ADP_eff + ATN_eff) / 4)                      ADP_eff = clamp(ADP + bonus, 1, 99), same for ATN
  base  = PhysicalStatsPerLevelStatValuesParam[level].col / 100   col: backstep +0x68, roll +0x6c, landing roll +0x70
  A     = lack  > 0 ? 30 + 20 x lack  : 0                         lack = armour stat-requirement shortfall, 0..1
  B     = short > 0 ?  0 + 50 x short : 0                         short = 1 if stamina <= 0,
                                                                          (cost - stamina) / cost if stamina < cost, else 0
  ratio = base x (1 - clamp((A + B) / 100, 0, 1))
  roll i-frames     = max(4, 3 + floor(14 x ratio))   (animation 120020/120030: 110100 to 0.133 s + 110300 0.1-0.567 s)
  backstep i-frames = floor(11 x ratio), from frame 5  (110011/110031: 110300 0.133-0.5 s)
  landing i-frames  = floor(13 x ratio), from frame 1  (140020: 110300 0-0.433 s; no stamina cost, so no B term)
  menu AGL          = MenuStatsParam[level] +0x32 (u16)
```

With armour requirements met and enough stamina this reproduces the community spreadsheet (linked from the wiki)
**for all 99 investment rows and all four columns it gives: menu AGL, roll, backstep and landing roll, 396 values, 0
mismatches** (`tools\agility_iframes.py check`). The near-integer rows (14 x ratio = 9.002 at row 19, 11.004 at 33,
11.998 at 52, 12.99 at 71) all land on the side the floor predicts. Other columns don't fit: the roll with +0x68 gives 20
mismatches, the backstep with +0x6c gives 13.

## 1. Curves: demo vs retail (armour requirements met, enough stamina)

Demo (NPUB90979): level = the Agility attribute. Roll and backstep ratio = +0x64 / 100, landing = +0x6c / 100 (the
two columns are equal).

| demo Agility | ratio | roll frames | backstep | landing roll |
|---:|---:|---:|---:|---:|
| 1 | 0.150 | 5 (0.167 s) | 1 | 1 |
| 8 | 0.167 | 5 | 1 | 2 |
| 16 | 0.183 | 5 | 2 | 2 |
| 31 | 0.215 | 6 | 2 | 2 |
| 39 | 0.232 | 6 | 2 | 3 |
| 58 | 0.273 | 6 | 3 | 3 |
| 65 | 0.287 | 7 | 3 | 3 |
| 75 | 0.309 | 7 | 3 | 4 |
| 89 | 0.358 | 8 | 3 | 4 |
| 91 | 0.366 | 8 | 4 | 4 |
| 96 | 0.387 | 8 | 4 | 5 |
| 99 | 0.400 | 8 (0.267 s) | 4 | 5 |

Retail v1.00 (BLUS41045): level = floor((3 ADP + ATN) / 4) = the wiki's investment. Rows where the roll gains a frame:

| row (investment) | menu AGL | backstep ratio (+0x68) | roll ratio (+0x6c) | roll frames | backstep | landing roll |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 85 | 0.200 | 0.250 | 6 (0.2 s) | 2 | 3 |
| 2 | 85 | 0.248 | 0.295 | 7 | 2 | 3 |
| 5 | 85 | 0.320 | 0.362 | 8 | 3 | 4 |
| 8 | 88 | 0.392 | 0.430 | 9 | 4 | 5 |
| 12 | 92 | 0.480 | 0.512 | 10 | 5 | 6 |
| 16 | 96 | 0.560 | 0.587 | 11 | 6 | 7 |
| 19 | 99 | 0.620 | 0.643 | 12 (0.4 s) | 6 | 8 |
| 25 | 105 | 0.700 | 0.718 | 13 | 7 | 9 |
| 33 | 110 | 0.772 | 0.786 | 14 | 8 | 10 |
| 53 | 113 | 0.852 | 0.861 | 15 | 9 | 11 |
| 72 | 116 | 0.928 | 0.932 | 16 | 10 | 12 |
| 99 | 120 | 1.000 | 1.000 | 17 (0.567 s); 16 in the game, see 4b | 11; 10 in the game | 13; 12 in the game |

`tools\agility_iframes.py steps` prints every row where any count changes (`table` prints all 99). In short: rolls go
from 5-8 frames (demo) to 6-17 (retail), backsteps from 1-4 to 2-11, landing rolls from 1-5 to 3-13. Retail's weakest
roll (row 1, 0.25) is weaker than the demo's best (0.40) as a ratio, but retail reaches the full 0.567 s window at
row 99.

Penalty examples (retail): one armour piece 1 point short of a requirement of 13 (lack 1/13, as on the eighteenth
session's demo character) gives A = 31.5 %, so ratio x 0.685 (demo: x 0.777). Rolling with stamina at half the roll's
cost gives B = 25 %, so at row 99 the roll drops from 17 to 13 frames. If A + B reaches 100 % the ratio is 0: the roll
keeps only its fixed 110100 part (4 frames, 0.133 s) and a backstep has none.

## 2. Code path, demo and retail side by side

`p` below = `[chr+0x368]+4` (demo) / `[chr+0x378]+4` (retail, `FUN_005b261c` returns its argument + 4). The
eighteenth session's "pparam+0x98" is the demo's p+0x94 (index 0); the retail values are at pparam +0xac / +0xb0 /
+0xb4 for indices 0 / 1 / 2 (useful for [a later live cheat-table entry](../tools/cheat-table-port.md#2-per-entry)).

| step | demo NPUB90979 | retail BLUS41045 v1.00 |
|---|---|---|
| TAE event dispatcher | `FUN_005bdba0`, 110300 case, raise at 0x5bdfd8 | `FUN_007aeec8` (OPD 0x1cd4560), 110300 compare at 0x7af18c (`xoris r0,r9,0xfffe; cmpwi cr7,r0,-0x5124`), raise at 0x7af244 |
| state object S | `[chr+0x84]` | `[chr+0x94]` |
| ratio | S+0x90 | S+0xa4 |
| i-frame counters raised | S+0x3dc, S+0x3ec | S+0x5a0, S+0x5b4 |
| handler test | progress (t - max(start, 0)) / (end - max(start, 0)) < ratio | identical |
| roll start (flags 7 / 6 / 8) | `FUN_005c13a0`, store 0x5c14fc (live-verified in session 18), vslot +0x6c -> index 0 | `FUN_00864d30` (store 0x864e8c) and `FUN_007b2864` (0x7b2990), vslot +0x6c -> **index 1**, stamina cost from `FUN_0083a738` |
| backstep start (flags 10 / 11) | `FUN_005c15c8`, store 0x5c1678, vslot +0x6c -> index 0 | `FUN_00864fa0` (0x8650a8) and `FUN_007b2748` (0x7b2808), vslot +0x70 -> **index 0**, cost from `FUN_0083a898` |
| landing roll (by elimination and the fit) | `FUN_005cab14`, store 0x5caba0, vslot +0x98 -> index 2 | `FUN_007beb84`, store 0x7bec18, vslot +0x9c -> index 2, cost 0 |
| evasion-stat object | `[chr+0x2f4]`, vtable 0x19b3b50 | `[chr+0x2e4]`, vtable 0x1c2abe0 (one slot inserted before +0x6c) |
| index thunks | +0x68 -> 1 (0x6412ac, no callers found), +0x6c -> 0 (0x6412f0), +0x98 -> 2 (0x641378) | +0x6c -> 1 (0x849178), +0x70 -> 0 (0x8491bc), +0x9c -> 2 (0x849244, passes 0.0 as the cost) |
| ratio builder | vslot +0x108 `FUN_006421c8`: value(i) x vslot +0x38(lack, row 0x12) | vslot +0x124 `FUN_00849990`: value(i) x (1 - penalty), via vslot +0x3c (0x7a301c = 1 - vslot +0x34) |
| penalty | (20 + 30 x lack) / 100 if lack > 0 (PlayerLackOfStatsParam row 18 = 20, 50) | vslot +0x34 `FUN_0084ab7c`: {row 0x12, lack (`FUN_007a4b28` mode 2, equipment +0x214), short (`FUN_007a3420` -> `FUN_0083a428`, stamina at chr+0x140)}; row 18 = 30, 50, 0, 50; x 0.01, clamped 0..1 |
| value getter | `FUN_0065738c`: p + 0x94 + 4i | `FUN_00860408`: p + 0xa8 + 4i |
| where the values come from | derived-stat builder (prologue 0x659828), 0x659e2c-0x659ec8: RelatePhysicalStat bytes 26-28 (= attribute 10, the spendable Agility) pick the row, columns +0x64 / +0x68 / +0x6c x 0.01 -> p+0x94 / +0x98 / +0x9c | `FUN_008609f0(out = p+0x2c, attrs = p+0x16)` from `FUN_008626b8`; Agility block 0x861c4c-0x861d68 computes the row inline from ADP (+0x10) and ATN (+0x6), no table lookup; +0x64 / +0x68 / +0x6c / +0x70 x 0.01 (constant 0x3c23d70a) -> out +0x78 / +0x7c / +0x80 / +0x84 = p +0xa4 / **+0xa8 / +0xac / +0xb0** |
| effective attributes | `FUN_0065756c`, from `FUN_0065bd68` (read 26 Dec 2026): a plain copy of the base attributes p+0x00..0x14 to p+0x16, with no equipment bonus added. In states 1 and 2 (third argument) each is also multiplied by (100 - x) / 100, rounded and clamped to 1..99, x from a one-row table of 10 floats: HollowLevelStatsParam (holder slot 0x2b0 = entry 46 of the exe's param name list; four weapon params confirm the slot order). Every x in it is 0, so it changes nothing | `FUN_008626b8`: p+0x00..0x14 + an 11-byte bonus array (`FUN_00490fa0`, bytes +0x2fb..+0x305 of an equipment-side object), each clamped to 1..99 (`FUN_005b5f60`), stored at p+0x16 |
| menu AGL | (not checked) | `FUN_00863080`: MenuStatsParam[(3 x ADP + ATN) / 4] +0x32, read at 0x864074 |

So the retail roll reads the column the demo left unused (index 1), the backstep keeps index 0, and both now pass their
stamina cost into the builder.

## 3. The wiki (darksouls2.wiki.gg, Adaptability#Agility) against the game

| wiki | game | verdict |
|---|---|---|
| Agility rises with ADP and ATN, ADP three times as fast | row = (3 ADP + ATN) / 4 (builder and menu alike) | agree |
| "Investment" = ADP x 0.75 + ATN x 0.25, rounded down | the same integer: `(2a + a + b) >> 2` with `srawi/addze` (truncation; equal to floor for these positive values) | agree, exactly |
| Investment tiers describe the true i-frames; the menu value can hide them; 110 covers 7 tiers | the investment **is** the param row index; every Agility effect reads that row. The menu number is just another column (MenuStatsParam +0x32) that stays flat over 7 rows above 110. There are no hidden decimals in the game | agree on the effect; the "(a)-(g)" sub-values are simply rows that share a menu number |
| AGL calculated below 85 is shown as 85; SL -44 = 85(a) | MenuStatsParam rows 1-5 all hold 85; nothing is computed or clamped. Same table in PS3 v1.00, the Japan disc, PS3 Scholar and PC Scholar, and PC Scholar's code copies the number unchanged too (`14038c1f0`, read at `141ca247e`, 27 Dec 2026). By the row + 80 pattern of rows 5-29, rows 1-4 would be 81-84. Attributes all 1 give row (3 + 1) / 4 = 1 | agree on what you see; the mechanism is a table, not a floor |
| Bandit (ADP 3, ATN 2) = tier 2, 7 frames; Warrior / Cleric = tier 5, 8 frames | (9 + 2) / 4 = 2 -> 7; row 5 -> 8 | agree |
| Breakpoints 92 / 96 / 99 (and 88, 105) always match the menu | rows 8 / 12 / 16 / 19 / 25 have menu values 88 / 92 / 96 / 99 / 105 (menu = row + 80 for rows 6-29) | agree |
| 96 AGL = 11 frames; 110 = 13 or 14; backstep at 112 = 8 or 9 | row 16 -> 11; rows 30-32 -> 13, 33-36 -> 14; rows 44 -> 8, 45-50 -> 9 | agree |
| Hard cap 120 with ADP and ATN at 99 | row 99: menu 120, ratio 1.00 (the whole 110300 window) | agree |
| Agility, not equip load, sets i-frames; equip load only changes distance | the ratio has no equip-load input, but load picks the animation: over 70 % the tired roll and tired backstep, over 120 % failed ones with no i-frame event (PC Scholar code and files). The tired roll 120030 has the normal roll's windows; its play speed falls with load (code). The tired backstep's window is later and shorter (last row) | partly: true of the ratio, not of the evasion |
| Rolling with insufficient stamina reduces i-frames | new in retail: up to -50 % of the ratio, scaled by (cost - stamina) / cost | agree, and the code gives the size |
| (not on the wiki) armour stat requirements | -30 to -50 % of the ratio when an armour piece's STR / DEX / INT / FTH requirement isn't met (demo -20 to -50 %) | game-only detail |
| Item use multiplier changes only between 90 and 100 AGL | column +0x78: 0.975 / 0.97 up to row 10, rises from row 11 (AGL 91), 1.2 from row 20 (AGL 100) | agree. Used in PC Scholar's code (26 Dec 2026): the stat builder stores +0x78 at pparam +0xb8, and the item-use speed getter (`140381ab0`) reads it, then multiplies by 1.0 to 0.6 the faster you move; a missing-stats cut (`140380ca0`) applies on top |
| Weapon swap 120 % at 93 or less, 145 % at max | column +0x74: 1.2 through row 13 (AGL 93), 1.45 at row 99 | agree (param). Live on PC Scholar, 27 Dec 2026: swaps were quicker at 120 AGL than at 88 or 99 (3 each); the exact factor wasn't worked out |
| Guard raise 100 % at 89 and under, 150 % at max | column +0x7c: 1.0 through row 9 (AGL 89), 1.5 at row 99 | agree (param). Live on PC Scholar, 27 Dec 2026: a guard flag came on after 5 game frames (60 fps) at 120 AGL, 7 at 88 and 99 (3 each) |
| Breakpoints described "at 60 frames per second" | the chart's counts are 30 fps game frames: 6 frames = 0.2 s at 85(a), 17 frames = the 0.567 s window | wording differs; the numbers are 30 fps frames |
| Equipment that boosts Adaptability (Simpleton's Ring etc.) | the row is computed from effective attributes (base + an 11-value bonus array, clamped 1-99) | consistent; the bonus source wasn't traced to the ring (see [SL1: Large Club vs Old Knight Hammer](sl1-large-club-vs-old-knight-hammer.md#fourth-ring-simpletons-vs-royal-soldiers2-and-roll-i-frames-added-2026-11-01)) |
| 70 % equip-load backsteps: same counts, starting at frame 10 instead of 5 | the count fits the same ratio; over 70 % the game plays 110051 / 110071 (0.333-0.667 s), not 110011 / 110031 (0.133-0.5 s). So the i-frames start at frame 11 and number `floor(10 x ratio)`, at most 10. Confirmed live on PC Scholar at 120 AGL and 75 % load, 23 Dec 2026: on all 10 backsteps they began on the same game frame as the 0.333 s event of that animation. The lower counts follow from the rule, not from a run. At exactly 120 AGL the game gives 9 (section 4b) | one frame later, and at most 10 |

## 4. Limits and open points

- Static only. The live proof is the community's measured table (396 values); the demo's roll path was verified live in
  session 18 and the retail functions are its structural twins (same flags, same follow-on code). Which state number
  the flags 7 / 6 / 8 and 10 / 11 mean was not decoded; the roll / backstep split rests on that twin and on the fits.
- The armour `lack` value (retail equipment +0x214, demo +0x21c) and chr+0x140 = current stamina are read by analogy
  with the demo and by use (the stamina function only makes sense as stamina vs cost); neither was re-traced in retail.
- Each state has two writers in retail (`FUN_00864d30` / `FUN_007b2864`, `FUN_00864fa0` / `FUN_007b2748`); their
  difference (lock-on, another controller, network copy?) wasn't looked at.
- The frame rule `3 + floor(14 r)` is the observed count; it matches the handler if a frame's i-frame test uses the
  frame's end time, and it does (section 4b). At r = 1 the 17th frame ends exactly on the window's end, and the game counts
  that as finished, so the frame is lost. An earlier version said float timing decides it; it doesn't (24 Dec 2026).
- At exactly 120 AGL the game gives one i-frame fewer than the table (section 4b).
- Scholar (BLUS31528) not checked (see [balance: vanilla vs PS3 Scholar](../builds/balance-vanilla-vs-scholar.md)).

## 4b. How the game steps through the window (code read, 23 Dec 2026)

The animation file stores times in seconds, but the game turns them back into 30 fps animation frames before it tests them.
On each update it rounds the old and the new animation time to whole frames, and always covers at least one frame. The i-frame
event switches off as soon as the *end* of that span reaches the ratio.

### In plain English

On every update the game asks where the *current* animation frame will end. If that end has reached your limit, the i-frames
are already off for that frame. Reaching the limit exactly counts, because the test is "limit <= progress".

| | Limit of 14.1 | Limit of 17 |
|---|---|---|
| Second-to-last check | frame 14 ends at 14: on | frame 16 ends at 16: on |
| Last check | frame 15 ends at 15, past the limit: off | frame 17 ends at 17, exactly on the limit: off |
| I-frames you get | 14 | 16 |
| What is lost | the spare 0.1 | a whole frame |

The look-ahead and the lost whole frame are the same check, not two effects. The look-ahead goes to the end of the current 30 fps
animation frame, not one 60 fps game frame ahead. Each step runs between whole frames, but the limit itself isn't rounded.

So the frame your limit falls in is always lost. With a fraction that looks like ordinary rounding down. With a whole number
it looks as if a frame has gone missing.

- **It isn't a countdown.** The i-frame handler (`140326240`) compares progress through the window with the ratio. No timer is
  subtracted from.
- **Changing `<=` to `<` wouldn't give the frame back.** A separate end signal (`140b3f2c0`) also fires when the step reaches
  the window's end exactly, and it switches the i-frames off as well.
- **It isn't a floating-point error.** The roll's end is stored as 16.9999999 frames, but the same rule run with exact
  fractions gives the same counts: 16 / 12 / 10 / 9 at 30 fps and 31 / 23 / 20 / 18 at 60 (roll, landing roll, backstep,
  backstep over 70 %).
- **Intent isn't known.** The code shows how it happens, not whether anyone meant it. We call it a side effect.

### Checks

- **Same code** in PS3 v1.00, the first PC release (1.0.1.0) and PC Scholar 1.0.3.0. The step and the i-frame test were read in all three.
- **Pre-release PC build too** (exe linked 31 Mar 2014; checked 25 Dec 2026, code and data, not run). The step (`0085dab0`), the track pass (`0085dec0`), the
  overlap search (`00d4c3d0`) and the damage handler (`006ea060`) were compared with 1.01's instruction by instruction, ignoring only moved addresses: all the same.
  The step's constants are 0.5 and 1.0 in both. The Agility columns and menu AGL are the same in all 99 rows as in 1.01, 1.02 and Scholar, and no player
  animation file is in the list of GameData files that changed between 31 March and 1.01. Not checked: the frame timer of that build.
- **Check against live runs (PC Scholar, 60 fps):** the rule, run in the game's own 32-bit numbers, gives all eight recorded
  results exactly: the roll at five ratios (6 / 11 / 17 / 25 / 31 game frames at 0 / 0.25 / 0.5 / 0.75 / 1.0), the roll's
  3 / 3 / 25 counter pattern, and the normal and over-70 % backsteps at 120 AGL (20 and 18 game frames).
- **Against the community table:** at 30 fps the rule gives 98 of the 99 rows for the roll, the landing roll and the normal
  backstep. The odd row each time is investment 99 (120 AGL), where the ratio is exactly 1 and the last frame is lost:

  | 120 AGL | table | rule at 30 fps | PC at 60 fps, game frames |
  |---|---|---|---|
  | roll | 17 | 16 | 31 (live) |
  | landing roll | 13 | 12 | 23 (rule only) |
  | backstep | 11 | 10 | 20 (live) |
  | backstep over 70 % | (window in the file: 10) | 9 | 18 (live) |

- **30 against 60 fps:** backsteps last the same time. Rolls and landing rolls are one game frame (1/60 s) shorter at 60, at
  every Agility level, because the first animation frame gets one game frame instead of two. 30 fps and the landing roll
  weren't measured live. Other frame rates weren't worked out.
- **Over 70 % load, other levels:** investments 1, 18, 25, 40 and 65 also land on a boundary, and the rule gives one frame
  fewer than `floor(10 x ratio)` there. Not run live.
- Tool: `Research\DS2 Scholar PC\tools\timeact_step_sim.py`.

### What the live counts can and can't show

At most Agility levels the rule and plain rounding down give the same count, so those rolls can't tell the two apart. 120 AGL can: the
limit is exactly 17, plain rounding down would give the roll 17 frames, and the game gives 16 by the rule at 30 fps. At 60 fps the roll at
120 AGL has 31 game frames, the same as at 116 (both live), where one more whole frame would have made it 33.

This isn't why the Buckler's parry has an extra frame. That comes from a window opening early
([parries](frame-edge-rounding-survey.md#parries)).

## 4c. Breakpoints: why several Agility levels give the same count (24 Dec 2026)

The limit rises a little with every step of (3 x ADP + ATN) / 4, but only whole frames count. A breakpoint is where the limit
passes the next whole number. At 111 AGL the roll's limit is 14.21 to 14.52 frames and at 112 it is 14.58 to 14.90, so both
give 14.

The Agility shown in the menu is rounded too. From 110 to 119 most values cover seven steps, so two characters who both show
113 can get different rolls: 14 frames at step 52, 15 at step 53. "110 (4/7)" below means the fourth of the seven steps that show 110.

Where each count starts, with armour requirements met and enough stamina. "30" is frames at 30 fps, "60" is game frames at 60 fps:

| Evasion | Step | AGL shown | 30 | 60 |
|---|---:|---|---:|---:|
| Roll | 1 | 85 (1/5) | 6 | 11 |
| Roll | 2 | 85 (2/5) | 7 | 13 |
| Roll | 5 | 85 (5/5) | 8 | 15 |
| Roll | 8 | 88 | 9 | 17 |
| Roll | 12 | 92 | 10 | 19 |
| Roll | 16 | 96 | 11 | 21 |
| Roll | 19 | 99 | 12 | 23 |
| Roll | 25 | 105 | 13 | 25 |
| Roll | 33 | 110 (4/7) | 14 | 27 |
| Roll | 53 | 113 (3/7) | 15 | 29 |
| Roll | 72 | 116 (1/7) | 16 | 31 |
| Landing roll | 1 | 85 (1/5) | 3 | 5 |
| Landing roll | 3 | 85 (3/5) | 4 | 7 |
| Landing roll | 6 | 86 | 5 | 9 |
| Landing roll | 10 | 90 | 6 | 11 |
| Landing roll | 14 | 94 | 7 | 13 |
| Landing roll | 18 | 98 | 8 | 15 |
| Landing roll | 23 | 103 | 9 | 17 |
| Landing roll | 30 | 110 (1/7) | 10 | 19 |
| Landing roll | 50 | 112 (7/7) | 11 | 21 |
| Landing roll | 70 | 115 (6/7) | 12 | 23 |
| Backstep | 1 | 85 (1/5) | 2 | 4 |
| Backstep | 4 | 85 (4/5) | 3 | 6 |
| Backstep | 7 | 87 | 4 | 8 |
| Backstep | 11 | 91 | 5 | 10 |
| Backstep | 16 | 96 | 6 | 12 |
| Backstep | 20 | 100 | 7 | 14 |
| Backstep | 28 | 108 | 8 | 16 |
| Backstep | 45 | 112 (2/7) | 9 | 18 |
| Backstep | 68 | 115 (4/7) | 10 | 20 |
| Backstep over 70 % load | 1 | 85 (1/5) | 1 | 2 |
| Backstep over 70 % load | 2 | 85 (2/5) | 2 | 4 |
| Backstep over 70 % load | 5 | 85 (5/5) | 3 | 6 |
| Backstep over 70 % load | 9 | 89 | 4 | 8 |
| Backstep over 70 % load | 13 | 93 | 5 | 10 |
| Backstep over 70 % load | 19 | 99 | 6 | 12 |
| Backstep over 70 % load | 26 | 106 | 7 | 14 |
| Backstep over 70 % load | 41 | 111 (5/7) | 8 | 16 |
| Backstep over 70 % load | 66 | 115 (2/7) | 9 | 18 |

**The last useful step comes before 120:** 116 for the roll, and during 115 for the landing roll and both backsteps. At 120 the limit
reaches the next whole number without passing it. Basis: the params and the rule. The tie between 116 and 120 has not been run live.

Tool: `Research\DS2 Scholar PC\tools\timeact_step_sim.py breakpoints`.

## 4d. What is proven, and what is still being tested

| Claim | Code | Live |
|---|---|---|
| The step looks at the end of the frame, and an exact hit switches the i-frames off | yes, in three builds | fits all eight recorded results |
| Roll at 120 AGL: 31 game frames at 60 fps | yes | **yes**, PC Scholar |
| Backstep at 120 AGL: 20, and 18 over 70 % load | yes | **yes**, PC Scholar |
| Landing roll at 120 AGL: 23 | yes | not yet |
| 116 to 119 AGL give the same roll as 120 | yes | 116: **yes** (31, 3 of 3); 117 to 119 not yet |
| Every 30 fps count | yes | not yet; the community table agrees on 98 of 99 rows |
| The roll's 11 breakpoints, 85 to 116 AGL | yes | **yes**, PC Scholar at 60 fps, 27 Dec 2026: 3 rolls and 3 backsteps at each breakpoint, at the step before it and at 120 AGL (21 stat levels, 126 moves, about 6 % load, on-screen slow-down on), every count as predicted. The same at full speed at 85, 110 and 120 AGL (18 moves) |

**Further testing is planned.** Dark Souls II is full of quirks, and another one could offset part of this or add to it. The
counts above are how long the game's i-frame counter is up. Whether a hit lands also depends on the parts around it:

- **A touch on the last protected frame can land on the next one.** In the 6 Nov logs, 2 of 12 hits did, while the hitbox was still
  there. Three more turned up in later logs (Sir Alonne, blade 0.23 to 0.91 m clear). The cause, shown live on 28 Dec 2026 for one attack: when a contact ends, the game reports
  it for one more update (`140bdd280`), and that is judged with the new update's i-frames. See [Late hits](late-hits-pc.md).
  **Tested on its own on 27 Dec 2026** (L109; PC Scholar, one attack (Sir Alonne, 168000420), standing still, i-frames held on and dropped by a tool, about 60 fps): when the i-frames ended right after the blade's last touch it hit 10 times out of 10,
  though the blade was already 48-80 cm clear. One game frame later, 0 out of 10. A second enemy, the Old Knight with the ultra greatsword, gave the same 10 of 10 and 0 of 10. So against an attack that is still out, the last protected game frame doesn't fully protect you: at
  120 AGL that makes about 30 fully safe game frames out of 31. **Measured with real rolls the same day** (L120; PC Scholar, 120 AGL, about 6 % load,
  about 60 fps, the same Old Knight attack, nothing writing the i-frames): the blade's last touch on i-frame 31 hit 10 times out of 10, on i-frame 30 0 out of 5, and on 25 to 29 0 out of 25. So 30 of the 31 are safe from an
  attack that is still out: 15 in the community's 30 fps count.
- **A near miss may cost more.** The physics engine keeps a contact until the shapes are 5 cm apart (code). If a held contact still hurts, a weapon that lingers
  within 5 cm could hit for as long as it stays there, plus one game frame. Not tested (L109 part C).
- **Hitboxes have their own edges.** They can open early and stay one game frame longer than their event
  ([what else loses a frame](frame-edge-rounding-survey.md)). That changes how long an attack can hit, not how long you are protected.
- **The order inside an update** is partly known: characters, physics, characters again, then hits (code). In the 6 Nov logs all 12
  hits at the end of a roll were judged with the current update's i-frame counter.

Planned: a video test where every i-frame can be counted on screen (L108), with 116 and 119 AGL
against 120; the exit margin (L109 part C); and a true 30 fps run (L111).

## 5. Files

- `findings\agility-iframes-community.tsv`: the community's raw table (investment, menu AGL, roll, backstep, landing
  roll), copied from the "DS2 Raw iFrames" tab of the spreadsheet linked from the wiki page (the "Fromsoft Framedata
  Charts" sheet), 2026-10-16.
- `tools\agility_iframes.py check | table | steps`: both curves from the params and the check above.
- `timeact\c000100_pl.tae`: the retail player TAE (`DS2_GAME=vanilla gamedata.py x c000100_pl.tae timeact`). Its
  i-frame windows are the demo's: 120020 / 120021 / 120030 / 120031 (110100 -0.167-0.133 + 110300 0.1-0.567), 110011 /
  110031 (110300 0.133-0.5), 110051 / 110071 (0.333-0.667), 140020 (0-0.433).
- Shared tools used: `tae.py`, `gamedata.py`, `elfread.py`, `immscan.py`, `ppcdis.py`, `tocrefs.py`; Ghidra
  `FuncAt.java` / `DefineAndDecomp.java` on DS2V and DS2NT_mac (read-only).

## Related pages

- [Port: player character](../tools/port-character.md): carries these retail offsets (state object, i-frame counter, roll ratio, pparam) into the full Network Test to retail character table.
