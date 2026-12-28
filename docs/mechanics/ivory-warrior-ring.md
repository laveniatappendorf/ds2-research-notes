# Ivory Warrior Ring: what its two numbers do (PC Scholar 1.0.3.0 live, PS3 Scholar and PC code, 25 Nov - 3 Dec 2026)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

**Status (3 Dec 2026): settled.** Both of the ring's numbers are known: live on PC Scholar 1.0.3.0, and in code on PS3
Scholar and PC. This is the one note on the ring. On 3 Dec 2026 it took in the L13 run sheet, the RPCS3 trace plan, the
26 Nov review and the PvP plan, which are archived (Appendix C).

Question: what does the Ivory Warrior Ring do? Its text says "Attacks greatly decrease enemy stamina", but its effect
script sets two separate numbers. What is each one?

## Answer

- While worn, the ring adds **20 to status slot 21** and **4 to status slot 22**. No other effect script sets either
  slot (section 1).
- Both numbers do the same job: **+10 stamina damage per point on a hit the target blocks**. The game uses one of
  them per blocked hit, picked by the category of the character who blocks:
  - **slot 21** when an enemy, NPC or boss blocks: **+200** with the ring;
  - **slot 22** when a real player blocks (category 1 or 2): **+40** with the ring, a fifth.
- **Slot 21 is live** against a shield enemy (L13, 25 Nov): one test attack's blocked hits went from 152.09 to 352.09
  stamina damage.
- **Slot 22 is live** against another player (L43, 3 Dec: two PCs on the Seamless Co-op mod, friendly fire on). The
  blocker lost 244.12 + 40.00 per blocked hit with the ring, and slot 21 added nothing.
- The bonus is scaled down with the rest of the hit by the attack's distance cut (code; the L13 log fits it hit by
  hit).
- In the L13 runs the ring changed nothing else: not unblocked hits, HP damage, poise, the regen delay or the
  attacker's own stamina (one attack, two targets).
- Both numbers ride on the wearer's own hits. On PS3 they are also packed into the hit message sent to the blocking
  player's game (section 6). The PC version of that message hasn't been found.
- **History:** the hit-record bytes they fill date back to the Network Test, but nothing filled them until 1.04-1.06,
  and the first build we've seen read them is 1.08 (1.06's reader is unread). PS3 1.06 has a draft of the script with
  slot 22 at 10, cut to 4 before the ring's item row appeared in 1.08. So the player / enemy split came with the ring
  (section 7).
- **Not tested:** an invasion, play on FromSoftware's servers, a ring wearer who blocks, and other attacks
  (section 9).

## How sure we are

| claim | basis |
|---|---|
| The ring adds 20 to slot 21 and 4 to slot 22 | **data**: its effect script, the same bytes in PS3 1.08, 1.10, PS3 Scholar, PC 1.12 and PC Scholar |
| Slot 21 = +10 stamina damage per point on a blocked hit (ring: +200) | **live** (PC, L13: 46 blocked hits at exact values) and **code** (PS3 and PC) |
| The bonus is scaled with the rest of the hit by the distance cut | **code** (the PC caller), and the L13 log fits it hit by hit (section 3) |
| Slot 22 replaces slot 21 when the blocker's category is 1 or 2 | **code** (PS3, and a byte-exact PC decompile) and **live** (PC, L43: 24 blocked hits at exact values, 1 lower hit and 5 guard breaks) |
| Category 1 = your own character, 2 = another real player's character on your game | **code** (PC creators, [character categories](character-categories-pc.md)) and **live** for both (L43, read on both games) |
| So the ring gives +200 per blocked hit against enemies and NPCs, +40 against players | **live**: +200 against a shield enemy (L13); +40 against a player in a two-PC Seamless Co-op session with friendly fire (L43). Not tested: an invasion, FromSoftware's servers |
| Slot 22 does nothing else | **not shown**: nothing else was found by the L13 runs (section 3) or the code searches (sections 5 and 6) |
| Which game (the attacker's or the blocker's) decides a blocked hit in PvP | **open**, and it doesn't change the result: both games see the blocker as a category with the player gate (section 4) |

## 1. The ring and its script

**The item.** Ivory Warrior Ring, ItemParam / RingParam 41030000. SimpleExplanation "Attacks greatly reduce enemy
stamina"; DetailedExplanation "Attacks greatly decrease enemy stamina." Neither line mentions blocking, or a second
effect.

**The script.** `SpEffectRing.emevd` event 41030000 (event id = item id), four instructions:

| instruction | meaning |
|---|---|
| `100130:2 (40, ...)` | status icon 40 |
| `100040:1 (5449, 220, 45, ...)` | SFX 5449 |
| `1000:0 (21, 0, 20)` | byte slot **21** += **20**, while worn |
| `1000:0 (22, 0, 4)` | byte slot **22** += **4**, while worn |

`1000:0` adds to a byte at `status + 0x305 + index` ([tearstone rings](tearstone-rings.md#3-the-threshold-byte)), so
slot 21 is `status + 0x31A` and slot 22 `status + 0x31B`, the last byte of the array. The status object rebuilds that
array from the active effects **every frame**: a poke of slot 21 was back to 0 within 0.85 ms (wall clock). So the
live tests changed the ring's amounts in its loaded script instead (`ivory_pc.py patch`, section 3).

**No other effect script sets either slot.** Search: every `1000:k` user in PC Scholar's `SpEffect*.emevd`
(`scripts\slot_users.py`). The community SpEffect dump agrees: each slot's name appears once in the whole dump set, in
this event. That covers scripts, not code.

**Names.** The community SpEffect dump (`Ref\SpEffectDumps`) labels the two lines
`ChrStatusValue.BlockStaminaDamage` (slot 21) and `ChrStatusValue.Unknown22` (slot 22). Those labels aren't in any exe
we have (`Ref\SpEffect dev names.md`), so they're the dump author's names: support, not proof. The first
agrees with what we measured; the second shows slot 22 had no name.

**`1000:0` slots by build:**

| build | slots used | 21 / 22 |
|---|---|---|
| PS3 v1.00, 1.03; PC 2014-03-31 | 0-5, 7, 8, 12, 13, 17-20 | unused |
| PS3 1.06 (read 27 Nov 2026) | adds 6, 9, 10, 11, 14, 21, 22 | event 41030000 only, as an earlier draft: SFX 5449, `1000:0 (21, 0, 20)`, `1000:0 (22, 0, 10)`, no status-icon instruction. RingParam has no row 41030000 yet |
| PS3 1.08, 1.10, PS3 Scholar, PC 1.12, PC Scholar | adds 6, 10, 11, 14, 21, 22 | the Ivory Warrior Ring only |
| Network Test (US, JP) | none: the NT scripts status effects with a different command set | n/a |

**The item's own history** (from other notes):

- **1.06 placeholder name.** In PS3 1.06 (data built 26 Jun 2014) item-name slot 41030000 reads "no text" in English and
  carries the Japanese working label （削除）奪取, "(deleted) seizing". In 1.08 (9 Sep 2014; we don't have 1.07) it
  becomes "Ivory Warrior Ring" (`Research\DS2 Vanilla Patches\findings\1.03-to-1.08.md`, not on this site yet).
  The script above is already in 1.06, before the item row exists.
- **The icon is older than the ring.** IC_0041030000 is the Network Test's Ring of War icon IC_0040050000, shifted one
  pixel; after the shift the mean difference is 2.7 out of 255, re-encoding noise. Retail kept id 40050000 as the Ring
  of Steel Protection with new art. Source: [the unknown ring icons](../unused/unused-ring-icons.md), which found the icon in v1.10 and PS3 / PC Scholar.

## 2. The tests at a glance

| test | when | build | what was done | result | logs |
|---|---|---|---|---|---|
| **L13** PC live runs (A-G, V0, V1) | 25 Nov | PC Scholar 1.0.3.0, offline | the ring's amounts changed in its loaded script; blocked and unblocked hits on a shield enemy and on the Huntsman's Copse Forlorn | slot 21 = +10 per point on blocked hits; slot 22 changed nothing (both targets take the slot 21 path) | `Research\DS2 Scholar PC\logs\ivory_2026-11-25.tsv` (copy in `data\`) |
| PC tag scan and Cheat Engine | 25 Nov | PC Scholar | ring at 59 / 167; memory scan for tagged hit records; CE "find out what accesses" | four record copies at fixed addresses; CE's debugger froze and crashed the game, so the PC debugger route is closed (section 5) | `data\ivory_ce_callers.txt` |
| **L41** session 1 (RPCS3, LLVM) | 25 Nov | PS3 Scholar BLUS31528 | character made; an RPCS3 patch tags every player hit record with 59 / 167 | the patch runs: an enemy's guard broke on the first blocked hit every time (+590) | Appendix A |
| **L41** session 2 (RPCS3 interpreter + GDB) | 25 Nov | PS3 Scholar | three breakpoint sweeps on loads and copies of the record | the tag followed into the damage struct and the hit message; the reader found by reading the damage struct's other users (section 6) | `data\ivory_trace_*.jsonl` |
| Review and AI council (desk) | 26 Nov | PS3 and PC code | every test, code read and claim re-checked; new code read; three outside reviewers | the code reading holds; wording fixed; tests ranked (section 8) | `Archive\Research\DS2 Scholar PC\review\2026-11-26-ivory\` |
| **L43**, two-machine version (R0-R6) | 3 Dec | PC Scholar 1.0.3.0 + Seamless Co-op v0.0.8 | a real player blocks; the attacker's slots set by hand | slot 22 live for a blocking player; category 2 read live (section 4) | `Testing\Completed\L43 Ivory ring slot 22 forced category\logs` |
| L41 branch check | not run | PS3 Scholar | stop in the reader, normal hit then category forced to 2 | optional now (section 9) | `Testing\L41 Ivory ring PS3 branch check` |
| L42 PC leftovers | not run | PC Scholar | guard break, stagger and riposte with slot 22 raised | waits for a forced category (section 9) | `Testing\L42 Ivory ring slot 22 PC leftovers` |
| Forced-category check (L43 as first planned) | not run | PC Scholar | write an enemy's category byte, then hit it | not needed after the two-machine run; kept for L42 (Appendix B) | n/a |

## 3. L13: blocked hits on an enemy (PC, 25 Nov)

### Harness and method

`Research\DS2 Scholar PC\tools\ivory_pc.py`, run as `uv run --no-project --python 3.12 python -I -X utf8
tools\ivory_pc.py <command>`. It reads by default; writes are offline-only and logged to `saves\pcmem_writes.log`. The
hit log is `logs\ivory_<date>.tsv`, one row per hit. Each run started only on the author's go.

| command | what it does |
|---|---|
| `show` | the player's slot 21 / 22, stamina, poise, HP |
| `probe <row>` | HP, stamina and poise of the live enemies of an EnemyParam row (read-only) |
| `scan <row> [s]` | every float in an enemy's first 0x600 bytes that moves while you hit it (read-only) |
| `log <row> [s] --label L [--chr <address>]` | one line per hit (HP, stamina, poise lost; regen wait). `--chr` for a PlayerCtrl target such as an NPC invader or another player, which the row lookup skips. Since 26 Nov each row also has the target's category (`blocker_cat`) |
| `cat [others] [--chr <address>]` | (26 Nov, read-only) a character's category byte (chr + 0x54) and that row's player gate; `others` lists every other PlayerCtrl object |
| `script` / `patch <a21> <a22>` / `unpatch` | show / set / restore the ring's two amounts in its loaded script. **The ring must be worn** |
| `set` / `restore` | write the status bytes directly. **Doesn't work**: the game rebuilds them every frame |

- The ring was given with the Boss Arena library's item give (the game's own pick-up call). Enemy HP was raised by
  writing chr +0x168 / +0x170 / +0x174.
- One weapon and one attack for every run; which weapon wasn't recorded. No buffs, resins or other rings that touch
  damage or stamina.
- **Target 1:** a shield enemy (EnemyParam 102000). Its stamina at chr +0x1AC / +0x1B4 matches EnemyParam +0x2C (1240);
  +0x1B8 matches EnemyParam +0xFC (4400, a regen value, though not a plain per-second rate while guarding). Its poise
  isn't at +0x218 (reads 0) and wasn't found. Category 14.
- **AI frozen with the shield up** (AI turned off while it guards) gives clean blocked hits from the front and
  unblocked hits from the side, with no counter-hit variance. The AI-on runs (A, B, C) had unblocked hits of 105-297.
- No Die sets the enemy's minimum HP (+0x16C) to 1; once HP reaches 1, a hit that takes no stamina leaves no trace in
  the log. Later runs raised its HP to 9999 instead.
- **Target 2:** the fixed Forlorn in Huntsman's Copse (EnemyParam 694003), a **PlayerCtrl** with category 5 (an NPC
  phantom, not a real player). Its poise is readable at +0x218. AI frozen; it never guarded.

### Results

| run | target | slot 21 / 22 | stamina lost, blocked | stamina lost, unblocked | HP lost | poise lost | regen wait (wall clock) | guard breaks |
|---|---|---|---|---|---|---|---|---|
| A | shield enemy, AI on | 0 / 0 (no ring) | 152.09 (10 of 11; one 130.14) | 0 (2) | blocked 21-22 (first 34); unblocked 171 | n/a | 0.11-0.125 s | none |
| C, void | shield enemy, AI on | meant 20 / 0; logged 0 / 0 (`set` didn't hold) | 152.09 x2, 126.81, 104.32, 91.35 | 0 (2) | blocked 18-22; unblocked 112, 105 | n/a | 0.11-0.12 s | none |
| B | shield enemy, AI on | 20 / 4 (the real ring) | **352.09** (9 of 13; others 332.32, 307.94, 224.18, 141.26) | 0 (2) | blocked 16-41; unblocked 114 | n/a | 0.113-0.125 s | none |
| C | shield enemy, AI on | 20 / 0 | **352.09** (11 of 13; others 350.72, 347.83) | 0 (1) | blocked 22-34; unblocked 114 | n/a | 0.113-0.126 s | none |
| E | shield enemy, AI on | 0 / 100 | 152.09 (1) | 0 (1) | unblocked 297, cut off by the HP floor | n/a | 0.115 s | none |
| E2 | shield enemy, frozen, HP 9999 | 0 / 100 | **152.09** (5 of 5) | 0 (6) | blocked 22; unblocked **114** (5), 110 | n/a | ~0.11 s | none |
| G | shield enemy, frozen | 0 / 0 (ring worn) | **152.09** (6 of 6) | 0 (5) | blocked 22; unblocked **114** (5) | n/a | ~0.11 s | none |
| F | shield enemy, frozen | 100 / 0 | **1152.09** on a fresh guard (2 of 2) | n/a | blocked 22; riposte 1647 | n/a | 0.11-0.12 s | **2 of 2**: the next hit broke the guard (485.82, 408.74 = all it had left) |
| V0 | Forlorn, frozen, HP 9999 | 20 / 0 | n/a | **0** (5) | **106** each | **10.0** each | n/a | n/a |
| V1 | Forlorn, frozen, HP 9999 | 20 / 100 | n/a | **0** (5) | **106** each | **10.0** each | n/a | n/a |

Run D was skipped, since E at 100 showed nothing. Two runs share the label C in the log: 13:29 (the void 0 / 0 run) and
13:36-13:38 (20 / 0, valid).

### What the runs show

- **Slot 21 = +10 stamina damage per point on a blocked hit.** Counted over the whole log: 24 blocked hits at exactly
  152.09 with slot 21 at 0, 20 at exactly 352.09 with it at 20 (9 in B, 11 in C), and 2 at 1152.09 with it at 100.
  Linear. Unblocked hits and HP damage unchanged. Every other blocked value is the distance cut (below) or a guard
  break taking what stamina was left (F: 485.82, 408.74).
- **A guard breaks when a blocked hit's stamina damage is more than the target has left.** F fits this, but the runs
  don't separate "more than" from "at least".
- **Slot 22 changed nothing measured:** B = C (4 vs 0), E2 = G (100 vs 0), V0 = V1 (100 vs 0). Measured with slot 22 at
  4 and 100: blocked and unblocked stamina damage (shield enemy), unblocked stamina damage, HP damage and poise
  damage (Forlorn), the regen wait, and the attacker's own stamina.
  - **The code explains it** (section 6): the shield enemy is category 14 and the Forlorn 5, neither has the player
    gate, so the game used slot 21 every time and never read slot 22.
  - The Forlorn never blocked, so V0 / V1 only speak for unblocked hits.
- **The ring did nothing else in what was measured:** G (ring worn, both amounts 0) = A (no ring).
- **Unblocked hits never took stamina** with this attack. In the community param definitions DamageCtrlParam +0x16 is
  named `is_always_deal_stamina_damage`. It's set on only 59 of 3228 rows, none in the weapon ranges seen before, so
  our attack couldn't show an effect that only applies on that path (field name not checked).
- **Unblocked hits with AI on varied** (297, 171, 105-114): most likely counter hits on an attacking enemy, not the
  ring.
- **Regen:** the enemy's stamina regen started 0.11-0.13 s (wall clock, hit logger) after every blocked hit in every
  run.
- **The attacker's own stamina** read 1863.2 (of 2000) 0.25 s (wall clock) after the hit in every row of the slot 22
  comparisons (E2, G, V0, V1). Six of the 89 rows elsewhere read something else (1833.8, 1718.3, 1592.0, 1856.0,
  2000.0, 1568.0; log lines 12, 20, 22, 52, 79, 80); they look like a different action or timing.
- **Measurement:** the log's `enemy_sp_after` is sampled after regen has started (18-21 above what `sp_lost`
  implies), but `sp_lost` itself is exact to two decimals across runs.

### The lower blocked hits are the distance cut

The reader's caller multiplies the whole result, ring bonus included, by (1 + DamageCtrlParam +0xb0 x t x 0.01),
where t is the hit's 0-to-1 distance value (section 6). With -70 for stamina and -30 for HP (the usual weapon values;
the test weapon's own row isn't recorded), each low blocked hit gives one t that also predicts its HP loss:

| time | run | slot 21 | stamina lost | / full | t | HP predicted | HP logged |
|---|---|---|---|---|---|---|---|
| 13:26:26 | A | 0 | 130.14 | 0.856 | 0.21 | 20.6 | 21 |
| 13:29:21 | C (void) | 0 | 91.35 | 0.601 | 0.57 | 18.2 | 18 |
| 13:29:32 | C (void) | 0 | 126.81 | 0.834 | 0.24 | 20.4 | 21 |
| 13:29:44 | C (void) | 0 | 104.32 | 0.686 | 0.45 | 19.0 | 19 |
| 13:34:22 | B | 20 | 224.18 | 0.637 | 0.52 | 18.6 | 19 |
| 13:34:31 | B | 20 | 141.26 | 0.401 | 0.86 | 16.4 | 16 |
| 13:34:37 | B | 20 | 332.32 | 0.944 | 0.08 | 21.5 | 22 |
| 13:37:27 | C | 20 | 350.72 | 0.996 | 0.01 | 22.0 | 22 |

Times are the hit log's wall-clock stamps. "Full" is 152.09 without the ring and 352.09 with it. An unscaled +200
can't produce 141.26 or 224.18 at all (the base part would be -58.74 and 24.18). Left out: 13:34:01 (a different
action: HP 41, attacker stamina 1592) and 13:37:46 (HP cut off by the No Die floor). To make the fit exact rather than
"the usual values", record the test weapon and its DamageCtrlParam row (+0xac and +0xb0) next time.

### Not covered by L13

Real-player targets (covered by L43); blocked hits on an NPC invader; a guard break with slot 22 raised; stagger by eye
on normal enemies; attacks other than the one test attack; the attacks behind the 59 `is_always_deal_stamina_damage`
rows.

## 4. L43: a real player blocks (PC, two machines, 3 Dec)

L43 was planned as a forced-category check on one PC (Appendix B). It was run with a second PC instead, so a real
player did the blocking and no category byte was written. Runs, logs and the write log: `Testing\Completed\L43 Ivory ring
slot 22 forced category` (README "Runs", `logs\`).

**Setup.**

- Two PCs, each with PC Scholar 1.0.3.0 (the same exe hash, Steam build 9527516), Seamless Co-op mod v0.0.8 (the same
  file hashes) and its own Steam account, online. The rig is described in `Research\DS2 Seamless Coop\README.md`.
- The second PC (B, a laptop) hosted with the mod's Pharros' Heliograph, and this PC (A) joined its world as a co-op
  phantom. B's Hallucinogenic Elixir set "PvP is off / Friendly fire is on".
- Both characters were new SL 12 Warriors (HP 826, SP 920) in Majula, holding a Broken Straight Sword 1200000 (right)
  and an Iron Parma 11020000 (left), read from memory. Upgrade and infusion weren't read.
- Only A wore a ring, the Ivory Warrior Ring, its amounts set with `ivory_pc.py patch` under the write guard's
  `PCMEM_SEAMLESS=1` exception.
- B stood with the Iron Parma raised, and A used a one-handed R1 from the same spacing each time, B's stamina refilled
  between hits. B's stamina was logged on B by `ivory_pc.py log 0 180 --chr <B's PlayerCtrl>` (read-only), run over SSH.

**Categories (run R0, read-only, both machines, 19:29-19:34 by A's clock):**

- each game's own character: **1**, gate 1;
- the other player's character: **2**, gate 1, standing at the position the other game gave for its own character, so
  it's one session;
- the PlayerCtrl-vtable scan found one category-2 object on each game, so no third player was seen (a player held in
  another class wouldn't show);
- two category-7 objects (HP 2376 / 1980) sat at the same positions in both games; which NPCs they are wasn't read.

**Blocked hits on B** (stamina lost per hit; B's SP max 920; loggers 19:38-19:57 by A's clock):

| run | A's slots 21 / 22 | hits | stamina lost | reading |
|---|---|---|---|---|
| R1 | 0 / 0 | 5 | 244.12 each | the base |
| R2 | 20 / 4 (the ring as it is) | 5 | 284.12 each | base + 40 = 10 × slot 22. Slot 21 would give 444.12 |
| R3 | 0 / 10 | 5 | 344.12 on 4; 253.44 on 1 | base + 100 = 10 × slot 22; the odd hit is lower (not settled: the distance cut, or another swing) |
| R4 | 10 / 0 | 5 | 244.12 each | the base: slot 21 not used |
| R5 | 0 / 100 | 5 | guard break each time, on both screens; B's SP read −150.0 after each (logged loss 1070.00) | base + 1000 > 920 |
| R6 | 100 / 0 | 5 | 244.12 each, no break | the base: slot 21 not used |

- **B's category** read 1 at every logged hit. HP lost was 8 per hit (7 on R3's odd hit). Regen began 0.14-0.20 s
  after a blocked hit, and 0.88-1.20 s after R5's guard breaks (wall clock).
- **Bonus size:** R2's +40.00 is exact, so at this spacing the distance cut was ×1.00 (or doesn't scale the bonus).
- **This test's base:** 244.12 is the base for this attack against this shield and blocker. It isn't the 152.09 of
  section 3, which was another attack against an enemy.
- **Rows that aren't A's hits:** R2's log has five rows with HP 0 (SP −254.02 three times, −57.74 and −7.78), with
  regen after 0.83-0.86 s (0.07 s on the last). Most likely B's own actions; not settled.
- The ring was unpatched to its own 20 / 4 at 19:56:00.

**What it shows:** the code's reading holds in a real two-player session. A blocking player loses 10 × the attacker's
slot 22, and slot 21 plays no part.

**Which game decides is still open, and doesn't change the result.**

- The patch ran only on A, yet it changed what B lost on B's own game. So the attacker's slot values, or a result
  worked out from them, reach the blocker's game (on PS3 the hit message carries them, section 6).
- The blocker is category 1 on its own game and category 2 on the attacker's. Both rows have the player gate, so
  either game would pick slot 22. This test can't tell them apart.

**Caveats.** The mod carries the session (peer to peer over Steam, its own saves), so this tests the game's hit path as
the mod carries it. Co-op with friendly fire was run, not an invasion.

**Rules the rig taught us (26 Nov - 3 Dec), for any rerun:**

- Use co-op (B hosts with the Heliograph, A joins with a Fragment of Brilliance), not invasions: invasions ignore the
  session password, and A's first Fragment of Malevolence on 26 Nov landed in a stranger's world.
- Never patch while connected until the host's name ("Joined the world of {}") is B's: the write guard can't see Steam
  P2P sessions. Stop if anyone else turns up.
- `unpatch` before quitting; set `PCMEM_SEAMLESS=1` only in the one window running the writes; never copy a `.co2`
  back to `.sl2`.
- From R4 on, wait until B's logger has printed its start line before telling the blocker to hit.

## 5. Where the bytes go (code)

**PC: status to hit record.** As far as the exe file's bytes can be read, slots 21 and 22 are each read once, back to
back, inside the anti-tamper region (`scripts\scan31a.py`, every operand with displacement 0x31A / 0x31B; a read in a
part of that region that doesn't decode from the file would be missed):

    0x141b806be   movzx  eax, byte ptr [r13 + 0x31a]   ; slot 21
    0x141b806c6   mov    byte ptr [r14 + 0x84], al
    0x141b806cd   movzx  eax, byte ptr [r13 + 0x31b]   ; slot 22
    0x141b806d5   mov    byte ptr [r14 + 0x85], al

right after the block that stores the hit's multiplier product at record +0x78 (the same shape as damage-ctrl slot 13,
[Brightbug](brightbug.md#3-where-the-game-reads-them)). The other hits at +0x31B are the status reset's stores.

**PC: hit struct to damage struct, in ordinary code.** `0x1401373b0` (`ChrDamageActionCtrl` slot 13, the multiplier
fold from the Brightbug note) copies them from the hit struct, at the same offsets as PS3 `0x489f88`:

    0x1401377a9  mulss xmm8, [r13+0xc0]      ->  [rdi+0x84]   ; record +0x78 product
    0x1401377bb  movzx eax, byte [r13+0xcc]  ->  [rdi+0x8c]   ; slot 21
    0x1401377c9  movzx eax, byte [r13+0xcd]  ->  [rdi+0x8d]   ; slot 22
    0x1401377e4  movzx eax, byte [r13+0xce]  ->  [rdi+0x70]   ; slot 2

In the PC damage-ctrl code (`0x140130000`-`0x14013c000`) those are the only accesses to +0x8C / +0x8D on that struct:
two writes here, two reads in the reader (section 6). So the only PC steps still inside the protected code are the
status-to-record copy above and whatever carries the record into the hit struct. Slot 21, the byte next door, takes
the same path and works live, and L43 now shows slot 22 getting through too.

**PC, live: the tag scan and Cheat Engine (25 Nov).** With the ring's amounts set to 59 / 167, a memory scan after a
blocked hit (`scripts\recscan.py`) found **four record copies at fixed addresses** that every hit rewrites: two queue
entries, and two **attack objects** of 0x128 bytes with the record at +0x64. Cheat Engine's VEH debugger ("find out
what accesses") showed every access to them is a bulk copy (`repe movsb`, a 0xBC struct copy) into or out of stack
locals. Watching the stack slowed the game to ~1 fps (wall clock), and a Lua logger (`tools\ce_ivory_callers.lua`)
caught one event, then froze and crashed the game. The PC debugger route is closed.

**PC: no reader of the attack object's +0xE8 / +0xE9 was found** (corrected 26 Dec 2026, E-157). A scan for byte reads at
those offsets (slots 21 / 22) gave 0x1403478f8 / 0x14034791b, which this note took for the object being written to the
network. They read a `PlayerStatusParam` row instead: `0x140347760` sets a character's starting kit, and those two
bytes are the Estus Flask's uses and strength. The PC pack and unpack for the hit message that carries the damage struct
to the blocking player's game (section 6, PS3) haven't been found.

**PS3 Scholar** (unprotected; headless Ghidra on the DS2S project, read-only, plus raw PowerPC):

- **`FUN_008b3a38` builds the hit record for player attackers.** `FUN_008b52d0` picks it when the attacker's category
  has the player gate set; other attackers go to `FUN_008af398`, which copies no ring bytes. It writes record
  **+0x84 = slot 21, +0x85 = slot 22, +0x86 = slot 2** (status +0x307), after the +0x78 / +0x7C / +0x80 floats. The
  copy is `0x8b4538 lbz r0,0x31a(r31)` / `0x8b4540 lbz r9,0x31b(r31)`. It is not in 1.03 and is already in 1.06 (the
  same instruction pair at `0x8a1408`; section 7).
- **The Red Tearstone is in the same builder**, attacker side: record +0x6C = rate slot 25 x rate slot 27 (the Red's
  x1.2) when the HP check passes against the +0x309 threshold. That's the PS3 form of the block the
  [tearstone note](tearstone-rings.md#10-open) couldn't place.
- **The record's route:** `FUN_008b52d0` -> `FUN_0087e3a8` (the attacker's `[*chr + 0x1BC]` object, 10 slots of 0xC4
  at +0x718; entry = 32-byte header + record) -> `FUN_0087ecf0` (up to four 0xC0 entries at +0x120, count +0x420) ->
  `FUN_00880510` -> `FUN_00812228` -> `FUN_009d6f80`, a global manager that spawns an **attack object** carrying the
  record. Record initialiser `FUN_008de100`; memcpy `0x184dd1c`. The live route to the target is in section 6.

**Categories.** `chr + 0x54` is a category byte, looked up in a 17-row, 5-byte table (PC `0x1410bfff0`, PS3
`0x1865e20`). Byte 3 of a row, the **player gate**, is what the Brightbug, the hit-builder choice and the reader test.
The byte is set once, when the character is created ([character categories](character-categories-pc.md), 27 Nov,
code): 1 = your own character ("Player_"), 2 = another real player's character on your game ("NetworkPlayer_",
`0x14051ce20`); NPC phantoms are 5 / 12, ordinary enemies 14, "Boss" rows 15, other players' ghosts 3. No code was
found that changes it later (search: every `.pdata` function plus a raw scan of both `.text` sections for byte stores
at +0x54; not covered: wider stores, computed addresses and the anti-tamper code that doesn't decode from the file).
Read live: 1 (your own, PlayerCtrl), 2 (the other player, L43), 5 (the Forlorn, a PlayerCtrl with the gate clear), 14
(ordinary enemies, CharacterCtrl). *Corrected 27 Nov (errata E-055): an older version of this paragraph said the game
only writes 1 and 2 for the player's own character, "switched to 2 for a while by event 240000". Those 240000 writes
go to the ChrDeadActionCtrl's +0x54, not the character's.*

## 6. The reader: blocked-hit stamina damage (PS3 and PC, code)

### How it was found: the RPCS3 trace (L41 sessions 1 and 2, 25 Nov)

An RPCS3 patch made every player hit record carry slot 21 = 59 and slot 22 = 167 (`0x8b4538 li r0,59`, `0x8b4540 li
r9,167`). Under the PPU interpreter, instruction breakpoints then went on every load or copy that could touch the
record's +0x85, in three sweeps of one or two blocked hits each. By eye the tag worked from the start: the first blocked
hit from a Broken Straight Sword always broke the enemy's guard (+590). Method, patch and RPCS3 lessons: Appendix A.

| run | breakpoints | result | log (`data\`, from `Research\DS2 Scholar\logs`) |
|---|---|---|---|
| first check | 0x8b453c, 0x8b4548 | r0 = 59, record 0xd003f1b0 (main-thread stack) holds `3B A7`: breakpoints fire on RPCS3 0.0.43, the patch runs | (daemon output) |
| sweep 1 | 60 (28 loads, 32 copies of size 0x9C / 0xBC) | 4 tagged copies (queue -> list -> stack x3), no load read 167; 3 loads fire every frame | `ivory_trace_20261125_171458.jsonl` |
| sweep 2 | 114 (+0xE1 loads, and 52 copies the old 12-word size search missed) | 10 tagged copies: the 0x114-stride hit list and the 0x48-header hit struct; no load read 167 | `ivory_trace_20261125_172316.jsonl` |
| sweep 3 | 65 (every +0xCD and +0x8D byte load) | **`0x48a538` (hit struct +0xCD -> damage struct) and `0x4cc574` (damage struct +0x8D -> message) read 167**; reading the damage struct's other users found `FUN_00491050` | `ivory_trace_20261125_173438.jsonl` |
| branch check | `FUN_00491050`, 4 stops, normal then category forced to 2 | **not run**: the re-attach after a detach came up broken | n/a |

**The trace never stopped inside the reader.** It caught the tag being copied into the damage struct (`0x48a538`) and
packed into the hit message (`0x4cc574`). The reader's slot 22 load (`0x491150`) was a breakpoint that didn't fire (the
targets were NPCs), and its slot 21 load (`0x491214`) wasn't a breakpoint. What ties the function to the game's
behaviour is the live results: slot 21's +10.00 per point on PC (L13) matches its 10.0 and its +0x8C read, and L43's
slot 22 results match its other branch.

### The record's route (PS3, live)

Every copy carried `3B A7` at the slot offsets:

| step | where | container | slot 22 at |
|---|---|---|---|
| builder | `FUN_008b3a38` (main thread, record on the stack) | record | +0x85 |
| queue to list | `0x87ec38` -> list entry 0x3291eeb4 | list entry | +0xA5 |
| emit / stack copies | `0x8807f8`, `0x7dd560`, `0x7d8d78`, `0x8e2114` | records on the stack | +0x85 |
| hit list | `0x8e3efc`, `0x8e2750` (`FUN_008e1fa0`), entries 0x114 apart from 0x30e973cc, shifted by `0x8e28e0` / `0x8e0218` | list entry | record +0x85 |
| out of the list | `0x8e52e8` (`FUN_008e4b1c`'s stack, 0x5c header) | struct | +0xE1 |
| hit struct | `0x7d1ba8` in `FUN_007d1a20` (0x48 header) | struct | **+0xCD** |
| to the target | `FUN_007d198c`: target chr+0xA8 component vtable+0x9C, and `FUN_004af790` (chr+0x308) | | |
| damage struct | `0x48a538` in `FUN_00489f88` (live: read 0xA7) | damage | **+0x8D** |
| hit message | `0x4cc574` in `FUN_004cc1a0` (live: read 0xA7) packs it to msg +0xB2; unpacker `0x4cc0e0` | message | +0xB2 |

In the damage struct the ring bytes sit beside the hit's numbers: +0x84 = record +0x78 x multipliers, +0x88 = record
+0x7C, **+0x8C = slot 21, +0x8D = slot 22**, +0x70 = slot 2.

### The function

The reader is `FUN_00491050` on PS3 and `0x140139210` on PC (`ChrDamageActionCtrl::BlockStaminaDamage`), the blocked
hit's stamina damage. Re-read from the bytes on both platforms for the 26 Nov review, constants read from the exes:

    chr = the damage ctrl's owner (PS3 [this+4], PC [this+8])          ; the character being hit
    if hit+0x16 == 0 and type+0xC != 2 and chr's state flag bit 2 is clear:   return 0.0     ; not guarding
    guard = 1.0
    mode  = chr state +0x14
    if mode != 0:            guard = 1.0 - chr.guardCtrl.GetGuardRate(mode == 2 ? -2 : -1)
    elif type+0xC == 2:      guard = 1.0 - chr.guardCtrl.GetGuardRate(-2)
    atk = 1.0;  if dmg+0x90 != 0:  atk = (u16 at [dmg+0x90]+6) x 0.01        ; the attack's stamina value
    slot = (table[category(chr)] byte 3 != 0) ? dmg+0x8D : dmg+0x8C          ; slot 22 : slot 21
    return dmg+0x68 x guard x atk x dmg+0x84  +  10.0 x slot

- **Whose category.** The character whose category is looked up is the one whose guard state and guard rate are read,
  so it's the one blocking, not the attacker. The attacker's only inputs are in the damage struct.
- **Constants.** PS3, through the function's own TOC (descriptor `0x1d4cbb8`): 0.0, 1.0, 0.01 and **10.0**
  (`0x1d0177c`); the table pointer is `0x1865e20`. PC: the same 0.01 (`0x1410acb08`) and 10.0.
- **The result isn't the final number:** the caller applies the distance cut (below).

So for the ring (20 / 4): **+200 per blocked hit when an enemy or NPC blocks, +40 when a player blocks**, before the
distance cut.

### The category table

PS3 `0x1865e20` and PC `0x1410bfff0` are identical for rows 0-16 and differ after that, so the table has 17 rows (not
the 14 the Brightbug note and the ledger first said: errata E-056). Byte 3, the player gate, is set only on rows 1 and
2.

| row | bytes | read live | row | bytes | read live |
|---|---|---|---|---|---|
| 0 | `00 04 01 00 01` | | 9 | `01 04 01 00 01` | |
| **1** | `02 00 01 01 01` | your own character | 10 | `01 03 01 00 01` | |
| **2** | `02 01 01 01 01` | another player's character (L43) | 11 | `01 03 00 00 00` | |
| 3 | `02 02 00 00 00` | | 12 | `01 01 01 00 01` | |
| 4 | `02 02 00 00 00` | | 13 | `01 02 00 00 00` | |
| 5 | `02 01 01 00 01` | the Copse Forlorn | 14 | `01 04 01 00 01` | ordinary enemies |
| 6 | `02 04 01 00 01` | | 15 | `01 05 01 00 01` | |
| 7 | `02 03 01 00 01` | two NPC objects in Majula (L43; which NPCs wasn't read) | 16 | `03 06 01 00 01` | |
| 8 | `02 03 00 00 01` | | | | |

Who gets each row, from the creators in code: [character categories](character-categories-pc.md). PS3's character
creators aren't traced, but the EBOOT has the same character-name strings and the same 17-row table.

### The distance cut scales the whole result

PC `0x140137aa0` (`ChrDamageActionCtrl` slot 14, the [distance cut](distance-damage-cut-pc.md)) calls the reader
and multiplies what it returns:

    0x140137e2e  movss xmm6, [rcx+0xb0]     ; DamageCtrlParam +0xb0
    0x140137e4c  mulss xmm6, [rdi+0x78]     ; x t, the 0-to-1 distance value for this hit
    0x140137e51  mulss xmm6, xmm7           ; x 0.01
    0x140137e5a  call  [rax+0x110]          ; the reader -> xmm0
    0x140137e71  mulss xmm1, xmm6           ; (xmm1 = xmm0)
    0x140137e75  addss xmm1, xmm0           ; result x (1 + row[+0xb0] x t x 0.01)
    0x140137e79  movss [r14+0x38], xmm1     ; hit result +0x38

So DamageCtrlParam +0xb0 ("Unk37" in the SmithBox names, usually -70) is the distance cut for blocked-hit stamina
damage, and hit result +0x38 is that value. The distance cut note had left this field unnamed. The L13 fit is in
section 3.

### The hit message (PS3)

- **The packer** `0x4cc1a0` puts damage +0x8C / +0x8D into message +0xB1 / +0xB2.
- **Two senders.** `0x4cc780` sends the packed 0xBC bytes as message type **0x1D** with no recipient. `0x4cc838` sends
  them as type **0x1C** to one peer, the one `0x4e3610` returns for the **target character**, and sends nothing if
  that's 0.
- **Which one.** `0x5d6ee0`, a send override in another damage-ctrl vtable (near `0x1d51958`; the class isn't
  identified), picks by the **target's** player gate: set -> type 0x1C to that character's peer; clear -> type 0x1D.
  The base class (`0x488448`) always sends 0x1D. In the trace, an offline hit on an NPC ran the 0x1D packer (sweep 3).
- **The receiver.** `0x4cc958` handles types 0x1C, 0x1D and 0x1E the same way: `0x4cbb58` rebuilds the hit struct and
  the damage struct from the message, then the handler calls the target character's vtable +0x118 with them. The
  unpack writes **message +0xB1 / +0xB2 back to damage +0x8C / +0x8D** (`0x4cc0e0`-`0x4cc0f0`), fills +0x84 and +0x88
  from the message, and works out +0x68 and +0x90 again on the receiving side: exactly the reader's inputs.
- **So** the game that owns the blocking player gets the attacker's slot 21 and slot 22 with the hit, along with
  everything else the reader needs. Sending type 0x1C "to the target character's peer" when the target has the
  player gate only makes sense if a gated character can belong to another player, which L43's category 2 now shows.
- **Not followed:** that vtable +0x118 reaches the reader; what `0x4e3610` returns for your own character; the PC pack
  and unpack.

### No other reader of the damage struct's +0x8D

- **PS3:** the EBOOT has 30 byte loads at displacement 0x8D: 11 are stack-relative, 19 aren't. All 19 were breakpoints
  in sweep 3 and eight fired; one of those carried the tag (`0x4cc574`, the packer). The ten that didn't fire and aren't
  the reader (`0x2232b4`, `0x223968`, `0x2ad28c`, `0x337d50`, `0x480c3c`, `0x5c4594`, `0x5c47b4`, `0x5c5224`,
  `0x8dc574`, `0xc90964`) were read in code: each tests or copies a flag on some other object. So the damage struct's
  slot 22 byte has two readers: this function and the message packer.
- **PC:** in the damage-ctrl code the only wider reads at +0x8C are two floats on other structs (`0x140137642` on the
  hit struct, `0x14013baec`); the PS3 `lwz 0x8c` hits in that area look like vtable loads (one checked against its
  decompile). So a 16- or 32-bit read of the two bytes wasn't found either.
- A displacement scan can't see an indexed load, or a second copy of the struct in another layout; the message is one
  such copy and is accounted for.

### The PC copy, and a byte-exact decompile

On PC Scholar 1.0.3.0 the function is `0x140139210` (302 bytes), found from the references to the category table
(0x1410bfff0). RTTI names its class: it is **`ChrDamageActionCtrl` vtable slot 34** (+0x110), shared unchanged by the
`EnemyDamageActionCtrl`, `EnemyPartsDamageActionCtrl` and `PlayerDamageActionCtrl` vtables. Same logic and the same
damage-struct offsets as PS3 (+0x68, +0x84, +0x8C, +0x8D, +0x90); the blocker's category comes from chr+0x54
(`0x14014eca0`), the guard term from chr+0x398 vtable +0x1F0, and the constants are 1.0, 0.01 and 10.0.

It has a **matching decompile**: C++ that VS2012 Update 4 (the game's compiler, `DS2 Decomp`) compiles to the game's
exact 302 bytes, 74 of 74 instructions, on the fifth compile:
`decompiled\pc-scholar\140139210_ChrDamageActionCtrl_BlockStaminaDamage.cpp` (recompiled 27 Nov with the 17-row
table: still a byte match; the file itself isn't published). The core of it (field names are ours):

    float guard = 1.0f;
    if (mode != 0)            guard = 1.0f - guardCtrl->GetGuardRate(mode == 2 ? -2 : -1);
    else if (type->kind == 2) guard = 1.0f - guardCtrl->GetGuardRate(-2);
    float atk = 1.0f;
    if (dmg->atk) atk = dmg->atk->stamina * 0.01f;
    guard *= atk;
    float base = dmg->stamina;
    unsigned char slot = g_chrCategory[category].isPlayer ? dmg->ringSlot22 : dmg->ringSlot21;
    return base * guard * dmg->mult + slot * 10.0f;

PS3 can't do the same. Ghidra's readable decompile of the PS3 copy is in `decompiled\ps3-scholar` and agrees line
for line, but a byte-exact PS3 decompile would need the compiler that built the PPU code. The EBOOT doesn't name it:
its 1,162 "GCC 4.1.1 (SDK420)" strings belong to the embedded SPU programs. The PPU code's prologues (stack frame
allocated before the link register is saved) don't look like GCC's usual pattern, which suggests SN Systems' SNC,
but that's an inference. Either compiler comes with Sony's licensed PS3 SDK, which we don't have; the open-source PS3
GCC is a different build and wouldn't match.

### Ledger rows

- `scholar` (code): `00491050` Hit_BlockedStaminaDamage, `004b1c88` Chr_GetCategory, `004cc1a0` HitResult_Pack,
  `00489f88` DamageCalc_FillFromHit, `007d198c` Chr_DispatchHit, `007d1a20` HitEvent_BuildForTarget, `004cbb58`
  HitResult_Unpack, `004cc958` HitMsg_Receive, `004cc838` HitResult_SendToChrOwner, `004cc780` HitResult_Broadcast,
  `00493b10` ChrDamageActionCtrl_RunHit, `00488448`, `005d6ee0`; also from the record hunt `008b3a38`
  HitRecord_BuildForPlayer, `008b52d0` HitRecord_BuildAndQueue, `008af398` HitRecord_BuildForNonPlayer, `008de100`
  HitRecord_Init, `0087e3a8` HitQueue_Push, `0087ecf0` HitQueue_MoveToList, `00880510` / `00880758`
  HitList_EmitEntry, `00812228` HitRecord_ToAttackEvent, `009d6f80` AttackObjectMgr_AddEvent.
- `scholar` (guess): `008e1fa0` HitResolve_Process, `008dfec8` HitList_RemoveEntry, `004baf20` HitHistory_Record,
  `004e3610`; (seen) `005d6530`.
- `nt 00378230` and `vanilla 0046f2b0` Hit_BlockedStaminaDamage (code).
- `pcsotfs 140139210` ChrDamageActionCtrl::BlockStaminaDamage: matched, and **live** since L43 (the ring-slot term; the
  other terms are read from code). `pcsotfs 140137aa0` (the +0xb0 cut is blocked-hit stamina, result +0x38) and
  `14014eca0` (17-row table) updated 26 Nov.

## 7. History: Network Test to Scholar

**The reader in five PS3 builds**, found by matching masked instruction windows outward from Scholar (Scholar -> 1.08
-> 1.03 -> v1.00 / NT; `scripts\xm_map.py`). Disassembly of all five, plus the message packing in 1.03 and Scholar:
`decompiled\reader-by-build.txt` (in the note's working folder; not published).

| build | address | blocked hit's stamina damage |
|---|---|---|
| Network Test | `0x378230` | (1 - guard) x dmg+0x68 |
| PS3 v1.00 | `0x46f2b0` | (1 - guard) x attacker's stamina value x dmg+0x68 x dmg+0x84 |
| PS3 1.03 | `0x476d68` | the same as v1.00 |
| PS3 1.08 | `0x48fae0` | the same **+ 10.0 x slot**, slot 21 or slot 22 by the blocker's category |
| PS3 Scholar | `0x491050` | identical to 1.08 |

- No build before 1.08 that we've read has the ring term, the category lookup, or any read of the damage struct's
  +0x8C / +0x8D (builds read: NT, v1.00, 1.03; 1.06's reader is unread).
- **The hit message grew at the same time.** 1.03 packs the damage struct's slot-2 byte to msg +0xAE and nothing after
  it; Scholar packs slot 21 to +0xB1, slot 22 to +0xB2 and moves slot 2 to +0xB0.
- **The record bytes are older.** Record +0x84 / +0x85 / +0x86 exist in the **Network Test** and **PS3 1.03**: their
  record initialiser and copy functions handle them (1.03: 0x8a1f18 / 0x8a21c4 / 0x8a23b4; NT: 0x39f548), but no code
  in either build fills them. 1.08 has the copy from the new status slots, plus a +0x87 byte. So the empty bytes were
  reused, not an old feature switched back on. The NT's reader has no attacker stamina factor and no +0x84
  multiplier, so blocked-hit stamina damage itself was reworked between the NT and v1.00.
- **PS3 1.06 narrows it (27 Nov 2026, the EU 1.06 package).** Two things are already in 1.06:
  - the script: event 41030000 with slot 21 += 20 and **slot 22 += 10** (4 from 1.08 on), and no icon yet;
  - both places where the program reads the two slots. A search of each EBOOT for byte loads at displacement
    0x31A / 0x31B finds none in 1.03 and the same two pairs in 1.06, 1.08 and 1.10: `lbz r9,0x31a(r29)` /
    `lbz r11,0x31b(r29)` (1.06 `0x373d98`, 1.08 `0x374904`, 1.10 `0x374e8c`) and `lbz r0,0x31a(r31)` /
    `lbz r9,0x31b(r31)` (1.06 `0x8a1408`, 1.08 `0x8aca00`, 1.10 `0x8b4538`, the copy in section 5).
  - So the slots and their copy onto the hit record came in somewhere in 1.04-1.06, and the ring's value for blocked
    hits on players was cut from 10 to 4 before the ring shipped. Not read in 1.06: the reader's ring term, the
    category lookup and the message bytes (mapping `0x48fae0` back from 1.08 with `scripts\xm_map.py` would settle
    it). We don't have 1.04, 1.05 or 1.07.
- **So by 1.08 four pieces had been added:** the status-to-record copy, the ring term in the reader, the slot 21 /
  slot 22 choice, and the message bytes. The player / enemy split is not from the NT: slot 22 came with the ring, as a
  separate value for blocked hits on players.

## 8. The 26 Nov review

Before anything was published, the findings were re-checked: the test results, the code and the reasoning, then three
outside reviewers. No live test was run and no web search was used.

**What was checked:** the three notes as they were then, the PC hit log (89 rows), the three RPCS3 sweep logs and the
decompiles. The reader was re-read from raw bytes on both platforms. New disassembly was read for the review (capstone
scripts; the Ghidra connection was down): the PC caller of the reader, the PC function that fills the damage struct,
both category tables, the PS3 hit message's senders and receiver, and every PS3 byte load at +0x8D. All of it is in
sections 5 and 6 now. Also read: the community SpEffect dump and `Ref\SpEffect errors found.md`.

**Verdict then, and now:**

| claim | 26 Nov | 3 Dec |
|---|---|---|
| Slot 21 = +10 per point on a blocked hit | confirmed (live PC, code PS3 and PC) | unchanged |
| Slot 22 replaces slot 21 when the blocker's category is 1 or 2 | right in code on both platforms; never seen running | **live** (L43) |
| Categories 1 and 2 are player characters | likely, not shown: only your own character had been read (1) | category 2 read live for the other player (L43); creators traced in code on 27 Nov |
| +40 per blocked hit against players | a well-supported prediction | **live** in co-op with friendly fire (L43 R2); invasion and FromSoftware's servers not tested |
| Lower blocked hits are the distance cut scaling the bonus too | confirmed in code (new) | unchanged |
| The split came with the ring, between 1.03 and 1.08 | sound | narrowed with 1.06 (27 Nov) |

**The council.** Three models through opencode, read-only and confined to a pack folder: `openai/gpt-5.6`,
`google/gemini-pro-latest`, `deepseek/deepseek-v4-pro`. The pack held sanitised copies of the notes, the hit log, a
summary of the sweeps, the code the notes rest on, and the new disassembly with no interpretation; they weren't told
our conclusions. Pack, brief, raw output and cleaned reviews: `Archive\Research\DS2 Scholar PC\review\2026-11-26-ivory\`
(`build_pack.py` and `run-review.ps1` there still use the old paths).

- **All three agreed:** the function is read correctly; slot 21 is established and the slot 22 nulls follow from the
  code; the distance cut scales the whole result; "the game only writes 1 / 2 for the player's own character" was
  unsupported; the note's one-line formula was a shorthand; nothing needs repeating from the PC runs; and L41 can't
  stand in for a real player on the other end (GPT and Gemini put the two-machine test first, DeepSeek L41 first; all
  three wanted both).
- **GPT** (the most careful): the attacker-stamina sentence conflicted with the log (upheld: six rows); "player" is a
  reading, say "category row with byte 3 set" (upheld); "+40 against players" was a prediction (upheld then; live
  since L43); "the breakpoint that reads 167 is the reader" was the plan, not what happened (upheld); an indexed load
  or a copy would escape a displacement list (upheld as a gap, low odds); "nothing else uses either slot" and "the
  ring does nothing else" were too broad (upheld); PC's weakest link is record -> hit struct inside the protected code
  (upheld; slot 21 and now slot 22 cross it live).
- **Gemini:** the two formula omissions (upheld); a wider load at +0x8C (checked, not upheld: section 6). It slipped on
  facts: it gave the packer's address for the unpacker, said the trace saw the reader run (it didn't), and named rows
  3-16 "bosses, normal enemies" with nothing behind it.
- **DeepSeek:** "the other 18 +0x8D loads" undercounted the exe's 30 (upheld as wording: 19 + 11 stack-relative);
  "each slot is read once in the whole exe" can't be checked inside the anti-tamper region (upheld as a caveat, now in
  section 5); re-run C because the logged C was the void run (not upheld: the log has two runs labelled C, and the
  13:36-13:38 one is valid); an effect hidden in untested situations (agreed: low odds, testable only with a forced
  category; L42). It repeated the old mix-up of the PC attack-object serialiser with the hit message.
- **Not upheld from anyone:** nothing gave a reason to doubt the code reading itself. All three ended on the same
  doubt, what category another player's character has and which game decides; L43 answered the first.

**Rewordings.** The review's rewordings (the trace caught the fill and the pack, not the reader; "category 1 or
2" rather than "player"; "+40" as a prediction; scope for "nothing else uses either slot", "the ring does nothing
else", "as far as the file's bytes can be read"; the full formula; the 30 / 19 load count; which message carries the
bytes; the 17-row table) went into the 1 Dec rewrite and stand in this note. Its suggested wording for the category
writes was itself wrong and is overtaken by the categories note (errata E-055).

**Our own SpEffect mistakes as a checklist** (`Ref\SpEffect errors found.md` lists nothing wrong with the ring
work, but three of its four kinds showed up here in milder form):

| kind of mistake | here |
|---|---|
| a whole-game claim from a narrow scan | "nothing else in the game uses either slot" (a script scan); "the game only writes 1 / 2 for the player's own character" (a constant-write scan); "the other 18 loads read other objects" (ten had only not fired; since read) |
| a reading made from one case | one weapon, one attack, two targets; "the ring does nothing else" |
| a label filled in by analogy | "player" for byte 3 (now live for 1 and 2); PS3 standing in for PC (closed for the last two steps in code, and live through L43) |
| trusting the first name found | not an issue: the dump's names are used as support only |

## 9. What's left

None of these changes the answer above; each would widen it.

| open point | what would settle it |
|---|---|
| **An invasion** (only co-op with friendly fire was run) | the same rig with A invading B: read both categories, then R2's ring-as-is run. Invasions ignore the session password, so a stranger can turn up: patch nothing until the host's name is B's |
| **Play on FromSoftware's servers** (the mod carries the session) | ordinary online play between two accounts. Our tools won't write while the game has an outside connection, so only the ring as it is (+40) could be checked there, by a logged read on the blocker's side |
| **A ring wearer who blocks** | the code predicts nothing: the slots ride on the wearer's own hits, and a blocked hit uses the attacker's slots. One L43-style run with the roles swapped would show it |
| **Other attacks and weapons** | any attack's base + 10 × slot; one more weapon in an L43-style run |
| **Which game decides a blocked hit in PvP** | desk checks (Ghidra): follow the PS3 receiver's vtable +0x118 to the reader; what `0x4e3610` returns for your own character; the class of `0x5d6ee0`; the PC pack and unpack |
| **L43's odd rows**: R3's 253.44 hit, R2's five non-hit rows | R3: rerun at fixed spacing and read t; R2: watch B's actions while logging |
| **L41 branch check** (PS3, optional) | `FUN_00491050` stops with the tag at 59 / 167, then the category forced to 2 at `0x491128` (expect 590, then 1670): the first sight of the PS3 function running. Needs one GDB attach per boot (Appendix A). Untick the tag patch after |
| **L42, the PC leftovers** (guard break, stagger and riposte with slot 22 raised) | needs the target's category forced (Appendix B), since an enemy never reads slot 22. L43's R5 already gives one case: guard breaks against a player with slot 22 at 100 |
| **1.06's reader** | map `0x48fae0` back from 1.08 (`scripts\xm_map.py`) |
| **The distance-cut fit** (if published) | record the test weapon and its DamageCtrlParam +0xac / +0xb0 |

Not worth running: more slot 22 values against the same enemy; more unblocked hits on the Forlorn; more memory scans
for tagged records.

## 10. Wording that is safe to share

> The ring sets two numbers. The first adds 10 stamina damage per point to a hit an enemy or NPC blocks, so +200.
> The second is the same bonus, which the game uses instead when a real player blocks, so +40. Both are confirmed live
> on PC Scholar: the first against a shield enemy, the second against another player in a two-PC co-op session with
> friendly fire on the Seamless Co-op mod. Both are scaled down with the rest of the hit by the attack's distance cut.
> Invasions and FromSoftware's own servers weren't tested.

## Appendix A: the PS3 trace method, and RPCS3 lessons

**Why a trace.** Every PC test of slot 22 showed nothing, and the PC can't be debugged for this (the anti-tamper hides
the code; Cheat Engine's debugger froze and crashed the game). The PS3 Scholar build has no anti-tamper, the same record
layout and the same ring script.

**The constraint.** RPCS3's GDB stub (`rpcs3/Emu/GDB.cpp`, read 25 Nov) implements `Z0` / `z0` (software breakpoints)
and nothing else: `Z1`-`Z4` (hardware breakpoints and watchpoints) get an empty "unsupported" reply, and conditional
breakpoints get `E01`. Breakpoints only fire under the PPU interpreter; memory reads and writes work under LLVM too.
So the method can't watch a byte. Instead: **tag** every hit record with a value nothing else uses, put an
**instruction breakpoint on every load that could read the tag** and on every record copy, then hit once.

**The tag patch.** The player hit builder `FUN_008b3a38` copies the two status slots at:

| address | original | patched | effect |
|---|---|---|---|
| `0x8b4538` | `881f031a` `lbz r0,0x31a(r31)` | `3800003b` `li r0,59` | record +0x84 (slot 21) = 59 |
| `0x8b4540` | `893f031b` `lbz r9,0x31b(r31)` | `392000a7` `li r9,167` | record +0x85 (slot 22) = 167 |

No ring, inventory work or menus are needed: every hit a player character lands carries 59 / 167, and slot 21 at 59
(+590 per blocked hit) shows the patch works. Entry for RPCS3's `patches\imported_patch.yml`:

```yaml
PPU-e2da49d8c8b32cdddd8639ca215b6b5c00ff64b0:
  "Ivory Warrior Ring trace tag (research)":
    Games:
      "Dark Souls II: Scholar of the First Sin":
        BLUS31528: [ 01.01 ]
    Author: "DS2 research notes (ivory-warrior-ring.md)"
    Notes: "Research only. Every player hit record gets slot 21 = 59, slot 22 = 167. Untick after the trace."
    Patch Version: 1.0
    Patch:
      - [ be32, 0x008b4538, 0x3800003b ] # lbz r0, 0x31a(r31) -> li r0, 59
      - [ be32, 0x008b4540, 0x392000a7 ] # lbz r9, 0x31b(r31) -> li r9, 167
```

The disc's APP_VER is 01.01 (VERSION 01.00), so the entry needs `[ 01.01 ]`: with `01.00` RPCS3 won't apply it. Guest
memory with the patch on: `0x8b4538 3800003b`, `0x8b453c stb r0,0x84(r29)`, `0x8b4540 392000a7`.

**Breakpoint candidates** (`Research\DS2 Scholar\tools\ivory_ps3_candidates.py`, static, reads `EBOOT.elf`;
`--json` for the daemon):

| container | slot-22 offset | loads |
|---|---|---|
| the record | +0x85 | 12 |
| queue entry (32-byte header + record) | +0xA5 | 5 |
| four-entry list entry | +0xA9 | 5 |
| attack-object event (0x30 header + record) | +0xB5 | 6 |
| record copies: `memcpy` (`bl 0x184dd1c`) with size 0x9C / 0xBC | n/a | 20 + 12 |

The 105 copies of size 0xC0 were left out: that size is too common to say anything. Sweeps 2 and 3 added the +0xE1,
+0xCD and +0x8D loads and the copies the first size search missed (section 6).

**Session 1 (25 Nov, LLVM boot, the author at the PC):**

- **Save:** the Scholar disc saves to `savedata\NPUB31358-GAME_000`, the same folder as retail vanilla (not a BLUS31528
  folder). The character is "CT", slot 1; vanilla's characters sit in slots 2 and 3. Snapshot of the whole savedata
  folder: `Research\DS2 Scholar\saves\20261125_162813_savedata_before_scholar_ivory` (taken after Scholar's first
  write at 16:24-16:27, so not a pre-Scholar copy); character backup `20261125_163441_scholar_char_created`.
- **RPCS3 0.0.43** (the NT work was on 0.0.42); the guest base is still 0x300000000 (checked by comparing guest code
  with `EBOOT.elf`).
- **A scan filter error, corrected in session 2** (errata E-049): the session 1 record scans assumed
  +0x34..+0x80 stay near 1.0 and +0x87 <= 1. A live record has +0x34..+0x64 = 0, +0x00 = 100.4 (`42c8cccd`), +0x68
  0.8375, +0x6C..+0x74 1.0, +0x78 0.7875, and +0x87 above 1. The "before" scan held four tagged records (0x30ed9300,
  0x30ed9414, 0x3291eed4, 0x3291f96c) that the filter threw out. So tagged copies **do** stay in PS3 memory.

**Lessons (all in the tools now):**

- **OpenGL crashed rpcs3.exe** loading the character (`nvoglv64.dll`, 0xc0000005). The author runs Scholar with "Boot with
  default configuration" (Vulkan, 16:9); the global `config.yml` is OpenGL + 4:3. `scholar_session.ps1 -Boot` writes a
  config with only PPU Decoder = Interpreter (static), Renderer = Vulkan, 16:9 and the GDB server.
- Interpreter speed: ~20-30 fps in game (window title). Input worked with the global input config, and the character
  loaded without blank menus (the Network Test's interpreter problem).
- **Only the first GDB connection per boot works.** After `-Detach`, a new connection's large-read probe fails (`read
  chunk = 0x200`) and breakpoint commands time out; reconnecting couldn't release a game left paused. Attach once per
  boot and keep the connection (`-Attach` warns on 0x200). This is what stopped the branch check.
- The daemon splits commands on spaces: `ps3dbg.py`'s `py` op rejoins a path up to `.py`, catches script errors (an
  OSError used to read as "connection lost", ending the session with the game paused) and resumes the game;
  `ivory_trace.py` rejoins `key=value` values with spaces.
- Every-frame breakpoints make the game crawl (one frame per 2-3 s, wall clock) until each reaches the `hot` limit;
  `skip=` leaves known ones out.
- From the NT work: a GDB read into an unmapped page wedges the stub until reboot, and a raw connect + close wedged the
  game; read only known-mapped addresses and always resume cleanly. Writing code memory host-side doesn't reach
  LLVM-compiled code: use the patch file for the tag. After a crash RPCS3 may rebuild its SPU cache for minutes.

## Appendix B: the forced-category check (planned, not run)

The one-PC version of L43, kept because L42 needs a forced category. PC Scholar 1.0.3.0, offline, the shield enemy of
section 3 (EnemyParam 102000, stamina 1240) with its AI off and its shield up, one weapon and one attack. The ring's
amounts are set with `ivory_pc.py patch`, and the enemy's category byte (chr+0x54) is written by hand. **That write
command isn't built** (`ivory_pc.py` has the read, `cat`, and the `blocker_cat` log column); building it waits for
the author's go.

Expected, blocked hits at full distance with section 3's attack (with another attack, step 1 gives the base and every
later step is that base + 10 × the slot named):

| step | ring (slot 21 / 22) | enemy category | slot the reader should use | expected stamina lost |
|---|---|---|---|---|
| 1 | `patch 0 100` | 14 (as is) | 21 = 0 | 152.09 |
| 2 | `patch 0 100` | **1** | 22 = 100 | **1152.09** (no guard break: it has 1240) |
| 3 | `patch 100 0` | 1 | 22 = 0 | **152.09** |
| 4 | `unpatch` (20 / 4) | 1 | 22 = 4 | **192.09** |
| 5 | 20 / 4 | 14 (written back) | 21 = 20 | 352.09 |
| 6 | steps 2-4 again | **2** | 22 | the same as with 1 |

- **Why the write should hold:** the reader gets the category from chr+0x54 through the getter `0x14014eca0`, and no
  code was found that writes that byte after creation (section 5, with that search's limits).
- **If step 2 gives 152.09:** the write didn't take, or something reads the category from another copy. Check the byte
  with `ivory_pc.py cat` just before the hit.
- **A value that fits neither slot at full distance:** suspect the distance cut first (re-hit from the same spot), then
  the tool (C6), before writing anything down.
- **Side effects:** the player gate also picks the player hit builder for that character's own attacks, and decides
  the Brightbug, Ring of Steel Protection and Break effects. Keep the enemy's AI off and those items out of the test,
  and keep each forced step to a few hits.

## Appendix C: files

**Archived on 3 Dec 2026** to `Archive\Research\DS2 Scholar PC\findings\ivory-warrior-ring\`, all folded into
this note: `ivory-warrior-ring-test-plan.md` (the L13 run sheet), `ivory-warrior-ring-rpcs3-plan.md` (the PS3 trace
plan and sessions 1-2), `ivory-warrior-ring-review-2026-11-26.md` (the review), `ivory-warrior-ring-pvp-plan.md` (the
two-machine plan; its reusable rig sections went to `Research\DS2 Seamless Coop\README.md`), and this note's own
version before the merge. `START-PROMPT.md` (the RPCS3 session's prompt) was archived on 29 Nov.

**Live tests:** `Testing\L41 Ivory ring PS3 branch check`, `L42 Ivory ring slot 22 PC leftovers`, `Completed\L43 Ivory ring
slot 22 forced category` (done). L13 predates the test folders; its run sheet is section 3.

**Tools that stay in their projects:**

| tool | what |
|---|---|
| `Research\DS2 Scholar PC\tools\ivory_pc.py` | PC harness: show / probe / scan / log / cat / script / patch / unpatch (section 3) |
| `Research\DS2 Scholar PC\tools\pcmem.py` | PC memory access under ivory_pc.py; writes need Steam offline, or `PCMEM_SEAMLESS=1` with the Seamless Co-op mod loaded and no outside TCP connection from the game apart from the mod's GitHub check; `status` lists the mod's modules |
| `Research\DS2 Scholar PC\tools\ce_ivory_callers.lua` | Cheat Engine one-shot caller logger. **Don't use**: CE's debugger froze and crashed PC Scholar |
| `Research\DS2 Seamless Coop\laptop-tools\hands_b.py` | read-only: the loaded character's hand item ids and rings (written for machine B in L43) |
| `Research\DS2 Scholar\tools\ivory_ps3_candidates.py` | PS3 Scholar breakpoint candidates for the RPCS3 trace (`--disp`, `--json`, `--window`, `--sizes`) |
| `Research\DS2 Scholar\tools\scholar_session.ps1` | RPCS3 interpreter boot of BLUS31528 (`-Boot [-Kill]`, defaults + Vulkan + 16:9 + GDB), `-Attach` / `-Detach` the ps3dbg daemon (**attach once per boot**) |
| `Research\DS2 Scholar\tools\ivory_trace.py` | the breakpoint sweep (runs in the daemon via `ps3dbg.py py`): logs every stop; tags = loads reading 0xA7 / copies carrying `3B A7` |
| `Research\DS2 Scholar\tools\ivory_bpcheck.py` | the first check: two breakpoints in the hit builder (r0 = 59, record address) |
| `Research\DS2 Scholar\tools\ivory_branchcheck.py` | **L41's pending check**: `FUN_00491050` stops, optional `force=2` on the blocker's category; prints the slot path and the stamina damage |
| `Research\DS2 Scholar\tools\ivory_recscan.py` | host-side scan / diff / watch for tagged records (its session 1 layout filter was wrong; Appendix A) |
| `Research\DS2 Scholar\tools\ivory_stackreads.py`, `ivory_slotpairs.py` | static: stack-relative uses of a copied record; byte-load pairs at (0x84 + header, 0x85 + header) |
| `Research\DS2 Scholar\tools\ssaves.py`, `sguest.py` | Scholar save backups (`NPUB31358`, shared with vanilla) and host-side guest memory reads |

**`data\`:**

| file | what |
|---|---|
| `ivory_2026-11-25.tsv` | the L13 hit log, one row per hit, all runs (copy of `Research\DS2 Scholar PC\logs\ivory_2026-11-25.tsv`) |
| `ivory_ce_callers.txt` | the one Cheat Engine event caught: the queue copy-in and its call stack |
| `ivory_ps3_candidates.json` | `ivory_ps3_candidates.py --json` output: 28 loads + record copies |
| `ps3_two_byte_copies_*.txt` | `scripts\ps3copy.py` per build (1.03, 1.08, Scholar); the 1.03 vs 1.08 diff found the new status -> record copy |
| `ivory_trace_20261125_171458/172316/173438.jsonl` | RPCS3 sweeps 1-3 (one JSON line per breakpoint stop; `tag: true` = saw the tag) |
| `ivory_candidates_v2.json`, `ivory_candidates_v3.json` | the candidate lists for sweeps 2 and 3 |

L43's logs are in its test folder.

**`decompiled\`:** `ps3-scholar\` holds headless Ghidra output (`FuncAt.java` / `DefineAndDecomp.java`, read-only, DS2S
project) for every PS3 Scholar function read in the hunt, plus `funcat_reports.txt` (callers of each); the ones worked
out are in the ledger (section 6), the rest were read and ruled out (other structures). Ghidra cuts several of them off
at `memcpy` (0x184dd1c), which it wrongly treats as never returning: read the raw code past it with
`scripts\ppcdis.py`. `reader-by-build.txt` is the reader in five builds (section 7). `pc-scholar\140139210_ChrDamageActionCtrl_BlockStaminaDamage.cpp`
is the matched PC decompile (harness in `DS2 Decomp\match\ivory`).

**`scripts\`:** research scripts from the 25-26 Nov sessions, with absolute local paths inside. Run with uv,
adding the libraries they import:

    uv run --no-project --python 3.12 --with capstone --with pefile python -I -X utf8 scripts\<script>.py [args]

| script | what |
|---|---|
| `scan31a.py` | PC: every operand with displacement 0x31A / 0x31B (and 0x309 / 0x30A): found the one read of each slot |
| `pc_dis.py`, `pcwin.py`, `xref.py` | PC: disassemble ranges (`pc_dis.py 141b80640:320 ...`); linear disassembly printing lines with given substrings; rel32 jmp / call / jcc into given addresses |
| `pc9c.py` | PC: every `mov r8d, 0x9C / 0xBC / 0xB8` before a call: the record copy sites (0x1403ae74d copies an attack object's record at +0x64) |
| `cat54.py` | PC: constant byte writes to `[reg+0x54]`, imm 0-13 (found 1 and 2 in the TimeAct event 240000 handler; those write the ChrDeadActionCtrl, not the character: errata E-055) |
| `scan84.py`, `scan85.py`, `scanE9.py` | PC: byte reads at +0x84 / +0x85 / +0xE8 / +0xE9 with context filters (scanE9's hits turned out to be a `PlayerStatusParam` read, E-157) |
| `rd.py`, `vt.py` | PC: the damage-ctrl vtables and a recursive-descent walk of each slot for given displacements |
| `recscan.py <label>` | PC live: scan memory for tagged hit records (`3B A7` at +0x84 / +0x85, ring patched to 59 / 167); diff before / after a hit |
| `sim_ivory.py <dir>` | offline check of `ivory_pc.py log` against a fake game |
| `slot_users.py` | data: every `1000:k` user per slot in PC Scholar's `SpEffect*.emevd` |
| `ring_script_builds.py` | data: the ring's script across PS3 and PC builds |
| `txt.py`, `erow.py` | data: the ring's item text; EnemyParam row lookup |
| `ppcdis.py <elf> <hexstart>:<len> ...`, `dis.py` | PS3: disassemble ranges (capstone; `len` in decimal bytes); word-by-word disassembly that skips invalid words |
| `xm_map.py <target_elf> <lo> <hi> [n] [step]` | PS3: map a range of one build onto another by masked instruction windows (wraps `Research\DS2 Vanilla\tools\xmatch.py`; source = Scholar, or `XSRC=<elf>`) |
| `ps3copy.py <elf>` | PS3: two-byte copies (lbz / stb pairs); diffed across builds |
| `ps3disp.py <elf> <hexdisp> ...` | PS3: every load / store with given displacements |
| `ps3pair.py`, `ps3reads.py` | PS3: +0x85 reads near +0x84 / +0x78 on the same base; the copy site |
| `ps3newreads.py <elfA> <elfB>` | PS3: byte reads at a set of displacements whose context is new in B (run with {0x85, 0xA5}, {0xA8, 0xA9, 0x1C8, 0x1C9}, {0xB4, 0xB5}) |
| `ps3init2.py <elf>` | PS3: stores to +0x84 and +0x85 together: the record initialiser / copies (found them in the NT and 1.03) |
| `ps3initcmp.py`, `ps3slots.py`, `ps3local.py` | PS3 attempts that found nothing: byte-matching the initialiser across builds, the `1000:0` apply pattern (PPC indexes instead), r1-relative reads of a record copied to the stack |
| `ps3list2.py`, `ps3mulli.py` | PS3: users of the four-entry list (+0x120 / +0x300) and of the 0xC4-stride queue |

Gotcha: the Bash tool's heredocs collapse `\\` to `\`. Write scripts and text with the Write tool.

## Related pages

- [Character categories](character-categories-pc.md): what sets chr+0x54, and who gets 1 and 2.
- [Tearstone rings](tearstone-rings.md): the `1000:0` byte array and the Red Tearstone's attacker-side multiply.
- [Brightbug](brightbug.md): damage-ctrl slot 13, the +0x78 product and the category gate.
- [Distance cut](distance-damage-cut-pc.md): the hit-distance ramp that also scales the ring's bonus.
