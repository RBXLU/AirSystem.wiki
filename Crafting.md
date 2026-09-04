# Crafting

Everything is a shaped recipe on a normal crafting table. Nothing needs a
special workstation, and no recipe is hidden behind an advancement.

Aircraft and gun mounts are built from four intermediate **modules**, so making
the modules first is the whole of the progression.

## Modules

### Drone frame

```
I I I        I = iron ingot
I   I
I I I        -> 1x drone frame
```

Eight iron. This is the bulk item — every aircraft takes four of them.

### Engine module

```
I C I        I = iron ingot
C R C        C = copper ingot
I C I        R = redstone

             -> 1x engine module
```

### Warhead module

```
T T T        T = TNT
T G T        G = gunpowder
T T T
             -> 1x warhead module
```

Eight TNT. This is by far the most expensive part of the mod — see the cost
table below.

### Camera module

```
  G          G = glass
G E G        E = eye of ender
  I          I = iron ingot

             -> 1x camera module
```

The eye of ender means a scout needs a trip to the Nether for blaze powder and
an ender pearl, which is the one real gate on the whole tree.

### Guidance module

```
R G R        R = redstone
G D G        G = gold ingot
R G R        D = compass

             -> 1x guidance module
```

## Aircraft

Every drone uses the same pattern. The only difference is the payload in the
middle: a **warhead module** for anything armed, a **camera module** for
anything unarmed.

```
F E F        F = drone frame
F P F        E = engine module
F G F        P = warhead module (armed) or camera module (unarmed)
             G = guidance module

             -> 1x aircraft
```

**Warhead** (loitering munitions): Shahed-131, Shahed-136, Shahed-238, Lancet-1,
Lancet-3, KUB-BLA, Liutyi, UJ-22, RAM II.

**Camera** (scouts and strike carriers): Orlan-10, Orlan-30, Eleron-3,
ZALA 421-16E, ZALA 421-08, Granat-4, Leleka-100, SHARK, PD-2, Inokhodets,
S-70.

> **Worth knowing:** a Shahed-238 and a KUB-BLA cost exactly the same, because
> the recipe does not vary by type. Crafting is not where the aircraft are
> differentiated — performance is. If you are running a server and want the
> heavy types to be rarer, this is the place to change it: `tools/build_assets.py`
> generates all twenty recipes from one pattern.

## Anti-aircraft mounts

Also one pattern for all four.

```
N G N        N = netherite scrap
I F I        G = guidance module
I I I        I = iron block
             F = drone frame

             -> 1x mount
```

Two netherite scrap puts the guns behind Nether ancient debris, which is
deliberate: a MANTIS covering 110 blocks should not be an early-game item.

## Ammunition

**35 mm** — for the Gepard and MANTIS:

```
  G          G = gunpowder
G I G        I = copper ingot
  I
             -> 8x 35 mm round
```

**30 mm** — for the Slinger and Terrahawk Paladin:

```
  G          G = gunpowder
G I G        I = copper ingot

             -> 8x 30 mm round
```

Same shape, one row shorter. Three gunpowder either way; the 35 mm takes two
copper against the 30 mm's one.

TACZ ammunition of a matching calibre works as well, if you have it.

## Control items

### Remote control

```
I   I        I = iron ingot
R G R        R = redstone
I I I        G = glass pane

             -> 1x remote control
```

### World map

```
  C          C = compass
P P P        P = paper
  C
             -> 1x world map
```

### Linking cable

```
C C C        C = copper ingot
R R R        R = redstone
C C C
             -> 4x linking cable
```

## Alarm blocks

### Alarm loudspeaker

```
I N I        I = iron ingot
I R I        N = note block
I I I        R = block of redstone

             -> 1x alarm loudspeaker
```

### Air raid button

```
I B I        I = iron ingot
I R I        B = red dye
I I I        R = redstone

             -> 1x air raid button
```

## What one aircraft actually costs

Adding the modules up:

| Aircraft | Iron | Copper | Redstone | Gold | Other |
|---|---|---|---|---|---|
| Armed (any) | 36 | 4 | 5 | 4 | 1 compass, 8 TNT, 1 gunpowder |
| Unarmed (any) | 37 | 4 | 5 | 4 | 1 compass, 3 glass, 1 eye of ender |
| Gun mount (any) | 53 | — | 4 | 4 | 1 compass, 2 netherite scrap |

Those 8 TNT are the real bill: 40 gunpowder and 32 sand per loitering munition.
A creeper farm, or a lot of patience, is the practical prerequisite for using
them at any scale.

Iron block count for a mount is five, which is 45 iron, plus the 8 in its frame.
