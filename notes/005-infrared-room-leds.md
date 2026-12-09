# 005 — Infrared: my room's LED lights

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (reinstalling that night — see Note 004)
**Tool used:** Infrared
**Target:** My own room LED lights and their remote

## What I was trying to do
Done fidgeting with firmware for the day. Figure out whether the
Flipper could talk to the LED lights in my own room.

## What I did
1. Opened Infrared on the Flipper.
2. Used the Flipper on the LED lights in my room.
3. Changed the LED colors from the Flipper.

## What it actually does
LED remotes are infrared, same as a TV remote. The remote sends
timed flashes of invisible light; each button — power, color,
brightness — is a different flash pattern. The Flipper records
patterns like that and plays them back, or sends patterns it
already has saved. The light strip cannot tell the difference,
because infrared has no identity check. The pattern is the
permission.

## What clicked
First protocol, first real use. Not a lab exercise — the lights
in the room I actually sit in now answer to the device I carry.
This is what the Flipper is for.

## What broke / what confused me
I did not record whether the working signals came from learning
the original LED remote or from a saved remote file. Next session
I write that down when it happens, not after.

## Result
Works. The Flipper changes my room LED colors. First infrared
win, on my own gear, in daily life — the EDC plan doing what
it was supposed to do.

## What's next
The full infrared session, done properly: learn my TV remote
button by button and save it as a named remote.
