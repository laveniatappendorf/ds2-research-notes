# The Great Hammer Drakekeeper: does he speed up if you don't hit him?

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

14 December 2026, PC Scholar 1.0.3.0, from the AI scripts, params and exe code. Nothing was tested live.

Revised the same day. Section 7 (what staggers him) was added after the author asked. It found that ordinary hits can't
stagger him, so sections 1, 4 and 5 were corrected (errata E-109).

**The claim** (the author, 14 Dec): the mace-wielding giant in the Dragon Shrine gets faster and uses longer attack strings
if you don't hit him.

## 1. Short answer

- **Not supported by the data.** No check was found in his AI scripts or param rows that makes him faster or
  lengthens his strings when he goes unhit. The search behind this is in section 6.
- **His strings are a fixed length.** He has a 3-hit combo and a 2-hit combo, written out in his combo row (section 3).
- **They don't stop on a dice roll.** Every link's chance of stopping is 0 %. A string ends early only if you get far
  away or round his side, if you're in certain states, if he's off the navmesh, or if he's staggered (section 4).
- **Ordinary hits don't stagger him.** His common row gives him a permanent "no hit reaction" state from the moment
  he spawns, whatever the hit's poise damage. Code shows two ways through: breaking his posture (4400, a second
  meter that hits drain), or an attack whose damage row has `stagger_mode` 2 (section 7).
- **So hitting him barely changes what he does.** The one hit-driven behaviour in his script is a routine that can
  make him dodge or turn (section 5), and whether it runs without a hit reaction isn't known. Nobody has compared the
  two cases in the game.
- **His break between strings depends on what you're doing, not on a hit** (section 4, "After a string"). A newer
  form of the claim (added 14 Dec) says he spams strings back to back unless hit, then takes breaks. His script does
  give him a break after a full string, but only while you're within 5 m and in one of six undecoded player states.
  If attacking is one of them, fighting him would bring the breaks whether or not your swings land. Live test L84
  (`Testing\L84 Drakekeeper breaks and posture`) is set up to tell the two apart. It hasn't been run.

## 2. Who he is

- **Enemy 331031**, named "Drakekeeper (Great Hammer)" by the community enemy sheet
  (`Misc\...Comprehensive Enemy Defenses V2.xlsx`, via `enemy_placements_pc.tsv`). His routine is named 両手鎚
  "two-handed hammer" by the developers (PS3 Scholar `ai331000.edd`; PS3 groups paired with PC groups by content,
  `esd.pair`).
- **Map m10_27**: one generator (2010) in PC, two in v1.00 and v1.10 (`unused_attacks_pc.tsv`). He stands at z −64,
  with the other three Drakekeepers between z −37 and −99. That's the Shrine side of the map: the Aerie's Emerald
  Herald is at z +161 and the Ancient Dragon at z −291.
- **Scripts**: logic `ai330010`, behaviour `ai331000` (GeneratorRegistParam). All four Drakekeepers share them.
- **His weapon is in slot 4** (EnemyParam `equip_weapon_id_4` = 33103000). The logic's equipment switch
  (【LIB】遠近装備切替, PC `g2147483635`) pairs slot 4 with behaviour state 50, 下位ステート：両手槌 "lower state:
  two-handed hammer". So state 50 is his, but only by that pairing (inference); I didn't watch it in the game.
- **His rows**: EnemyParam `behavior_param_id` 330040, `speffect_id` 0 (no SpEffect).

## 3. His attacks and how he picks them

In his attack routine (攻撃行動：両手鎚, PC `g2147483596`) he rolls 1-100 (`1:1(0, 1, 100)`) and picks:

| Move | Hits | You within 5 m | You beyond 5 m |
|---|---|---|---|
| Combo 50 | 3 | 16-65 (50 %) | 71-90 (20 %) |
| Combo 51 | 2 | 66-100 (35 %) | 91-100 (10 %) |
| Attack 13 (single, through 【LIB】攻撃：汎用) | 1 | 1-15 (15 %) | — |
| Attack 14 (single, through 【LIB】攻撃：汎用（ナビ）, which moves in first) | 1 | — | 1-70 (70 %) |

The table is skipped if you're within 5 m, more than 110° round from his front (`f7002`, 目標との角度), and `f5018`
(背後攻撃すべきか "should he attack behind") is true. Then he uses 【LIB】背後攻撃 "attack behind" with combo 51.

The hit counts come from `EnemyComboBehaviorParam` row 330040, which writes each string out in full:

| Group | Attack | Opens with | Damage ids |
|---|---|---|---|
| 1 | 50 | 11 | 133004110, 133004120, 133004130 |
| 2 | 51 | 12 | 133004210, 133004220 |

The other groups are empty. The row also holds fixed speed numbers for each part. Our paramdef names them
`..._startup_speed`, `..._to_1_speed` and `..._combo_end_recovery_speed` (group 1: 1.6, 1.0, 0.6 and 0.8; group 2: 1.4,
0.7 and 0.8). What they do on an enemy wasn't checked, but they're constants: nothing in the scripts changes them.

## 4. Why a string stops early

Both combos go through 【LIB】攻撃：コンボ "[LIB] attack: combo" (PC `g2147483618`), called as
`(50 or 51, 3, 8, 10, 30, 90, 5, 1)`. That routine calls the shared watcher 【LIB】攻撃行動：コンボ確率キャンセル
"[LIB] attack action: combo probability cancel" (PC `g2147483625`) as `(attack, 10, 90, 1, 0, 0, 0, 0.5)`. It's the
same watcher the Pursuer note reads (section 9).

- **The roll arguments are all 0.** Each link's state rolls 1-100 and cancels on a roll at or under its argument
  (`f1(0) <= arg4`, `arg5`, `arg6`). A 1-100 roll is never 0 or below, so these combos never stop by chance. The
  Pursuer passes 30 here and Alonne's combos 20 or 30 (`alonne-combo-length.md`).
- **What does stop them** (`5208`, 【攻撃】コンボ攻撃キャンセル "combo attack cancel"). Once 0.5 s of state time (game
  seconds) has passed in a link, and while he isn't blade-dashing (`f5013`):
  - you're more than 10 m away (`f7001`, 目標との距離);
  - you're more than 90° round from his front (`f7002`);
  - you're in target state 7, 13 or 14 (`f5050`): down after a knockdown, held in a grab, or holding someone in one;
  - he isn't on the navmesh (`f5643`).
- **Attack failed** (`f5010`, 攻撃失敗を取得) also cancels. What counts as a failure wasn't decoded.
- **A stagger** interrupts the animation. That's the engine's hit reaction, not a line in his script. For him it
  takes a posture break or a `stagger_mode` 2 attack, not an ordinary hit (section 7).
- **The logic level** (`f5208`, ロジックレベル取得) doesn't matter here: the combo routine checks it, but all five
  branches make the same call with the same arguments.

PS3 v1.00 and PS3 Scholar run the same routines (section 6).

### After a string

Added 14 Dec, from the PC dump of his target routine (PC `g2147483597`), the hammer attack routine (`g2147483596`), the
combo routine and watcher, and the spacing routine. Return values were followed by hand.

- **Two paths after an attack:**
  - **The spacing routine** comes next after a string that ran to its end. So does a single attack 13 that swung.
  - **No spacing**: he goes straight back to walking in after a string the watcher cut short (the cancels above). He
    does the same after a string that began while he was "in damage" (`f5005`, ダメージ中か).
  - Attack 14's routine (【LIB】攻撃：汎用（ナビ）) wasn't read.
- **The spacing routine** is 【LIB】間合い行動（人型汎用）, PC `g2147483634`, called as `(2, 4, 5, 0, 0, 4, 0.8)`.
  - Beyond 5 m it ends at once.
  - Within 5 m he strafes round you (`5565`, 水平移動_ロック_ランダム), for up to a random 2-4 game seconds × the
    NG-cycle multiplier (`f5101`).
  - It ends sooner once you're in none of target states 2, 3, 7, 13, 14 or 17 (`f5050`; 3 is in a hit reaction, 7 down, 13
    held in a grab, 14 holding someone in one, 2 rolling or backstepping, 17 in the animation state HitBack), provided he isn't guarding,
    nothing blocks the line between you, and he isn't using an object.
  - Its dodge and guard branches have their chances set to 0.
  - It's line for line the same in PS3 v1.00.
- **Walking in** (【LIB】移動：歩行接近) lets him start the next attack early: within 8 m on a 6-in-11 roll, 6.5 m on 9
  in 11, or 5.8 m while on camera. Each needs you to be in none of the same target states (one check has 18 in place
  of 3; the exe always answers no to 18).
- **So the length of his break depends on your state as his string ends.**
  - Target state 1 is "guarding" (inferred live in L81, [Sir Alonne's moves](sir-alonne-moves-pc.md), and read in the code since).
  - The others are 2 rolling or backstepping, 3 in a hit reaction, 7 down, 13 held in a grab, 14 holding someone in one, and 17 the
    animation state HitBack (read in the code, 26 Dec 2026).
  - So being hit is among them, and attacking isn't. That could explain the report "back to back unless hit". Live test L84 is
    set up to check it.
- **Onlookers.** When he's an onlooker (`f5070`, 野次馬中か), the top of his loop circles (【LIB】取巻行動) instead of
  attacking. The game ranks everyone going for you, mostly by distance, and lets them attack while their weights fit a budget
  (read in the code, 27 Dec 2026). Each Drakekeeper weighs 50, if the row used is LogicComParam 330010 (their logic script's number). Then
  two of them always may attack, a third about 78 % of the time and a fourth about half the time, rolled again every 15 s. Hitting an
  onlooker brings him in for at least 10 s.

## 5. What being hit does

- **The damage reaction.** When `f5202` (ダメージからのリセットが実行されたか "has the reset from damage run") is
  set, his target routine (ターゲット行動：両手鎚, PC `g2147483597`) runs 【LIB】ダメージ行動：Comパラ優先 "[LIB] damage
  action: Com param priority" (PC `g2147483638`) with argument 0. It rolls 0-30 and branches on `f5090(1)`
  (行動優先取得 "get action priority"):
  - **4**: a dodge on 22-30 when `f5022` (回避タイプ取得 "evade type") is 1, 2 or 3 (`5221`, 【攻撃】ランダム回避_角度指定
    "random evade, angle given"), else a turn on 15-30 (【LIB】近距離行動：左右旋回 "close-range action: turn left or
    right"), else nothing;
  - **1**: a turn on 23-30;
  - **2**: a turn on 10-30;
  - **0**: nothing.

  `f5090(1)`'s value for him wasn't found. (His EnemyParam +0x40 is 15000. The community
  definition calls that field `logic_com_id`, but the exe uses it as a DeadTypeParam id, so it says nothing about his AI:
  errata E-155.) The routine's guard-and-back-off branch (【LIB】防御後退行動) needs argument 1, and only the sword
  and shield routine (PC `g2147483601`) passes 1. So the hammer Drakekeeper never uses it.
- **The setup for that reset** is `1:5230(1, 6)` (【攻撃】ダメージ下位ロジックリセット設定 "damage lower-logic reset
  setting"), run the first time a weapon state starts (when shared flag 2 is still 0). Its arguments weren't decoded.
- **This routine doesn't run on an ordinary hit** [code, 26 Dec 2026]. `f5202` is set by `140426fc0`, which needs the hit
  to give a reaction, and ordinary hits give him reaction 0 (section 7). So he dodges or turns only after a hit that does,
  such as a posture break. Not tested in the game.
- **Other damage checks** only wake him up or react to particular attacks:
  - damage taken (`f5201`, 被ダメージ量) wakes him (logic 【LIB】上位：起動条件, PC-only behaviour `g110`);
  - being hit by any bullet (`f5009(5)`; it read "damage of type 5" here until 26 Dec 2026, errata E-159) sends him to 【LIB】遠隔攻撃対応 "response to ranged attack" when your weapon is a
    ranged one (`f5103`). It also wakes him, and pulls him out of the logic's no-target, search and
    return-to-generator routines;
  - object and map damage (`f5212`, `f5213`) breaks off his circling, walking and spacing routines.
- **Low health.** While targeting, his weapon state sets shared flag 6 to 37 whenever his HP reading (`f5200`,
  ＨＰ取得) is 40 or under, and back to 0 above that. Neither of his two scripts reads flag 6. Other scripts weren't
  searched.

## 6. What was searched

- **Both PC scripts in full.** Every call to these was checked: the damage functions `f5009`, `f5201`, `f5202`,
  `f5212` and `f5213`; the combo count `f5008`; the timers `f2` and `1:2`; the NG-cycle multiplier `f5101`; and
  `f5200`. The NG-cycle multiplier scales how long he spaces, circles and turns after a hit, not his attacks.
- **No speed command.** Every command the two scripts call was listed (banks 1 and 5; bank 6 calls sub-routines and
  bank 7 returns from them). None applies a SpEffect or sets a speed. Command names come from the PS3 Scholar `.edd`
  files.
- **Builds.** Five routines were paired by content (`esd.pair`, `esd.aligned`) and are line for line the same in PS3
  v1.00, PS3 Scholar and PC: the hammer attack and target routines, the combo routine, the combo watcher and the damage
  reaction. `ai_compare_pc.tsv` puts the script's own v1.10 → PC changes in states 10, 20, 50, 60 and the PC-only
  wake-up `g110`. State 50 has two of those changes: an extra argument to the return-home routine, and setting flag 7
  to 61 while targeting. Vanilla PC 1.12 and the Network Test weren't read.
- **Not read:** his animation events (TAE), which could apply effects inside an animation, and other enemies'
  scripts (for shared flag 6).

**What would settle it live:** set up as L84 (`Testing\L84 Drakekeeper breaks and posture`), not yet run. It logs
fights with `movelog_pc.py`: never hitting him, hitting him once per string, and swinging without touching him. It
compares how many parts each string reaches and the gaps between strings.

## 7. What staggers him

The author asked: does any hit stagger him, or does it take a certain amount of poise damage? Neither. Code and his
params give this:

- **Poise plays no part.** His EnemyParam `stat_poise` (+0x118) is 0 (regen 1.47). More to the point, his common row
  makes ordinary hits give no reaction whatever his poise.
- **His common row has `damage_action_state` 1.** EnemyCommonParam 331000 is shared by all four Drakekeepers. Its byte
  +0x70 is 1 (SmithBox DS2S name). When he spawns, `0x14030dce0` (ledger `ChrDownActionCtrl_Create`) adds 1 to status
  counter +0x5E8 for state 1 (code).
- **The counter stays up.** I scanned the exe for the offset 0x5E8. The
  other writes it found are of two kinds:
  - TimeAct and damage-event windows that take back only what they added: each decrement is guarded by its own
    open flag or end marker;
  - stores into other objects: `0x14034b101` is an 8-byte timer store; `0x140080394` and `0x1401137c6` weren't traced.

  So the counter stays at 1 or more for as long as he lives. That it never drops is an inference from this scan.
- **What the counter does.** ApplyHitReaction (`0x140136570`) decides a plain hit's reaction (hit kind 1). It does
  this only while the victim is alive (character slot +0x1B0 = HP above 0, `0x140314440`). Counter +0x5E8 gives
  reaction 0, unless the attack's DamageCtrlParam `stagger_mode` (+0x02) is 2. Reaction 0 is also what a non-player
  gets when its poise holds (code). So however much poise damage an ordinary hit
  does, it doesn't stagger him.
- **The way through is posture.**
  - Hits still take posture off him under +0x5E8. Only +0x5EC (state 2) stops that (ApplyHitResult `0x140136220`).
  - When a hit takes his posture to 0 or below, the posture ctrl flags a break (`0x1401468e0`, `0x140146910`).
  - The reaction for that same hit is decided after its result: RunHit calls slot +0xF0, then +0x80. The decision
    finds the break flag (`0x14030dca0` returns the posture ctrl) and gives reaction 10, before the counter test.
  - The next frame, posture refills to full and the flag clears (`0x140146920`).
  - What reaction 10 looks like in the game wasn't traced. His common row's `stance_break_anim_speed` 0.8 and
    `stance_break_anim_wait_speed` 2.0 (SmithBox names) hint at a "stance break" animation. That's a guess from the
    names.
- **His posture numbers.**
  - EnemyParam 331031: `stat_posture` 4400 (+0xFC). It regenerates at `stat_posture_regen` 2.2 (+0x100) times the
    frame time, so 2.2 a second if that time is in game seconds (the unit is inferred).
  - A second pair, +0x104 = 1467 and +0x108 = 2.2 (unnamed `Unk36` / `Unk37`), replaces them while status counter
    +0x614 is set. Posture refills to the new max when it switches. What raises +0x614 wasn't traced.
  - An equipment term (chr+0x398 vtable +0x1F8) is added to the max. It wasn't read.
- **How much posture a hit takes.** For a player's hit, FoldHitMultipliers (`0x1401373b0`) multiplies DamageCtrlParam
  `posture_damage` (+0x14) by:
  - the attacker's slot-45 factor, which is 1.0 for a player (`0x140380390`);
  - a value from the hit (+0xC8), and two percent-table entries, one for the attacker and one for the victim
    (`FUN_140164b40` / `FUN_140164c00`). None of these three was decoded.

  Then co-op scaling applies (ChrMultiplayParam, ×1.0 solo, ledger `140139340`), and the distance cut (+0xB4, up to
  −70 %). Over the 3,949 weapon-move cells of the community poise sheet (first damage row each), `posture_damage` runs
  0 to 68, median 18. For example: Dagger 1h R1 5, Bastard Sword 1h R1 24, Large Club 2h R2 #1 68.
- **So if the undecoded factors are about 1,** breaking 4400 takes about 65 of the heaviest hits. That's far more
  than his HP lasts (1370 in NG), so in practice ordinary hits would never stagger him. That last step rests on the
  undecoded factors and isn't established.
- **Other routes, not checked:**
  - `stagger_mode` 2 attacks. Among the poise sheet's weapon moves there's one: Channeler's Trident 2h R2 #1. Spells,
    bullets and other attackers weren't counted.
  - Parries. These are another hit kind, and that path wasn't traced for him.
  - Backstabs and ripostes.
  - Guard breaks: his +0xED is 0, and the counter blocks them as well.
- **He isn't unusual.** The same `damage_action_state` 1 is on 51 EnemyCommonParam rows. Among placed enemies
  (`enemy_placements_pc.tsv` names) that includes the giants, Old Knights, Ironclad Soldiers, the Ogre, Iron
  Warriors, Primal Knights, Sanctum Knights, Ruin Sentinels, the Pursuer, the Smelter Demons, Sir Alonne and most
  other bosses.

**Live check:** L84 part B, not yet run. It hits him with a heavy weapon while logging his posture (character +0x1B8,
the same offset the Practice Tool panel reads) and his reaction. He should take no reaction until his posture reaches
0.

## 8. Sources

- Scripts: PC `ezstate\ai331000.esd` and `ai330010.esd`, dumped with `Research\DS2 Network Test\tools\esd.py`
  (corrected comparisons, 3 Dec) through a scratch wrapper that kept the sub-routine ids. PS3 v1.00 and PS3 Scholar
  `ai331000.esd` for the build check. Routine, function and command names: PS3 Scholar `ai331000.edd` and `ai330010.edd` (`edd.py`).
- Params: PC `regulation\EnemyParam.param` (331031), `EnemyComboBehaviorParam.param` (330040), `EnemyCommonParam.param`
  (331000), `DamageCtrlParam.param`, `LogicComParam.param`.
- Code (PC 1.0.3.0): the decompiles named in section 7, plus capstone reads of the exe for the posture ctrl
  (`0x140146820`-`0x140146ad0`) and the 0x5E8 scan. Functions are in the ledger (`pcsotfs`, 14 Dec).
- Weapon posture values: worked out per weapon, joined to PC
  `PlayerDamageParam` → `DamageCtrlParam`.
- Placements: `enemy_placements_pc.tsv` and `unused_attacks_pc.tsv`.
- Related: [the Pursuer's curse shots](pursuer-curse-shots-pc.md#9-why-the-guard-and-poke-sometimes-stops-early-combos-50-51) section 9 and `alonne-combo-length.md` (the same combo watcher).
