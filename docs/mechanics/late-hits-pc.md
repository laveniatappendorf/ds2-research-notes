# Late hits: why an attack can hit you just after it has left you (PC Scholar 1.0.3.0, live 27 and 28 Dec 2026)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

**Question.** An attack passes through you during your i-frames. Its last touch is on your last protected frame. On the next frame the blade is clear of you and your
i-frames are off. Why do you still take damage?

**Answer: the attack's own contact list reports the touch for one frame too long.** When a contact ends, the game sends two more messages about it, and the code treats either one
as a touch. If your i-frames have just gone, nothing stops it.

- **It happens every time** in what we tested: 10 of 10 on Sir Alonne, 10 of 10 on an Old Knight and 10 of 10 with real rolls.
- **The cause is shown live** for one attack: with the late messages blocked, 0 of 11 swings hit. Unchanged, 25 of 25 did.
- **What it costs:** if an attack's last touch is on your last protected frame and its hitbox is still out on the next, that frame's hit gets through. A roll at 120 AGL has 31 protected frames
  at 60 fps (15.5 in the community's 30 fps count). With real rolls, a last touch on the 31st hit 10 of 10 times, and one on the 25th to the 30th 0 of 30. The earlier ones follow the same rule, so 30 of
  the 31 are safe (15 in the 30 fps count).
- **Which attacks:** ordinary hitboxes, about 94 % of damage rows. Multi-hit and expanding attacks use another kind ([phantom hitboxes](phantom-hitboxes-pc.md)), which by the code shouldn't do this. That
  isn't tested.

All frames here are game frames at about 60 fps unless a line says otherwise.

## How the contact list works (code)

Each ordinary attack hitbox keeps a list of what it's touching, with one entry per body part. Your character has 11 parts that can be hit; a full swing of the Old Knight's attack usually had 9 of them
listed at its last touch. An entry holds:

- which body part it is, and where it was touched
- how many contacts the physics engine (Havok) has for that pair
- two flags: whether a contact point has arrived yet, and whether "started touching" has been sent

Each frame:

1. **Physics moves everything.** Havok adds new contacts to the list and marks the ones that have ended.
2. **The game goes through the list** (`140bdd280`). For each entry with a contact point it sends "started touching" the first time, or "still touching" after that. **Only then** does it check whether
   the contact has ended. If it has, it also sends "stopped touching" and deletes the entry.
3. **The hit manager turns messages into hits** (`1403b1870`). It loses the message's type on the way, so "started", "still" and "stopped" all count as a touch. It keeps the nearest contact for
   each target, and skips targets this attack has already hit.
4. **The target's damage code decides the outcome.** Before any damage, it checks your i-frames. If they're up it stops there, the hit is ignored, and the hit manager doesn't record it.

## Frame by frame

A roll at 120 AGL whose last touch is on its last protected frame, by a blade that was already touching you before frame 30. The messages are from code. The results match the real rolls (L120).
"Blade" is where the physics has it. It's drawn one frame ahead of that, so on screen it already looks clear on frame 31.

| Frame | Blade | Messages sent | I-frames | Result |
|---|---|---|---|---|
| 30 | touching | still touching | on | ignored |
| 31 | touching, for the last time | still touching | on, last frame | ignored |
| 32 | **clear of you** | still touching, stopped touching | off | **hit** |
| 33 | clear | none, the entry is gone | off | nothing |

If the last touch is on frame 30 instead and the blade moves well clear of you (see "Near misses" below), both late messages arrive on frame 31 and are ignored. By frame 32 there's nothing left to
send.

A touch that lasts a single frame ends the same way: "started touching" on frame 31, then the same two late messages on frame 32.

## Two quirks

- **"Stopped touching" is accurate but counts as a touch,** because the type is lost. It's enough by itself (shown live, below).
- **"Still touching" is out of date.** It's sent before the check that the contact is over, so the hit manager couldn't catch this one even if it looked at the type. By the code it would be enough by
  itself too, but no test left only this message.

So making the hit manager ignore "stopped touching" wouldn't fix it alone. The list would also have to check that a contact is live before it sends "still touching", **and before it sends "started
touching"**. That one goes out before the check as well. A light touch on your last protected frame can get its contact point one step later, when the blade may already have gone.

Whether this was intended isn't known. It looks like a side effect of the order in step 2, but the code doesn't say why it was written that way.

## Why you don't normally notice

The hit manager keeps lists of who each attack has already hit. Normally the first touch hits you and puts you on them, so the late messages do nothing. A hit your i-frames ignored doesn't put you on those
lists (code), so the attack can still hit you.

A late hit needs all four:

- the hitbox is an ordinary one, not a multi-hit or expanding one (code)
- the last touch is on your last protected frame
- the hitbox still exists on the next frame. In the 6 Nov logs, two rolls where the hitbox was deleted on that frame took no hit
- the attack hasn't already hit you

## The evidence

**It happens (27 Dec 2026).** In the first two rows a tool held the i-frames on for a standing player and dropped them on a chosen frame. In the third, nothing touched the i-frames.

| Test | Last touch on the last protected frame | Last touch earlier |
|---|---|---|
| Sir Alonne, move 53 (168000420) | **10 of 10** hit, blade 48-80 cm clear | one frame earlier: 0 of 10 |
| Old Knight with the ultra greatsword, move 13 (133001310) | **10 of 10** hit, 33-42 cm clear | one frame earlier: 0 of 10 |
| Real rolls into the same Old Knight attack, 120 AGL, about 6 % load | **10 of 10** hit, 25-60 cm clear | one frame earlier: 0 of 5; two to six frames earlier: 0 of 25 |

Five older cases from ordinary logs in November, found on 24 Dec, all hit too ([phantom hitboxes](phantom-hitboxes-pc.md), section 4).

**Why it happens (28 Dec 2026).** The Old Knight's move 13 again, with a standing player and the i-frames dropped right after the last touch. On that last frame the tool changed the attack's contact
list, or a setting on the hitbox that controls what gets reported. It didn't move the blade or change when the i-frames ended. The blade was 29-95 cm clear when the damage was due.

| Change | Late messages left (from code, not logged) | Hit on the next frame |
|---|---|---|
| none | both | **25 of 25** |
| "still touching" switched off | "stopped touching" | **10 of 10** |
| both flags cleared on every entry | most likely a new "started touching", then "stopped touching" (see below) | **11 of 11** |
| new contact points refused (control) | both | **12 of 12** |
| flags cleared and new points refused | **none** | **0 of 11** |

- **"Stopped touching" is enough by itself** (second row).
- **The third row was a design mistake.** It was meant to block both messages. Havok hands over ordinary new contact points at the start of the next physics step
  ([contact margin](contact-margin-pc.md)), which most likely sets the "point arrived" flag again before the game reads the list, so it reports a new touch. That's read from code; the last two rows fit it.
- **Left out of the counts:** one unchanged swing where the player had 1 HP, so a hit couldn't show, and two in the last row where the tool stopped at its own time limit (13.5 ms into the frame) with one body part left to clear. Both of those
  hit, so one listed part looks to be enough.
- **The changes came after the last frame's own hit check, not during it.** In 67 of the 69 counted swings, a contact first reported on that frame was already marked as sent when the tool read the list,
  before it wrote anything. The other two had no new contact to check. In the 20 swings whose last touch was one frame earlier (first table), the i-frames were dropped just as early in the frame, and none hit.

## When you see the damage

What's drawn is one frame ahead of what the physics tests, and that adds to the late hit. In all 30 clean late hits on 27 Dec, HP dropped **2 frames after the last drawn touch**: one frame for the drawing, one for
the late message. "Drawn" is worked out from positions in memory, not read off video, and this is the HP value in memory. When the bar moves on screen wasn't checked.

## What this doesn't cover

- **30 fps.** The list, the physics and the hit manager each run once per update (code), so the late hit should still be one update: 1/30 s, the length of two 60 fps frames. That would leave 15 safe
  updates of a roll's 16 at 120 AGL. Not tested (L111).
- **Multi-hit and expanding attacks.** Their hitboxes report a contact and drop it in the same update (code), so there should be nothing left over for the next one. Not tested.
- **Other attacks.** Two were tested for the late hit, and one of them for the cause.
- **Other Agility levels.** Real rolls were only tested at 120 AGL. The same code runs at every level, so one frame fewer is the prediction.
- **Other versions.** PS3 v1.00 also has no live check before "still touching" (code). The Network Test does have one, but it sends "stopped touching" too, and we can't read enough of its hit manager to know whether that hits
  ([exact frame edges](../network-test/frame-edge-rounding-nt.md)). No version but PC Scholar has been tested.
- **Near misses.** Havok can keep a contact until the shapes are 5 cm apart (code). What counts is when Havok lets go, which can be after the shapes part. In every clean swing here the blade was at least 25 cm clear. Whether a blade that lingers that close still hurts, and for how long, is untested (L109 part C).
- **Being hit again.** "Clear" means clear of that touch. If the swing touches you again, or another hitbox reaches you, that's a new contact.

## For checking

| What | Where |
|---|---|
| Contact list, on the hitbox (`PXBulletRigidBody`) | start `+0xD0`, end `+0xD8`, 0x50 bytes an entry |
| Entry | other body `+0x30`, contact count `+0x3C`, countdown `+0x3E`, point arrived `+0x3F`, "started" sent `+0x41` |
| "Still touching" switch, on the hitbox | `+0xC8`, 1 on ordinary hitboxes |
| Mask that lets contact points in, on the hitbox | `+0x10`, tested by `140bdd750` (pair added) and `140bdd8d0` (point stored) |
| Contact ended | `140bdd890`: count down by one, countdown to 0. With no contacts left the next pass takes the countdown below 0, which erases the entry, and sends "stopped touching" if "started" was sent |
| Where the message's type is lost | `1403b1870`. The first copy keeps it (message `+0x00`), but nothing reads it there. The second copy starts at `+0x10` |
| The i-frame check | `RunHit` (`1401345c0`) sets the outcome to 0 and asks `CanHitAffectTarget` (`14013a6a0`), which asks `14016d8a0`: is the counter at `+0x5F0` up? If so, `RunHit` ends there. Attacks can be flagged to skip this check |
| Already-hit lists, on the hit manager | `+0x120` by attack key, `+0x630` by hitbox. Written only when the outcome isn't 0 (ignored) |
| Tests and logs | `Testing\L109 Late hits after i-frames end` (runs A1, K1, EK1, EK2); L120 for the real rolls |
| Tool | `tools\iforce_pc.py late` and `causesort` |

## Related pages

- [Phantom hitboxes and hitbox timing](phantom-hitboxes-pc.md): the frame between what's drawn and what hits, and the older cases
- [Contact margin](contact-margin-pc.md): why the *first* touch can also land a frame late
- [Agility and i-frames](agility-iframes.md): how many protected frames each level gives
