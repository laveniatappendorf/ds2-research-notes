# Boss move swaps: what was tried, and what might work next (PC Scholar 1.0.3.0, 2026-12-16)

!!! success "Status: Confirmed live"
    Seen working in the game or emulator, not only read from files. See [status labels](../status-labels.md).

> Dark Souls II: Scholar of the First Sin, PC, Steam 1.0.3.0. Written 16 December 2026. "Played" means by one person, by eye, in one or a few sessions. The method is on
> [giving a boss another game's moves](boss-animation-port-how-to.md).

## Played

| Test | Boss | Moves from | Result |
|---|---|---|---|
| L86-L88 | Fume Knight | Pontiff Sulyvahn (Dark Souls 3) | Works, recognisably Pontiff. Sword at odd angles in places; his second phase swings an empty right hand. Much more natural once Pontiff's own travel was used |
| L91 | Fume Knight | Crucible Knight (Elden Ring) | Mixed. The combos worked well and still suited him; several single moves missed |
| L92 | Fume Knight | a mix | Mixed, version 1. Moves with two swings had one hit, a leap passed overhead, a thrust bent. A second version isn't played |
| L94, L96 | Looking Glass Knight | Dragonslayer Armour (Dark Souls 3) | **Pass, finished.** Three versions. Also runs as a separate fight beside the original |
| L99 | Old Dragonslayer | Crucible Knight Siluria, the spear set (Elden Ring) | "Probably the best fit so far". One dive missed, because its hit ended before the spear reached the ground; version 2 fixes it and gives the charged thrust the glow from his own ranged moves. Version 2 isn't played |
| L95 | Sir Alonne | Nameless King (Dark Souls 3) | Good, with faults: the empty left hand hit, and one thrust flicked sideways. Version 2 isn't played |

## Built, not played

| Test | Boss | Moves from | Note |
|---|---|---|---|
| L97 | The Lost Sinner | Slave Knight Gael (Dark Souls 3) | Version 1 partly played: two single moves fine, one combo's first two swings too fast, one combo's empty left hand hit. Version 2 fixes both. Three combos not played yet |
| L93 | The Lost Sinner | Leonine Misbegotten (Elden Ring) | Parked: feet up to 0.54 m short. Gael fits far better |

## What each boss taught

| Lesson | First seen on |
|---|---|
| Keep the source's travel, capped. The old attack's travel under new motion looks wrong | Fume Knight, L87 and L88 |
| Line a move up on the hit, not on its fastest moment | Fume Knight, L91 |
| Every swing needs its own hit. Times from the source's own files are best | Fume Knight L92, Looking Glass Knight L94 |
| A source with matching legs, weapon and grip saves more work than any tool | Looking Glass Knight, L94 |
| Remove the slot's old hit when the new move uses another weapon | Looking Glass Knight, L94 |
| Longer combos can make a boss less varied | Looking Glass Knight, L94 |
| A copy needs its own animation network id | Looking Glass Knight, L96 |
| Look for hitboxes on the arms | Sir Alonne, L95 |
| A leap or dive needs its hit held until it lands: the source's window can close in mid-air | Old Dragonslayer, L99 |
| A move can be right on every frame and wrong in between | Sir Alonne, L95 |

## Candidates

Measured on paper. "Usable" counts the source's attacks that pass the quick sieve in [step 1](boss-animation-port-how-to.md#step-1-choose-the-pair). It doesn't say whether they look right.

| Boss | Moves from | Usable | What to expect |
|---|---|---|---|
| Velstadt | Dragonslayer Armour (DS3) | 19 of 22 | The source is already understood. Velstadt has no shield for the shield moves |
| Burnt Ivory King | Abyss Watchers (DS3) | 19 of 21 | Scaled up 1.3 times; they also use an off-hand dagger |
| Old Dragonslayer | Nameless King (DS3) | 21 of 25 | A spear for a spear. The source work is already done |
| Vendrick | Godfrey (Elden Ring) | 14 of 21 | Godfrey's axe is in his left hand, so everything is mirrored. Vendrick's clips are 15-20 Hz, so fast swings will be coarser |
| Throne Defender | Crucible Knight (Elden Ring) | 11 of 14 | The source is already understood |
| The Pursuer | Gundyr (DS3) | 12 of 19 | A polearm's moves on a greatsword |
| Ruin Sentinels | Rellana (Elden Ring) | 23 of 29 | She has two swords, so many hits need the other hand |
| The Rotten | Demon (DS3) | 9 of 14 | Upper body only: The Rotten has no legs to move. Needs a different way of copying |

Source character names for Elden Ring and Dark Souls 3 come from a community tool's name lists. For Nameless King, Gael, Crucible Knight and Dragonslayer Armour the map each one stands in fits the name as well; for the others it wasn't checked here.
[data, community labels]

92 of the PC game's 173 character bundles have all 24 of the core bones this method needs. [data] Which of them are bosses hasn't been counted.

## Pick the next one

1. Same weapon type, same hand, similar legs.
2. A source that's already been read, if one fits. That saves unpacking and studying it again.
3. A boss whose fight people already like. His own AI still does the choosing.
4. One odd body at a time. Bosses without legs, with two weapons, or with a second phase each need something new.
