# Which stat sets each bonus, and how long buffs last (PC Scholar 1.0.3.0, 2026-12-23)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

Question: which stat does the game read for each attack bonus and defence, how does a buff's duration grow with
Intelligence or Faith, and how does duration gear combine?

**In short**

- Fire uses the average of INT and FTH, dark uses the lower of the two, and Mundane uses your lowest stat.
- Most weapon and body buffs last longer as INT or FTH rises, in a straight line between a floor and a cap that belong
  to each spell.
- Duration gear multiplies. All four Northwarder pieces with Lingering Dragoncrest Ring +2 make a buff last x1.699 as
  long.

Each point says what it rests on: **[code]** read in the game's code, **[data]** read in its files, **[live]** timed in
the game.

## 1. The stat behind each value

**[code]** Read in the PS3 1.00 stat builder. **[data]** The table that links stats to values
(`RelatePhysicalStatToLevelStatParam`) is the same in all 17 retail builds compared, PS3 1.00 to PC Scholar. PC
Scholar's own code was read for the cast speed and Agility rows, and does the same.

| Value | Level it's read at |
|---|---|
| Strength / Dexterity bonus | STR / DEX |
| Magic bonus | INT |
| Lightning bonus | FTH |
| Fire bonus | (INT + FTH) / 2, rounded down |
| Dark bonus | the lower of INT and FTH |
| Mundane | the lowest of the nine stats |
| Physical defence | (END + VIT + STR + DEX) / 4, rounded down |
| Magic, lightning, fire and dark defence | the same stats as the matching bonus |
| Cast speed | (2 x ATN + INT + FTH) / 4, rounded down |
| Agility values | (3 x ADP + ATN) / 4, rounded down |

- The switch for the single-stat rows (STR, DEX, magic, lightning) didn't decompile, so those four are read from the
  pattern of the table's numbers. The averages and lowest-stat rows are read directly.
- **[data]** Strength, Dexterity and Lightning share one curve, the same at all 99 levels. So do poison and bleed.
- **[data]** The innate magic, fire, lightning and dark defences share one curve too. The status screen's table goes 60,
  140, 180 and 200 at levels 10, 20, 60 and 99. PS3 1.00 to 1.03 and PC up to 1.02 have a different one: 50 at level 1,
  87 at 20, 120 at 30.
- **[data]** For physical defence, the status-screen table and the table the stat builder reads aren't quite the same:
  the second is 1 higher at 45 of the 99 levels. Damage uses the stored one (code, traced 24 Dec for L49; not live).

## 2. Buff durations

**[code]** For a buff that scales:

    duration = base x (min + (stat - floor) / (cap - floor) x (max - min)), held between min and max

Below the floor the duration is flat, and above the cap it stops growing. **[data]** The numbers are in each spell's
script in `SpEffectSpell.emevd`:

| Buff | Stat | Floor | Cap | Base | Multiplier | At the floor | At the cap |
|---|---|---|---|---|---|---|---|
| Magic Weapon | INT | 10 | 15 | 90 s | x0.7 to x1.5 | 63 s | 135 s |
| Great Magic Weapon | INT | 10 | 27 | 90 s | x0.3 to x1.2 | 27 s | 108 s |
| Crystal Magic Weapon | INT | 14 | 42 | 90 s | x0.3 to x1.1 | 27 s | 99 s |
| Strong Magic Shield | INT | 10 | 27 | 30 s | x0.7 to x2 | 21 s | 60 s |
| Hidden Weapon | INT | 10 | 21 | 90 s | x0.85 to x1.25 | 76.5 s | 112.5 s |
| Cast Light | INT | 10 | 21 | 45 s | x0.75 to x1.5 | 33.75 s | 67.5 s |
| Hush | INT | 10 | 22 | 90 s | x0.65 to x1.25 | 58.5 s | 112.5 s |
| Fall Control | INT | 10 | 22 | 90 s | x0.65 to x1.25 | 58.5 s | 112.5 s |
| Unleash Magic | INT | 29 | 87 | 60 s | x0.5 to x2 | 30 s | 120 s |
| Dark Weapon | INT | 10 | 24 | 90 s | x0.3 to x1.1 | 27 s | 99 s |
| Numbness | INT | 21 | 61 | 20 s | x1 to x4.5 | 20 s | 90 s |
| Great Magic Barrier | FTH | 14 | 42 | 90 s | x0.2 to x1 | 18 s | 90 s |
| Perseverance | FTH | 10 | 25 | 60 s | x0.65 to x2 | 39 s | 120 s |
| Sunlight Blade | FTH | 18 | 54 | 90 s | x0.3 to x1.1 | 27 s | 99 s |
| Denial | FTH | 14 | 44 | 240 s | x0.25 to x1 | 60 s | 240 s |
| Resonant Flesh | FTH | 10 | 30 | 60 s | x0.9 to x3 | 54 s | 180 s |
| Resonant Weapon | FTH | 12 | 36 | 60 s | x0.3 to x1.2 | 18 s | 72 s |

Resonant Flesh and Resonant Weapon are shown at their longest base time. Each has shorter ones as well: 50, 40 and 30 s
for Flesh, 30, 20 and 10 s for Weapon. They look tied to how many souls are paid, but which payment gives which wasn't
traced.

**[data]** Two miracles go up in steps instead:

- **Magic Barrier:** 60 s, then 70 / 80 / 90 / 95 s from FTH 10 / 14 / 24 / 34.
- **Sacred Oath:** 40 s, then 45 / 50 / 60 / 65 s from FTH 15 / 20 / 25 / 35.

**[live]** Crystal Magic Weapon lasted 27 s at INT 10, 12 and 14, and 63 s at INT 28, as the table predicts.

**[data]** These numbers are the same in PS3 1.08 to 1.10, PC 1.04 and 1.12, and both Scholar editions. In PS3 1.00 to
1.03 and PC up to 1.02 the durations are fixed and no stat changes them. PS3 1.04 to 1.07 weren't checked, and neither
were PC 1.05 to 1.11.

## 3. Duration gear

**[data]** What each piece does:

| Piece | Duration |
|---|---|
| Northwarder Hood | x1.05 |
| Northwarder Robe | x1.025 |
| Northwarder Manchettes | x1.10 |
| Northwarder Trousers | x1.025 |
| Lingering Dragoncrest Ring / +1 / +2 | x1.15 / x1.25 / x1.40 |

**[code]** The pieces multiply with each other and with the stat multiplier. The game keeps one running factor, rebuilds
it every frame from what you're wearing, and applies it when the buff starts. Vanilla PC 1.12 works the same way.

**[live]** Magic Weapon at INT 16:

| Worn | Duration |
|---|---|
| nothing | 135 s |
| Manchettes | 148.5 s |
| all four Northwarder pieces | 163.8 s |
| ring +2 | 189 s |
| Manchettes and ring +2 | 207.9 s |
| all four and ring +2 | 229.3 s (x1.699) |

Only Magic Weapon was timed with gear. **[code + data]** The other buffs in section 2 carry the same switch that lets gear
extend them, except Sacred Oath, which has no such switch and stays at its own duration.
