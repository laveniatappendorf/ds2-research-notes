# Vanquisher's Seal: where it comes from and what it does (2026-12-09)

!!! info "Status: From the data"
    Read straight from game files or compared between builds. What the files contain is checked; why they are that way (developer intent) is interpretation. See [status labels](../status-labels.md).

Question (the author): what do we know about the Vanquisher's Seal, and can it be found anywhere besides Victor's Stone?

Build: PC Scholar 1.0.3.0, with the source search repeated in PS3 Scholar, PS3 1.10, PS3 v1.00, vanilla PC 1.12 and
both Network Tests (section 2). Translations of the Japanese are ours (the AI assistant).

## 1. The one way to get it: Champions rank 3

- **Lot 2009013** (`ItemLotParam2_Other`) holds item 40760000, one copy.
- Victor's Stone gives it: `talk_m10_04_00_00.esd` machine 7860 s8 calls the library routine
  【Lib】メニュー項目：奉納する：OBJ：誓約アイテム授与 ("menu item: offer: object: covenant item award") with area
  variable 61, lots 2009011 / 2009012 / 2009013 and flags 103110 / 103111 / 103112.
- The routine hands out each lot once, when area variable 61 reaches 1, 2 and 3. Lot 2009013 is the third and sets
  flag 103112. If your inventory is full, it shows the item with dialog 1011 instead.
- Area variable 61 holds the player's Champions covenant level. The offering routine writes it from `f130362(8)`, dev
  name プレイヤーの誓約レベルを取得 ("get the player's covenant level"). [code: script; names: .edd]

**How rank goes up at the stone.** The stone's "offer" item takes one Awestone (62150000) at a time. The routine is
【Lib】イベントアクション：奉納：OBJ：強者の石碑, "event action: offer: object: monument of the strong". Each offering:

1. consumes the Awestone (`1:131401`, アイテム消費 "consume item");
2. adds 1 to the Awestone ranking (`1:130633`, 力石ランキングのカウント加算 "add to the count for the 力石 ranking");
3. adds 1 Champions contribution (`1:130382(8, 1)`, プレイヤーの誓約貢献度加算 "add player covenant contribution");
4. stores the new level in area variable 61, and saves.

Once flag 103112 is on (the Seal has been handed over), step 3 is skipped. Awestones still go into the stone and still
count for the ranking, but they no longer add to your rank. [code: script; names: .edd]

**Rank thresholds** (how many points make rank 1, 2 or 3) are not in the scripts, which only ask the game for the
level. No regulation param name mentions covenants. Where the thresholds live hasn't been checked; the exe is the
next place to look.

**Where Awestones come from**, by a scan of every PC Scholar regulation param for item 62150000:
- `ItemLotParam2_Chr` lot 6000000, a 12.5 % drop. No param names this lot; the exe adds it. It is rolled on each kill
  of one of 47 enemy types (`EnemyParam` +0x160 set), but only while you are in the Company of Champions. Details:
  [Awestone drops](awestone-drops.md).
- `ItemLotParam2_Other` lot 10000 and `ItemLotParam2_SvrEvent` lot 11000. Of the 82 `ResultEventParam` rows, only
  row 2200 names them, and the item-placements note found no other param pointing at lots 10000-10280. Row 2200's
  message is IngameSystem 1221104, "Dark spirit %s has been vanquished." Which online result it stands for isn't
  labelled.

Other covenants' contribution also goes through `1:130382` (covenant 6 in `event_m10_19`, 9 in `event_m40_03`, and
library routines in five NPC talk scripts). Whether any of those can pass covenant 8 wasn't checked. Neither was
whether PvP wins add Champions contribution outside the scripts. [data]

## 2. Anywhere else? No, in any build

The search covered every regulation param, plus every GameData param and every script (talk and event `.esd`) where the
build has them. It looked for item 40760000, then for every lot holding it, then for anything naming those lots.

| Build | Lots holding the Seal | What names the lot | Other rows with the Seal |
|---|---|---|---|
| PC Scholar 1.0.3.0 | 2009013 | the stone's script only | PlayerStatusItemParam 7000, 2000015, 2010013 |
| PS3 Scholar | 2009013 (also in the older `ItemLotParam`, same id) | the stone's script only | the same three |
| PS3 1.10 | 2009013 (both lot params) | the stone's script only | the same three |
| PS3 v1.00 | 2009013 (both lot params) | the stone's script only | PlayerStatusItemParam 7000; DbgPlayerStatusParam 816, 824 (as ring 1) |
| Vanilla PC 1.12 | 2009013 (both lot params) | not checked (no script reader for this build) | the same three as PC Scholar |
| Network Test, JP Network Test | none: no item 40760000 at all | | |

No shop row, enemy drop, map pickup, NPC trade or reward from another script holds the Seal in any of them. [data]

**The other rows are debug kit, not a second source.**
- `PlayerStatusItemParam` rows are item loadouts. The only param that points at them is `DbgPlayerStatusParam`
  ("Dbg" is in the param's own name). Its fields `player_status_item_id_1-3` name 7000 in 48 of its 278 rows, and
  2000010 / 2010010 (the first rows of the blocks holding 2000015 / 2010013) in others.
- The 18 rows of `PlayerStatusParam`, the normal starting classes, name none of them, and no param names 2000015 or
  2010013 directly. That the game reads a block on from its first row is our reading.
- PS3 v1.00's two debug presets also equip the Seal directly. Whether retail code ever reads `DbgPlayerStatusParam`
  wasn't checked. [data]

**The exe doesn't name it.** A raw search of the PC exe for the 32-bit values 40760000 (item), 2009013 (lot) and
103112 (handed-over flag) found nothing. 3406000 (its fist row) occurs once, inside an unrelated run of rising values.
A raw search would miss an id the code builds at runtime. [data]

## 3. What it does

**Wearing it swaps your bare hands for stronger ones.** `SpEffectRing.emevd` event 40760000 holds a single
instruction, `1000:5` (printed `10:0[k=5]` by `tools\speffect_pc.py`), with the arguments 0, 3406000, 3407000 and
3408000. Vanilla PC 1.12 has the same instruction.

The PC exe's label for that instruction is 強い素手装備, "strong bare-hand equipment" (RTTI class
ChrStatus_StrongFist; `SpEffect dev names.md`). That file matched labels to instructions by meaning, not by
tracing the handler. Still, this gives a dev name to what `@In\parry-framedata--parry-animation-timing.md` marked as
a guess.

WeaponParam 3406000 (the bare-hand row the Seal brings in) against plain fists 3400000, PC Scholar:

| Field | Fists 3400000 | Seal fists 3406000 |
|---|---|---|
| weapon type | 10 | 30 |
| model | 3400 | 3400 (same hands) |
| base physical (WeaponReinforceParam 3400 / 3406) | 10 | 200 |
| scaling row | 1003090 | 1002020 (STR 75 % B, DEX 25 % C: `Graphs\Sheet checks\weapon-sheet\REPORT.md` 4.2) |
| guard: physical / magic / fire / lightning / dark | 20 / 5 / 15 / 15 / 10 | 45 / 10 / 30 / 30 / 40 |
| guard: poison / bleed / petrify / curse | 10 / 10 / 0 / 0 | 15 / 15 / 15 / 15 |
| `stamina_consumption` | 151 | 173 |
| `parry_frames_duration` (unit not settled) | 0.45 | 0.715 |
| counter, poise, backstab / riposte rows | same | same |

The column names come from the SmithBox param definitions. 3407000 and 3408000 are identical to 3406000, as are
their reinforce rows; the motion-values sheet check reads them as the ladder left / right rows. The Seal can't be
upgraded (`weapon-scaling-data\REPORT.md`: reinforce rows allow 10 levels but use cost row 0). [data]

**The ring itself doesn't strengthen enemies.** Its description ends by saying the covenant does. The ring's effect
script holds only the fist swap. The enemy buff belongs to covenant 8: `DamageAdjustParam` `enemy_damage_mult_coc`
was 1.35 in v1.00 and 1.5 from patch 1.10 and in Scholar ([balance, vanilla vs Scholar](../builds/balance-vanilla-vs-scholar.md); field
name from the community param definition). So taking the ring off shouldn't lower enemy damage. That is inference from
the script and the empty exe search, not tested live. [inference]

**Item row** (`ItemParam` 40760000): a ring (type 40), at most one held, `base_price` 10000. RingParam: weight 0.2,
durability 100. Its names: English "Vanquisher's Seal"; Japanese 覇者の印, "mark of the champion"; short text "Covenant
ring for Champions" / 覇者が持つ誓約指輪, "covenant ring held by champions". Its long description, and how it's the only
plain warning about the covenant: [Victor's Stone warnings](victors-stone-warnings.md#1-the-warnings-a-player-can-meet). [data: params, text]

## Open

- Rank thresholds for covenant levels 1-3 (exe).
- What `ResultEventParam` row 2200 stands for. (Who drops lot 6000000: answered in [Awestone drops](awestone-drops.md).)
- Live: does enemy damage change when the Seal is taken off while still in the covenant? (Expected: no.)
- Whether `DbgPlayerStatusParam` is read by retail code at all.

## Related

- [Victor's Stone warnings](victors-stone-warnings.md): the covenant's warnings; the Seal's text is the only plain one.
- [Sweet Shalquoir's lines](shalquoir-talk.md): Shalquoir's hint about the stone.
