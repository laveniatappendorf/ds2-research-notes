# Victor's Stone: every warning about the Company of Champions, used or not (2026-12-09)

!!! info "Status: From the data"
    Read straight from game files or compared between builds. What the files contain is checked; why they are that way (developer intent) is interpretation. See [status labels](../status-labels.md).

Question (the author): Shalquoir's hint and the stone's own prompt are vague. Does the game hold any other warning about the
covenant, active or not, or developer messages?

Build: PC Scholar 1.0.3.0, with checks in PS3 v1.00, 1.10, PS3 Scholar and the Network Test (section 5). Translations
of the Japanese are ours (the AI assistant) and should be reviewed before being quoted.

## 1. The warnings a player can meet

Here they are in the order a player meets them. "Covenant 8" is the Company of Champions (`common.fmg` 40000008).

| Where | Text id | What it says | Japanese (our translation) |
|---|---|---|---|
| Shalquoir, Talk (default rotation, 5th of 5) | talk 77701900-930 | The rock behind her was called Victor's Stone; speak to it if you want greater challenges, though you'd do as well not to | 77701920 "If you wish for **further hardship** (更なる苦難), try speaking to the stone"; 77701930 "I don't recommend it, though" |
| The stone, question 1 | `mapevent` 1360 | An arduous path; join? | 苦難の道を進むことになります "You will walk the **path of hardship**. Make the covenant?" |
| The stone, question 2 | `mapevent` 1361 | Are you prepared to join? | 本当に誓約を結びますか？ "Do you **really** want to make the covenant?" |
| The stone, question 3 | `mapevent` 1337, or 1347 if you're in another covenant | The ordinary "Join the Company of Champions covenant?" | the same |
| Vanquisher's Seal, item description | `DetailedExplanation` 40760000 | Ends: joining strengthens the enemies in your world | Ends 誓約を結んだ者の世界に存在する敵を強化する "Strengthens the enemies that exist in the world of one who made the covenant"; calls those who join 勇ましき愚か者 "brave fools" who dare to take on **hardship** (苦難) |

The script path is in section 2. [data: text; code: script]

**The only plain statement of the effect is the Vanquisher's Seal's description, and the player gets the Seal last.**
Joining gives the Champion's Tablet (lot 2009000, item 50940000). Its text is about the ranking only. The Seal is the
covenant's rank-3 reward: the stone's offering routine gives lot 2009011 (Great Magic Weapon) at covenant level 1,
2009012 (First Dragon Ring) at level 2 and 2009013 (Vanquisher's Seal) at level 3 (`f130362`, dev name
プレイヤーの誓約レベルを取得 "get the player's covenant level"). Where else the Seal could come from, by search: lot
2009013 is the only `ItemLotParam` row with item 40760000. No shop row and none of the 370 per-map GameData params holds
40760000 or 2009013, and no other script names the lot. Three `PlayerStatusItemParam` rows (7000, 2000015, 2010013)
list it; which characters those loadouts belong to wasn't checked. [data: params, scripts]

**Victor's Stone is the only covenant object that asks more than once.** Across the 538 PC scripts, 1360 and 1361 are
shown only by the stone's machine. A script in `event_m10_25` (Black Gulch tar, machine 4008000) also contains the
number 1360, but as an argument to a condition command, not as a dialog (checked by hand). Every other covenant asks one
question (1330-1338 or 1340-1348). [data: script scan]

**The Japanese ties the warnings together with one word, 苦難 "hardship".** Shalquoir's hint, question 1 and the Seal
all use it, plus 苦難に挑む "take on hardship" in the Seal. The English uses a different phrase each time ("greater
challenges", "arduous path", "the harder path"), so the thread is lost. Question 2 is a plain "really?" in Japanese.
[data: text]

## 2. How the stone asks (script)

`talk_m10_04_00_00.esd` machine 7860, dev name 強者の石碑 (section 4). Choosing "Swear covenant" at the stone runs
machine メニュー項目：誓約を交わす：強者の石碑 ("menu item: swear covenant: Victor's Stone"):

1. Already in covenant 8: dialog 1305 "You already belong to this covenant", end.
2. Otherwise **1360**. Yes leads to **1361**. Yes leads to machine 誓約締結：OBJ：貴重品 ("covenant join: object:
   valuables"). That machine asks **1337** if you have no covenant, or **1347** if you have one. Yes joins, unless a
   phantom is present, in which case it shows 1311. No or Back at any question ends it.

The "valuables" copy of the join routine differs from the shared one in one way: it won't give a second Champion's
Tablet if you already hold one. [code: script]

## 3. Inactive: what the script and text hold but never show

- **The stone still holds the shared one-question route.** State s4 of the "swear covenant" machine calls the shared
  library 【Lib】誓約締結：OBJ, which every other covenant object uses and which asks only 1337 / 1347. No transition
  leads to s4 (state-graph search from s0). The live path reaches the same 1337 / 1347 question by way of 1360 and 1361.
  Likewise, the "valuables" machine's state that calls the shared join action (【Lib】イベントアクション：誓約：OBJ)
  has no way in. My reading, not stated anywhere: the two extra questions were added on top of the standard join, and
  the old route was left in place. [data: reachability; inference: the history]
- **"Nothing more to offer"** (1309, "There is nothing more to offer. You have done fine work.") sits in a dead state
  of the stone's offering routine, so the stone never says it. The other covenant objects that use 1309 reach it.
  [data]
- **Generic covenant dialogs no script uses**: 1312 (you belong to another covenant; abandon it to join another?), 1313
  (a second "No covenant to abandon") and 1316 ("Cannot do this now"). None names the Champions. The per-covenant
  1340-1348 questions do 1312's job. Scan: every state of all 538 PC scripts, for the numbers 1300-1361. [data]
- **No unused Champions text was found.** Every entry that names the covenant, the stone, the Tablet, the Seal or the
  awestones is used. The English searches covered every English FMG of PC Scholar, PS3 Scholar and v1.00, for
  champion / victor / arduous / awestone, plus phrasing about enemies growing stronger or summoning. The Japanese
  searches covered every Japanese FMG of PS3 Scholar and v1.00 for 覇者 and 苦難, and both Network Tests for 覇者.
  v1.00 and Scholar return the same set of entries. [data]

## 4. Developer names and messages

- **The stone's dev name is 強者の石碑, "monument of the strong"** (the `.edd` machine name for 7860, and in three of
  its sub-machine names). The shipped Japanese is 覇者の石碑, "monument of the champion" (`npcMenu` 8400, Shalquoir
  77701910). The script names don't call it a warning, a difficulty mode or anything more. [data: .edd]
- **No developer message about the covenant in the programs.** The PC exe and the PS3 v1.00 and Network Test EBOOTs
  were searched for 覇者, 強者, 苦難, 誓約 and 石碑 (UTF-16 LE / BE, Shift-JIS, UTF-8, EUC-JP) and for champion, victor
  and covenant (ASCII and UTF-16). The 覇者 hits in the PC exe are byte coincidences inside code. The 誓約 hits are
  network debug messages about duel phantoms, which name other covenants. The only Champions-related string is the
  bare name "Covenant of the Fittest". It sits in a run of English covenant names in the PC exe ("Brilliant Covenant",
  "Abysmal Covenant", ...) next to "Master of Hexes", which look like achievement names. No description is stored with
  it. [data]

## 5. Other builds

- **PS3 v1.00, 1.10, PS3 Scholar and PC Scholar:** the stone's script is identical (every machine reachable from 7860,
  sub-machines renamed in call order, diffed). The English and Japanese of 1360, 1361 and the Seal's description are
  the same in v1.00. [data]
- **Network Test:** none of it exists. No text anywhere names 覇者 or Champion. Its covenant dialogs stop at 1320 (no
  1330-1361), and it has no Majula talk script. The covenant and all its warnings arrived between the Network Test and
  v1.00. [data]

## Aside: the game is plainer elsewhere

The Bonfire Ascetic's texts state their effect outright: `DetailedExplanation` / `SimpleExplanation` 60527000 (enemies
near the bonfire grow stronger; it can't be undone), `mapevent` 1400 and 4005. The Japanese gift text (`charamaking`
11090560) adds "unneeded unless you seek greater heights". So the vagueness at Victor's Stone isn't for want of a plain
way to say it. That is an observation, not a claim about intent.

## Related

- [The Vanquisher's Seal](vanquishers-seal.md): the Seal itself (its one source, how rank is earned, what wearing it does).
- [Sweet Shalquoir's lines](shalquoir-talk.md#5-talk-the-rotations), section 5: when her Victor's Stone line plays (her default Talk rotation, 5th block).
