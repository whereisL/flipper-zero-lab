# 005 — Infrared: the lights in my room answer to me now

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (that night — see Note 004)
**Tool used:** Infrared
**Target:** The LED lights in my own room

**TL;DR:** First protocol, first real use. My room lights change color from the Flipper now.

## Why this one
I'd spent the whole day inside firmware menus. I wanted the
Flipper to do one real thing in the real world before I put
it down.

## What I did
1. Opened Infrared.
2. Pointed the Flipper at the LED lights in my room.
3. Changed the colors. From the Flipper. Sitting at my desk.

## What it actually does
LED remotes are infrared, same as TV remotes. The remote sends
timed flashes of light you can't see, and every button — power,
color, brightness — is a different pattern of flashes. The
Flipper records patterns like that and plays them back, or
sends ones it already has. The lights can't tell the difference
between the remote and the Flipper, because infrared never asks
who's sending. The pattern is the permission.

## The security angle
That's fine for lights. It would be a terrible way to lock a
door. Anything that trusts a bare IR signal trusts anyone who
can copy the signal — and copying it takes seconds.

## What clicked
This is the whole point of carrying the thing. Not a lab
exercise. The room I actually live in, responding to the device
in my pocket.

## What broke / what confused me
I didn't write down whether the working signals came from
learning the original LED remote or from a saved file. Sloppy.
Next time I write it down when it happens, not after.

## Result
**Verdict:** Works. Room LEDs, controlled by the Flipper.
First infrared win, on my own gear.

## What's next
The universal remote hunt: my dog ate the TV remote, so the
Flipper's built-in TV code database has to find my TV on its
own. (Early sign Dec 9: I powered on our shared house TV from
across the room. The hunt works. Full session still to do.)
