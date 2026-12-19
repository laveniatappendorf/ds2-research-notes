# Sir Alonne's moves: the range slash, the parry counter, the kick, the beam and every attack recorded (PC Scholar 1.0.3.0, live 24 and 30 Nov 2026)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

**Questions.**
1. Attacks 5, 6 and 7 are on his AI's list but seem to have no animation of their own. What are they?
2. His pause-slide-slash varies in start time, speed and distance. Is it one move stretched to fit, like
   [Aava's leap](aava-leap-distance.md), or several?
3. Turning and running away when he winds up that move always works. Why, and when does he stop tracking you?
4. His "parry": he holds his sword out, and if you attack he knocks you down and stabs you. Forced with a practice
   tool, he knocks you down with no stance. What is it?
5. Attack 13 looks like a slower copy of a move he uses often, but no render shows the other one. Which is it?
6. His beam shows two or more beams on screen. Can more than one hit you?
7. What sets off the counter, and when does he take the stance?
8. When does he kick?

**Answers.**
1. **The delayed copies of the range slash.** Attacks 5, 6 and 7 play exactly the same animations as 14, 18 and 19,
   with the same hitbox settings and damage. Only the wind-up is slower: 70 % speed against 110 %.
2. **Both.** Six attack numbers play one move. His AI picks one of three animations by your distance (close 14,
   middle 18, far 19). Each animation blends a short and a long slide by your distance, set up the same way as
   Aava's leap. On top of that, about one time in three he uses the delayed copy (5, 6, 7).
3. **He commits to your distance the instant he launches forward.** Up to then he re-reads it; after that the slide
   is fixed, and the close and middle versions have a longest slide they can't exceed. In 12 run-aways with no roll,
   the gap while the slash could hit was 3.6-8.4 m and he never hit; his slash reaches about 2.5 m. He stops turning
   about 0.2 s into the slash.
4. **A grab thrown from a guard stance.** The counter (attack 17) is set up as a grab, the same way as his dashing
   lunge (16). The stance is a separate part of his AI: he takes it now and then, and throws the counter only if you
   act within 3 m in front of him. A tool that swaps his attack ids skips the stance, so a forced 17 grabs at once.
5. **The slash that opens his sideways combos (54 and 56).** It is the same animation bone for bone, used on its own
   with a slightly slower wind-up. The renders only show it inside the combo clips.
6. **No: one beam, one hitbox.** The beam is attack 20. It fires one bullet, and in 17 beams there was never a
   second one. The extra beams on screen are effects. One roll through the first beam is enough.
7. **A parryable attack of yours, while your HP is at or under 60 %.** He only takes the stance while your HP is at
   or under 60 %. In it, a light or heavy attack within 3 m set off the counter 6 times in 7 (the miss came near the end of
   the stance); a jump attack, which can't be parried, never did (0 of 2); walking up and standing there didn't
   either (0 of 2). Using an item ended the stance with an ordinary attack instead. He turns to keep you in front, so
   you can't get round his side.
8. **Only while you hold your guard up within 5 m.** He kicked 4 times while you guarded close and never in 333 picks
   with your guard down. The kick breaks your guard, and the grab follows (4 of 4).

**How this was found.** Two recorded fights in the Boss Arena on 24 Nov 2026: 23 minutes of ordinary fighting, then
a shorter run that forced the four attacks the first never showed (4, 13, 17, 19). A recorder logged each attack his
AI chose, when his hitboxes came out, the player's distance and angle from him, both health bars and the player's
rolls, on the same clock as the video. That was read alongside his AI script, animation network, time-acts and
params. Each claim below is tagged **(live)** when the fights showed it and **(files)** when it rests on the game
files. The logs, videos and clips are kept with the source notes, not on this site.

Questions 6-8 come from a second session on 30 Nov 2026 (live test L81), in the Boss Arena with the same recorder
plus a frame-by-frame log of every hitbox, the player's hit model, HP, roll invincibility and guard. The player was
held at 1 HP with the Practice Tool for the counter takes, and kept at full HP for the rest. Times are wall-clock
seconds on the recorder's clock unless they say otherwise. Dev names are the routine names in his PS3 Scholar AI
script (`ezstate\ai680000.edd`; the PC and PS3 Scholar scripts are identical), and the English glosses are ours.

## 1. The range slash: six attack numbers, one move

He pauses, slides forward and slashes upward. He doesn't use it when you're right next to him. The further away you
are, the later the slash comes and the further he slides, and during the pause he keeps adjusting to how far away you
are. About one time in three he holds the pause for roughly half a second longer.

| How far away you are | Usual version | Delayed version (about 1 in 3) |
|---|---|---|
| Close (about 4-11 m) | attack 14, hits about 0.95 s after he starts | attack 5, about 1.4 s |
| Middle (about 11-15 m) | attack 18, about 1.05 s | attack 6, about 1.6 s |
| Far (about 15-25 m) | attack 19, about 1.25 s | attack 7, about 1.85 s |

Times run from his choice of attack to the moment his hit can land **(live)**: medians over 15 / 5 / 4 / 5 / 3 picks.
The far usual version was only recorded forced at close range (1.26-1.38 s, 3 picks), and the files predict 1.23 s.

- **One set of animations, two speeds (files).** In his network (c6800), each of AttackCategory 5, 6 and 7 has its own
  state machine, but its distance blend and play-speed nodes are identical byte for byte to those of 14, 18 and 19. They play `a65_14_1010`,
  `a65_18_1010` and `a65_19_1010` and their `_L` partners. In the behaviour params, each pair differs only in the
  damage id (1680011x0 against 1680006x0, rows identical apart from the id) and in `attack_speed`: 0.7 against 1.1.
  For 7 against 19, `recovery_speed` also differs (1.0 against 1.4). The game plays a clip at `attack_speed` while
  morpheme event 150 runs, which here is the wind-up (the first 0.83 s of clip time).
- **How he picks a version (files, live).** His AI script (`ai680000`, the group that requests these six ids) does
  nothing under 4 m; 4-11 m gives 14, 11-15 m gives 18, beyond that (up to 25 m) gives 19. Then a 1-100 roll of
  1-35 (35 %) swaps in the delayed copy (`f1(0) >= 0 && <= 35`; read as 1-34 before the 3 Dec decoder fix, E-104). In the 23-minute fight every pick fell inside its band (14 at 5.8-10.8 m, 5 at
  7.0-10.8, 18 at 11.6-12.6, 6 at 11.1-13.9, 7 at 15.8-19.4), and the delayed copy came 13 times in 32 (41 %).
- **How far he slides (files).** Each animation is a Blend2 of a short and a long clip on `Target_Distance`: fully
  short at 7 / 10 / 16 m, fully long at 12 / 18 / 30 m (close / middle / far). The `TD` event track (event 125,
  re-reading `Target_Distance`) covers the same 0.83 s as the wind-up, as on Aava's leap. Alonne's animation exports
  carry no forward movement, so the slide's length in metres wasn't measured from the files; the fights give the gap
  instead.

### Turning and running

**When he commits (live).** In all 32 picks he started moving forward within 0.07 s of the end of the wind-up, the
moment the distance stops being re-read (the recorder samples the distance about every 0.05 s). From that launch on,
the usual and delayed copies are identical:

| Attack | Distance fixed | Starts moving (median) | Slash from | Launch to slash |
|---|---|---|---|---|
| 14 | 0.76 s | 0.75 s | 0.96 s | 0.20 s |
| 5 | 1.19 s | 1.18 s | 1.39 s | 0.20 s |
| 18 | 0.76 s | 0.76 s | 1.02 s | 0.26 s |
| 6 | 1.19 s | 1.23 s | 1.46 s | 0.27 s |
| 7 | 1.19 s | 1.23 s | 1.82 s | 0.63 s |
| 19 | 0.76 s | not seen | 1.23 s (files) | 0.47 s |

**What running did (live).** Every range slash in the fights, by what the player did during the wind-up:

| During the wind-up | Times | Gap while the slash could hit | Hit |
|---|---|---|---|
| ran, no roll | 12 | 3.6-8.4 m | never |
| ran, then rolled | 2 | 1.8-3.4 m | never |
| held or came in, rolled | 15 | 1.1-2.4 m (one at 3.4) | 4 times |
| held, no roll | 3 | 3.6-5.2 m | never |

All four hits came with the player 1.1-2.4 m from him, so the slash reaches about 2.5 m. Running put the player
1.5-5.5 m further away by the time he launched, and he never made that up.

- **The delay doesn't matter if you run until you see him launch.** The delayed copy only gives you longer to run
  before he commits. The delayed close and middle versions missed by more (6.1-8.4 m) than the usual ones (3.6-5.8 m).
- **The way to get caught is to stop too soon**, for example after the usual wind-up when it's a delayed one. He then
  commits to where you stopped.
- **The far version adapts the most.** Its slide keeps growing up to 30 m, so running gives him a longer slide
  rather than taking him to his limit. Its two run-aways still fell 4.0-4.6 m short.
- **Rolling has to be timed per version.** From the wind-up, the slash comes between about 0.95 s and 1.85 s. From
  the launch it is about 0.2 s for the close version, close to a reaction time, so a roll has to anticipate, and that
  is what the delayed copies catch.

**Turning (files; read as degrees per second, which the fights agree with).** Time-act event 280100 for the close
usual version, in real time:

| From the start | What he's doing | Turning |
|---|---|---|
| 0-0.36 s | wind-up | 180 |
| 0.36-0.79 s | late wind-up | 60, then 30 |
| 0.79-0.96 s | launch | a snap, 270 |
| 0.96-1.19 s | slash | 180, then 45 |
| after 1.19 s | recovery | 0 |

The delayed copies follow the same pattern 0.43 s later; 18 and 19 snap at 300. A sidestep late in the wind-up is
caught by the snap; about 0.2 s into the slash he stops turning, so he stays facing where he slashed. Live, the player
stayed within about 15 degrees of his front through every wind-up, and after a roll past him the angle opened to
60-120 degrees within a second without him following.

## 2. The parry counter is a grab

Now and then he holds his sword out in a guard stance for a few seconds. If you act while you're close and in front
of him, he answers with a counter that works as a grab: if it connects he knocks you down and stabs you. The catch
itself does no damage.

- **A grab in the game's terms (files).** The counter swing's damage row, EnemyDamageParam 168000910, has
  `grab_param_id` set (168000910). Among his attacks only the dashing lunge (16, row 168000810) is set up the same
  way; every other hit has -1. The swing does 0 damage (`damage_0` 0, `damage_mult` 0); the damage (876 base) is in
  the follow-up row 168000920, which uses the same DamageCtrlParam row (590030200) as the lunge's follow-up. In the
  network, AttackCategory 17 plays `a65_17_1010` and switches to `a65_17_1020` on the morpheme message
  `CatchAttack`. It doesn't use the player-style parry. For how grabs land against rolls, see
  [grab timing](grab-timing-pc.md).
- **The stance is its own part of his AI (files).** Routine `g2147483634`, dev name パリィブレイクスタブ "parry-break
  stab": "parry" is the developers' word, though the counter plays out as a grab.
  - **Taking it:** after one of his attacks, with you 3-7.5 m away, his script checks `f7023() <= 60` and then rolls
    15 % for the stance. The dev name of `f7023` is 目標のＨＰ％取得 "get target's HP %", so the check is **your HP
    at or under 60 %** (read as `< 60` until the 3 Dec decoder fix, E-104; whether `f7023` gives a whole percent
    isn't read). (This note first called it "meaning unknown"; the name and the 30 Nov run below fill that in.)
    Searched: the PC script calls the stance routine once, and that call is reached only through this check.
  - **Holding it:** a random 4-6 s (AI timer, game seconds), unless something ends it sooner.
  - **The counter:** checked first, after at least 1 s in the stance, with you within 3 m and within 45 degrees of
    his front, target states 0 and 19 passing, and `f5093` (ターゲットを投げることが可能か "can the target be thrown").
  - **What ends it sooner:** you over 7 m away after 4 s; target state 5, 7, 13, 14 or 15; or two more checks
    (`f5201(6) >= 1`, and `f5900(4)` from 38 to 40; not read. Until the 3 Dec decoder fix these read as `> 1` and
    `== 39`, E-104). All but the 7 m one wait for the stance's first second. None of the
    states has a label.
- **Forcing skips the stance (live).** A tool that swaps the attack id he asks for turns every attack of his into 17,
  so the counter comes straight away: 0.18 s from his choice to the catch (11 picks), with no stance and no attack
  from you.
- **In the fights (live).** He never took the stance in the 23-minute fight. In the second run he took it twice and
  threw the counter both times; neither caught the player. In both, the player's HP was at 1.
- **The HP gate holds (live, 30 Nov).** At full HP: 108 picks, 35 of them with you 3-7.5 m away, 33 of those with
  your HP over 60 % (at least 986 of 1643) through the 2 s before; no stance and no counter. If HP didn't matter, a 15 % roll each time
  would leave a 0.5 % chance of none. (Your distance at his next pick stands in for the distance when his last attack
  ended.)
- **What sets the counter off (live, 30 Nov).** One action per stance, with the player held at 1 HP, within 3 m and
  in front of him:

| Your action in the stance | Can it be parried? (DamageCtrlParam byte +3) | Takes | Countered |
|---|---|---|---|
| Light attack: Rapier one-handed; Craftsman's Hammer two-handed, and its two-handed running attack | yes (0) | 5 | 4 |
| Heavy attack: Craftsman's Hammer, one- and two-handed | yes (0) | 2 | 2 |
| Jump attack: Rapier; Craftsman's Hammer | no (1) | 2 | 0 |
| Walk up and stand, guard down | | 2 | 0 |
| Throwing knife | | 1 | 0 (the stance ended) |
| Lifegem | | 1 | 0 (the stance ended) |

  - Each take is a stance seen on the video and an action that started within 3 m of him. Three more that started
    3.0-3.5 m away are left out (a jump attack, and two of the Rapier's one-handed R2, which is a guard-break move
    rather than a heavy swing). Which move was used comes from its damage id in the hitbox log.
  - The counter was requested 0.10-0.19 s before your weapon's hitbox came out, during your wind-up. Counters came with
    you 1.5-3.0 m away and 24-43 degrees round his front. In the two that the author described, it knocked the player down
    and stabbed.
  - The one light attack not countered started about 5.3-5.8 s into the stance, near the end of its timer; he made
    an ordinary attack 0.17 s after it began, most likely because the timer ran out first.
  - Both jump attacks hit him (342 and 349 HP), and he answered with an ordinary attack 0.10 s after each hit.
  - So target states 0 + 19 pass for attacks that can be parried and not for one that can't: **state 19 reads as
    "the attack can be parried"** (inferred from these takes; state 19 has no label, and in all 528 PS3 Scholar AI
    scripts it only ever appears beside state 0, 194 of 194 uses).
- **Items end the stance (live, one take each).** A throwing knife and a Lifegem each ended the stance about 1 s in,
  with an ordinary attack (a hop away; a combo) at about the moment the item use began: 0.54 s before the knife's
  hitbox appeared, and 0.72 s before the first tick of the heal. That fits one of the unlabelled target states that end
  the stance after its first second; "using an item" is a candidate, not shown.
- **You can't get round his side (live).** Aiming to attack from more than 45 degrees round him, the player was
  turned to every time; both tries became counters from in front (24 and 36 degrees). Standing "square in front" by
  eye read about 40 degrees round his front on the recorder's angle (from his forward axis), so his stance pose is
  turned from his facing.
- **What the stance looks like (live).** Upright, sword held low and level in front of him. A frame with the sword
  raised often comes about 1 s before it. One stance ended 2-3 s after the held pose first showed, shorter than the
  4-6 s timer, so the timer may start before the pose is reached (not pinned).
- **A second guarded routine (files, a lead).** Routine `g2147483637`, dev name 間合い行動 "spacing behaviour",
  raises his guard with `1:5206(1, 0)` (the stance uses `1:5206(1, 1)`) and walks or circles for a random time. It
  has no counter. Several times the author saw him start what looked like the stance and drop it after a moment; some of
  those may be this routine. Not checked on video.

## 3. Attack 13 is the opener of combos 54 and 56

- **The same animation (files).** AttackCategory 13 plays `a65_13_1010`. Its bone rotations match `a65_15_1010`
  exactly (0.0 degrees mean difference over the clip), the first part of action 15, which opens combos 54 and 56
  ([the combo table](unused-attacks-pc.md)). The renders show it only as the start of those combo clips.
- **Timing (files, live).** The wind-up runs at 0.65 for 13 and 0.8 in the combos. Live, 13's hit came 0.88 s after
  his choice (9 forced picks) against 0.84 s for 56 (22) and 54 (16).
- **How often (live).** He never chose 13 on his own in the 23-minute fight, while 56 and 54 were among his most
  frequent attacks.
- **Open.** In an earlier practice session with no recorder running, a much quicker version was seen fairly often.
  Nothing recorded matches it. The state machines of 13 and 15 both hold a dash clip (`a65_13_1011`) that goes into
  the slash on the morpheme message `Combination`; a dash into the slash would show no wind-up.

## 4. The kick

Attack 4 is a kick **(live)**. Its damage row (168000710) puts a sphere on dummy point 5, where the other rows
compared (610, 810, 910, 1110, 1210) put a capsule on the sword's dummy point 100 **(files)**. He never chose it on his own in the 23-minute fight.

- **When he kicks (files).** Routine dev name 行動４：前蹴り "action 4: front kick". The kick's only caller is set
  in the first check of each attack pick (`g2147483642` s2 → s20, shared flag 7 = 40), which passes when you're
  within 5 m, target state 1 passes, a 1-100 roll comes up 1-40 (40 %; read as 2-39 until the 3 Dec decoder fix, E-104), and the kick is off cooldown (`f5091(4)`,
  行動が実行可能か "can the action be performed"; the cooldown's length isn't read). Searched: the PC script, for calls
  to the kick routine and for where flag 7 is set to 40.
- **Only with your guard up (live, 30 Nov).** He kicked 4 times, each with the player's guard up at his pick and
  through the second before (the guard flag was logged every frame). With the guard down he never kicked: 0 in 333
  picks made with the player within 5 m, over the whole session (and 0 in 179 attacks on 24 Nov). So **state 1 reads
  as "guarding"** (inferred; it has no label, and the same check alone gates `ai150000`'s 連続攻撃：ガードブレイクスタブ
  "chain attack: guard-break stab" and `ai650000`'s action 18 front kick).
- **How often (live, one session).** 4 kicks in 32 picks made with the player guarding within 5 m (12.5 %), under
  the 40 % roll. Some of those 32 aren't separate checks (a hop chained straight into a combo), and the check runs when
  he chooses, sometimes before he closes in, while the recorder has the distance at his attack request; so 12.5 % is a
  floor. 13 of the guarded close picks came 19.5-71 s after the previous kick without one, so a cooldown alone doesn't
  explain the gap.
- **It breaks your guard (live).** The player's guard flag dropped within 0.05-0.08 s of the kick's hitbox coming
  out, all four times, with no HP lost. In the files, its knockback (EnemyDamageParam 168000710, `knockback_amount`)
  is 1.5, against 8.0 for his big swings (168000610, 168001110), so it leaves you close. Its `poise_damage` (9999 in
  DamageCtrlParam 768000080) is no different from theirs (768000070).
- **The grab follows (files, live).** In his attack routine (`g2147483641`, dev name 攻撃行動：STEP1 "attack action
  STEP1"), the kick's branch is the only one of its 16 attack branches that can go straight on to another attack: once
  the kick is over, if target state 16 passes, it runs the grab, dev name 行動１６：踏み込み突き（投げ） "action 16:
  stepping-in thrust (throw)". That is why the grab looks like a thrust. Live, all 4 kicks were followed by the grab
  request 1.96-1.99 s after the kick's, with the player's guard broken in between; the author had also seen it 4 times out
  of 4 in unlogged practice. So **state 16 reads as "guard broken"** (inferred; no label). The grab caught once in the
  four.
  - His target-behaviour routine (`g2147483643` s11) has a second, general follow-up: after any of his attacks, if
    target state 15 passes, one 1-100 roll of 1-45 (45 %) sends the grab when you're within 4 m in front (1-40 sends the
    range slash at 6-10 m, 1-35 at 10-14 m, 1-30 at 14-25 m). Until the 3 Dec decoder fix these read as 2-44 and
    2-39 (E-104). That one can follow any attack.

## 5. How often he used each move (live)

From the 23-minute fight, 179 attacks. One player and one fight, so a rough guide only: how often he uses each move
depends on how far away you keep. Names come from the author's guide (the combos checked by hand in the game) except for
0, 13 and the range slash's other ids, which keep working names.

| Attack | Name | Times |
|---|---|---|
| 0 | Crouch, high jump, sideways landing (no hit) | 38 |
| 14, 18, 19 / 5, 6, 7 | The range slash, usual / delayed (the guide's Jump Back & Upward Slash; the jump back is attack 0) | 32 (19 / 13) |
| 56 | Horizontal slash > Jump Back > Thrust | 22 |
| 52 | Downward slash > Downward slash > pause > Horizontal slash | 16 |
| 54 | Horizontal slash > Thrust > Horizontal slash | 16 |
| 9 | Jump Back & Forward Thrust | 14 |
| 16 | Grab | 14 |
| 50 | Downward slash > Horizontal slash > Thrust | 8 |
| 55 | Downward slash > Horizontal slash > Jump Back > Thrust | 8 |
| 53 | Jumping attack | 6 |
| 51 | Downward slash > Upward slash | 3 |
| 20 | Beam attack | 2 |
| 4, 13, 17 | Kick / Guard Break; lone sideways slash; Parry | 0 |

His AI can choose 20 attack numbers. A 21st, 15, only plays inside combos 54 and 56. With the forced run, every one
of the 20 was recorded, and a clip of each was cut from the videos. The developers' names for each are in §9.

## 6. The beam is one bullet (attack 20)

He swings and sends a blade of light down the arena. On screen it looks like several beams; only one can hit you.

- **It's attack 20, not 13 (files).** EnemyBehaviorThirdParam 680000 group 1 (attack 20) has the sword's damage row
  168001310 (follow-ups 168001312 and 168001313) and bullet 168001311. Dev names: 攻撃：行動２０：逆払い（光波ブレード）
  "action 20: backhand sweep (light-wave blade)", and 攻撃：行動０→行動２０：ブレード光波 "action 0 → action 20: blade
  light wave". Attack 13 has no bullet; its routine is 行動１３：水平払い "action 13: horizontal sweep".
- **One bullet (files).** Its animation (time-act 65201010) has one bullet event, at 1.500-1.633 s clip time, beside
  the sword's hit window at 1.433-1.667 s. EnemyBulletParam 168001311 shoots once, with no child bullets, at 30 m/s for
  up to 3 s, without homing. Its damage row, 168001311, is 584 base.
- **One hitbox per beam (live, 30 Nov).** 17 beams, forced with the Practice Tool: 17 bullet hitboxes, one per beam,
  never two alive in the same frame (11,906 frames logged). The bullet's hitbox is a capsule 0.6 m in radius and
  1.2 m long. Standing in its path 5-20 m away, the player lost HP once per beam, the same amount each time (10 of
  10). Rolling through it did no damage and nothing hit afterwards (4 of 4): the bullet passed through the player
  during the roll's invincibility.
- **What you see.** In slow motion with hitboxes drawn, the author counted four beams: two main ones, a short tail that
  comes out quickly and fades, and a trailing echo that appears half way along the one with the hitbox. Only that one
  ever had a hitbox. The rest are effects (effect id 8449 on the bullet; what it draws wasn't read).
- **Up close, the sword and the beam can both hit (live).** About 1 m from him, the sword's swing and the bullet both
  landed: once as two hits 0.035 s apart, once as one combined drop in a single frame.
- **In free play** he chose 20 twice in the 23-minute fight, from 11.6 and 14.6 m; both times the recorder saw
  exactly one bullet.

## 7. The dashing grab buffs him

- **A buff after a grab that catches (files).** When his dashing grab (16) catches you, its follow-up animation
  (`a65_16_1020`) hits Alonne himself with damage row 168000000, which applies SpEffect 96800000: x1.35 on rate slot
  25 (the attack multiplier, read the same way as the Brightbug's) for 60 s game time. The counter (17) doesn't apply
  it.
- **Seen live (30 Nov).** That self-hit appeared 8 times, each 3.34-3.64 s after a grab swing: 8 of his 41 grab
  swings that evening caught. On the video he glows red afterwards. How much his hits grew wasn't measured.

## 8. Two more gates in his AI (files)

- **The leaping slam (combo 53) only while his own HP is at or under 60 %.** His attack pick (`g2147483642` s6) offers
  53 only when `f5200() <= 60` (read as `< 60` until the 3 Dec decoder fix, E-104). Dev names: 5200 ＨＰ取得 "get HP", and 5209 ＨＰ取得絶対値 "get HP (absolute)", so 5200
  reads as a percentage (inferred from the pair). On 24 Nov he picked it 6 times at 9-61 % of his HP (the 61 % one
  isn't explained). On 30 Nov his HP never went below 74 % (7478 of 10140), and he never picked it in 498 picks.
- **The hop back is attack 0, its own move.** Routine 攻撃：行動０：跳躍で後退 "action 0: jump back". Two routines
  chain it into another attack: 行動０→ブースト攻撃 "action 0 → boost attack" (the range slash, called with a 4-25 m
  band) and 行動０→行動２０ (the beam). On 24 Nov, 19 of the 32 range slashes came 1.5-1.6 s after an attack 0.

## 9. The developers' names for his attacks (files)

From the routine names in his AI script (PS3 Scholar `ai680000.edd`; the PC script is the same). Where the name
carries the attack number, that gives the id; for the combos, the id is the number the attack routine passes to each
(`g2147483641` s2-s8). English glosses are ours.

| Attack | Dev name | Gloss |
|---|---|---|
| 0 | 行動０：跳躍で後退 | action 0: jump back |
| 4 | 行動４：前蹴り | action 4: front kick |
| 9 | 行動９：バックステップ＆急接近突き | action 9: backstep and rush-in thrust |
| 13 | 行動１３：水平払い | action 13: horizontal sweep |
| 16 | 行動１６：踏み込み突き（投げ） | action 16: stepping-in thrust (throw) |
| 17 | パリィブレイクスタブ | parry-break stab (the stance and counter) |
| 20 | 行動２０：逆払い（光波ブレード） | action 20: backhand sweep (light-wave blade) |
| 5, 6, 7, 14, 18, 19 | ブースト攻撃 | boost attack (the range slash) |
| 50 | コンボ１：振り下ろしコンボ | combo 1: downward-cut combo |
| 51 | コンボ２：振り下ろし派生コンボ | combo 2: downward-cut, derived combo |
| 52 | コンボ３：振り下ろし（強）コンボ | combo 3: downward cut (strong) combo |
| 53 | コンボ４：大ジャンプ振り下ろしコンボ | combo 4: big-jump downward-cut combo |
| 54 | コンボ５：逆払いコンボ | combo 5: backhand combo |
| 55 | コンボ６：振り下ろしコンボ派生 | combo 6: from the downward-cut combo |
| 56 | コンボ７：逆払いコンボ派生 | combo 7: from the backhand combo |

So 55 and 56 are named as offshoots of 50 and 54, which fits §5's grouping of 50 / 51 / 55 and 54 / 56.

## Not checked

- The much quicker version of 13 seen in practice.
- Whether the guard stance also cuts the damage of your attack before the counter (one heavy attack took 72 HP off
  him during the stance, against about 345 for a jump attack; different moves, so only a lead).
- Which target state ends the stance when you use an item, and the meanings of states 5, 7, 13, 14 and 15.
- How long the stance lasts on screen against its 4-6 s timer (one ended 2-3 s after the held pose showed).
- Whether the "spacing" routine (`g2147483637`) is what looks like a stance dropped after a moment.
- The kick's cooldown, and its rate per check.
- How much the grab buff adds to his hits.
- Why the delayed middle slash (6) lands up to 0.1 s later than the files predict at 11-12 m.
- How far each slide goes in metres.
- The original release and the console versions.

## Related pages

- [Aava's leap](aava-leap-distance.md): the same `Target_Distance` blend and event 125.
- [Parries and ripostes](parry-and-riposte-pc.md): his one parryable hit (the leaping slam, attack 12) and why he
  can't be riposted.
- [Grab timing](grab-timing-pc.md): grabs against rolls.
- [Unused enemy attacks](unused-attacks-pc.md): which combo plays which action, his included.

## Data reference

- AI script `ai680000`: the six range-slash ids are requested only in group `g2147483627` (`1:5204(5 / 6 / 7 / 14 /
  18 / 19, 0)`), called as `(65, 4, 1, 25)`; the stance is group `g2147483634` (`1:5206(1, 1)` on entry, the counter
  is `1:5204(17, 0)`), entered from `g2147483643` (3-7.5 m branch, roll 41-55 of 100; 40-54 before the 3 Dec decoder fix, E-104); the dump hides which group a
  call goes to, so the stance's numbers assume the call `(6, 4, 7, 1, 3, 3, 1, 45)` from that branch.
- 30 Nov additions (from a dump of the PC script with the real sub-routine ids, kept with the source notes):
  stance gate `g2147483643` s4 (`f7023() <= 60`) → s8 (roll 41-55) → s17; stance exits in `g2147483634` s2; kick
  check `g2147483642` s2 → s20 (flag 7 = 40), kick branch `g2147483641` s9 → s12 (grab) on `f5050(16)`; general
  follow-up table `g2147483643` s11; spacing routine `g2147483637`; 53's gate `g2147483642` s6 (`f5200() <= 60`).
- Comparisons re-read on 3 Dec 2026 with the fixed `esd.py` (errata E-104: 0x91 `<`, 0x92 `>`, 0x93 `<=`, 0x94 `>=`,
  from the PC interpreter). Changed here: the kick roll 1-40, the follow-up rolls 1-45 / 1-40, the stance roll 41-55,
  the delayed-copy roll 1-35, and both 60 % gates now include 60.
- Beam: EnemyBehaviorThirdParam 680000 group 1; damage rows 168001310 / 312 / 313 (sword), 168001311 (bullet);
  EnemyBulletParam 168001311; time-act 65201010. Grab buff: damage row 168000000 → SpEffect 96800000.
- Live test L81 (30 Nov): its run sheet, hitbox and move logs, and the list of videos are kept with the source notes.
- Network c6800: AttackCategory 5 / 6 / 7 -> state machines 532 / 544 / 556 (Blend2 542 / 553 / 565); 14 / 18 / 19 ->
  690 / 773 / 785 (Blend2 700 / 782 / 794); 17 -> 756; 13 -> 672; 15 -> 702.
- Behaviour row 680000: 5-7 = EnemyBehaviorParam groups 6-8; 13, 14, 17, 18, 19 = EnemyBehaviorSecondParam groups 4,
  5, 8, 9, 10. All six range-slash groups use EnemyAttackMoveParam 1010.
- Time-acts `c680000_pl`: 65141010 / 65181010 / 65191010, hit windows (event 2200) 1.033-1.233 / 1.100-1.300 /
  1.467-1.667 s clip time.
