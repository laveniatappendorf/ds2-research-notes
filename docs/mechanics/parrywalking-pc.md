# Parrywalking on PC - where it stands, 22 Nov 2026

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

PC Scholar of the First Sin 1.0.3.0 (Steam), offline, with vanilla PC 1.02 / 1.04 / 1.12 for comparison. This is
the current state in one place. The dated detail, the logs, the video offsets and every idea that was later dropped
are in `parrywalking-pc.md`; where the two disagree, this file wins.

**Status.** The mechanism was read in the exe on 21 Nov and **confirmed live on 22 Nov** (three logged and recorded
runs, 22 grabs, 6 parrywalks). Why the hold lasts about 30 s at any frame rate was read in the exe the same day
and the 60 fps half checked live. **The 30 fps run is still to do.**

## In one paragraph

A riposte is run by a record in the game's grab manager. Once the record is locked in, it keeps the player's
gravity (and the rest of the riposte's suppression) switched off and holds the enemy down. Normally the riposte
animation ends it: animation event 170 (`AttackMasterBind`) clears a byte on the player (`T+0x28D`), the manager
sees that and tidies up both sides. In a parrywalk the jump replaces the riposte animation before that event can
clear the byte, so the record stays locked in. The player walks about with gravity off and the enemy stays pinned
until the manager's own safety limit releases both after **30 s of game time**.

## How it is done

- **Moon Butterfly Skirt or Wings.** They drop the jump's minimum speed from 4.4 to 1.0 m/s (`SpEffectArmor`
  event `10:0`, six floats at `T+0x3A4`-`+0x3B8`, gate bit 5 of `T+0x4B8`), so a walking jump is allowed.
- **Walk forward and press jump and riposte together.** Macro that works: L3 + R1 down together, R1 up at 94 ms,
  L3 up at 125 ms. Standing still gives a plain riposte (the jump never fires).
- **The frame that matters.** Every parrywalk so far (12 of 12 over two days) locked in on the **5th game frame**
  after the record was created. Failures lock in on frames 0-4 and end exactly 6 frames in, when the jump takes
  over the animation. Among attempts where the jump fired, frame 5 sorted parrywalk from failure 68 times out of
  68. It does not separate a parrywalk from a plain riposte (those lock in on frames 4-7), and *why* frame 5 is
  not yet explained: the buttons are not logged.

## Confirmed live, 22 Nov

| what the code says | what the logs show |
|---|---|
| The record sits in state 3 (locked in) for the whole hold | Yes, in every parrywalk |
| The player's `T+0x28D` is never cleared | Reads 1 throughout |
| The end handshake never starts | `r_11` / `r_12` stay 0 |
| No hit limit applies | Hit counter `r_cnt` reads -1 in every grab |
| The release is the 30.0 s check | Ends on the first frame past 30.0 (last value 29.9997 / 30.000) |
| The victim is held by the same record | Held byte `+0x298` 1 throughout; knock-down timer reached 26.9 s against a 2.0 s threshold without firing; sits up one frame after the release |
| A plain riposte ends by the manager's own check | Within one frame of `T+0x28D` clearing, handshake still 0 |

The victim's own timer does not end the hold (the theory from 21 Nov is dead): it was blocked, not counting down.

## Why about 30 seconds, at any frame rate

Each frame the manager adds the frame's time step to the record's timer, and releases a locked-in record once
the timer passes **30.0** (10.0 in the earlier states). The step comes from the game's frame timer
(`FUN_140b4a380`):

- the measured frame time, **averaged over 3 frames** and **clamped to 1/60-0.05 s**;
- the game's own 60 fps cap sleeps when frames run fast, and **leaves that sleep out** of the measurement;
- a fixed-step switch exists (`app+0x158`) but only a developer menu sets it, and retail removes that menu.

Live read on 22 Nov (`tools\frametimer.py`): fixed-step switch 0, mode 1, **step 0.01667 on all 174 frames
sampled**, measured work 0.76-1.73 ms a frame, 59.49 fps.

| frame rate | step per frame | frames to 30.0 | hold, wall clock |
|---|---|---|---|
| 60, the game's own cap, fast PC | exactly 1/60 | 1800 | **30.26-30.38 s measured** (the cap overshoots: 16.82 ms frames, so the game runs ~1 % slow) |
| 30, external cap (driver, RTSS) | ~1/30, wobbling a little | ~900 | **~30 s, predicted** |
| 20-60 | the measured frame time | 30 / step | ~30 s |
| under 20 | 0.05 (clamped) | 600 | longer, predicted: 40 s at 15 fps (the whole game slows down) |

- **The community's "28 seconds" is this 30 s limit.** Timed from where a normal riposte would have finished
  (~2.3 s in), it comes to about 28 s. There is no 28 anywhere in the game, and the 28.000 s seen on 21 Nov was a
  coincidence.
- **Why 30 fps feels easier, an inference only:** if the trick needs things to land on particular frames, each
  frame lasts 33 ms instead of 17 ms, so the window for a human roughly doubles. The 30 fps run can test it; the
  lock-in should come on about frame 2-3 there.

## What ends it early

- **An area unloading the victim.** Grabs 9 and 14 ended at the same spot, about (61, -239) on the test route,
  from different starts and 51 / 65.5 m from the victim. The victim stopped resolving one sample before the
  cleanup ran, and in grab 14 all 13 enemies the logger knew went at once. It is *where* you walk, not how far,
  which also fits the short holds of 21 Nov.
- **Touching the floor does not end it.** Grab 20 walked onto rising floor and held the full 30 s with height
  frozen at 1.695; the legs follow the ground through foot placement while the body cannot rise (the crouch
  look). Grab 9 was held 1.15 m inside a raised floor and pushed out on top in one frame at the release. The
  community's "floor collision cancels it" matches what players see, but the cancels logged were the area edge.
- **Other exits in the code, not seen in a parrywalk:** the player taking a damage animation (`T+0x7E6`), bit 36
  of `T+0x4C8`, or the victim's held byte clearing.
- **Not explained:** grab 10, which ended on raised floor at the held height, 18 m from the start, with no victim
  data.

## By build

| build | locked-in timer | limit |
|---|---|---|
| vanilla 1.02, 1.04 | counts down from 10, skipped once locked in | **none** (125.6 s hold on 1.02, probably ended by a hit) |
| vanilla 1.12 | counts up, 30.0 | 30 s |
| Scholar 1.0.3.0 | counts up, 30.0 | 30 s |

The roll form (roll, then attack ~67 ms in) works on 1.02. 1.04 added TimeAct event types 2106 and 260005 to the
four long rolls only, which is probably the roll fix; not tested live.

## Corrected along the way

- "The 28 s is stored somewhere" - no; it is the 30 s limit.
- "The victim's knock-down timer ends the hold" - dead, live on 22 Nov.
- "1800 frames, not 30 seconds; the step is fixed" (22 Nov, earlier) - wrong. The step is the measured frame time;
  it is exactly 1/60 only because this PC is faster than the game's cap. Corrected after the author pointed out that
  30 fps players do not report holds twice as long.
- "1.04 fixes nothing" - the jump form was being tested; 1.04 fixed the roll form.

## Seen, not measured

- An aggroed enemy did not attack during a hold, and the author walked through its upper body (no character
  collision).
- Victims sat at 1 HP in every tracked hold.

## Next

0. **30 fps run.** The NVIDIA cap did not take on 22 Nov; try adding `DarkSoulsII.exe` by hand in the driver
   settings, or RTSS. Check with `tools\frametimer.py` before recording (expect ~30 fps and a step near 0.033).
   Expect ~900 game frames, ~30 s, lock-in on frame 2-3, and compare the success rate with the 60 fps runs.
1. **The area edge without a parrywalk:** walk past where grab 14 ended and back, and watch `n_ctrls`.
2. **Grab 10 again:** a parrywalk onto raised floor at the held height, with the victim tracked.
3. **A hit during a hold.**
4. **Vanilla 1.02, run 5** (no limit there: stand safe, then take a hit).

