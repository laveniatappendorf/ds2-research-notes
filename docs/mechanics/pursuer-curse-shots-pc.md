# The Pursuer's curse shots (attacks 24, 25, 26)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

3 December 2026, PC Scholar 1.0.3.0, from the AI scripts and the exe's AI interpreter. Not yet checked in a live fight
(test L82). Revised the same day: the first version left open whether the shots can fire at all; the interpreter
settles that (section 8). Two more of his moves were added the same day: why the guard-and-poke combos sometimes stop
early (section 9), and why the triple slash sometimes starts much faster (section 10).

The author forced attacks 24, 25 and 26 with the Practice Tool's move picker. They look like one move, but 24 fires 3 orbs,
25 fires 4 and 26 fires 5. The questions: what picks each one, and when in the fight does he start using them? the author
added that the Forest Pursuers don't fire them unless (maybe) after a grab, while the later fights fire them without
a grab, so the gate may depend on the location.

**Sources.** The behaviour script `ai318000.esd` and logic script `ai318010.esd`, read with `esd.py` (a scratch wrapper
kept the sub-machine ids). Every Pursuer spawn uses this pair (GeneratorRegistParam, all maps: logic 318010, default
318000). Routine names come from the PS3 Scholar `.edd` files; PS3 groups were matched to PC groups by content
(`esd.pair`). The names of the functions and commands come from the same `.edd` files. Attack names for 12, 13, 14 and
20 come from the Network Test `.edd`. Builds read: Network Test, PS3 v1.00, v1.10, PS3 Scholar, PC Scholar. Vanilla
PC 1.12 was not read (`esd.py` has no profile for it). Comparisons are given as the PC interpreter runs them
(section 8); every script quote below uses the corrected `esd.py`.

## 1. Short answer

- **It isn't a random pick between the three.** The shot depends on how many times he has absorbed souls. After the
  first absorption he fires 24 (3 orbs), after the second 26 (5 orbs), after a third 24 again.
- **25 (4 orbs) is never requested in retail.** The shot routine names it in a state that no transition enters. This
  holds in all four retail builds read (v1.00, v1.10, PS3 Scholar, PC), and no other routine names 25. So the move
  picker is the only way to see it. It's a leftover from the Network Test (section 5).
- **He absorbs souls when his grab (attack 13) catches you.** Some Pursuers also absorb once as the fight starts, with
  no grab. Which ones depends on the spawn's AIThinkID, which is set per spawn, so it does differ by location
  (section 6).
- **No shots before the first absorption.** After it, a timer runs. Once it passes 45 s (× the NG+ loop multiplier)
  each check fires on a 3-in-10 roll. Past 90 s it always fires. The timer restarts after each shot.
- **HP matters only for the Forest boss.** He doesn't grab until his HP is at or below 80 %, so his shots can't start
  before that either.

## 2. Which shot: the stage of his soul absorption

Routine 特殊行動：呪いの放出 "special action: release of the curse" (PC `g2147483626`; PS3 `g2147483627`) picks the
shot from shared flag 3 (`f5900(3)`; 共有フラグ取得 "get shared flag"):

| Flag 3 | Stage | Attack | Orbs (TimeAct) |
|---|---|---|---|
| 37 (start of the fight) | none | nothing: the routine ends without firing | |
| 38 | first absorption | 24 | 3 |
| 39 | second absorption | 26 | 5 |
| (none) | | 25: state s5, no way in | 4 |

The orb counts are the TimeAct's (`DS2 Boss Move Renders\PLAN.md`, 21 Nov: the three animations match bone for bone,
and the damage, bullet and behaviour rows match field for field). The author's forced moves on 3 Dec showed the same 3 / 4 / 5.

## 3. How he absorbs: the grab, or the start of the fight

- **Attack 13 is the grab.** The Network Test names its routine 行動１３：吸魂投げ "action 13: soul-absorbing throw".
  It's a catch move with a follow-up animation (`DS2 Boss Move Renders\PLAN.md` section 11).
- **The absorption after a grab runs only if the grab catches.** In the close, mid and long range routines (PS3 names
  近距離 / 中距離 / 遠距離; PC `g2147483618` / `g2147483619` / `g2147483623`), state s13 runs attack 13. If target
  state 13 passes (`f5050(13)`, 目標の状態と比較 "compare the target's state") while it runs, the script goes to
  routine 特殊効果：吸魂 "special effect: soul absorption" (PC `g2147483627`). Target state 13 is "held in a
  grab": the exe tests the held-in-a-grab byte, status +0x298 (`140426d00`, read 26 Dec 2026). It doesn't say whose grab.
- **The absorption** waits until the current attack animation has finished (`f5001`, 攻撃中か "is attacking"). Then:
  - if flag 3 isn't 38: SpEffect 93180010 on (5281, 特殊効果発動), flag 3 = 38, weapon slot 1 (5210, 装備武器切り替え);
  - if flag 3 is 38: SpEffect 93180010 off, 93180020 on, flag 3 = 39, weapon slot 2.

  So a third catch puts him back to 38. The stage goes 1, 2, 1, 2 with each absorption: an odd number gives 24, an
  even number gives 26. What the two SpEffects and the two weapon slots do wasn't read.
- **Callers of the absorption:** state s14 of the three range routines (after the grab), and the opening of modes 110
  and 130 (section 6). No other caller was found (all calls of PC `g2147483627` in both scripts).

## 4. When: the timer and the roll

The range routines pick the grab on a 1-100 roll (slot 0): **71-100** when you're within 5 m, **71-100** at 5-12 m,
**61-65** beyond 12 m. Read this way the picks tile 1-100 exactly (close: 1-10, 11-25, 26-35, 36-50, 51-70, 71-100).
Each grab pick also needs flag 0 to be 39 (the boss's STEP3) or 46 (the "normal fight" mode), plus `f5091(13)` and
`f5093()`. The developers call them "the action can be done" and "the target can be thrown"; what sets the first wasn't read. When those fail, the routine rolls again.

After each of his actions, one of three routines checks for a shot. They're the same check in three places: the
logic's `g10` s7 / s3 for the Forest boss, behaviour `g2147483622` (下位：STEP行動（通常戦）) for mode 100, and the
PC-only `g2147483616` for mode 120:

1. The stage must be 38 or 39 (`f5900(3) >= 38 && f5900(3) <= 39`). The boss's routine checks this first; the other
   two check it with each firing condition below.
2. Timer 3 starts at the first check (`1:2(3)` while it reads 1 s or less). At 45 s × `f5101(0)` or less: no shot.
3. Over 90 s × `f5101(0)`: fire.
4. Otherwise fire on a 1-10 roll of 8-10 (`1:1(3, 1, 10)`; 3 in 10 if the roll includes both ends, as the 1-100 rolls'
   tiling suggests).
5. After a shot, timer 3 restarts.

`f5101` is 行動ループ時間周回倍率取得, the action-loop time multiplier for the NG+ cycle; its value in NG wasn't read.
Times are game seconds. For the boss the timer doesn't start until he's at stage 38, so the first shot comes at least
45 s × `f5101` after the first check that follows his first absorption. For mode 100 the timer starts with his first
action, so a long fight can fire at the very next check after the first absorption.

The shot itself: the boss sets flag 0 = 45 (STEP9, behaviour `g90`), which runs the shot routine and returns to STEP3.
Modes 100 and 120 run the shot routine from within their check.

### The Forest boss (AIThinkID 10)

The `.edd` names his behaviour groups 下位：STEP1 / STEP2 / STEP3 / STEP9, picked by flag 0 = 37 / 38 / 39 / 45. That
he starts in STEP1 is inferred: of the logic's start-up branches (上位：起動設定), the only one that gives think 10 a
valid mode sets flag 0 to 37.

1. **STEP1** (g10): he closes in and makes one attack (or gives up after 10 s), then moves to STEP2.
2. **STEP2** (g20): his normal moves, but no grab (flag 0 = 38 fails the grab gate). After each action the script
   checks `f5200() <= 80` and moves to STEP3. 5200 is ＨＰ取得 "get HP" (5209 is ＨＰ取得絶対値 "get HP (absolute)"),
   so 5200 reads as a percentage. That reading is inferred from the pair, as in
   [Sir Alonne's note](sir-alonne-moves-pc.md#8-two-more-gates-in-his-ai-files).
3. **STEP3** (g30): the grab joins his moves. From the first catch the shot timer of the list above runs.

## 5. The Network Test design, and what retail changed

- **Network Test:** the shot routine picked 37 → 24, 38 → 25, 39 → 26. So the volley grew 3 → 4 → 5 orbs with each
  catch, and he could fire the 3-orb one before any catch. He fired it on a 1-20 roll of 0-10 once timer 2 passed
  45 s × the NG+ multiplier. (Read with the PC operator table; the PS3 interpreter wasn't checked.) A third catch left
  him at 39.
- **From v1.00:** 37 fires nothing, 38 → 24, 39 → 26. State s5 (25) still exists but nothing enters it. The absorption
  now alternates on later catches (section 3), and the shot needs stage 38 or 39 (section 4). In the PS3 v1.00, v1.10
  and PS3 Scholar scripts, the shot routine, the absorption and the flag checks match PC line for line (only these
  lines were compared).

## 6. Each Pursuer fight

Every Pursuer spawn found (GeneratorRegistParam rows with a 3180xx enemy, all PC maps) and its AIThinkID
(GeneratorParam). Map names come from the bonfires each map's MapObjectInstanceParam holds (BonfireName.fmg).

| Fight (the author's list) | Map | Generator · enemy | Think | Stage at start | Shots without a grab? | 5-orb shot |
|---|---|---|---|---|---|---|
| Forest, the early one | m10_10 (Cardinal Tower, Soldiers' Rest ...) | 2255 · 318011 | 100 | 37 | no: one grab first | after a 2nd catch |
| Forest boss | m10_10 | 853 · 318010 | 10 | 37 | no: grab only at HP ≤ 80 % | after a 2nd catch |
| Lost Bastille (four) | m10_16 (Straid's Cell, The Tower Apart ...) | 4000, 4010, 4020, 4030 · 318030 | 110 | 38 | yes: 24 | after a catch |
| Iron Keep | m10_19 (Ironhearth Hall, Eygil's Idol ...) | 5000 · 318020 | 100 | 37 | no: one grab first | after a 2nd catch |
| Things Betwixt | m10_02 (Fire Keepers' Dwelling) | 3350 · 318040 | 130 | 38 | yes: 24 | never: this mode doesn't grab |
| Drangleic Castle, first of the pair | m20_21 (King's Gate ...) | 8000 · 318000 | 110 | 38 | yes: 24 | after a catch |
| Drangleic Castle, second of the pair | m20_21 | 8010 · 318000 | 100 | 37 | no: one grab first | after a 2nd catch |

Which generator is "the early one" in the Forest is inferred: it's the only non-boss Pursuer spawn in m10_10. Which of
the castle pair is which wasn't read.

- **Mode 100** ("normal fight", flag 0 = 46): the start-up sets every flag to 37, and mode 100 doesn't absorb, so he
  needs one catch before any shot. The grab is offered from the start.
- **Mode 110** (flag 0 = 47): runs the absorption once at the start of the fight, no grab needed, so he begins at 38.
  Then he switches to flag 0 = 46 and fights as mode 100.
- **Mode 130** (flag 0 = 49): absorbs once at the start like 110, then switches to flag 0 = 48 (mode 120). Mode 120 uses
  the same range routines, but their grab picks need flag 0 = 39 or 46, so he never grabs and stays at 38. Mode 120
  is also think 120's own mode; no spawn uses think 120.

**Start-up, and what the table assumes.** The logic's start-up (上位：起動設定, `g2147483644`) has several branches,
chosen by functions whose answers weren't followed: `f5065` ("in the start-up state"), `f5903` and `f5909` (the spawn's event flags), `f7091` and `f7092`. Only one branch (s6) uses the
think id. It sets flag 0 to 46 / 47 / 48 / 49 for think 100 / 110 / 120 / 130 and resets flags 1-3 to 37. For think
110 and 130 it then holds until the equipped weapon slot is no longer 0 (`f5100`). Only the absorption changes the
weapon slot, so the start-up waits for the opening absorption, which supports the "begins at 38" rows. The table
assumes every non-boss spawn takes this branch. Two things weren't settled:

- For think 120 and 130, s6 also switches the lower state map to 100 (5301). The Things Betwixt row assumes `f5901`
  then reads the switched map. If instead it reads the spawn's own think id, the start-up waits forever, and that
  Pursuer never absorbs or fires.
- A spawn that took the other branch (flag 0 = 37) would fight like the boss: STEP1-3, and no shots until a catch.

So the author's reading is right that it differs by location: it's the per-spawn AIThinkID. The data agrees with the
Forest fights (no shots until a catch) and with the Lost Bastille, Things Betwixt and one of the castle pair. It
**disagrees for Iron Keep**: by the data that Pursuer needs a catch before his first shot. Not checked, and possible
reasons: event scripts that change a spawn's AI or flags; whether shared flags are shared between the two castle
Pursuers. Test L82 covers this.

## 7. Copies of the "25 is used" claim

The [unused attacks](unused-attacks-pc.md) list counts an attack as requested if any state names it, entered or not. It says so ("errs
towards used"), so 25 sits on its "used" side by design. The Boss Move Renders cross-reference and the Practice Tool's
`moves.json` carry that "used" verdict for 25 without the caveat, so the move picker presents it as a move the AI uses.
Errata E-103 lists the copies.

## 8. How the comparisons were settled: the AI interpreter

Every route to the shot tests flag 3 with two comparisons. Until 3 Dec `esd.py` printed these as `> 38 && < 39`, which
no whole number passes. So the question was whether its opcode table was right.

- **The interpreter** is `FUN_14098e040` in PC Scholar 1.0.3.0 (function ledger). It reads opcode bytes until 0xa1 and
  calls each one's handler from a 256-entry table at 0x1415b2920. Values sit on a stack of 16-byte entries at
  context + 0x480 (value, then type: 1 float, 2 int, 3 string).
- **The four comparison handlers** each pop the right operand, then the left, and compare them as doubles. The
  disassembly settles the direction: 0x91 `comisd right, left` + `seta` = left < right; 0x92 left > right;
  0x93 `comisd right, left` + `setae` = left <= right; 0x94 left >= right. 0x95 / 0x96 are `==` / `!=`, and the
  arithmetic handlers (0x8c-0x90) match `esd.py`.
- **So `esd.py` had 0x91-0x94 swapped** (strict read as inclusive and the other way round). It's fixed, and errata
  E-104 lists every note that quotes a decoded comparison. The gate is `>= 38 && <= 39`: stages 38 and 39 pass.
- **Two checks in the data agree:** the 1-100 grab rolls now tile exactly (section 4), and the NG+ scripts' total
  check becomes `>= 2`, the same switch the exe makes (Boss Arena wiki, NG+ differences).
- The PS3 interpreter wasn't checked. Its scripts use the same bytecode.

The PC exe's second code section is encrypted on disk, so the interpreter can't be read from the file with a plain
disassembler. It was found in the Ghidra project, which holds the decrypted code.
## 9. Why the guard-and-poke sometimes stops early (combos 50 / 51)

The author's question (3 Dec): his two guard-and-poke combos sometimes stop short. What decides it? Sir Alonne's combos did
the same, partly by where you stood round his front.

**Which moves.** the author's names in the Practice Tool (`app\move-names.json`) are 50 "Guard and poke (3 hits)" and 51
"Guard and poke with flourish finish". In `EnemyComboBehaviorParam` row 318000 they're groups 1 and 2 (id − 49), three
parts each: damage 131800010, 020, then 030 (50) or 040 (51). 51's `unk02` = 3 sends the second part on to the other
third part (`DS2 Boss Move Renders\PLAN.md` section 7, the 12 Nov Pursuer entry). The AI raises his guard before both (`5206(1, 0)`, 【攻撃】防御
"guard") and not before 52 / 53 (`5206(0, 0)`), which fits the author's names.

**Short answer: mostly a dice roll, and also where you stand, but much less than with Alonne.** Each time the combo
reaches its next part, his AI rolls 1-100 and cancels the rest on 30 or less. On top of that, it cancels if you're
more than 120° round from his front or more than 10 m away. From the rolls alone, with you close and in front:

| Outcome | Chance (rolls only) |
|---|---|
| stops after the first poke | 30 % |
| stops after the second | 21 % (70 % × 30 %) |
| all three parts | 49 % |

The 30 % takes the roll as 1-100 with both ends included, as section 4's tiling suggests. The 30 / 21 / 49 split also
rests on the timing reading below. So about half his guard-and-pokes are cut short however you play. Standing far
round him can only add stops.

**The routine** (script reading; the routine names are dev labels from the PS3 Scholar `.edd`, which has the same ids
and bodies as PC). The range routines request every one of his combos (50-53) and attacks 13 and 14 through
`g2147483624` (近接攻撃【改良】 "melee attack (improved)"). For the four combos it turns him to within 20° of you and
closes to 10 m (its `arg2` and `arg1`), then calls the library routine `g2147483640`,
【LIB】攻撃行動：コンボ確率キャンセル "[LIB] attack action: combo probability cancel", as `g2147483640(attack, 10, 120, 0, 30, 30, 30, 0.5)`:

- s2 requests the attack (`5204`, 【攻撃】近接攻撃 "melee attack").
- s3 waits until `f5008()` (現在コンボ数取得 "get current combo count") is above 0.
- s4, s5 and s6 are one state per link. Each rolls 1-100 on entry (`1:1(0, 1, 100)`). A roll of 30 or less
  (`f1(0) <= 30`; `arg4`-`arg6`) goes straight to `5208` (【攻撃】コンボ攻撃キャンセル "combo attack cancel"). Otherwise
  the state waits for the count to rise (on to the next state) or the attack to end.
- In s4-s6, once 0.5 s of state time has passed (game seconds) and while he isn't blade-dashing (`f5013() != 1`,
  ブレードダッシュ中か), `5208` also fires on any of: distance to you over 10 m (`f7001`, 目標との距離); angle to you
  over 120° (`f7002`, 目標との角度); your state 7, 13 or 14 (`f5050`: down after a knockdown, held in a grab, or holding
  someone in one); he isn't on the navmesh (`f5643() != 1`).
- s6's roll guards a link to a fourth part. None of his combos has one, so it does nothing here.

**Which part each roll lands in** rests on reading `f5008` as 1 during the first part. Confirmed in code on 17 Dec 2026: `140424fc0` returns the attack step
(status +0x214, 0 in the first part) plus one. Before that, the case rested on Sir Alonne's
wrapper: it runs one watcher per link (up to the part count it's given, minus one), each waiting for the
count to pass its own number, which only lines up if the count is 1 in part 1. In code, 5008 is registered in
`FUN_1404e5800` with handler `FUN_1404e5a10`, which passes it on through a virtual call that wasn't followed. If the
count were 0 in part 1, the first roll would land in part 2 instead: no roll-made stop after the first poke, and 30 %
after the second.

**What the cancel does in code** (PC Ghidra project, the 22 Nov read-only copy in `Archive\_scratch\ghidra-copy`,
since the live project was locked by another session):

- `FUN_1403a9870` starts a combo. It copies the row's `unk01`-`unk03` (bytes +4 to +6) into the attack state at +0x28 /
  +0x2c / +0x30. `FUN_1403a4e70` hands those three values to the animation network every frame as `Combo1_Route` to
  `Combo3_Route`.
- The network links part N to part N+1 only when `ComboN_Route` matches (PLAN.md section 7, the 12 Nov Pursuer
  entry).
- The per-frame attack update `FUN_1403a7ce0` sets all three routes to 0 when attack request bit 6 is set, for any
  attack that isn't a shot. With the routes at 0, the current part plays out and the combo ends there.
- That `5208` is what sets bit 6 is inferred: the label and the effect match, but the path wasn't traced.

**A second route to 52.** After the spinning shield turn (14), when 追撃すべきか "should follow up" (`f5015`) and
ターゲットを投げることが可能か "can throw the target" (`f5093`) both pass, the close and mid routines pick, on a 1-100
roll, either 追撃行動 "follow-up action" (`g2147483634(60, 0)`, when flag 0 is 39 or 46 and the roll is 75 or less) or
52 through 【LIB】攻撃行動：ボス用 "attack action: for bosses" (`g2147483642(52, 0, 0, 0, 0, 0, 0, 0)`). That routine
cancels the combo once the distance to you is over its argument, which is 0 here. So by the script, this follow-up 52
should stop after its first part every time. It's a script reading only. A move log would show it as a 52 whose only
`dmg` is the first part's.

### Compared with Sir Alonne

Alonne's combos use a different library routine, `g2147483646` in `ai680000`, 【LIB】攻撃：多段（コンボ）【DLC改修版】
"[LIB] attack: multi-stage (combo) [DLC revised version]" (PS3 Scholar `.edd`, read 4 Dec). Per link it has an
optional 1-100 roll. After a wait (0.7-0.8 s of state time for most of his combos) it adds a distance cut, an angle
cut, and target states 7 or 13. All seven of his combos are tabled in `alonne-combo-length.md` ("What the script
does"). His 55, the combo in the 21 Nov live test (`alonne-combo-length.md`), has **no roll** at either link, so
position is the only thing that can stop it. That's what the live test found: the stop rate after part 1 climbed from
6 % in front to 50 % behind.

| | Pursuer 50-53 | Alonne 55 | Alonne 50 and 54 |
|---|---|---|---|
| Roll per link | 30 %, 30 % | none | 20 %, then 30 % |
| Angle cut | over 120° | over 90° | over 90° (50's second link: over 45°) |
| Distance cut | over 10 m | over 5 m | over 5 m |

Read from `ai680000`: 50 through `g2147483633(50, 3, 18, 30, 5, 90, 0, 4.7)`, 54 through `g2147483626`, 55 through
`g2147483625`. Their `arg4` and `arg5` (5 and 90) are the distance and angle passed on to `g2147483646`.

So the Pursuer's stops are mostly chance. For position to cut his combo you have to be well behind his shoulder
(over 120°), while Alonne cuts at 90°. This also corrects an inference in `alonne-combo-length.md`: there, `unk25`-`unk27`
(99 for Alonne) were read as per-part ranges that let backing off cut a combo. They are per-part ranges, but the code
uses them for the blade dash (section 10), not to end a combo. Errata E-105.

**Not checked live.** The L82 move logs record what's needed (`req` with distance and angle, a `dmg` per part that
fires, `pose` at 20 / s), so the stop rates can be counted from those runs without extra play (L82 README, "Also read
from the same logs").

## 10. The triple slash's fast start (combos 52 / 53)

The author (3 Dec): sometimes he seems to do his triple slash much more quickly at first. Is that real, or a trick of
perspective? Taken here as the "Overhead 3 hit combo" 52 and its flourish version 53 (the author's names; groups 3 and 4,
attack 11 in the animation network).

**It's real, and it depends on distance.** If the combo starts with you more than 5 m from him, the opening chop plays
its blade-dash version. Partway into the swing he glides forward to close the gap, then the swing carries on. From
within 5 m he swings from where he stands. The swing speeds themselves never change.

- **The switch, in code.** When `FUN_1403a9870` starts a combo, it reads the row's `unk04` (byte +7). For 1, it
  compares the distance to you with the first part's range, `unk24` (+0x50, copied into the attack state at +0x54).
  - Farther than the range: the attack stays dash-type, and every frame `FUN_1403a4e70` sets the network's
    `IsBladeDash`.
  - Within the range: it becomes a plain attack, and a "no dash" byte (`[chr+0xB8]+0x90`) is set.
  - Single attacks do the same from `EnemyBehaviorParam` (`FUN_1403a8fb0`).
  - All four Pursuer combos have `unk04` = 1 and `unk24` = 5.0, so the guard-and-poke has a dash opener too.
- **The animation.** The c3180 network has `Attack_11_BladeDash_1_1` for attack 11 (likewise 10, 12 and 14). With
  `IsBladeDash` set, the swing goes over to the dash at its own event 100 (0.5 s blend) and comes back to the same swing
  on the message `Combination` (0.3 s blend) (`DS2 Boss Move Renders\WIKI-REVIEW.md`, read from the network). The dash
  clips are 0.3-0.8 s of glide.
- **When the dash stops.** While it runs, `FUN_1403a7ce0` compares the distance with the current part's range every
  frame and raises a status flag (`[chr+0xB8]+0x4C0` bit 22) once you're inside it. The same flag can also come from a
  time limit in another param row, or a ray test from him towards you. That this flag ends the dash is inferred. What
  it does wasn't traced.
- **How often.** `g2147483624` requests the combo once you're within 10 m and within 20° of his front. Anything
  between 5 and 10 m at that moment gives the dash opener. The mid-range routine (5-12 m) picks 52 on 21-30 and 53 on
  31-45 of its 1-100 roll, so most of its triple slashes start from beyond 5 m. The close routine (under 5 m; 26-35 and
  36-50) gives plain openers. That fits "sometimes".
- **Swing speed is never changed.** `FUN_1403a7ce0` sets `Attack_SwingSpeed` to 1.0 except inside two animation
  windows, where it uses the row's per-part speeds (row +0x60 to +0x6c, then +0x70 to +0x7c). Every speed in rows 52
  and 53 is 1.0. The one exception is 53's recovery after its last part, 0.7, which is slower, not faster.

**Open.**
- Whether the first hit also lands sooner in time after the request, or only from farther away. That depends on
  whether the swing resumes or restarts after the dash, which the data doesn't settle (WIKI-REVIEW.md).
- Whether `unk25`-`unk27` (2.0, or 1.0 for 53) let later parts dash too. The network has a dash only for the first part.

The L82 move logs can answer the first: time from `req` to the first `dmg` of 131800110 (game seconds, log clock),
split by the `req` distance (5 m or less, more than 5 m).

Another reading of "at first" is early in the fight. Nothing in the combo rows changes over a fight. The absorption
SpEffects (93180010 / 93180020) and the weapon-slot change (section 3) weren't read for anything that changes his
animations.
