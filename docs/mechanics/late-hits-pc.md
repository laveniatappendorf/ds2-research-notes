# Late hits: why an attack can hit you just after it has left you (PC Scholar 1.0.3.0, live 27 and 28 Dec 2026)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

**Question.** An attack passes through you during your i-frames. Its last touch is on your last protected frame. On the next frame the blade is clear of you and your
i-frames are off. Why do you still take damage?

**Answer: the attack's own contact list reports the touch for one frame too long.** When a contact ends, the game sends two more messages about it, and either one counts as a hit.
If your i-frames have just gone, nothing stops it.

- **It happens every time** in what we tested: 10 of 10 on Sir Alonne, 10 of 10 on an Old Knight and 10 of 10 with real rolls.
- **The cause is shown live** for one attack: with the late messages blocked, 0 of 11 swings hit. Unchanged, 25 of 25 did.
- **What it costs:** against an attack that's still out, the last protected frame doesn't protect you. A roll at 120 AGL has 31 protected frames at 60 fps, and 30 of them are safe (15 in the
  community's 30 fps count).

All frames here are game frames at about 60 fps unless a line says otherwise.

## How the contact list works (code)

Each attack hitbox keeps a list of what it's touching, with one entry per body part. Your character has 11 parts that can be hit; a full swing of the Old Knight's attack usually had 9 of them
listed at its last touch. An entry holds:

- which body part it is, and where it was touched
- how many contacts the physics engine (Havok) has for that pair
- whether a contact point has arrived yet
- whether "started touching" has been sent

Each frame:

1. **Physics moves everything.** Havok adds new contacts to the list and marks the ones that have ended.
2. **The game goes through the list** (`140bdd280`). For each entry with a contact point it sends "started touching" the first time, or "still touching" after that. **Only then** does it check whether
   the contact has ended. If it has, it also sends "stopped touching" and deletes the entry.
3. **The hit manager turns messages into hits** (`1403b1870`). It drops the message's type when it copies it, so "started", "still" and "stopped" all count as a touch. It keeps the nearest contact for
   each target, and skips targets this attack has already hit.
4. **The target's damage code decides the outcome.** This is where i-frames count. If the hit is ignored, the hit manager doesn't record it.

## Frame by frame

A roll at 120 AGL whose last touch is on its last protected frame. The messages are from code. The results match the real rolls (L120).

| Frame | Blade | Messages sent | I-frames | Result |
|---|---|---|---|---|
| 30 | touching | still touching | on | ignored |
| 31 | touching, for the last time | still touching | on, last frame | ignored |
| 32 | **clear of you** | still touching, stopped touching | off | **hit** |
| 33 | clear | none, the entry is gone | off | nothing |

If the last touch is on frame 30 instead, both late messages arrive on frame 31 and are ignored. By frame 32 there's nothing left to send.

## Two quirks, and either is enough

- **"Still touching" is out of date.** It's sent before the check that the contact is over. The hit manager couldn't catch this one even if it looked at the type.
- **"Stopped touching" is accurate but counts as a touch,** because the type is dropped.

So making the hit manager ignore "stopped touching" wouldn't fix it alone. The list would also have to check that a contact is live before sending "still touching".

Whether this was intended isn't known. It looks like a side effect of the order in step 2, but the code doesn't say why it was written that way.

## Why you don't normally notice

The hit manager keeps lists of who each attack has already hit. Normally the first touch hits you and puts you on them, so the late messages do nothing. A hit your i-frames ignored doesn't put you on those
lists (code), so the attack can still hit you.

A late hit needs all three:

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
list and left the blade, the physics and the timing alone. The blade was 29-95 cm clear when the damage was due.

| Change to the list | Late messages left | Hit on the next frame |
|---|---|---|
| none | both | **25 of 25** |
| "still touching" switched off | "stopped touching" | **10 of 10** |
| the entries' flags cleared | a new "started touching" (see below) | **11 of 11** |
| new contact points refused (control) | both | **12 of 12** |
| flags cleared and new points refused | **none** | **0 of 11** |

- **"Stopped touching" is enough by itself** (second row).
- **The third row was a design mistake.** It was meant to block both messages. Havok hands over ordinary new contact points at the start of the next physics step
  ([contact margin](contact-margin-pc.md)), which most likely sets the flags again before the game reads them. That's read from code; the last two rows fit it.
- **Left out of the counts:** one unchanged swing where the player had 1 HP, so a hit couldn't show, and two in the last row where the tool ran out of time with one body part left to clear. Both of those
  hit, so one listed part looks to be enough.

## When you see the damage

What's drawn is one frame ahead of what the physics tests, and that adds to the late hit. In all 30 clean late hits on 27 Dec, HP dropped **2 frames after the last drawn touch**: one frame for the drawing, one for
the late message. "Drawn" is worked out from positions in memory, not read off video, and this is the HP value in memory. When the bar moves on screen wasn't checked.

## What this doesn't cover

- **30 fps.** The list, the physics and the hit manager each run once per update (code), so the late hit should still be one update: 1/30 s, the length of two 60 fps frames. That would leave 15 safe
  updates of a roll's 16 at 120 AGL. Not tested (L111).
- **Other attacks.** Two were tested for the late hit, and one of them for the cause.
- **Other Agility levels.** Real rolls were only tested at 120 AGL. The same code runs at every level, so one frame fewer is the prediction.
- **Other versions.** PS3 v1.00 also has no live check before "still touching" (code). The Network Test does have one, but it sends "stopped touching" too, and we can't read enough of its hit manager to know whether that hits
  ([exact frame edges](../network-test/frame-edge-rounding-nt.md)). No version but PC Scholar has been tested.
- **Near misses.** Havok keeps a contact until the shapes are 5 cm apart (code). Whether a blade that lingers that close still hurts, and for how long, is untested (L109 part C).
- **Being hit again.** "Clear" means clear of that touch. If the swing touches you again, or another hitbox reaches you, that's a new contact.

## For checking

| What | Where |
|---|---|
| Contact list, on the hitbox (`PXBulletRigidBody`) | start `+0xD0`, end `+0xD8`, 0x50 bytes an entry |
| Entry | other body `+0x30`, contact count `+0x3C`, countdown `+0x3E`, point arrived `+0x3F`, "started" sent `+0x41` |
| "Still touching" switch, on the hitbox | `+0xC8`, 1 on ordinary hitboxes |
| Mask that lets contact points in, on the hitbox | `+0x10`, tested by `140bdd750` (pair added) and `140bdd8d0` (point stored) |
| Contact ended | `140bdd890`: count down by one, countdown to 0. With no contacts left the next pass takes the countdown below 0, which sends "stopped touching" |
| Already-hit lists, on the hit manager | `+0x120` by attack key, `+0x630` by hitbox. Written only when the outcome isn't 0 (ignored) |
| Tests and logs | `Testing\L109 Late hits after i-frames end` (runs A1, K1, EK1, EK2); L120 for the real rolls |
| Tool | `tools\iforce_pc.py late` and `causesort` |

## Related pages

- [Phantom hitboxes and hitbox timing](phantom-hitboxes-pc.md): the frame between what's drawn and what hits, and the older cases
- [Contact margin](contact-margin-pc.md): why the *first* touch can also land a frame late
- [Agility and i-frames](agility-iframes.md): how many protected frames each level gives
