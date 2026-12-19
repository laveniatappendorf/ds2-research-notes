# Parrying below a weapon's or shield's stat requirements (PC Scholar 1.0.3.0)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

2026-12-05. The question: what happens to parry frames when you don't meet the requirements of the shield (or weapon)
you parry with? Code: PC Scholar 1.0.3.0 `DarkSoulsII.exe` in Ghidra. Params: the PC Scholar regulation. Times are
**60 fps frames of real time from the clip start** unless a line says otherwise. Nothing here is live-tested yet.

## Answer

- **The window keeps its share of the animation.** The parry flag goes up when progress through TimeAct event 1220
  reaches `1 - parry_frames_duration` (WeaponParam +0x74) and comes down at the event's end (`14016cd70`). No stat,
  requirement or stamina term enters that test. **Confirmed in code.**
- **An unmet requirement slows the animation instead.** Attack animations play at `Attack_SwingSpeed`, which is the
  motion row's start-up speed inside the AttackSpeedControl event-150 stretch and its recovery speed inside 151
  (`14035d580`). `140393350` multiplies those speeds by `1 - penalty` of PlayerLackOfStatsParam rows 7 (攻撃アニメ速度
  開始部, wind-up) and 8 (攻撃アニメ速度 終了部, recovery). It does this on the spell branch (SpellParam +0xE0 / +0xE4,
  traced by emulation for the cast-speed check) and on the weapon branch: when the record has no spell row
  (`[rec+0x70] == 0`), it reads `[rec+0x60]+0x08` / `+0x0C` and joins the same penalty code at `1403933b2`.
  **Confirmed in code** (`141afd0dc`, `trace_140393350.txt`). That `[rec+0x60]` is the WeaponAttackMotionParam row
  rests on its offsets matching `startup_speed` / `recovery_speed` in our paramdef: **inference**.
- **Penalty sizes** (PlayerLackOfStatsParam, dev row names): row 7 is 10-40 % and row 8 is 10-30 %, as
  min + (max - min) x shortfall, so even 1 point short costs the full 10 % minimum (`1403811f0`: the min applies as soon
  as the shortfall is above 0). Low stamina adds its own term from the rows' stamina columns (row 7 0-30 %, row 8
  0-20 %). What fills the record's +0x20 / +0x24 (the stamina inputs) for a parry wasn't traced.
- **Where the shortfall comes from.** `FUN_14034a980` fills a per-slot cache for both hands' three slots (plus one more
  record per hand): each 0x48-byte record gets Weapon_LackFraction_All (STR / DEX / INT / FTH, STR halved for grip
  states 2 / 3) at +0x38, StrDex at +0x3c and IntFth at +0x40, from that slot's WeaponParam row. Shields are
  WeaponParam rows, so they're in it. **Confirmed in code.** The speed code picks the record of the hand named by the
  attack record's first field (`(rec[0] != 0) - 2`, the same hand formula the window code uses) and reads its +0x3c,
  the STR / DEX value. That the reader's records are the same layout as the writer's (so +0x3c is STR / DEX) is an
  **inference** from the matching id-at-+0 / empty-is--1 pattern. That a left-hand parry names the left hand wasn't
  traced: **inference**.
- **That parries take this path** rests on data: every parry is a WeaponAttackMotionParam row, and all six parry
  animations sit under `Attack_SwingSpeed` with 150 / 151 events in `c0001.nmb`
  (`Graphs\Sheet checks\parry-framedata\REPORT.md` 5.1). How a parry's attack record is built wasn't traced, and the
  speeds were live-checked for swings only.

### What it does to each parry animation

Where event 1220 sits against the speed stretches (30 fps frame units, `nmb_tracks_parry_7builds.txt`,
`tae_parry_anims_pc.txt`):

| Animation | Used by (examples) | 150 (wind-up) | 1220 (window, before trimming) | 151 (recovery) | Window length under requirement |
|---|---|---|---|---|---|
| 44010290 | Buckler, parry shields 1h | 0-13 | 7-14 | 20-30 | longer: most of it is in the slowed wind-up |
| 45010290 | 1h shields | 0-10 | 5-12 | 16.5-25 | longer, by how much of the trimmed window is before 10 |
| 21010290 | Parrying Dagger | 0-9 | 5-10 | 20-25 | longer |
| 27010290 | (not looked up) | 0-9 | 6-10 | 13-25 | longer |
| 32030290 | Demon's Great Hammer 2h | 0-18 | 10-20 | 23-45 | longer |
| 45030290 | every shield 2h | 0-10 | 13-18 | 20-30 | **unchanged**: the window sits between the stretches |
| 29020290 | (no clip in the network) | | 5-10 | | not modelled |

Model: `parry-framedata\game_model.py`'s timeline with the motion row's speeds x (1 - row 7) and x (1 - row 8), full
stamina. Script: `tools\parry_lack.py <WeaponParam id> ...` (the change is two multiplications in `timeline`).
**From the data and code; not live-tested.**

| Parry | Case | Window opens | Window | Total (to roll gate 30) |
|---|---|---|---|---|
| Buckler 1h (d 1.0) | met | 13.6 | 14.0 | 79.6 |
| | 1 point short (10 % / 10 %) | 15.1 | 15.3 | 84.7 |
| | half short (25 % / 20 %) | 18.1 | 18.0 | 93.1 |
| | all short (40 % / 30 %) | 22.6 | 22.0 | 105.2 |
| Large Leather Shield 1h (d 0.765) | met | 13.0 | 10.7 | 59.7 |
| | 1 point short | 14.5 | 11.5 | 63.8 |
| | all short | 21.7 | 15.2 | 80.2 |
| Drangleic Shield 1h (d 0.68) | met | 14.2 | 9.5 | 64.0 |
| | all short | 23.7 | 13.2 | 86.2 |
| Any shield 2h (45030290, e.g. Large Leather) | met | 27.9 | 7.7 | 84.6 |
| | all short | 41.0 | 7.7 | 108.4 |
| Parrying Dagger 1h (d 1.0) | met | 9.7 | 10.0 | 62.2 |
| | all short | 16.2 | 15.3 | 79.4 |
| Demon's Great Hammer 2h (d 0.45) | met | 38.2 | 10.3 | 96.9 |
| | all short | 63.7 | 14.4 | 144.8 |

"All short" means a shortfall fraction of 1.0, which needs the stat at or near 0 against the requirement; it bounds
the effect. The live-checked window shows one more flag frame than its length (Buckler 14.0 -> 15 frames,
parry-framedata REPORT 4.5).

So: **no parry frames are lost.** One-handed, the window gets longer in real time (it opens later and the parry ends
later). Two-handed shield parries keep the same window and only get later and slower. Weapons and shields work the same
way; the differences come from where each parry animation's window sits.

### Not changed by a shortfall (code read)

- The parry test itself (`ChrDamageActionCtrl::CheckParry`, `140139f40`, and the facing test `140144b00`): no stat
  term found.
- The shield's guard penalties (rows 4 / 5 / 6, stability, block cut, guard regen; `Research\DS2 Scholar PC\wiki\Blocking.wiki`)
  act on blocking, not on the parry.

## Leads, not findings

- **The cache may go stale.** The shortfall is cached per slot by `FUN_14034a980`, called from five places
  (`14008c700`, `14008e350`, `1400975b0`, `14037d1f0`, `14037d380`; what triggers each wasn't read). If a stat edit
  doesn't rerun it, the old shortfall stays. That could be why L02's 19 Nov run saw the same cut at 1 and 10 points
  short; whether the attack-power cut (row 0) reads this cache wasn't traced.
- Row 9 (ガードアニメ速度 構え部, raising guard slower) wasn't looked for in code.

## What would settle it

A live run of `Testing\L69 Parry timing 60 fps` (Buckler 1h, `hitlog_pc.py` column `pw`) once with every requirement
met and once with STR below the Buckler's requirement, after a reload so the cache refreshes. The model says the flag
should go from 15 frames to about 16-17 at 1 point short, opening about 1.5 frames later.

## Related

- `Graphs\Sheet checks\parry-framedata\REPORT.md` (the window rule, the speeds, the timeline model)
- `@In\cast-speed--spell-swing-speed-windows.md` (rows 7 / 8 on the spell branch)
- [Armour requirement penalties](armour-requirement-penalties.md) (PlayerLackOfStatsParam rows and dev names)
- `Testing\L02 Unmet stat requirement penalty` (the attack-power and stamina side, live)
