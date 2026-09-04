# Air raid alarm

Three items make up the system.

## Alarm loudspeaker

Wails, audible over 160 blocks (`alarm.sirenRadius`). Right click it to raise
the alert by hand, right click again to stop it.

The sound is synthesised as a real electromechanical siren rather than as a
tone: the rotor chops the air through the stator ports (two ports at a ratio of
1.2, which is where the characteristic chord comes from), the pulse train is
shaped by a horn resonant at 1150 and 2300 Hz, and spin-up, coast-down,
rotational amplitude modulation and urban reverberation are added on top.

## Air raid button

One press raises the alert on every bound loudspeaker; the next press sounds the
all-clear.

The button reads the sirens' actual state rather than toggling blindly. That
matters because an alert stops by itself after `alarm.alertDuration` seconds — a
blind toggle would then send all-clear to sirens that had already gone quiet,
and you would have to press twice to raise a new alert.

## Linking cable

Click a loudspeaker, then click a button, to bind them.

A button with nothing bound to it drives every siren within 64 blocks. That is
the quick way to wire a small base; bindings are for when you want one button
per district.

## On screen

Players inside the audible radius get a banner: **AIR RAID ALERT** in red, or
**ALL CLEAR** in green, with a light vignette at the edges of the screen.

## Duration

`alarm.alertDuration` is in seconds and defaults to 90. Set it to **0** and an
alert sounds until somebody gives the all-clear or presses the button again —
useful for a server where the alarm is meant to be answered by a person, less
useful when nobody is around to switch it off.

All-clear is always finite: it runs for 20 seconds and stops itself.
