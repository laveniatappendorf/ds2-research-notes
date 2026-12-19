# Sweet Shalquoir: her lines and what triggers each one (2026-12-09)

!!! success "Status: Confirmed in code"
    Read from the game's code or logic (disassembly or data), but not run live. See [status labels](../status-labels.md).

Build: PC Scholar 1.0.3.0 (`pcsotfs`). Her talk script is the same in PS3 v1.00, PS3 1.10 and PS3 Scholar (section 6).
Sources: her talk script `ezstate\talk_m10_04_00_00.esd` (machine 7770, dev name 猫 "cat") and its `.edd`, her
`NpcTalkParam_m10_04_00_00` rows, the English talk text `menu\Text\English\talk\m10_04_00_00.fmg`, and the event
script `event_m10_04_00_00.esd`. All read from the game archives. The archive's script matches the Debug copy's
`talk_m10_04_00_00.esd.orig` byte for byte (SHA-1 ca4f1a92...). [data]

The lines are described below in our own words.

## 1. Her text

100 English entries, ids 77700000-77705070. They come in blocks: in `NpcTalkParam`, every row has
`play_next_line` = 1 except the last row of each block, which has 0. The field name comes from SmithBox's DS2S def; the
1-then-0 pattern in every block fits that name. So a script that starts a block plays the whole block. Every voiced row
has `audio_id` = `text_id`. [data]

| Block | Lines | What she says (paraphrase) |
|---|---|---|
| 77700000-070 | 8 | First meeting: notes you're Undead and close to falling apart, gives her name, remarks on your smell |
| 77700100-110 | 2 | Leaving the menu, "satisfied" farewell |
| 77700200-210 | 2 | Leaving the menu, "nothing suited you" farewell |
| 77700300 | 1 | Walking off mid-menu: "haste makes waste" |
| 77700400-430 | 4 | Default greeting: pretends to forget you, likes your scent |
| 77701000-020 | 3 | Talk: this place is dead, things crumble so new things can be born |
| 77701100-120 | 3 | Talk: Majula gets peculiar visitors |
| 77701200-260 | 7 | Talk: the four Old Ones, so old no one knows their names; your scent grows nicer each day |
| 77701300-340 | 5 | Talk: the bastille built to lock up the Undead, the **Lost Sinner** inside |
| 77701400-470 | 8 | Talk: human vanity and iron castles, the liar who became **Ichorous Earth** |
| 77701500-540 | 5 | Talk: the hole in Majula, vermin below, someone **Rotten** further down |
| 77701600-670 | 8 | Talk: men consumed by fascination, the traitor, the **Writhing Ruin** still searching |
| 77701700-770 | 8 | You've grown; go to the castle and meet the King, who once smelled like you |
| 77701800-850 | 6 | Talk: the man by the sea and covenants |
| 77701900-930 | 4 | Talk: **Victor's Stone** behind her |
| 77702000-040 | 5 | You're looking for the King; he keeps company with the dead |
| 77702100-130 | 4 | A great creature far to the east; open the door and go in |
| 77702200-230 | 4 | Trespassing in the dreams of those who crossed the sea |
| 77702300-320 | 3 | "We must now part", because she's a cat |
| 77702330-340 | 2 | "Honourable Sovereign, take your throne" |
| 77702700-730 | 4 | The glint in your eyes, the scent of many sins |
| 77705030 / 040 / 050 | 3 | Reactions to being hit (mocking) |
| 77705070 | 1 | Her death line (laughing) |

The talk ids her script uses for hostility map to other text ids: 77709400 / 410 / 420 -> 77705030 / 040 / 050
(voiced); 77709600 -> 77705070 (voiced); 77709000 / 9100 / 9200 / 9300 / 9500 -> 77706000 / 77705000 / 010 / 020 /
060. Those last five have `audio_id` 99999999 and `hide_subtitle` 1, and PC Scholar has no English text at them. [data]

## 2. How a talk starts

Machine 7770 first calls the library 【Lib】イベント：分岐 ("event: branch") with her flags 103870, 104370 and 104020181.
103870 is her hostile flag ([NPC menus](../modding-menus/npc-menus.md)). The library checks 104370 first: if it is on, the
library waits for 104020181 and returns 0. Otherwise it returns 1 if 103870 is on, else 0. Her script handles only 0,
which leads to the talk state.
104370 and 104020181 aren't decoded. [code: script]

**She never turns hostile through this script.** A state-graph search from s0 over every machine her script uses (PC
Scholar; scratch `shal_reach.py`) found no transition into the "first hostile" state (77709100), the "hostile again"
state (77709200) or the "hostile" state (77709500). With 103870 on, the script waits and plays nothing. [data]

Hitting her: up to two reactions per damage count. The talk state goes to 【Lib】敵対化待ち ("waiting to turn
hostile") after her 1st and her 2nd hit (`f130311(1)`, dev name "number of times damaged"; flags 104020184 / 104020185
stop each one repeating). The library rolls a random number (`1:1(0, 0, 100)`, dev name 乱数生成 "generate random
number") and plays one line by band: 80-100 and 20-40 "Oh what now" (77705030), 60-80 "spare me" (77705050), 40-60
"keep trying" (77705040), below 20 nothing. That is roughly 40 / 20 / 20 / 20 %, if the roll is uniform. Whether the
two flags reset on reloading the map wasn't checked: they are nine-digit map-local flags. [code: script]

If her HP falls below 1 (`f130301() >= 1` fails) she plays her death line (77705070). Whether her HP can actually drop
wasn't checked. [code: script]

## 3. Talking to her: the line before the menu

Machine 猫：会話 ("cat: conversation"), each time you talk to her. First match wins. [code: script]

| Check | Plays | Then |
|---|---|---|
| Flag 205500 off (never met) | First meeting, 77700000-070 | sets 205500 |
| `f130307() == 2` and flag 205501 off | Sins line, 77702700-730 | sets 205501, so once only |
| otherwise | the greeting below | nothing set: it plays every time |

`f130307` is 【ステータス】プレイヤーの生者亡者タイプを取得, "get the player's living/hollow type" (dev name from the
`.edd`). What value 2 stands for is **not settled**. The only other script that reads it is the sealed man's talk in
Aldia's Keep (`talk_m10_15`, machine 7710 封じられた人; the model c7710 is Navlaan's per [NPC invaders](npc-invaders-pc.md)). That
script treats 1 and 2 alike and 0 apart. To settle it, decompile the handler for function 130307, or read the value
live as human and as hollow.

**Greeting** (machine 猫：初回会話, "cat: first conversation", though it is the greeting on every later visit). First
match wins:

| Order | Condition | Greeting |
|---|---|---|
| 1 | Flag 100972 on: the Giant Lord's global "beaten" flag (BossBattleParam row 2010000, `DS2 Boss Arena\bosses.md`) | 77702300-320, "we must now part" |
| 2 | Holding the Ashen Mist Heart (item 50910000, `f131401` = item count) | 77702200-230, the dreams of those who crossed the sea |
| 3 | Holding the King's Ring (item 40510000) | 77702100-130, the great creature to the east |
| 4 | Flag 201700 on: set by Queen Nashandra's first talk (`talk_m20_21`, machine 王妃：通常会話, line 70200000) | 77702000-040, the King keeps company with the dead |
| 5 | Flag 102083 on: all four Old Ones beaten (below) | 77701700-770, go and meet the King |
| 6 | otherwise | 77700400-430, the default greeting |

**102083** is set by the Majula event OBJ：龍の巫女：ボス撃破カウンター ("Emerald Herald: boss-kill counter",
`event_m10_04` machine 111054). It sets 102083 once all four of these global flags are on: 100963 The Lost Sinner,
100952 Old Iron King, 100966 The Rotten, 100951 The Duke's Dear Freja (flag-to-boss from `DS2 Boss Arena\bosses.md`).
[code: script; data: boss table]

## 4. Her menu

`NpcEventParam` row 77700000. Besides her shop and Talk, it has Abandon covenant and a Covenants entry. The Covenants
entry is on no other NPC, and what it opens isn't known ([NPC menus](../modding-menus/npc-menus.md)). [data]

| Choice | What happens |
|---|---|
| Talk | the Talk rotation, section 5 |
| Abandon covenant | runs a machine named 免罪の教戒師：メニュー誓約解除 ("Pardoner: menu covenant release"). With no covenant it shows "No covenant to abandon"; otherwise it asks "Abandon covenant?". A phantom present blocks it; otherwise it abandons and sets 104020193 (texts `mapevent.fmg` 1302 / 1303 / 1304 / 1315). Three of its states, which play Pardoner lines 78405300-500, have no transition into them |
| Leave | if 102083 is on: **no line**. Otherwise "satisfied" (77700100-110) if 104020193 is on or `f130453()` ("NPC window usage result") is non-zero, else "nothing suited you" (77700200-210). Reading the usage result as "bought something" is an inference |
| Walked off / cancelled (window result 19) | if 102083 is on: no line. Otherwise "haste makes waste" (77700300) |

So once all four Old Ones are beaten, she says nothing when you close her menu. [code: script]

## 5. Talk: the rotations

Machine 猫：メニュー会話. First match wins. [code: script]

| Order | Condition | Plays |
|---|---|---|
| 1 | 100972 on (Giant Lord beaten) | 77702330-340, "take your throne", every time |
| 2 | Holding the King's Ring | Old Ones rotation A |
| 3 | 201700 on (Nashandra has spoken to you) | Old Ones rotation B |
| 4 | 102083 on (all four Old Ones beaten) | Old Ones rotation C |
| 5 | otherwise | the default rotation |

Each rotation steps one block per Talk and loops. It remembers its place in global flags:

- **Default rotation** (flags 205510, 205511, 205512, 205517, 205518): 77701000 (place is dead) -> 77701100 (peculiar
  visitors) -> 77701200 (the Old Ones) -> 77701800 (the man by the sea, covenants) -> 77701900 (Victor's Stone) -> back
  to the start. Her Victor's Stone hint, set beside the game's other warnings about the covenant:
  [Victor's Stone warnings](victors-stone-warnings.md).
- **Old Ones rotations A / B / C**: 77701300 (Lost Sinner) -> 77701400 (Ichorous Earth) -> 77701500 (the Rotten) ->
  77701600 (the Writhing Ruin) -> back to the start. The three keep separate places: A in 205541-205544, B in
  205531-205534, C in 205521-205524.

So her four Old Ones hints come only after one of three things: you hold the King's Ring, the Queen has spoken to you,
or all four are already dead. Before that, Talk gives only the five default blocks.

**States with no way in** (same state-graph search as section 2). Each holds a line that is reachable elsewhere:

- The default rotation has states for the four Old Ones hints (flags 205513-205516). Nothing transitions to them.
- Rotations A, B and C each have a fifth state, playing 77702100, 77702000 and 77701700 respectively (flags 205540,
  205530, none). Nothing transitions to them. Those three blocks still play as greetings (section 3).
- The Talk machine has a state for 77702200 (Ashen Mist Heart). Nothing transitions to it. That block plays only as
  the greeting.

Every one of the 100 English entries is played by at least one reachable state. Exceptions: the death line needs her
HP to reach 0, and the silent hostility rows sit in unreachable states, apart from 77709300 ("killed the player"),
which needs her to kill you.

## 6. Other builds

- **Script:** the cat's machines are identical in PS3 v1.00, PS3 1.10, PS3 Scholar and PC Scholar. Checked by dumping
  every machine reachable from 7770, renaming sub-machines in call order and diffing. [data]
- **English text:** PC Scholar = PS3 Scholar = PS3 1.10. PS3 v1.00 differs in punctuation in five lines (77700410,
  77701250, 77701420, 77702720, 77702730). It also has "(no -line)" placeholders at the five silent ids (77705000 /
  010 / 020 / 060, 77706000); its Japanese has ― there. Later builds leave those ids empty. [data]
- **Network Tests (US and JP):** no `talk_m10_04` script. The only Shalquoir text is the draft in the language-less
  `menu\Text\talk` folder: 68 lines of a different character (a guide who needs a ring to be understood). It is
  translated in `..\..\DS2 Vanilla\findings\nt-draft-talk-folder.md`. [data]

## 7. Open

- What `f130307() == 2` means (section 3). This decides when the sins line plays.
- Whether her HP can reach 0, and so whether the death line can play.
- What flags 104370 and 104020181 are, in the event-branch call.
- What the `f131401` item-count call's last argument does: 1 in the greeting, 0 in the Talk branch's King's Ring check.
- No live test of any of this.

## How it was read

Scratch scripts: `esd.py` with sub-machine ids kept raw (`esd.ANON = 0x80000000`), so they match the `.edd` machine
names, as `DS2 Boss Arena\drafts\majula-menu\dump.py` does; `edd.py` for the names; `paramdef.py` for `NpcTalkParam`;
`fmg.py` for the text; a scan of all 538 PC scripts for the flag ids. `esd.py`'s comparison opcodes are the corrected
ones of 3 Dec (E-104).
