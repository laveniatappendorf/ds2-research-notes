# Awestone drops: who drops them, and when (2026-12-09)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

Question (the author): who drops the 12.5 % Awestone, item lot 6000000 in `ItemLotParam2_Chr`?

Build: PC Scholar 1.0.3.0 for the code. The enemy list and the drop chance were also compared in the other builds
(section 3).

## Short answer

The Awestone only drops while **you are in the Company of Champions** (covenant 8), and only from the **47 enemy
types** whose `EnemyParam` byte +0x160 is set. The Smithbox community definition already calls that byte
`drops_awestone`. Each kill of one of them gets one extra roll:
- 12.5 % in PS3 1.10, Scholar and vanilla PC 1.12;
- 3 % in PS3 v1.00 and 1.01.

The roll comes on top of the enemy's normal drop and doesn't depend on it. No param links lot 6000000 to anything:
the exe names it directly. That is why no `EnemyParam` lot field, generator or script points at it. [code + data]

## 1. The code

| Step | Function | What it does |
|---|---|---|
| 1 | `14016dd70` (EnemyDrop_RollOnDeath) | After the lot selector `1401e2580`, sets a flag when both hold: the dying enemy's `EnemyParam` row has +0x160 non-zero, and `1402aabf0` returns 8. It passes the flag to `14016db10` (DropRecord_Init), which stores it at drop record +0x94. |
| 2 | `1402aabf0` | Returns the signed byte at `[[[0x1416148f0]+0xD0]+0x490]+0x1AD`, or 0 when there's no player. |
| 3 | `1401e2820` | Rolls a drop record. Gives nothing if the record's lot id is 0. Calls `1401e3880`, then finds the lot row by kind (0 Chr, 1 Other, 2 SvrEvent) and rolls it by the row's mode (0 / 1 / 3 → `1401e3690` / `1401e30b0` / `1401e34f0`). If +0x94 is still set, it calls `1401e17b0`. |
| 4 | `1401e3880` | If +0x94 is set, rolls `ItemLotParam2_Chr` 6000000 on a record of its own whose +8 float is a fixed 1.0. If that roll gives nothing, it clears +0x94. |
| 5 | `1401e17b0` | Builds a request for lot 6000000 and adds what it gives to the drop's item list (at most 8 entries). |

**The byte `1402aabf0` reads is the player's current covenant.**
- Our Boss Arena tools read the covenant there (`b56.py`, `arenalib.py`; base and offsets from the SotFS community
  table's BaseA +D0 +490).
- In the Boss Arena's B56 playtest (`DS2 Boss Arena\PLAYTESTS.md`, "champ_on"), it went from 0 to 8 when the script
  command `1:130381(8)` put the character in the Company of Champions.
- So the check is "the local player is in covenant 8". [code; offset meaning: live]

**Only enemy deaths set the flag.** `DropRecord_Init` has seven callers. The other six (`140182130`, `140199cc0`,
`14019a3c0`, `1401cf930`, `1401d2e70`, `1401e1b30`) all pass 0 for it. So chests, world pickups and online result
rewards never add the Awestone. One more function, `1401e60a0`, calls `1401e17b0` when its own record's byte +0x10 is
set; it reads a stored record (`1401e6e00`) and wasn't traced further. [code]

**The roll doesn't depend on the normal drop.** `1401e2820` returns what the normal roll returns, and the death handler
drops nothing when that's false (`14016e023`). But mode 0 (`1401e3690`) returns true on both of its exits. All 47
flagged enemies' own lots (`death_itemlot_id`) are mode 0. So a kill gets its 12.5 % chance whether or not the normal
drop hits. A generator's `ItemLotID1`, which can replace the enemy's own lot, wasn't checked for mode. [code + data]

**The exact odds and repeats.** Lot 6000000 is mode 0 with one roll. Its only live slot is the Awestone at 12.5 %; the
other nine slots are "Rubbish" (60510000) at chance 0, which is padding. In mode 0,
a slot's weight is its chance × 100 (here 1250), the roll is `r = rand % (max(10000, S) + 1)` and it drops if
`r <= S`. That is 1251 in 10001, so about 12.5 % (3 % in v1.00: 301 in 10001). The Awestone slot's
`infinite_lot_0` is 1, so the once-only mask never blocks it: the same enemy can drop one again after it respawns.
[code; data]

**Neither New Game+ nor the Bonfire Ascetic changes it.** The bonfire-intensity ladder ([drop table selection](drop-table-selection.md))
only shifts the enemy's own lot. `1401e3880` and `1401e17b0` use 6000000 as a fixed number. [code]

**Item Discovery probably doesn't raise it.** The Awestone's own roll carries a fixed 1.0 at record +8, the field
the ledger's DropRecord_Init entry reads as the item-discovery bonus. So the 12.5 % probably ignores Item Discovery.
That rests on the +8 reading; it hasn't been tested live. [inference]

**The other places the exe uses 6000000 aren't this lot.** A raw search of the exe for 6000000 finds 9 places. Two
are this lot (`1401e17b0`, `1401e3880`). The other seven sit in `140152f50`, `140162150`, `140345350`, `14034f300`
(twice), `14050d800`, and `14034f110`, which is too small to have an unwind record. None of them builds a lot request.
All seven use it as a weapon id (`WeaponParam` 6000000, traced 26 Dec 2026) [code]:

| Where | What it does with weapon 6000000 |
|---|---|
| `14034f110` | Answers whether a weapon id is 6000000 |
| `14034f300` | Puts it in a hand and tells the other players (two uses). TimeAct event 210099 calls it for the left hand |
| `140162150` | Receives that message: for another player's character, accepts only this weapon or "none" |
| `140152f50` | Loads its model ahead of time |
| `140345350` | Gets it from its own resource holder, not the normal weapon one |
| `14050d800` | The equipment menu panel leaves it out of a check, along with "nothing", bare fists (3400000) and 3251000 (Santier's Spear) |

That it's the Torch is an inference: `ItemName.fmg` has no name under 6000000, but event 210099's neighbour 210100 and
the code that calls `14034f300` both set fields next to the torch level (status +0x6D4). [inference]

## 2. The 47 enemy types (PC Scholar)

"Name" is the Smithbox community row name. It's a community claim (the rows have no name text of their own), kept
because it's how the editor shows them. "Maps" lists the maps whose `GeneratorRegistParam` names the row. Map names
come from our notes: m10_02 Things Betwixt, m10_10 Forest of Fallen Giants, m10_14 Brightstone Cove Tseldora, m10_15
Aldia's Keep, m10_16 Lost Bastille, m10_18 No-man's Wharf, m10_19 Iron Keep, m10_23 Huntsman's Copse / Undead
Purgatory, m10_25 the Gutter / Black Gulch, m10_27 Dragon Aerie, m10_30 / m10_31 Heide's Tower, m10_32 Shaded Woods,
m10_34 Grave of Saints, m20_10 the Giant memories, m20_21 Drangleic Castle, m20_24 Undead Crypt, m50_37 Eleum Loyce.
m10_33, m20_11, m50_35 and m50_36 are named here only by the community row names.

| EnemyParam | Model | Name (community) | Maps |
|---|---|---|---|
| 300000 | c3000 | Ogre - Things Betwixt / Forest of Fallen Giants | m10_02, m10_10 |
| 300001 | c3000 | Ogre - Shrine of Amana | m20_11 |
| 300002 | c3000 | Ogre - Aldia's Keep | m10_15, m10_32 |
| 6220, 6260, 6300 | c3000 | (none) | none found |
| 137022 | c1370 | Prowling Magus - Unused | m20_11, m20_21 |
| 141002 | c1410 | Undead Aberration - Sinner's Rise NG+ | m10_16 |
| 146010 | c1460 | Lord Tseldora | m10_14 |
| 150000 | c1500 | Stone Knight | m20_21 |
| 151209 | c1512 | Old Ironclad Soldier (Black Phantom) | m10_10 |
| 206000 | c2060 | Razorback Nightcrawler - Black Gulch | m10_25 |
| 206001 | c2060 | Razorback Nightcrawler - Cave of the Dead | m50_35 |
| 209002 | c2090 | Hunting Dog - The Gutter | m10_25 |
| 303300 | c3033 | Flexile Sentry (boss) | m10_18 |
| 303302 | c3033 | Flexile Sentry - Frozen Eleum Loyce | m50_37 |
| 303303 | c3033 | Flexile Sentry - Sinner's Rise | m10_16 |
| 309000 | c3090 | Elite Giant - Giant Memories | m20_10 |
| 312001, 312021 | c3120 | Grave Warden (Sickle) - Undead Crypt | m20_24 |
| 312032 | c3120 | Grave Warden (Spear) - Undead Crypt | m20_24 |
| 314000 | c3140 | Hollow Primal Knight - Doors of Pharros | m10_33 |
| 314002 | c3140 | Hollow Primal Knight - Unseen Path to Heide | m10_30 |
| 314003 | c3140 | Hollow Primal Knight - Unused | none found |
| 315000 | c3150 | Primal Knight - Drangleic Castle | m20_21 |
| 325010 | c3250 | Ruin Sentinel - Drangleic Castle | m20_21 |
| 330010 | c3300 | Old Knight (Ultra Greatsword) - Heide's | m10_30, m10_31 |
| 330012 | c3300 | Old Knight (Ultra Greatsword) - Drangleic | m20_21 |
| 509000 | c5090 | Leydia Witch | m20_11, m20_24 |
| 601000 | c6010 | Flame Lizard - Forest of Fallen Giants | m10_10 |
| 601001 | c6010 | Flame Lizard - Memory of the Old Iron King | m50_36 |
| 730001 | c7300 | Looking Glass Phantom (Faraam) - Aldia's Keep | m10_15 |
| 731011 | c7310 | Looking Glass Phantom (Knight) - Aldia's Keep | m10_15 |
| 835000, 835100, 835200, 835300 | chr 1 | Black Dragon Knights (greataxes; warpick and shield; sword and shield; sword or greatbow and shield) - Dragon Aerie | m10_27 |
| 836400 | chr 1 | Ironclad Warrior Phantom - Iron Keep NG+ | m10_19 |
| 838200, 838201 | chr 1 | Forest Guardian (Dagger) - Shaded Woods | m10_32 |
| 838300, 838301 | chr 1 | Forest Guardian (Longsword) - Shaded Woods | m10_32 |
| 846000 | chr 1 | Porcine Peasant Phantom - Brightstone Cove | m10_14 |
| 849200 | chr 1 | Rhoy the Explorer - Grave of Saints | m10_34 |
| 851000 | chr 1 | (none) | none found |
| 852000 | chr 1 | Greatsword Phantom - Undead Purgatory | m10_23 |
| 854000 | chr 1 | Aurous Knight Phantom - No-man's Wharf NG+ | m10_18 |

Count: the 976 `EnemyParam` rows of PC Scholar, read at +0x160. 47 are 1 and the rest are 0. A "none found" means
no `GeneratorRegistParam` row names the row; an enemy can also be placed by other means, which weren't searched.
Every one of the 47 has a `death_itemlot_id` that exists in `ItemLotParam2_Chr`. [data]

## 3. Builds

| Build | Enemy types flagged | Lot 6000000 |
|---|---|---|
| PS3 v1.00, 1.01 | 34 | Awestone 3 % |
| PS3 1.10, PS3 Scholar, vanilla PC 1.12 | 40 | Awestone 12.5 % |
| PC Scholar 1.0.3.0 | 47 | Awestone 12.5 % |
| Network Test, JP Network Test | 0 | no such lot |

- **v1.00 to 1.10:** the six rows added are 6220, 6260, 6300, and the DLC-map enemies 206001, 303302 and 601001.
- **PS3 Scholar to PC Scholar:** PC Scholar adds 303303, 314002, 314003, 330012 and 835300, which are new rows not in
  PS3 Scholar. It also replaces PS3 Scholar's 838000 / 838100 with 838200, 838201, 838300 and 838301.
- The code was read in PC Scholar only. For the other builds, the field and the lot are data only. [data]

## Open

- Live check: in the Champions covenant, kill a flagged enemy (an Ogre in Things Betwixt) a few dozen times: about
  1 kill in 8 should give an Awestone. Out of the covenant: never.
- Whether the roll also runs for a summoned phantom in the Champions covenant. (The covenant check reads the local
  player.)
- What `1401e60a0` is (a second path that adds the Awestone from a stored record).
- Item Discovery (above).

## Related

- [The Vanquisher's Seal](vanquishers-seal.md): what Awestones are for (rank at Victor's Stone).
- [Drop table selection](drop-table-selection.md): the enemy drop selector and the intensity ladder.
- [Item placements, vanilla vs Scholar](../builds/item-placements-vanilla-vs-scholar.md): the 3 % → 12.5 % change.
