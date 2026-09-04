# Flying a drone

Craft the aircraft, a remote control and a world map first — see [[Crafting]].

## 1. Mark the target

Right click the **world map**. It draws the terrain from above around you.

* left click — mark a point, and its coordinates go to your clipboard
* right click and drag — move the map
* wheel — zoom

Redrawing the map costs tens of thousands of block lookups, so it is deferred to
the next tick after you stop moving. A brief pause after a drag is that, not a
freeze.

## 2. Put the aircraft down

Right click the drone item onto a solid surface. It becomes a pad block — that
is what the aircraft is while it is on the ground, and it is where it will come
back to.

## 3. Link the remote

Right click the parked aircraft with the **remote control**.

## 4. Launch

Right click the remote in the air to open the launch screen.

* **Paste** pulls the coordinates out of the clipboard. It understands
  `100 64 -200`, `100, 64, -200` and a pasted `/tp 100 64 -200`.
* **Point: required / not required** decides whether this flight needs a target
  at all. With it off, the aircraft takes off on the pad's heading, is handed
  straight to you and has to be flown by hand — the coordinate box disappears
  because an empty one is no longer an error. Scouts are set to "not required"
  automatically when you link them.
* **LAUNCH** sends it.

## 5. Fly it

The feed from the aircraft opens by itself. Along the top:

| Button | What it does |
|---|---|
| **Manual control** | Hands the aircraft to your keyboard |
| **Strike** | Immediate dive for a munition, bomb release for a carrier |
| **View** | Switches between heading-locked and free gimbal |
| **Land** | Recovery, on types that can land |

Manual keys: `W`/`S` pitch, `A`/`D` heading, `Space` throttle, `Shift` throttle
off. Without input the aircraft levels itself out in pitch.

The panel on the left is telemetry: phase, altitude, speed, position, target,
distance, fuel and — on a carrier — munitions remaining.

## 6. Bring it home

**Land** turns the aircraft towards its own pad, brings it down to circuit
height, flies the glide path and touches down. The pad block reappears with the
same aircraft on it, and the remote re-links to the pad by itself.

Recovery also starts on its own the moment the remaining fuel is exactly enough
to reach home. The aircraft does not fall out of the sky when the tanks run dry;
it heads for the pad. Watch for **Returning** and **On approach** in the phase
line.

Loitering munitions cannot land. Pressing **Land** on one does nothing and does
not change its phase.

## Picking it back up

`Shift` + right click the pad, or simply break the block. Break the surface it
stands on and the aircraft falls with it.

When a flight ends you return to your own position, in the game mode you were in
before.

## Range

`drone.controlRange` is 4000 blocks by default. The link is not what limits the
flight, though — fuel is, at `drone.flightTicks` (12000 ticks, ten minutes).
