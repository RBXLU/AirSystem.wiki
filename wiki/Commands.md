# Commands

All of these need permission level 2 (operator).

```
/airsystem flights
```

Lists everything airborne in the current dimension: type, position and phase.

```
/airsystem abort
```

Recalls every flight at once. Aircraft are removed, not crashed, and the chunks
they were holding loaded are released.

```
/airsystem launch <type> <x> <y> <z>
```

Puts an aircraft in the air aimed at a target, without a pad or a remote. Meant
for testing — it is the fastest way to see a type fly without building anything.

`<type>` is the lower-case id: `shahed_136`, `orlan_10`, `lancet_3` and so on.
The full list is the id column of `DroneKind`; the [[Drones]] table gives them
in the same order.
