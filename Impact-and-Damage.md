# Impact and damage

## The explosion

The vanilla explosion is switched off completely — no particles, and a silent
sound event in its place. Everything you see and hear is drawn by the client, in
stages:

1. **Flash.** A full-screen wash from white through orange, dimmed by distance
   and killed entirely if there is a wall between you and the epicentre, plus a
   short punch to the field of view as the wave arrives.
2. **Core.** A fireball, flame, lava drops, firework sparks and soil thrown out
   of the crater.
3. **Blast wave.** A ring of dust and soot spreading along the ground at 2.4
   blocks per tick for about 18 ticks, with a condensation ring in the air above
   it.
4. **Smoke column.** Rises and spreads for about seven seconds, with ash
   settling underneath.

Detail falls off with distance: a far-off impact is visible but not drawn in
full, because hundreds of particles merge into one grey blob anyway.

## Sound

Close by, a sharp report. Far away, a dull boom that arrives **late** — the
sound travels at about 17 blocks per tick, so a hit a kilometre away is heard
roughly three seconds after you see it.

## Screen shake

Up to 90 blocks (`impact.shakeRadius`), decaying with distance and over time.
Near the epicentre the camera is thrown around; at the edge of the radius it is
a tremor.

## Broken glass

The shockwave spreads from the epicentre over about 16 ticks
(`impact.shockwaveTicks`) and takes glazing with it. The further a pane is from
the centre, the lower the chance it goes — so the result is a ragged front, not
a clean sphere of missing blocks.

Radius depends on the warhead: 35 blocks for a Shahed-136, 18 for a Lancet-1.
What counts as breakable is the `airsystem:shockwave_fragile` tag — glass,
stained glass and panes, lamps and shop windows. Iron bars do not break.

Turn it off with `impact.breakWindows`.

## Fires

Incendiary warheads scatter fires around the epicentre: Shahed-136, Shahed-238,
Lancet-3, Liutyi and RAM II. Turn it off with `impact.startFires`.

---

# Shooting a drone down

The hit point is converted into airframe coordinates — Z along the fuselage, X
across the span — so **where** you hit decides what happens.

| Zone | Effect |
|---|---|
| **Centre** | Warhead and fuel. Enough hits here destroy the aircraft outright. |
| **Engine bay** | Twice the normal chance of stopping the engine. |
| **Wing** | Degrades control. Never brings an aircraft down on its own. |
| **Miss** | Outside the hull; nothing. |

**Core hits** in the [[Drones]] table is how many centre hits it takes: one for
a ZALA 421-08, five for an S-70.

**Any** hit has a 20 % chance (`drone.engineFailureChance`) of killing the
engine. The aircraft then stalls into a smoking spiral and explodes when it
hits the ground — which is often more destructive than shooting it down cleanly,
since it goes off wherever it lands.

A reconnaissance aircraft has no warhead, so it simply breaks up: debris and a
small fire, no blast.

## What can hit a drone

Since a drone is not an entity, bullets do not hit it by themselves. The server
looks for projectiles near each aircraft every tick and checks whether their
movement segment passed through the hull. That covers arrows, the mod's own
gun rounds and TACZ bullets alike. Anti-aircraft mounts trace their own line,
and a nearby explosion reaches the aircraft through the explosion event.
