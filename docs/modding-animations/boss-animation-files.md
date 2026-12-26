# The files behind a boss's attacks (PC Scholar 1.0.3.0, 2026-12-16)

!!! info "Status: From the data"
    Read straight from game files or compared between builds. What the files contain is checked; why they are that way (developer intent) is interpretation. See [status labels](../status-labels.md).

> Dark Souls II: Scholar of the First Sin, PC, Steam 1.0.3.0. Written 16 December 2026. Offsets are little-endian. Goes with
> [giving a boss another game's moves](boss-animation-port-how-to.md).

## Which file does what

| File | Holds | Found by |
|---|---|---|
| `model/chr/c<id>.bnd`, `.texbnd` | the body, and the points weapons and hitboxes hang from | EnemyParam `chr_id` |
| `sound/frpg2_c<id>.bnd` | his sounds | `behavior_param_id` / 100, rounded down to tens [code] |
| `morpheme4/chr/c<id>.anibnd.dcx` | the animation network (`.nmb`) and every clip (`.nsa`) | follows `behavior_param_id` [live L89] |
| `timeact/chr/c<id>_pl.tae` | hits and other timed events | `behavior_param_id` [live L89] |
| `timeact/chr/c<id>_snd.tae`, `_sfx.tae` | timed sounds, timed effects | as above |
| `ezstate/ai<id>.esd` | which attack he picks, and when | the generator's `DefaultLogicParamID` [code and data, 26 Dec 2026; not `enemy_param_id`, which had the same value in L96] |
| EnemyBehaviorParam, -Second, -Third, EnemyComboBehaviorParam | which damage rows and attack speeds each attack and combo uses | his weapon: EnemyParam `equip_weapon_id_0` → EnemyEquipWeaponParam, whose first field is the behaviour row's id [code] |
| EnemyDamageParam | damage, hitbox size and where it hangs | named by the rows above, or by an event |

Model ids have four digits (`c6260`) and enemy ids six (`626000`). The exe builds each path from the number with a format string, with no list of known characters. [code] So files for a new
number are found if they exist. The number does decide which archive the game looks in: 6500-6999 and 8600-8999 count as DLC for animations and sound. [code] Give a copy a number from the original's family of ten (5040 to 5041), or [he loses his sounds](second-version-of-a-boss.md#his-sounds).

## The animation bundle

`c<id>.anibnd.dcx` is a BND4 inside a DCX (zlib). **It has to stay compressed:** an uncompressed one crashed the game on load. [live L85] Replacing a clip is safe. If the new one is larger, move the entries after it
and correct their offsets. [live L86]

A clip's name carries its slot: `a65_10_1020_...` is the clip for TimeAct entry 65101020. Two clips can share one entry, a near and a far version that the game blends by distance. [data, Sir Alonne]

### A clip (`.nsa`)

Each clip stores a position and a rotation for every bone except the first. Each is either constant or sampled every frame, and all are quantised. A separate block holds his travel across the floor.

| Offset | What |
|---|---|
| 0x08 | offset of the frame section |
| 0x28, 0x2C | length in seconds, sample rate in Hz (floats) |
| 0x30 | number of channels, then section counts |
| 0x40, 0x48 | which channels have a constant position / rotation |
| 0x50, 0x58 | which are sampled |
| 0x60 | offset and scale for the position averages |
| 0x80, 0x88 | quantisation sets for positions / rotations |
| 0x90 | the constants |
| 0xA0 to 0xB0 | sections: first frames, sizes, pointers |
| 0xB8 | the travel block |

- A sampled position is packed in 32 bits (11 + 11 + 10), plus an average kept per section.
- A rotation is stored as a vector `v`, read back as the quaternion `(2v, 1 - |v|²) / (1 + |v|²)`, and multiplied onto a per-section average.
- Axes: +Z up, -Y forward, +X the character's left.
- Most boss clips are 30 Hz. Vendrick's are 15 to 20 Hz, and a few clips are 120 Hz. [data, only the characters we opened]

The layout began as a public community description. We checked it by reading the game's own clips and writing them back byte for byte: 21 player clips and 23 of Fume Knight's. The travel block is our own reading.

### The network (`.nmb`)

The rig, the rest pose and the state machine that picks clips. We only read it, apart from one number. **Every network has an id of its own**, and two characters with the same id share one set of animations:
see [a second version of a boss](second-version-of-a-boss.md#give-the-network-its-own-id).

When one combo part hands over to the next is in the network too (event 101, as we read it). A combo part has to have finished its swing by then.

## The timing file (TimeAct)

File size at 0x0C (u32), number of entries at 0x54, the table of entries at 0x58: (id, offset) pairs. An entry has pointers to its events, groups, times and file name, then the counts. An event is three pointers: start time, end time
and data. The data is a type number and a pointer to its parameters. [data]

| Event | What it does | Basis |
|---|---|---|
| 2200 | weapon hit, using the attack's own damage row | [live L94: moved, added and removed] |
| 2202 | a hit that names its damage row directly | [live L94] |
| 201 | a sound on a body point; 161 and 166 are the right and left weapon's swing | [data; read from where they sit] |
| 2100 | start an effect on a body point | [live L94, one effect] |
| 2101 | end an effect | [live L94, the same one] |

To edit an entry without moving anything else, write its new event lists at the end of the file and point its header there. The game accepts that. [live L94]

## Damage rows come in chains

A row's `damage_id_followup` names another row that is part of the same hit: an extra hitbox, usually on another body point. `hitbox_origin_dummy_poly_id` says where each one hangs. Sir Alonne's swings run sword (100),
right forearm (10), left forearm (20). [data] Setting the follow-up to 0 ends the chain there.

The damage row doesn't choose the animation. Three of Alonne's attacks use one damage row and play three different clips. [data]

## The source games

| | Dark Souls 3 | Elden Ring |
|---|---|---|
| Clip format | Havok 2014 packfile, spline-compressed | Havok 2018 tagfile, the same compression inside |
| Type information | in each file | in a separate compendium per bundle |
| Rate | 30 fps | 30 fps for nearly all |
| Axes | +Y up, -Z forward, +X left | the same |
| Travel | a separate track: x, y, z, turn | the same |
| Hits | TimeAct event type 1 | the same |

[data, from the four characters we have built moves from: Pontiff Sulyvahn, Dragonslayer Armour, Nameless King and Crucible Knight]

**One trap:** the list that ties animation tracks to bones isn't always in order. Pontiff's is; Dragonslayer Armour's isn't, and his right arm stood still until we read it properly.
