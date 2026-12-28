# Seven community claims checked (2026-11-02)

!!! warning "Status: Not yet rated"
    Not yet given a status. Treat as a research note and check anything you plan to rely on. See [status labels](../status-labels.md).

The author asked whether seven commonly repeated DS2 claims hold up. Checked against PC Scholar (exe 1.0.3.0, regulation
2.02) params, SpEffect*.emevd scripts, the player TAE and the exe code (headless Ghidra `script.cmd` with DecompRange /
FuncAt, plus capstone scans). Nothing was tested live. Verdicts: 1 true but not specific to guard breaks, 2 true,
3 mostly false, 4 plausible / not traced, 5 true, 6 true by the code (26 Dec 2026, not measured live), 7 effect real,
footstep link unproven.

## 1. Guard break "disables poise" (Gank Squad's Varg stunlocked)

The code explains the stunlock, but it is how every poise break works, not something special to guard breaks.

- ChrPoiseCtrl (vtable 0x1410bfc58): current poise at chr+0x218, floor +0x21c, max +0x220. Max = EnemyParam
  `stat_poise` (+0x118) + a virtual equipment term + two state terms (FUN_140145a40).
- Regen, FUN_140145ba0, runs every frame:
  - While byte [chr+0xb8]+0x7e6 is set, poise does not regenerate at all.
  - When that byte clears and poise is <= 0, poise snaps straight back to max.
  - Otherwise poise rises by EnemyParam `stat_poise_regen` (+0x11c) x dt. The +0x124 rate is used instead inside
    TAE event 111200 windows (counter +0x610), and poise refills to max when such a window opens or closes.
- The +0x7e6 byte means "in a hit reaction":
  - FUN_14013b4d0 sets it when a damage reaction starts.
  - TAE event 250 (0xfa, in FUN_140369890) holds it during damage animations.
  - FUN_14031c530 clears it every frame.
- So once poise is broken, it stays broken for the whole stagger. Every hit that lands before the target gets out of
  the stagger finds poise at 0 and staggers again. Leave a gap and poise comes back full at once.
- Gank Squad rows: Varg 863000 poise 220, Cerah 862000 66, Graverobber 864000 99. All three regen 0.33. Most enemies
  have poise 0 and regen 1.47.
- **Does a guard break zero poise? Not by itself, as far as the code shows** (26 Dec 2026, PC Scholar 1.0.3.0). Current
  poise is chr +0x218. A byte search of the poise code for writes to it, and the callers of each, found:
  - poise damage from a hit (140145970), called from three places in the hit code, none of them the guard break;
  - the refill and the regeneration, which only raise it or cap it at the maximum;
  - a reset to full when max poise changes, or when a player's gear first loads.
  - One of the three hit callers (FUN_140134eb0) takes the whole of max poise when hit record byte +0xa6 is set and
    status +0x640 is up. What sets that byte wasn't identified, so it isn't ruled out as a guard-break case. A write
    through a copied pointer elsewhere wouldn't have been found.

## 2. Left-hand attacks cost more stamina and deal less damage: TRUE for nearly every weapon

- Stamina: WeaponParam `weapon_stamina_cost_id` points to a WeaponStaminaCostParam row. The left_1h_* multipliers are
  x1.08 the right_1h_* ones on every row that weapons use, except row 30 ("special strong attack set": Smelter
  Sword, Drakewing UGS), which is x1.0.
  - That is 308 of 310 named base weapons.
  - The field names come from SmithBox's community defs, but the ratio is consistent across every attack kind.
- Damage: WeaponTypeParam multipliers are right 1 / left 0.9 on 263 weapons (97 types). The same applies to the
  stamina damage dealt to a blocker.
  - 28 weapons are 1 / 1 (catalysts, torch, Majestic GS).
  - Bows are 0.9 / 0.9 and Avelyn is 0.865 / 0.865, so they have no hand difference.
  - Orma's Greatshield is reversed: right 0.9 / left 1.

## 3. Dried Root (claimed: 10 min, ~3000 HP, only heal that keeps going at max HP, cheese by stacking): MOSTLY FALSE

- SpEffectActiveItem 60036000 `100050:0 (1, 850, 1000, 500.0, 0)` = 1000 HP over 500 s (8 min 20 s, 2 HP/s).
  It is the same in vanilla PC 1.12, and absent in the 2014-03-31 build. Fextralife has the same figure.
- Other healing items, as (HP, s, last byte):

  | Item | HP | s | last byte |
  |---|---|---|---|
  | Lifegem | 500 | 11.1 | 1 |
  | Radiant Lifegem | 850 | 18.8 | 1 |
  | Old Radiant Lifegem | 1300 | 28.8 | 1 |
  | Estus 60155000 | 550 | 1.8 | 1 |
  | Elizabeth Mushroom | 2000 | 44.4 | 0 |
  | Dried Root | 1000 | 500 | 0 |

- The "3000 HP" figure matches only abnormal-state event 901000 (3000 HP over 1 s), which is not the root.
- **The last byte means "end at full HP"** (26 Dec 2026, code, not tested in the game). With 1, the heal ends as soon as HP reaches the cap
  (`14014b810`, on the SpEffectEach_HealSub records that `14022b0e0` makes). With 0 it runs its full time, whatever your HP.
  - So **the Dried Root does keep going at full HP, but it isn't the only one.** The Elizabeth Mushroom, Replenishment, Resplendent Life and Bountiful
    Sunlight have 0 as well. Lifegems and Estus have 1.
  - The code tests HP against `+0x174`, the HP cap. In our one live reading that was above the current maximum (797 against 598). When it is, HP can't
    reach it, so a lifegem should keep running too.
- Stacking: Fextralife says the root doesn't stack with itself. The heal group keeps per-type counts (ItemParam
  `item_sp_effect_type`: lifegems 1, Mushroom / Root 2). Even stacked, 2 HP/s can't carry a hard fight.

## 4. Fire-infused bow + plain arrows light oil: LIKELY TRUE (the tar side is read, the arrow side isn't)

- The "oil" in DS2 is tar:
  - MapObjectParam 9113 floor tar, 9123 scorched tar, 9250 scattered tar, 3001 tar pot, 3007 oil pot.
  - System bullet / damage 200006010 "Tar Flame" trap.
  - GroundMaterial 100-109 oil, including the "Butcher room" oil-flame trap 200014050.
- Arrow hits carry the bow's elemental AR (Radai's ranged formula, eAR term), so a fire bow's plain arrows deal fire
  damage.
- **What lights tar: any hit with fire damage above 0** (26 Dec 2026, PC Scholar 1.0.3.0, code and prefab files).
  - When an object is hit, the game turns the hit's values into yes / no flags, one per element (1403ee840), and sends
    them to the object's script as message 3001 (1401d4960). It doesn't look at which weapon or ammunition was used.
  - Floor tar (`o00_9113.pfbbin`), scattered tar (9250) and the general flame barrel (2240) each have one handler for
    message 3001 and one use of condition 2006. That condition returns the fire flag (1404e5410).
  - Their state names agree: 9250 is 床タール表示（火で燃える）, "floor tar shown (burns with fire)", and 9113 has
    破壊中（燃えるタール）, "breaking (burning tar)". The barrel has 爆発 "explosion" and 通常破壊 "normal break".
  - The amount of fire damage doesn't matter for the flag. The attack also has to be able to hit objects at all (damage
    row +0x40 bit 0x80).
- **Still a prediction:** that a plain arrow from a fire bow carries fire damage. That rests on the community's ranged
  formula above, not on our own reading of how arrow damage is filled in. Community reports (Steam) say fire bows set off
  flame barrels without fire arrows, which fits.
- To settle it: shoot tar or a flame barrel with a fire-infused bow and wood arrows, then with the same bow uninfused.

## 5. Higher frame rates wore weapons out faster, fixed May 2015: TRUE

Kotaku (7 May 2015) reported the PC Scholar patch note: "Fixed issue whereby weapon durability was decreased
drastically when used on enemy corpses, friendly characters, etc." The wear rate had been tied to frame rate, so 60 fps
wore weapons out faster.

**Code check, 25 Dec 2026 (partly answered).** Vanilla PC 1.10 (exe Jan 2015) compared with 1.11 (exe 16 Apr 2015, public 7 May 2015),
function by function with relocated addresses masked:

- **The corpse half of the fix [code].** 1.11's ChrDeadActionCtrl helper (`005cbdf0`) gained a call to `0075a0d0`, which the 1.10 version doesn't
  have. It goes through 11 body slots of the dead character and takes each filled one out of its owner (or, if byte +0x490 is 1, one other
  body), under the physics world's lock. Read as: the corpse's hit bodies leave the physics world. Not called for the main player.
- **Why it could depend on frame rate [inferred].** In PC Scholar an ordinary hitbox reports "still touching" on every update
  (`140bdd280`), and the hit manager (`1403b1870`) uses lists of (attacker, target, attack key) to stop repeats. If a corpse or a friendly character
  didn't get a lasting entry, each update could cost wear again: twice as often at 60 fps as at 30.
- **Not found:** the code that takes the wear, the friendly-character half of the fix, and whether the wear rate was exactly double. Not run in the
  game. 1.10 and 1.11 can both be run for a live test.
- **Not the i-frame rounding.** That is the animation step (`1404e4e20`), which was the same before launch and is still there in Scholar.

## 6. Ripostes deal more damage at 60 fps than at 30 fps: TRUE BY THE CODE (not measured live)

**26 Dec 2026, code and data (PC Scholar 1.0.3.0).** Every critical damages twice at a steady 30 fps. At 60 fps many damage three times.

- **Damage tick.** Type 2201 is the damage event: `1403269e0` raises a flag, and `14015c2d0` applies the damage once and lowers it.
- **Why three.** The game tests events in whole 30 fps animation frames, so at 60 fps it tests each one twice. Each animation track remembers only the last event it
  ran. When both damage windows fall in the same animation frame, the second test takes them for new events and damages again.
- **Which ones.** It depends on how the window times round. Simulated at 60 fps and normal clip speed:

  | Player animation family | Backstab | Guard break | Riposte |
  |---|---|---|---|
  | 20 (Claws, Fists) | 3 | 3 | 3 |
  | 21 (Daggers, Thrusting Swords, Twinblades, Whips) | 2 | 3 | 3 |
  | 25 (Spears, Lances, Halberds) | 3 | 3 | 2 |
  | 29 (Straight Swords, Greatswords, Curved Swords, Katanas) | 2 | 2 | 3 |
  | 32 (Ultra Greatswords, Curved Greatswords, Reapers) | 3 | 2 | 3 |
  | 36 (Axes, Greataxes, Hammers, Great Hammers) | 3 | 3 | 2 |

  A few weapons use another class's family. Between 30 and 60 fps, those marked 3 give 2 or 3 depending on the moment.
- **Enemy grabs hardly change.** The same rule over every enemy animation file (`ticks_sim.py enemies`, 164 grab damage event tracks in 85 files) gives a different count
  for only two: one grab each of the Undead Aberration (c1410, animation 65151020) and the Undead Supplicant (c1470, 65121020), 3 at 60 fps and 2 at 30.
- **Not checked:** the count in the game (L24 d), and whether a backstab's slower start-up speed reaches the damage, which could make a fourth tick possible.

The first look, from 2 November:

- [Radai's guide](damage-formula-radai.md) (findings\damage-formula-radai.txt): every critical TAE has two damage events. Above 30 fps they can
  overlap for a frame, giving 3 ticks instead of 2 (his 60 fps table: ripostes 3 ticks for daggers / straight swords /
  UGS / fists, 2 for axes / spears).
- Player TAE c000100_pl.tae has 38 critical animations (xx0103xx, 6 weapon families). Each has two type-2201 events
  whose windows touch exactly, for example 20010300 at 0.8333-0.9333 and 0.9333-1.0333 s. That is the setup the
  overlap needs.
  - Type 2201 = damage tick (confirmed in code on 26 Dec 2026).
  - The tick counts weren't measured live.

## 7. Wet footsteps show the lightning-down / fire-up effect: EFFECT REAL, FOOTSTEP LINK NOT PROVEN

- ChrWetCtrl (vtable 0x1410bfcd8, update thunk_FUN_1401476b0):
  - It reads ChrWetParam rows 0-6 (0 water, 1 poison, 2 oil).
  - Every frame it passes the wetness level (0-1) to FUN_140145fe0, which applies abnormal-state effects: water
    900800, oil 900700, poison 900900, rows 3-6 902000-902300.
- 900800 (water) has 100090:4 fire 30 and 100090:5 lightning 15, both 300 s.
  - 100090:4 is the command the burrs and quartz rings use for resistance up; Small Orange Burr is fire 15.
  - 100090:5 is the clutch rings' defence-down command.
  - So the effect is fire resistance up, lightning down.
  - 902300 is fire 10 / lightning 10 over 5 s.
- Oil-wet 900700 has no defence change in its script, so "oil makes you weak to fire" is not in the data.
- Footstep visuals are a separate system:
  - Ground-material splash sfx: GroundMaterialParam Unk09 -> FootEffectWaterSfxParam 10 / 30 / 40 / 50.
  - Footprint decals: DecalParam 900003 "Footprint (Water) _Test".
- Whether the footprints end exactly when 900800 ends is not shown. The script's 300 s timer hints the effect may
  outlast the footprints. The apply call (14014bf90, body in protected code) has since been read (26 Dec 2026): it never
  removes the effect when the wetness level drops. The wet state counts down by itself, 300 s x the level it was given,
  and the fire and lightning changes end when it does. [code]
- Live test: walk out of water, then check 900800 against the footprints.
