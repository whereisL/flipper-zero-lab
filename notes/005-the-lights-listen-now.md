# 005 — the lights listen now

**date:** 2026-12-08
**firmware:** momentum dev d3f89dfe (that night — see note 004)
**tool:** infrared
**target:** the led lights in my own room

**in one line:** first protocol, first real use. my room lights change color from the flipper now.

## why
i'd spent the whole day inside firmware menus. i wanted the
flipper to do one real thing in the real world before i
put it down.

## what i did
1. opened infrared.
2. pointed it at the lights in my room.
3. changed the colors. from my desk.

## how it actually works
led remotes are infrared, same as tv remotes. timed flashes
of light you can't see. every button — power, color,
brightness — is a different pattern. the flipper records
patterns and plays them back, or sends ones it already has.
the lights can't tell the difference, because infrared never
asks who's sending. the pattern is the permission.

## the part nobody tells you
fine for lights. a terrible way to lock a door. anything that
trusts a bare ir signal trusts anyone who can copy it —
and copying it takes seconds.

## what clicked
this is the point of carrying the thing. not a lab exercise.
the room i actually live in, answering to the device in
my pocket.

## what went wrong
i didn't write down whether the signals came from learning
the original remote or from a saved file. sloppy. next time
i write it down when it happens, not after.

## verdict
**works.** room leds, controlled by the flipper.
first infrared win, on my own gear.

## next
the universal remote hunt. my dog ate the tv remote, so the
flipper's built-in tv database has to find the tv on its own.
(early sign, dec 9: powered on our shared house tv from
across the room. the hunt works. full session still to do.)
