# Air defence

Four gun mounts. Three of them can be crewed; one only ever runs itself.

| Mount | Calibre | Barrels | Range | Rate | Magazine | Accuracy | Crew |
|---|---|---|---|---|---|---|---|
| Gepard | 35 mm | 2 | 96 | 13 rounds/s | 320 | 0.85 | gunner or auto |
| Slinger | 30 mm | 1 | 72 | 10 rounds/s | 200 | 0.80 | gunner or auto |
| Terrahawk Paladin | 30 mm | 1 | 84 | 5 rounds/s | 260 | 0.78 | gunner or auto |
| MANTIS | 35 mm | 1 | 110 | 10 rounds/s | 400 | 0.88 | automatic only |

## Gepard

<img src="https://raw.githubusercontent.com/wiki/RBXLU/AirSystem/images/gepard.png" width="620">

Tracked chassis, twin 35 mm guns carried on the sides of the turret, a large
search radar dish on the stern and a tracking antenna at the front. The heaviest
volume of fire in the mod: two barrels every three ticks.

## Slinger

<img src="https://raw.githubusercontent.com/wiki/RBXLU/AirSystem/images/slinger.png" width="620">

A compact unmanned module with a single 30 mm cannon and a flat panel antenna on
the back wall. Short ranged at 72 blocks, but small enough to put anywhere.

## Terrahawk Paladin

<img src="https://raw.githubusercontent.com/wiki/RBXLU/AirSystem/images/terrahawk_paladin.png" width="620">

A container base with a turret and a masted radar. The slowest firing of the
four, but 84 blocks of reach and a large magazine.

## MANTIS

<img src="https://raw.githubusercontent.com/wiki/RBXLU/AirSystem/images/mantis.png" width="620">

A low faceted revolver-cannon module on an outrigger pedestal. The longest reach
(110 blocks), the best accuracy (0.88) and the largest magazine (400) — and no
sight to sit at. You place it, load it and it fights on its own.

## Using them

* **Manual.** Right click the mount to take the gunner's seat, then left click
  to fire. The turret follows where you look.
* **Automatic.** `Shift` + right click switches the mount to auto. Its radar
  sweeps the sector and engages what it finds. MANTIS is always in this mode.

Ammunition: the mod's own `airsystem:ammo_35mm` and `airsystem:ammo_30mm`, or
any TACZ round of a matching calibre. See [[Building from Source]] for how the
TACZ match is made.

## IFF

An automatic mount knows where every airborne drone took off from. Anything
launched **within 70 blocks** of the mount counts as friendly and is never
engaged — not deliberately, and not by a stray burst either. Everything launched
further away is tracked and shot at.

That radius is `turret.friendlyRadius`. Set it to 0 and the guns will happily
shoot your own aircraft down.

The check is on the *launch pad*, not on the drone's current position, so flying
your own aircraft back over a friendly battery is safe, and an enemy drone
cannot become friendly by approaching.

## Why automatic fire misses

Every burst rolls a hit chance. It starts at `turret.autoHitChance` (0.55),
multiplies by the mount's own accuracy, and then falls off with range to the
target and with the target's speed. On a failed roll the burst is deliberately
walked wide — the tracers visibly go past rather than silently doing nothing.

The practical consequence: a fast, distant drone will survive a lot of fire from
a Paladin and very little from a MANTIS at close range. Turning
`turret.autoHitChance` up to 1.0 makes automatic mounts close to unmissable and
removes most of the point of flying low.

## Radar sweep

An automatic mount does not re-examine every flight every tick. It sweeps its
sector on an eight-tick cycle and picks up new targets at the end of a sweep.
That is under half a second, which is invisible in play, and it keeps a field of
mounts from walking the whole flight list twenty times a second.
