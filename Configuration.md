# Configuration

Everything lives in `config/airsystem-common.toml`, created on first launch.
It is a server-side config: on a multiplayer server the values that matter come
from the server's copy.

## Drones

| Key | Default | Range | What it does |
|---|---|---|---|
| `drone.flightTicks` | 12000 | 600–432000 | Ticks airborne before the fuel runs out. 12000 is ten minutes. |
| `drone.cruiseAltitude` | 70 | 10–300 | Blocks **above the target** that the cruise leg is flown at. |
| `drone.engineFailureChance` | 0.20 | 0–1 | Chance any hit stops the engine. |
| `drone.controlRange` | 4000 | 64–100000 | Remote link range in blocks. |
| `drone.chunkLoadRadius` | 2 | 1–8 | Chunks force-loaded around each aircraft. |
| `drone.syncRange` | 320 | 64–2048 | How far away a player is sent nearby aircraft. |
| `drone.maxFlights` | 64 | 1–512 | Cap on simultaneous flights per dimension. |

`drone.chunkLoadRadius` is the one to watch on a busy server. Every held chunk
is ticked in full — mob spawning, random block ticks — for every aircraft in the
air. Going from 2 to 4 does not double the cost, it roughly triples it. Raise it
only if drones visibly stall at the edge of loaded terrain.

`drone.cruiseAltitude` is relative to the target, not absolute. A target on a
mountain therefore brings the drone down into gun range.

## Impact

| Key | Default | Range | What it does |
|---|---|---|---|
| `impact.shakeRadius` | 90 | 8–512 | Radius within which players feel the shake. |
| `impact.distantSoundRadius` | 320 | 32–2048 | Radius within which the distant boom is heard. |
| `impact.shockwaveTicks` | 16 | 1–200 | Ticks the blast wave takes to reach the edge of its radius. |
| `impact.breakWindows` | true | | Whether the blast wave breaks glazing. |
| `impact.startFires` | true | | Whether incendiary warheads set the ground alight. |

Turn both booleans off on a survival server where you do not want the map
permanently marked by test flights.

## Air defence

| Key | Default | Range | What it does |
|---|---|---|---|
| `turret.friendlyRadius` | 70 | 0–512 | Drones launched closer than this to a mount are friendly and never engaged. |
| `turret.autoHitChance` | 0.55 | 0.02–1 | Base chance an automatic burst hits, before range and speed. |

At 0 for `turret.friendlyRadius` the guns shoot your own aircraft. At 1.0 for
`turret.autoHitChance` automatic mounts are close to unmissable within range.

## Alarm

| Key | Default | Range | What it does |
|---|---|---|---|
| `alarm.sirenRadius` | 160 | 16–512 | Audible radius of a loudspeaker, in blocks. |
| `alarm.alertDuration` | 90 | 0–3600 | Seconds an alert sounds before stopping by itself. 0 means until all-clear. |

## Defaults before load

Every value has a sensible fallback baked into the code, used if something asks
for a setting before the config file has been read. Nothing crashes on an early
lookup, and nothing silently reads zero.
