# How the Looking Glass Knight picks his moves (PC Scholar 1.0.3.0, 2026-12-17)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

**The question.** "It feels like he does some combos a lot and others rarely. Ignoring positional moves, what are the chances of each?" Asked of a
modded version that keeps his AI scripts (L94 / L98). His picks are the game's own apart from the summon, so this holds for the original too, with that noted.

**Sources.** `ezstate\ai504000.esd` (attacks) and `ai504010.esd` (phases), read with `esd.py`; routine names from the PS3 Scholar `.edd` files, whose groups
pair one to one with PC's. All of it is [script], not counted in a fight.

## Summary

- **He isn't rolling dice for his main combos. He goes round a fixed list**, one step for each time he attacks you from the front.
- **The short-range swings are the ones he drops.** If you back out of reach before he starts, he throws a lunge or a lightning combo instead.
- **So the lunge (18) and, after the first phase, the lightning combos are what you see most.**

## Phases

| Step (dev name) | His HP |
|---|---|
| FirstStep | above 70 % |
| SecondStep | 70 % to above 40 % |
| ThirdStep | 40 % and below |

The summon is a separate timer in `ai504010` (group 11), not an HP trigger by itself: it can start once he's at 70 % HP or 30 s in, and other waits follow.

## Up close, in front (within 6 m)

The list position is shared flag 1 (`f5900(1)`), moved on by 攻撃成功フラグ操作 after each front attack. He keeps his place from one phase to the next.

| Step | The list | Share |
|---|---|---|
| First and Second | 51, 50, 54, 52, 53, then again | 20 % each |
| Third | each turn, a coin flip: that same list, or 55, 18, 55, 18, 56 | 55 and 18: 20 % each; 50, 51, 52, 53, 54, 56: 10 % each |

Between 6 and 9 m: 51, 50, **18**, 52, 53, 20 % each in every step.

**When he can't reach.** He has 1 to 1.5 s to get within about 4 m for 50-53 (6.4 m for 54). If he doesn't, he throws one of these instead:

| Step | 18 | 15 | 55 | 56 |
|---|---|---|---|---|
| First | 65 % | 35 % | - | - |
| Second and Third | 32 % | 8 % | 30 % | 30 % |

(30 % of these in Second and Third, and 70 % in First, come after a sidestep.) How often he fails to reach depends on you, so there is no single figure for a whole fight.

## Far away (over 9 m)

| Step | 18 | 15 | 55 | 56 |
|---|---|---|---|---|
| First | 36 % | 64 % | - | - |
| Second | 45 % | 55 % | - | - |
| Third, 9-12 m (a list, not a roll) | 40 % | 20 % | 20 % | 20 % |
| Third, over 12 m (a list) | 40 % | 20 % | - | 40 % |

## Never picked

11: two states would run it, and no condition in the script leads to either. 1 belongs to the online summon routine.

## How many hits of a combo

`f5008` (current combo count) reads 1 during the first hit: `140424fc0` returns the attack step, which starts at 0, plus one [code].

- **First step (50-53):** a coin flip. Half stop after hit 1, half after hit 2. A third hit never comes while he's above 70 % HP.
- **Second and Third:** all the way, unless you're out of range or behind him; 52 can also stop before its fourth hit in target state 3 (you're in a hit reaction; read 26 Dec 2026).
- **54-56** always run in full.
- Distance (4.9 to 6.6 m, by combo) and angle (over 150 degrees) stop any of 50-53 after the hit he's on.

## What ends the pause after an attack

TimeAct-style network event 102 in the recovery, and the recovery plays at the row's `recovery_speed`. Sir Alonne's log of 24 Nov fits: his attack 14 was
followed no sooner than 2.69 s, and the files put event 102 at 2.49 s. [one attack, inference] Within 6 m the script adds no wait of its own, only turning to face you
(up to 1.5 s). Over 6 m he walks for up to 3-6 s first.
