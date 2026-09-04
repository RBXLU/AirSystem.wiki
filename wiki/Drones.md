# Drones

Twenty aircraft in four groups. Every figure below comes from `DroneKind`, which
is the single source of performance data in the mod.

* [[Shahed Family]] — three loitering munitions
* [[Reconnaissance]] — six unarmed scouts
* [[Strike and Loitering]] — five armed types and two carriers
* [[Ukrainian Systems]] — six aircraft

## Roles

| Role | Behaviour |
|---|---|
| **Reconnaissance** | No warhead. Loiters over the target, returns and lands. |
| **Loitering munition** | Dives onto the target and detonates. Never lands. |
| **Strike carrier** | Releases a guided bomb, then returns and lands. |

Anything that can land does so on the pad it launched from, and the remote
re-links to that pad by itself. Recovery also starts automatically when there is
exactly enough fuel left to get home.

## Full performance table

Speed is given as blocks per tick (the number in the code) and km/h (the number
in the telemetry). Turn rate is the maximum heading change. Ceiling is a Y
coordinate. "Core hits" is how many hits to the centre section destroy the
aircraft.

| Aircraft | Role | Length | Span | Speed | Turn | Ceiling | Core hits | Warhead | Engine |
|---|---|---|---|---|---|---|---|---|---|
| Shahed-131 | munition | 3.5 | 3.0 | 1.05 (76 km/h) | 66°/s | 220 | 3 | 5.0 | piston |
| Shahed-136 | munition | 4.2 | 3.0 | 1.20 (86 km/h) | 62°/s | 240 | 3 | 6.5 fire | piston |
| Shahed-238 | munition | 4.2 | 3.0 | 2.60 (187 km/h) | 48°/s | 300 | 3 | 7.0 fire | jet |
| Orlan-10 | recon | 2.0 | 3.1 | 0.95 (68 km/h) | 99°/s | 260 | 2 | — | piston |
| Orlan-30 | recon | 2.4 | 3.4 | 1.05 (76 km/h) | 99°/s | 300 | 2 | — | piston |
| Eleron-3 | recon | 1.4 | 2.2 | 0.90 (65 km/h) | 121°/s | 200 | 2 | — | electric |
| ZALA 421-16E | recon | 1.8 | 2.8 | 0.95 (68 km/h) | 110°/s | 240 | 2 | — | electric |
| ZALA 421-08 | recon | 1.0 | 1.6 | 0.85 (61 km/h) | 143°/s | 180 | 1 | — | electric |
| Granat-4 | recon | 2.2 | 3.2 | 1.00 (72 km/h) | 99°/s | 280 | 2 | — | piston |
| Lancet-1 | munition | 1.1 | 1.0 | 1.30 (94 km/h) | 132°/s | 180 | 2 | 3.0 | electric |
| Lancet-3 | munition | 1.6 | 1.4 | 1.40 (101 km/h) | 128°/s | 200 | 2 | 4.0 fire | electric |
| KUB-BLA | munition | 1.3 | 1.5 | 1.25 (90 km/h) | 121°/s | 180 | 2 | 3.5 | electric |
| Inokhodets (Orion) | strike | 5.0 | 8.0 | 1.10 (79 km/h) | 77°/s | 300 | 4 | bombs | piston |
| S-70 Okhotnik | strike | 7.0 | 9.0 | 2.80 (202 km/h) | 55°/s | 320 | 5 | bombs | jet |
| Leleka-100 | recon | 1.6 | 2.0 | 0.95 (68 km/h) | 121°/s | 220 | 2 | — | electric |
| SHARK | recon | 2.2 | 3.0 | 1.05 (76 km/h) | 110°/s | 260 | 2 | — | electric |
| PD-2 | recon | 2.6 | 3.6 | 1.00 (72 km/h) | 99°/s | 280 | 3 | — | piston |
| Liutyi (An-196) | munition | 4.4 | 4.2 | 1.30 (94 km/h) | 66°/s | 260 | 3 | 6.0 fire | piston |
| UJ-22 Airborne | munition | 3.4 | 4.0 | 1.25 (90 km/h) | 77°/s | 240 | 3 | 5.0 | piston |
| RAM II UAV | munition | 1.7 | 2.0 | 1.35 (97 km/h) | 121°/s | 200 | 2 | 3.5 fire | electric |

"fire" marks an incendiary warhead: it sets the ground alight on impact, unless
`impact.startFires` is turned off.

## Reading the numbers

**Speed against turn rate is the real trade-off.** A Shahed-238 at 187 km/h
turns at 48°/s and needs a long run at the target; a Lancet-1 turns three times
as fast but is slow enough for a gun to track. Nothing in the table is fast
enough to outrun a burst — survivability comes from altitude and from being
small.

**Ceiling matters against the guns.** A Gepard reaches 96 blocks, so an aircraft
cruising at Y 300 is untouchable until it dives. Cruise altitude is
`drone.cruiseAltitude` blocks above the target, not an absolute height, so a
target on a mountain brings the drone into range.

**Core hits is toughness, not health.** Hits to the wing never bring an aircraft
down on their own; hits to the engine bay have double the chance of stopping the
engine. See [[Impact and Damage]].
