# A second version of a boss, beside the original (PC Scholar 1.0.3.0, 2026-12-16)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

> Dark Souls II: Scholar of the First Sin, PC, Steam 1.0.3.0. Written 16 December 2026 from tests L89 and L96. Goes with
> [giving a boss another game's moves](boss-animation-port-how-to.md).

## Summary

- **A boss can exist twice in one install:** the game's own, and a copy with its own moves, AI, name and fight. Data files only. [live L96]
- We tested it with Looking Glass Knight: an altered copy on its own menu entry, the original untouched on the ordinary one.
- Four easy things to miss: the copy's **AI file**, its **animation network id**, a **boss number** of its own, and (if you change his damage) a **weapon row** of his own.

**Why bother?** The Mod Engine serves one file per path. Change `c5040`'s animations and every Looking Glass Knight changes. A copy is the only way to have both.

## What the copy needs

`old` and `new` are six-digit enemy ids, `oldc` and `newc` four-digit model ids.

| # | What | Why |
|---|---|---|
| 1 | An EnemyParam row `new`, copied from `old`, with `chr_id` = `newc` | his model [live L89] |
| 2 | In the same row, `behavior_param_id` = `new` | animations, TimeAct and **sounds**. Without it the copy plays the original's moves [live L89] |
| 3 | Rows `old` and `old` + 10 of EnemyBehaviorParam, -Second, -Third and EnemyComboBehaviorParam, copied to `new` | his attacks |
| 4 | The same for BossParam, LockOnParam, CameraExFollowParam and BossEnemyGenerateParam, where the rows exist | numbered like the enemy; copied to be safe, not tested one by one |
| 5 | His files under the new numbers: model, textures, animations, three TimeActs (no sound bank: see "His sounds"), and the player's `c0001_c<id>` bundle if there is one | the exe builds the paths from the ids [code] |
| 6 | The same renaming for the files *inside* those bundles that carry the number | |
| 7 | An EnemyDefaultLogicParam row `new` with `enemy_param_id` = `new`, **and** the file `ezstate/ai<new>.esd` | his own AI [live L96]. A row naming a file that isn't there is the likely reason an early copy had no body [inference] |
| 8 | A new network id in his `.nmb` | below |
| 9 | A SoundFootParam row `newc` | his footsteps, below |

The new numbers must be free in the archive and in all of those params, and **`newc` must be in the original's family of ten**: 5040 can become 5041 to 5049.

### His sounds

The game takes the animation number (`behavior_param_id` / 100), rounds it down to tens, and uses the result twice: for the sound bank it loads, and for the name of every sound he asks for. [code] The names are in one master list, `sound/frpg2.fevbnd.dcx`,
which only knows the game's own characters. Our first copy of Looking Glass Knight was 5050, so his lightning asked for `c505007008`, which doesn't exist, and the sword lit up in silence. [live L98, run 4; the cause is from code and data] The original's is `c504007008`.

Number the copy 5041 and it rounds to 5040: same bank, same names, nothing to copy. [code; built, not played yet] The game does this itself: none of its 18 animation sets with a number not ending in 0 has a bank of its own, and 14 of them have one at the rounded number
(5061, 5062 and 5065 use 5060's). [data]

**Footsteps are the exception.** Their names use the exact number, unless SoundFootParam has a row for it: two bytes for the number to use, then one for the kind (0 = the common footsteps, 1 = that number's own). [code] Give the copy a row pointing at the original.
All 42 rows the game ships are zeros, so kind 1 comes from the code alone. [data; built, not played yet]

### Give the network its own id

The exe files a character's animations under a number stored inside the `.nmb`, not under his model id. If that number is already loaded, the second character joins the first one's set. [code] Our first copy kept the
original's, and **every** Looking Glass Knight had the new moves, whichever entry we picked. [live L96, run 1] One changed number fixed it. [live L96, run 2]

The 173 character bundles in the PC archive hold 173 different ids. [data] The id is in the network's asset table, in the entry of type 10.

### Damage rows of his own

**The game finds a boss's behaviour rows through his weapon**, not through `behavior_param_id`: EnemyParam `equip_weapon_id_0` names an EnemyEquipWeaponParam row, and that row's first field is the id of his behaviour rows. [code] A copy that still carries the original's weapon
attacks with the original's rows. We missed this: a left-hand hitbox we had removed on the copy's rows still hit. [live L98] So copy the weapon row too, put `new` in its first field, and name it in the copy's EnemyParam row. [data; built, not played yet]

Then the damage rows. Copied behaviour rows still point at the original's, so changing one changes both bosses. Copy the rows you need (whole chains, with their links corrected) and point the copy's behaviour rows
at them. [data; built, not played yet]

### Your half of his grab

A grab is two animations: his, in his own bundle, and yours, picked by the player's animation set (`morpheme4/chr/c0001.anibnd.dcx`). The game sends the player one number, `((80 + stance) * 100 + attack) * 10000 + behaviour id / 100`,
and the set tests both halves of it. [code] Sir Alonne's grab (attack 16) is category 8016, enemy 6800. Our copy of him was 6970, which the set doesn't know, so you hung in the air while he played the lift and the overhead swing. [live L98, run 3; the cause is from code and data]

Each test is a range, low and high, and both ends are normally the same number. [data] So raise the high end until it takes in the copy: 6800 to 6801. Nothing else changes, and the original's grab still works, as long as no other enemy with a grab in
the same category sits in between. [data; built, not played yet] Pick the copy's number with that in mind.

Of the 63 `c0001_c<id>` bundles in the PC archive, most of the clips are these "being grabbed" animations (87 of 96). [data] They keep their own names when the file is copied, which is right: the player's set asks for them by name.

## Giving him a fight

| What | Where |
|---|---|
| A spawn | new GeneratorRegistParam, GeneratorLocation and GeneratorParam rows in the arena's map, copied from the original's |
| A boss number | GeneratorParam `Unk02`, one no other spawn in the map uses. The fight's BossBattleParam row names it in `Unk06` (`Unk07` and `Unk08` for a second and third boss) [data; live L96] |
| A fight row | a copy of his BossBattleParam row, with the new boss number |
| A name | a new id in `charaname.fmg`, in every language, named by that fight row (`name_text_id_0`) [live L94, L96] |

**Both spawns stand in the arena unless you remove one.** As the map loads, the event script removes the one you don't want with `1:131721(<spawn>, 0)`, chosen by a flag. [live L96] For flags that are safe to use, see
[event flags and free ids](../modding-scripts/event-flags-and-free-ids.md).

**Then the fight script.** Every state that names the original's spawn or fight row needs a twin that names the copy's, with the flag deciding between them. Search for the numbers; don't assume where they are. Looking Glass Knight is
named in two places, Sir Alonne in three and the Lost Sinner in four. [data] See [event script groups](../modding-scripts/event-script-groups.md).

The kill flag, soul and rewards can stay shared.

## Picking him

We added one page, "Alpha bosses (test builds)", to the Boss Arena's fight list, listing only the altered bosses; the originals stay on the ordinary pages. Choosing an altered boss sets his flag. The hub map clears the flag each time it loads, so the ordinary
list and the boss rush always get the original. [live L96] How the menus work: [NPC menus](../modding-menus/npc-menus.md).

## Check it before you play

- No row or file of the original's has changed.
- Spawn, enemy, model, behaviour, AI, fight row and name all agree.
- The network id is different from every other character's.
- Every script state that names the original has its twin.
- The flags aren't used by the game, and the hub clears them.
- If the original has a grab, the player's animation set accepts the copy's number too.

## Not known yet

- **Several copies in one install.** A build with three (Looking Glass Knight, Sir Alonne, the Lost Sinner) passes these checks and worked in a first run [live L98]. Each fight hasn't been reported on separately yet.
- **Second phases.** Fume Knight has a separate enemy row for his second phase. We haven't copied it.
- **A fixed list in the exe.** Nine animation ids (1270, 1380, 3071, 6031, 6660, 6750, 6880, 7005, 7420) are on a list that sets which weapon stance the animations start in. It's set again every frame, so only the first frame should differ. A copy of one of them isn't on it. We saw nothing odd with Fume Knight's copy (6750). [code]
