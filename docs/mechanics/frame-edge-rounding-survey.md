# What else loses a frame at an exact frame edge? (PC Scholar 1.0.3.0, 23 Dec 2026)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

Desk study: code and data, checked against live logs already on disk. No new live run. Follows section 4b of
[how Agility becomes i-frames](agility-iframes.md).

## Short answer

**Yes. It isn't special to rolls.** Most on/off windows stored in the animation files (TimeAct events) shut by the same
rule: fixed i-frames, super armour, stamina-regen block, parry windows, weapon hitboxes and more. All 45,984 timed
events in the character animation files end exactly on an animation frame, so this is the normal case, not a rare one.

- **What is lost is one update of the game**, not always one animation frame: 1/30 s at 30 fps, 1/60 s (half an
  animation frame) at 60 fps.
- **Some windows get it back.** About a third are stored a hair early, so they open early. At normal speed those last
  exactly their length at 30 fps, and one update longer than it at 60 fps.
- **The biggest effect is on parries.** For any weapon or shield that uses only part of its parry window, the opening is
  also rounded, always later. These parries are up to 1.3 animation frames shorter than the plain sum says.
- **Agility i-frames lose slightly more.** Their test looks at the end of the step. At exactly 120 AGL and 60 fps the
  backstep loses two updates (20 of 22 game frames, live) and the roll three in all (31 of 34, live).
- **It does not apply to** hurtbox shape or position, falling, stamina and buff timers, hyper armour, or (from the code)
  the cancel and counter windows.

Labels: **code** = read in the exe; **data** = counted in the files; **live** = matches a log.

## What is proven, and what is still being tested (24 Dec 2026)

- **Proven in code and live (PC Scholar, 60 fps):** Agility i-frames on the roll and both backsteps, the backstep's super armour
  (110500), a full-length parry window (Buckler) and seven hitbox lifetimes.
- **Code and data only:** every other line in the list, including all parries that use only part of their window, the
  landing roll, and all 30 fps counts.
- **Further testing is planned:** parries at 60 fps (L69), i-frames counted on video with real hits (L108), the rest of the late-hit test (L109, parts B to D),
  the Network Test's counts (L110) and a true 30 fps run (L111). The rest of the list isn't covered by those.
- **Something else may still be at play.** Three other quirks are already known. Some windows open early, which gives a frame
  back. Hitboxes stay one game frame after their event, so attacks last a little longer. And a touch on the last protected
  frame sometimes lands on the next (2 of 12 hits in the 6 Nov logs), which costs the defender. The likely cause is in the code: a contact that has just ended is
  reported as "still touching" for one more update (`140bdd280`). Tested on its own on 27 Dec 2026 (L109, two enemies, one attack each, PC at 60 fps): 20 of 20. So read the counts as how long each *flag* is up, not as a promise about every hit.

## The rule

On each update the game rounds the old and new animation time to whole 30 fps frames, and always covers at least one
frame (`1404e4e20`, `1404e50a0`, `140b3f2c0`). An event is touched if that step overlaps it. Its "end" signal comes on
the update whose step *reaches* the end. What happens next depends on how the event's handler is written:

| Kind | How it works | Window of N animation frames, opened on time | Opened early (see below) |
|---|---|---|---|
| **On/off** | on at first touch, off at the end signal | 30 fps: N - 1. 60 fps: 2N - 1 game frames | 30 fps: N. 60 fps: 2N + 1 |
| **Set every update** | cleared each frame and set again while touched | N / 2N, nothing lost | N + 1 / 2N + 2 |
| **Agility i-frames** (110300) at ratio 1 | off when the step's *end* reaches the ratio | N - 1 / 2N - 2 | N / 2N |
| **Parry** (1220), share below 1 | on when the step's *start* reaches the opening point, off at the end signal | start rounded later, plus the end loss | same |

**Opened early.** Times are stored as 32-bit numbers. For some frame numbers the stored time is a hair below the game's own
value for that frame, so the event is touched one step sooner. It depends only on the frame number: 3, 6, 7, 12, 13, 14, 17,
19, 21, 23-29 and so on, 186 of the first 300. The opposite never happens at an end: 0 of the 45,984 ends are late.

**Windows that open with the clip.** The first animation frame gets one update at 60 fps, not two, so a window that starts at
frame 0 is one game frame shorter again than the table says (an on/off window 0-13 lasts 24 game frames).

**Other play speeds.** The counts above are for speed 1.0. In the simulation (0.7 to 1.5), an on-time on/off window still
loses about one update on average (0.8 to 1.0). The gain from an early start shrinks as the speed rises.

## The Network Test

The 2013 demo has the same edge rule but rounds more finely, to 1/60 s, and doesn't always look a whole frame ahead. None of its Agility levels
puts the roll or normal backstep on an exact edge, and its weapons all keep their full parry window. All of that is code and data, not live. See
[does the Network Test lose a frame too?](../network-test/frame-edge-rounding-nt.md).

## The list

n = events in `c000100_pl.tae` (player) and the other 231 `c*_pl.tae` files (enemies and other characters). "Early" = how
many open early. Every end is on an exact edge. Names are ours unless a source is given.

| Element (event) | Clock | Kind | Player n / early | Others n / early | Basis | Matters in play? |
|---|---|---|---|---|---|---|
| **Parry window** (1220) | TimeAct | parry for the player, on/off for enemies | 10 / 5 | 19 / 13 | code + data; share 1.0 live | **Yes, most.** See below |
| **Agility i-frames** (110300) | TimeAct | ratio | 9 / 4 | 8 / 0 | code + live | Yes: roll 17 -> 16 at 120 AGL (30 fps; 31 game frames at 60 fps, live) |
| **Landing roll i-frames** (140020, frames 0-13) | TimeAct | ratio | in the 9 | | code + data | Same: 13 -> 12 at 120 AGL (23 of 26 game frames at 60 fps, by the rule only) |
| **Fixed i-frames** (110100) | TimeAct | on/off | 87 / 27 | 662 / 164 | code + data | One update. 47 of the player's and 517 of the others' run to the clip's end, where the change of animation decides it |
| **Damage state by number** (110000) | TimeAct | on/off | 0 | 1,153 / 248 | code + data | One update on enemy armour and i-frames |
| **Super armour** (110500 / 110600) | TimeAct | on/off | 25 / 6 | 271 / 92 | code + data; backstep 110500 = 9 game frames live | One update |
| **Weapon hitboxes** (2200 / 2202 / 2204) | TimeAct, then physics | on/off | 639 / 402 | 5,319 / 3,324 | code + data + live | Mostly cancelled out. See below |
| **Bullets** (2300 / 2301) | TimeAct starts them | on/off | 631 / 291 | 1,094 / 652 | code + data | Length no. An early start fires one update sooner at 30 fps and two at 60 fps |
| **Stamina regen block** (101100) | TimeAct | on/off | 636 / 0 | not found by the scan | code + data | Regen starts one update sooner: too small to notice |
| **Gravity off** (280000), **lock-on** (2600), **ragdoll parts** (270000) | TimeAct | on/off | 3 / 0 (lock-on only) | 1,904 / 394 | code + data | No |
| **Hyper armour** (111900) | TimeAct | set every update | 136 / 11 | not found by the scan | code + data | **No loss** |
| **Part damage rate** (111000) | TimeAct | set every update | not found by the scan | 147 / 68 | code + data | No loss |
| **Cancel gates, counter window** (Morpheme, event 120 = counter) | animation network | see below | not counted | not counted | code | No rounding to 30 fps found |
| **Guard up** (+0x54C) | game time | counts up to a delay, then switches | - | - | code | No |
| **Falls** | game time + ground contact | fall timer and 0.5 m test each update | - | - | code | No |
| **Stamina pause, buffs, grab timers** | game time | count down to 0 | - | - | code | No |

### Parries

A weapon's `parry_frames_duration` (0 to 1, WeaponParam +0x74) keeps only the last share of the window. The game compares it
with the step's *start*, which is already rounded to a frame. So the window opens at the next whole frame at or after the
opening point, and still loses the end.

From the game's own parry data: 317 weapon and animation pairs play a parry with a window.
21 have share 0 (no window), 9 have share 1.0 and **287 are in between**, so nearly every parry in that table is affected.
Counts here are at speed 1.0:

| Parry | Window x share | Plain sum | Rule, 30 fps | Rule, 60 fps | Short by |
|---|---|---|---|---|---|
| Buckler, one-handed | 7 x 1.0 | 7 | 7 | 15 game frames (**live**, 85 windows) | longer by 0.5 |
| 27 medium shields, one-handed (Blue Wooden, Large Leather ...) | 7 x 0.765 | 5.36 | 4 | 9 | 0.9 |
| The same 27, two-handed | 5 x 0.765 | 3.83 | 2 | 5 | **1.3** |
| 59 weapons at 0.45, animation 32030290 (Claymore two-handed ...) | 10 x 0.45 | 4.5 | 3 | 7 | 1.0 |
| 54 weapons at 0.45, animation 45010290 | 7 x 0.45 | 3.15 | 2 | 5 | 0.65 |

"Short by" is in animation frames at 60 fps. An exact edge at the *opening* does no harm: it opens on time. Only one pair
has that (Watcher's Shield two-handed, 5 x 0.8).

This corrects our own 28 Nov note, which said the test isn't rounded and gave 8-9 game frames for the 5 x 0.765 parry
and 10 for the Claymore (errata E-125). **Not live tested for any share below 1.0.**

**Why the Buckler has an extra frame.** Its window is 7 animation frames, or 14 game frames at 60 fps, but it lasts 15 (live, 85
windows of 85). Two effects add up [code + data]:

- **+2 at the start.** The window starts at frame 7, stored as 0.23333333 s. The game's own time for frame 7 is a hair later
  (0.23333335 s), so the window opens one animation frame early.
- **-1 at the end.** The end signal comes on the update that reaches the end, as for every on/off window.

So the extra frame comes from the stored start time, not from the whole-number end that costs a roll its last frame at 120 AGL. That
end rule alone would give the Buckler 13. The Target Shield uses the same animation and share, so it should get 15 too (data, not live).

### Weapon hitboxes

The event loses its last update, but in the logs the hitbox itself stays in the world for one more game frame after the
event is off. So at 60 fps an on-time hitbox lasts its full length (2N), and an early one lasts one animation frame longer
(2N + 2). This fits the seven hitbox lifetimes checked: the Buckler parry's own hitbox, three from Sir Alonne, and three
from the Old Dragonslayer. That the extra frame comes from a queued removal is an inference (`140374790`, `1403749f0`).

294 of the player's 476 ordinary hitboxes (2200) open early. Whether a hit lands on a hitbox's first or last frame is
decided by the physics step ([hitbox timing](phantom-hitboxes-pc.md), [contact margin](contact-margin-pc.md)), not by this rule.

A few logged lifetimes on other enemies' damage ids (133001220, 133101211, 110201230, 130000002) don't match and weren't
explained.

### Where the rule doesn't apply

- **Hurtboxes.** The hit model follows the pose and moves with the physics step. No event we read times its shape or size.
  Events 270000 and the 290000 group switch collision on some characters (the 290000 group has 55 player events), by the
  rules above. What changes during
  i-frames is whether a hit counts, not the hurtbox.
- **Falls and landings.** The fall check (`140372620`) runs every update on game time and ground contact. The deadly fall
  time is compared with a running total, so at worst it is one update out. Landing recovery is a cancel gate (next point).
- **Cancel gates and counter windows.** These are Morpheme events on their own clock. The sampler (`140601ce0`) counts an
  event as present if either end of the update falls inside it, limits included. That can't lose the last update; it should
  hold about one update extra. Which end is old and which is new doesn't matter, as both get the same test (code, 26 Dec 2026).
  **The roll's log fits:** a 24-frame window should hold for 49 game frames at 60 fps, and the shortest ordinary roll-to-roll
  gap in the 30 Nov Sir Alonne logs is 49, 38 times. A plain 48 plus one update to
  start the next roll would give the same number, and the log can't tell the two apart.
- **Timers.** Stamina pause (`1403337e0`), buffs and grabs subtract game time and stop at zero. Adding up 32-bit
  numbers could cost or gain one update, but there is no animation-frame rounding.
- **Jumps.** The push comes 11 frames after the press ([baby jumps](baby-jumps-pc.md)). Which clock drives that isn't settled, so
  this survey can't place it.

## Worth a live test

1. **Trimmed parries (best value).** L69 already has the setups. At speed 1.0 the two versions differ clearly:
   Blue Wooden Shield one-handed should show **9** game frames (the old counting gives 11-12), and the Claymore
   two-handed **7** (the old note says 10). L69's predictions were updated to
   this rule on 23 Dec.
2. **Cancel gates.** L69 (a) counts window end to roll: 54 if the gate holds an extra update, 53 if not.
3. **30 fps.** All live checks are at 60 fps. One Buckler parry at a true 30 fps should show 7 frames, not 6 or 8.

## Limits

- PC Scholar 1.0.3.0 only. The step code is the same in PS3 v1.00 and the first PC release (agility note, 4b). The event
  handlers were not compared there.
- "Not found by the scan" means the 232 `timeact\chr\c*_pl.tae` files (28,892 clips, all 30 fps).
- Read in the PC code on 26 Dec 2026:
  - **111500** (status `+0x5C0`) switches off the character's *hitback* hitboxes, the second small shape an attack row has for
    bouncing off walls. The hit manager skips them while it's on. The damage hitboxes aren't touched.
  - **111600 / 111700 / 111800** set bits in the action flags at `[chr+0xC0]+0xF4`: 0x20 (hit now counts as a counter hit), 0x100
    (a hit that would land is guarded instead, at guard level 6) and 0x200 (hits are ignored, unless the damage row's `+0x65` bit 1 is set).
  - **120100** (status `+0x4D0`) lets the attack keep steering while movement input is otherwise held back. **120200** (`+0x590`) stops a rolling target
    from ending that: without it, a locked target that can't be hit while it dodges sets a "stop" byte. What an enemy does
    with its byte (enemy attack state `+0xF0`) was only followed as far as `1403a3950`, not read through.
- The three `+0xF4` bits are cleared on every animation update by `140322730`, which writes 8 bytes of zero at `+0xF0` (found
  26 Dec 2026; see `event-111800-and-interaction-protection.md`). The
  last three are on/off, so the rule applies (111500: 421 player events; 120100: 407; 120200: 348 player, 4,040 others).
- A window that runs to the end of its clip can be cut by the next animation before the rule matters.

## How it was checked

`Research\DS2 Scholar PC\tools\frame_edge_survey.py`: `check` (14 of 14 cases right: hand-worked ones and logged ones),
`scan` (the counts), `early` (the early frame numbers), `parry` (trimmed windows for any share). Functions read are in
the ledger under this note.
