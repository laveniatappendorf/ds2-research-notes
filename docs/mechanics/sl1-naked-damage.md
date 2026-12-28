# SL1, +0 weapons, no rings, no armour: best damage (2026-11-15)

!!! info "Status: From the data"
    Read straight from game files or compared between builds. What the files contain is checked; why they are that way (developer intent) is interpretation. See [status labels](../status-labels.md).

Question (the author): best damage output for an SL1 character with no weapon upgrades, rings or armour.

Data: PC Scholar weapons through the community Damage Calculator v2.44 formulas ([engine](infusion-vs-uninfused-sl120.md) from
`tools\infusion_sl120`, scripts in `tools\sl1_naked`). [Vanilla PC 1.12 weapon data is identical](../builds/damage-calculator-vanilla.md). PS3 v1.00 not checked.
Nothing tested in game.

Stats: SL1 = Deprived, all nine stats 6. At stat 6 every scaling stat already gives a bonus of 52-63
(STR / DEX 54, magic 52, lightning 54, fire / dark 63), so scaling still counts at SL1.
Two-handing halves the STR requirement (community rule, as the calculator does), so 2h reaches STR req 13.

## Weapons you can wield (1h needs STR 6 / DEX 6; 2h STR <= 13, DEX <= 6)

| | weapon | AR |
|---|---|---|
| best plain | Puzzling Stone Sword (2h; STR 7 / DEX 6) | 174 |
| | Mace (2h) | 166 |
| | Hand Axe (2h) | 162 |
| best one-handed | Broken Straight Sword | 96 |
| best infused | Fire / Dark Hand Axe (2h) | 216 (105 phys + 111 element) |
| | Lightning Hand Axe | 213 |
| | Fire / Dark Puzzling Stone Sword | 204 |
| | Fire / Dark Mace | 202 |
| best with a resin | Puzzling Stone Sword + Charcoal / Dark Pine Resin | 210 (calculator's resin formula, unverified) |

Raw, Enchanted and Mundane all lose at SL1: they trade away the stat-6 scaling (Mundane bonus at lowest stat 6 = 80).

Vanquisher's Seal (calculator "fist weapon", 254 AR, no requirements) is the Company of Champions ring
(ItemParam 40760000, "greatly increases attack power of bare hands"), so it is excluded.

## Per hit (calculator PvE model: physical (AR - DEF/6) x MV x type, element AR x (1 - res %) x MV)

| weapon | 2h R2 MV | Hollow Soldier (317 / 15-30 %) | Pursuer FoFG (514, lightning 10 %) | Lost Sinner (363) | 2h jump (MV 1.512) |
|---|---|---|---|---|---|
| Lightning Hand Axe | 1.44 slash | 184 | 166 | 173 | 193 / 175 / 182 |
| Fire Hand Axe | 1.44 | 186 | 137 | 143 | 196 / 144 / 151 |
| Mace (plain) | 1.44 strike | 163 | 139 | 152 | 171 / 146 / 159 |
| Puzzling Stone Sword (plain) | 1.2 slash | 145 | 99 | 136 | 183 / 124 / 172 |

Puzzling Stone Sword's 2h R1 is a thrust (MV 1.176): 192 on Hollow Soldiers (thrust x1.35).
Elemental splits win at SL1 because physical defence is subtracted (DEF/6, 53-86 here) while elements are cut by a
percentage. **Best all-round: Lightning Hand Axe, two-handed.**

## Under requirement

[PlayerLackOfStatsParam row 0](armour-requirement-penalties.md) (attack down 30-80 %; also slower wind-up / recovery, +30-50 % stamina). How the weapon
shortfall feeds it is read from the code (26 Dec 2026, PC Scholar 1.0.3.0):

- **Shortfall** = the sum over STR, DEX, INT and FTH of max(0, 1 - stat / requirement), cut to 1 (`14034d3c0`). It's the
  **sum**, not the worst stat. Two-handing halves the STR requirement, rounded down.
- **Cut** = 30 % + 50 % x shortfall, on the whole weapon's attack: base, stat bonus and flat bonuses (`140391fe0` calls
  `14038f6a0` with row 0 and the all-stats shortfall). Running short of stamina adds up to another 10 % (row 0's second pair).
- The menu's number uses the same shortfall and row (`1402019f0`), but there the flat bonuses are added after the cut.
- **The shortfall is stored, not worked out per swing** (`14034a980`). It's refreshed when a weapon slot, the grip or
  armour changes, or when stats are applied again. A stat written into memory doesn't refresh it. That explains why
  19 Nov saw the same cut at 1 and 10 points short, though it isn't proven: 10 short of 40 should be 42.5 %, not 31.25 %.

Not run in the game since: L02. With penalty = 30 % + 50 % x worst fraction missing (the model used for the
[Large Club](sl1-large-club-vs-old-knight-hammer.md#ps3-v100)), the best is Smelter Hammer at ~161 AR, below the Hand Axe and slower. Only a flat 30 % would change the
answer (Fire Smelter Hammer ~395), and the code rules that out. The ~161 stands: only STR is short on that hammer, and weapons short in
two stats lose more than the model gave them, so they can't overtake it.

### Live check (PAUSED 2026-11-15 at the author's request, nothing measured yet)

Tool: `tools\lackcheck.py` (info / read / sweep / give / run). Done so far, on the all-99 test character in
Huntsman's Copse (m10_15): Old Knight Hammer, Smelter Hammer, Uchigatana and Handmaid's Ladle given to the bag;
a DEX sweep 99 -> 1 left the attack block group A ([[PlayerCtrl+0x230]]+0xF08+0x1C) at 153 throughout. **That shows
nothing about the penalty or about when group A is worked out** (corrected 26 Dec 2026): the sweep measured straight after
each write, and the game goes on using the old stat until the area is reloaded (errata E-091). DEX put back to 99.
The tool now waits after each value until the game uses it, so expect one warp to the same bonfire per value.

Resume:
1. Start the recorder (background), then the author equips the Old Knight Hammer in right-hand slot 1, one-handed:
   `uv run --no-project --python 3.12 python -I -X utf8 tools\lackcheck.py run STR 99,30,29,27,24,20,15,10,6 2 60 okh-str 2730000`
   (waits for the weapon, three beeps; warp to the bonfire you stand at each time it asks; one R1 after each high beep; two low beeps = done; CSV in findings\lack-live\).
2. If group A doesn't refill on an air swing, or doesn't drop below 250 when short: measure HP drops on an enemy
   instead (Arena.chrs_of / set_hp in DS2 Boss Arena\tools\arenalib.py; damage = (AR - DEF/6) x MV).
3. Then Uchigatana DEX 16 -> 6 (STR 99) for the DEX side, Smelter Hammer at all 6 one- and two-handed for the SL1
   case, and OKH two-handed at STR 15 / 14 to confirm the halved requirement.

## Off-hand stat item (not a ring or armour)

Vessel Shield in the left hand: STR / DEX 10, other stats 7. Best: Fire / Dark Craftsman's Hammer 2h 265 AR, plain
Craftsman's Hammer 209. The shield's bonus still counts while two-handing: live, the author, 20 Dec 2026.

## Throwables (calculator ConsumablesDamage sheet at stat 6)

Black Firebomb 120 + 0.75 x fire bonus = 167 fire AR; the calculator says it hits twice (contact + explosion).
Firebomb 141, Lightning Urn 135, Throwing Knife 180 + 0.26 x DEX bonus = 194 physical.
