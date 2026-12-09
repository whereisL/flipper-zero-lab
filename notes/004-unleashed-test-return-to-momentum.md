# 004 — The firmware wheel: Unleashed, Momentum, Unleashed Extra, Momentum again

**Date:** 2026-12-08
**Firmware:** Unleashed (bare test) → Momentum Dev d3f89dfe → Unleashed Extra unlshd-097 → Momentum Dev reinstall
**Tool used:** Firmware — qFlipper / Web Updater
**Target:** My own Flipper Zero

## What I was trying to do
Decide the firmware question with my own hands instead of taking
someone else's word for it: Momentum or Unleashed, which one is
actually better for how I use this device.

## What I did
1. Flashed Unleashed bare for a quick test.
2. Tried it. Concluded Momentum has more things.
3. Flashed back to Momentum Dev d3f89dfe and added new animations.
   Passport showed Finesse, Mood happy, Level 3.
4. Changed my mind on the evidence: Momentum's last stable is
   Dec 31, 2025 and its dev build's last heartbeat is Aug 18, 2026.
   Unleashed is where the people are (about 23k stars vs 9.4k) and
   unlshd-097 dropped Dec 6, 2026.
5. Downloaded Unleashed again — this time the Extra pack, with the
   extra firmware base apps — and flashed unlshd-097 Extra over
   Momentum Dev. qFlipper showed the SD card at 5.0 MiB used with
   databases missing: the card had been cleaned in the switches.
6. Booted Unleashed Extra and used it. First verdict: it has more
   stuff than the bare build did. Second verdict, an hour later:
   Momentum is better. Started reinstalling Momentum Dev the
   same night.

## What it actually does
Unleashed is close to stock with the locks removed: stable, fresh
releases, strong on Sub-GHz (no region lock, extra protocols).
Momentum is the bigger toybox: larger app set, the Momentum
settings app, asset packs, animations, deeper customization.
Same hardware. Different amount of life inside it. The bare
Unleashed test felt empty because it was bare — the Extra pack
is the real Unleashed.

## What clicked
Firmware choice is not specs on a page. It is what is on the device
when you pick it up bored. And "which is better" kept changing
because the question was wrong — the real question is what I
actually open every day, and that answer is Momentum's app set
and customization.

## What broke / what confused me
- The SD card got cleaned during the firmware switches (updater
  showed 5.0 MiB used, databases missing). No dated backup of the
  card was confirmed before flashing, so the Momentum animations
  from earlier that day are presumed gone. Lesson recorded:
  back up the whole card before switching firmware families.
- I flipped verdicts four times in one evening. Each flash costs
  setup time and SD contents. The wheel is the mistake, not any
  single firmware.

## Result
Unleashed Extra booted and worked — it is a complete firmware,
not the empty shell the bare build felt like. Final call of the
night: back to Momentum Dev d3f89dfe, reinstall started
Dec 8 ~22:32 CT. That is the firmware I keep choosing when the
device is actually in my hand.

## What's next
Stop flashing. First real infrared session: my own TV remote,
learned button by button.
