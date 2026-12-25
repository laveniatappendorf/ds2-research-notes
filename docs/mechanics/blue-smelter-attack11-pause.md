# Blue Smelter Demon: why the pause before the overhead slam changes

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

**21 Nov 2026, desk check; live-checked 19 Dec 2026 (below)** (PC Scholar 1.0.3.0 regulation, `c3050.nmb`, `c305000_pl.tae` / `c305020_pl.tae`,
`ai305001.esd` / `ai305011.esd`). Asked: the blue Smelter's sword-overhead, pause, slam (attack 11, clip
`DS2 Boss Move Renders\out\c3050\c3050_a65_11_1010_Attack_11_1_1.webm`) has a pause that varies; the red one's does
not seem to. RNG, decided in advance, or a reaction to something?

**Answer: it changes with his phase, not with a dice roll.** Before he sets himself alight the wind-up plays at
x1.1; after, at **x1.6**. The red Smelter goes from x1.1 to only x1.2, which is why his looks steady.

## Which rows the blue Smelter uses

Generator 905 in `m50_36_00_00` places EnemyParam **305200** with logic `ai305011` and behaviour script `ai305001`.
Its `behavior_param_id` (305020) has no rows; the rows come from its weapon slots, as for every boss checked so far:

| slot | EnemyEquipWeaponParam | behaviour row | when |
|---|---|---|---|
| 0 | 30520000 | 305001 | from the start (the StartUp animation 75017111 sets slot 0) |
| 1 | 30521000 | 305011 | after attack 2, the ignition: TimeAct event 2500 value 1 at 6.1 s |

The red Smelter is the same with 305000 / 305010.

## Attack 11's speeds

`EnemyBehaviorSecondParam` group 2 (attack 11):

| | start-up (wind-up) | recovery |
|---|---|---|
| red, unlit (305000) | 1.1 | 1.1 |
| red, alight (305010) | 1.2 | 1.2 |
| blue, unlit (305001) | 1.1 | 1.1 |
| **blue, alight (305011)** | **1.6** | 1.2 |

Of the ten groups in the two alight rows (305010, 305011), attack 11's is the only one whose speeds differ between
the two (14 is 1.2 on both, 15 is 1.0 on both, the rest 1.0). Checked 19 Dec 2026 by decoding all four rows.

## Where the pause sits in the animation

`a65_11_1010_Attack_11_1_1` is 160 frames at 30 fps. Its AttackSpeedControl window (event 150, the part the start-up
speed scales) covers frames **0-50**; the hit window is 54-60. Summed joint movement of the spine, right arm and
weapon bones drops to about a third from frame **33 to 50**: that is the held pose at the top. Then the arm whips
down from 51.

| | start to downswing (frames 0-50) | the held pose (frames 33-50) |
|---|---|---|
| unlit, both (x1.1) | 1.52 s | 0.52 s |
| red alight (x1.2) | 1.39 s | 0.47 s |
| blue alight (x1.6) | **1.04 s** | **0.35 s** |

So the blue Smelter's slam comes about **half a second sooner** once he is alight, the red one's about an eighth of
a second sooner.

## What it is not

- **Not a loop waiting on the player.** In the network attack 11 is one state (the animation plus the shared
  additive-turn layer) inside the AttackCategory_Ene 11 branch, the same under both weapon categories. No hold
  state, no message or control parameter that could stretch the top.
- **Not a dice roll on the pause.** The AI's random numbers pick *whether* he uses attack 11 and from how far
  (in his alight move list it is 50 / 50 between closing to 6.6 m or to 13 m), not how long it takes. Nothing in
  either script touches its speed.
- The blue one does react to you *during* the pause, but only by turning: his TimeAct turn rate over the held pose
  (1.2-1.467 s of animation time) is 45 degrees / s where the red one's is 0, and 180 against 120 before it. That
  changes where the slam lands, not when.

## When the switch happens

`ai305011` / `ai305001`: attack 1 comes once his HP is at or under 85 % or 30 s have passed (each check a 90 % roll,
1-90 of 1-100); attack 2, the ignition, once HP is at or under 65 % or 30 s after attack 1, on the same roll
(`f5200() <= 85` / `<= 65`. Corrected 3 Dec 2026: read as `< 85`, `< 65` and an 89 % roll before `esd.py`'s
comparison fix, errata E-104). So the moment he changes
over depends on your damage and a timer, with a little chance in it, but within each phase the pause is fixed.
(`f5200` = HP, as read for Aava.) The behaviour script has two move lists, picked by whether `f5100()` is zero.
Reading the non-zero one as the alight list is an inference: it is the one that uses attack 11 from up to 13 m,
which fits the fire wave attack 11 only fires when alight (bullet 130511111).

## Live check (19 Dec 2026, test L11)

PC Scholar 1.0.3.0 (Boss Arena copy, blue Smelter row 305200), Steam offline. The Practice Tool's move picker forced
attack 11 ("Always use this one"); `pcmem.py nodeath topup` kept the player alive. Timed with `movelog_pc.py` from the
attack request to the first live hitbox, wall clock (frame rate not checked; at 60 fps wall clock = game time). Logs:
`Testing\Completed\L11 Blue Smelter attack 11 pause\logs\RUN-SHEET.md`.

| Phase | Takes | Request to first hitbox |
|---|---|---|
| unlit | 6 | 1.693-1.725 s |
| alight (after his attack 2 at 86.7 % HP) | 4 | 1.213-1.237 s |

- The difference, **0.47-0.49 s**, matches the 0.474 s the speeds above predict (50 frames at 30 fps, x1.1 against
  x1.6). Within each phase the takes spread by only 0.03 s, so **the pause is set by the phase, not by chance**:
  confirmed.
- The hitboxes change with the phase too: unlit attack 11 uses EnemyDamageParam 130510110 / 130510111, alight
  130511110-130511115. So the alight weapon slot (305011) carries its own damage rows.

## Open

- The red Smelter control (x1.1 to x1.2) was not run live.
- What makes the alight rows 130511113 / 130511114 fire every 2-5 frames for about a second after the swing (a fire
  trail is a guess), and whether the "two levels of fire" the author saw are more than the one ignition (attack 2).
- `group_N_unk09` (0.1 unlit, 0.2 alight on both Smelters; game-wide 0 / 0.1 / 0.2 / 0.3 / 0.5 / 1.0) is not
  decoded. It reads more like a blend time than a random speed range, and it is the same on red and blue, so it
  cannot be the difference between them.

Scratch scripts for this check (not kept): `aidump2.py` over the two AI files, a TimeAct reader over
`tae_compare_pc.parse`, and a bone-movement pass over the exported glTF.
