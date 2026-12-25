# Giving a boss another game's moves: the method (PC Scholar 1.0.3.0, 2026-12-16)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

> Dark Souls II: Scholar of the First Sin, PC, Steam 1.0.3.0. Written 16 December 2026 from tests L85 to L96. Tags such as [live L94] are explained in
> [how to read this site](../how-to-read.md#the-modding-pages).

## Summary

- **It works, from data files alone.** Attack animations from Dark Souls 3 and Elden Ring play on Dark Souls II bosses, travel and hits included. No exe change and no DLL of our own;
  the files are served by the legacy Mod Engine. [live L86, L88, L94]
- **The idea is to overwrite, not to add.** A boss keeps its attack slots, their lengths and its AI. We replace the motion inside each slot, then move the hits to match.
- **The pair decides most of it.** Two humanoids with similar legs, the same kind of weapon and the same hand give a good result in one pass. Looking Glass Knight with Dragonslayer
  Armour's moves needed three versions; Fume Knight is still mixed after four. [live L87, L88, L91, L92, L94]
- **Check on paper, then play.** Most of the faults we saw in the game could have been measured beforehand. The [checklist](#before-you-play-it) is those faults turned into checks.

Related pages: [the files involved](boss-animation-files.md), [keeping the original boss too](second-version-of-a-boss.md), and
[what was tried and what might work next](boss-move-swaps-so-far.md).

## What you can and can't change

| Wanted | Possible? | How |
|---|---|---|
| Replace how an attack looks | Yes [live L86] | new motion in the slot's clip |
| Replace how far it travels | Yes [live L88] | the clip's own travel track |
| Move, add or remove a hit | Yes [live L94] | edit the boss's TimeAct (`_pl.tae`) |
| Change what a hit does | Yes [live L94] | a new damage row, or point the hit at another row |
| Light up a weapon during a move | Yes, with an effect the boss already uses [live L94] | edit the `_sfx.tae` |
| Change how often, or from where, a move is used | Yes [live L94] | edit the AI script (`ezstate/ai<id>.esd`) |
| Make him quicker in a later phase | Built, not played (L98) | a second weapon slot with its own recovery speeds; the AI switches to it (below) |
| Rename the boss | Yes [live L94] | a new text id and the fight's row |
| Make an attack longer than its slot | Not tried | needs the animation network edited |
| Add an attack slot the boss doesn't have | Not tried | network, TimeAct and AI together |

## Step 1: choose the pair

Measure before you build. In order of how much trouble each caused us:

1. **Legs at rest.** Compare the direction of each thigh and shin in the two rest poses. Within about 10 degrees was easy in every pair we tried. Elden Ring's Leonine Misbegotten rests in a crouch, with thighs and
   shins 50 to 62 degrees away from the Lost Sinner's: her feet fell up to 0.54 m short. Slave Knight Gael rests within 7 degrees of her, and the worst shortfall is 0.06 m. [data]
2. **Which hand.** A right-handed source on a left-handed boss has to be mirrored. Fume Knight holds nothing in his right hand in his second phase, so right-handed moves swung an empty
   hand. [live L87]
3. **One hand or two.** A one-handed source on a boss who always holds the hilt with both looks less like him. You can keep his left hand on the hilt wherever the arm reaches.
   [live L95 for the look, on Sir Alonne; the hand fix is not played yet]
4. **Weapon length.** The hit uses the boss's own hitbox. A spear's thrusts given to a sword stop about a metre short. [data, Nameless King to Sir Alonne]
5. **What makes the hit.** Read it from the source game's params. Moves that hit with a foot, the body or a projectile don't carry over well.
6. **Travel and leaps.** Dark Souls 3 and Elden Ring bosses cross 14 to 25 m in one move; Fume Knight's own leaps in those slots cover 2.5 to 3.6 m. Long moves need a cap, and look wrong if cut too hard. [data]

A quick sieve, per source move: every hit is the weapon's; the hips rise no more than 1.5 m; the first hit can be timed within 0.45 s of one of the boss's own; travel isn't cut below
half. The pairs that did well pass on most moves (22 of 22 for Looking Glass Knight, 21 of 25 for Sir Alonne).

## Step 2: choose the moves

- **Look at pictures of every source move first**, then pick by hand. Automatic pairing by swing speed gave a playable first build and a poor final one. [live L87]
- **Use the source's own chains for combos.** If one move starts in the exact pose another reaches, the two were made to follow on. Those joins look right with no work.
- **Put the variety into the combos.** Boss AI here leans on them, and they carry the source's character: on Fume Knight the combos worked where several single moves missed. [live L91]
- **Keep the boss's own odd attacks** (grabs, kicks, counters, turns) unless you have a reason. They are tied to scripts and paired animations. A grab on a *copied* boss needs one more step: see [your half of his grab](second-version-of-a-boss.md#your-half-of-his-grab).
- Keep his own turn where an attack of his turns him to face you.

## Step 3: copy the motion

1. Read the source clip and the boss's skeleton in the same axes. Dark Souls 3 and Elden Ring are mirrored against Dark Souls II: their (x, y, z) is our (x, z, y).
2. **Arms and spine:** turn each limb so that it *points* the way the source's does. Copying each joint's turn away from rest only works when the two rest poses agree.
3. **Legs:** take the source's toe positions, scaled by leg length, and solve the knee to fit. Lower the hips when a stride is too long. Scale hip height by leg length, not by resting
   hip height, or a crouching source lifts your boss off the floor. [data; the first Lost Sinner build had this fault]
4. **Weapon:** turn it in the hand until it points where the source's does. Keeping the boss's idle grip bent a thrust. [live L92] Copying the source's grip turn left the sword at an
   odd angle. [live L87; the cause is an inference]
5. **Left hand** on the hilt, if it's a two-handed boss (step 1).
6. **Joins:** ease in from the last pose of the move before, over about a quarter of a second, and ease out to the slot's own last pose.
7. Fingers and cloth keep the boss's own motion. Nobody has remarked on the cloth so far.
8. Fit the result to the slot's exact length and frame rate. Choose a speed and a start point so the source's hit falls near the slot's.

**Smooth the sword, not the joints.** If the source moves very fast in one frame, the arm can flip between two frames. Each joint is blended on its own, so the blade then swings out
sideways in between, though both frames look right. One of Alonne's thrusts did this (an estimated 332 degree detour, seen in the game as a side slash). [live L95 for the fault] Spreading
the hand's path and the blade's direction over a few frames brought it to 9 degrees. [data; the fix is not played yet]

## Step 4: move the hits

Hits are not in the animation. They are timed events in the boss's TimeAct. If you change the motion and leave the events, swings miss or hit early, and a two-swing move has one swing with
no hit at all. [live L91, L92]

- **Take the times from the source game's own TimeAct.** In Dark Souls 3 and Elden Ring an attack's hits are event type 1, with a start and an end. Convert them to slot time. This was the
  biggest single improvement. [live L94]
- Give **every swing** its own hit, and remove the slot's old hit when the new move strikes with something else. [live L94: an unused sword still hit]
- Move the swing sounds by the same amount.
- **Check the whole chain of damage rows.** One hit can carry several hitboxes, linked row to row: Sir Alonne's swings have the sword, the right forearm and the left forearm. Once the
  move is one-handed, the empty left hand hits too. [live L95] Cut the chain on a copy of the rows.
- For a hit with a different weapon or limb, name a damage row directly in the event.
- On a copied boss, changed damage rows only count if he also has [his own weapon row](second-version-of-a-boss.md#damage-rows-of-his-own). [code]

## Step 5: distance

The AI picks an attack by how far away you are, so a new move must reach about as far as the one it replaces. [data]

- Compare how far ahead each hit lands with the original's. Shrink the travel until it's close. Looking Glass Knight's leaping slam pushed too far at 5.7 m and was right at 4.6 m, against his own 4.2 m. [live L94]
- Cap any clip at about 8 m of travel, unless the original went further. [live L88]
- Where the original sets its reach by its own travel, as Alonne's dash attacks do, keep his travel.

## Step 6: the AI

- **Start with the boss's own AI.** It already knows the slots.
- Longer combos sound better than they play. We let Looking Glass Knight finish his combos in his first phase; they ran longer, and he felt less varied. Reverted. [live L94]
- Small cuts are safe and useful: no summons (L94), no parry stance (L95, not played yet). Send the branch to an exit the script already has, rather than deleting it.

## Before you play it

Most of these are faults that reached one of our tests; the rest turned up on paper.

| Check | What it catches |
|---|---|
| Every swing has a hit, and nothing else does | two-swing moves with one hit; an old sword hit left in a shield move |
| The weapon passes through the space in front of him during each hit | swings timed on the fastest moment instead of the hit |
| How far each hit reaches, against the original's | an opener that stops short |
| The blade's path *between* frames | a thrust that flicks sideways |
| Each foot's distance from where it should be | floating or sunk feet |
| Hitboxes on the arms as well as the weapon | an empty hand that hits |
| Anything the source takes off the hand (a shield on the back) | a floating shield |
| The bundle is compressed the way the game's was | a crash on load |
| Only the files and rows you meant to change have changed | surprises in other fights |

## When something looks wrong

| In the game | Likely cause |
|---|---|
| Crash while loading | the animation bundle isn't compressed (DCX), or is damaged [live L85] |
| Health bar, no boss | the copy names an AI script that isn't in the mod [inference], or the save was made with another boss mod [live L86] |
| The original also has the new moves | both use the same animation network id: see [keeping the original too](second-version-of-a-boss.md#give-the-network-its-own-id) [live L96] |
| A swing goes through you | hit missing or mistimed: step 4 |
| He swings from too far away | reach: step 5 |
| Sword at an odd angle, or a bent thrust | grip: step 3, point 4 |
| He stands still between attacks | in one test this went away when the source's travel was used instead of the old attack's [live L87, L88; cause inferred] |

## Testing

- Play the new version **beside** the original, not instead of it, so you can compare and nobody's normal fight changes: [a second version of a boss](second-version-of-a-boss.md).
- First minute with no helper tools: does he load, attack and hit? After that, a tool that forces one move at a time makes it quick to judge every slot.
- Write notes by attack number. "The second part of 54 wobbles" can be traced; "some moves look off" can't.
- Expect two or three rounds.

## A quicker later phase (built 17 Dec 2026, not played)

The game's own bosses do this: the Pursuer and the Smelter Demon change weapon slot part-way through. The weapon row names the attack rows, so a second slot
gives a second set of speeds. [data]

1. Copy his EnemyBehaviorParam, -Second, -Third and EnemyComboBehaviorParam rows to a new id and raise the recovery speeds there.
2. Copy his EnemyEquipWeaponParam row, point its `chr_id` field at that id, and put it in EnemyParam `equip_weapon_id_1`.
3. The slot number also picks a set of animations, and slot 1 is empty for a boss with one weapon. `weapon_slots.py` makes both slots play slot 0's.
4. In his AI, add `5:5210(((f5100() == 1) != 1), 1)` where the later phase's loop waits for the last attack to end. It's the form the game's scripts use.

Worked example: `Testing\Completed\L94 ...\v4` (`ai_edit.py`, `make_spec.py`) and L98's `arena-swap-6.json`.
