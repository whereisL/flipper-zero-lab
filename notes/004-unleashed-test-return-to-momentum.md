# 004 — The firmware wheel: settled on Unleashed Extra

**Date:** 2026-12-08–09
**Firmware:** Unleashed (bare) → Momentum Dev d3f89dfe → Unleashed Extra unlshd-097 → Momentum Dev again → Unleashed Extra unlshd-097e (final)
**Tool used:** Firmware — qFlipper / Web Updater
**Target:** My own Flipper Zero

**TL;DR:** I flashed back and forth four times in one night like an idiot, then stopped guessing, did the research, and landed on Unleashed Extra for real reasons.

## Why this one
Everyone online has an opinion about Momentum vs Unleashed.
I didn't want an opinion. I wanted to know which one is actually
better, so I ran both. Then I ran both again. Then I did the
reading I should have done first.

## What I did
1. Flashed Unleashed, bare build, for a quick test. Felt empty.
   Verdict: Momentum has more things.
2. Flashed back to Momentum Dev d3f89dfe, added animations.
   Named the Flipper **Finesse** — passport: Mood happy, Level 3.
3. Got suspicious. Momentum felt outdated, so I checked: last
   stable December 2025, dev build's last heartbeat August 2026.
   Meanwhile Unleashed dropped unlshd-097 on Dec 6 and has about
   23k stars to Momentum's 9.4k. The crowd is somewhere, and it
   isn't on Momentum.
4. Flashed Unleashed again — this time the Extra pack, the one
   with the extra base apps. Booted it, used it. Verdict: this
   has more stuff. An hour later, verdict flipped again:
   Momentum is better. Started reinstalling Momentum.
5. Dec 9, I stopped flipping and asked for real research
   instead. Maintenance, stability, apps, protocols, future.
6. Read the verdict, formatted the card, and installed
   Unleashed Extra unlshd-097e as the final flash.

## What it actually does
Unleashed is close to stock with the locks removed — stable,
fresh releases, strong on Sub-GHz. Momentum is the toybox:
settings app, asset packs, fonts, menu layouts, animations.
The bare Unleashed build felt empty because it was bare.
The Extra pack is the real Unleashed. That one detail poisoned
my whole first test.

## The research, because feelings weren't cutting it
- Unleashed shipped 8 stable releases between July and
  December 2026. Momentum's last stable is December 31, 2025,
  and the project has barely moved in months.
- Unleashed runs API 88.30, tracking official firmware 1.5.1.
  Momentum is stuck on API 87.1 — and new apps built for the
  current catalog simply don't load on it. Developers ship
  Momentum as the legacy file now.
- Unleashed with the Extra pack carries roughly 226 apps out
  of the box. Momentum carries about 183.
- Sub-GHz isn't close. Unleashed kept adding protocols all
  through fall 2026. Momentum's set is mostly old Unleashed
  work, frozen last December.
- Momentum wins exactly one thing: customization. How the
  device feels to open. That's real, and it's not enough.

## What clicked
My own test gave me the wrong answer because I tested the wrong
build. And the question I kept asking — "which feels better
tonight" — was the wrong question. The right one is: which
project is alive, and which apps still load in six months.

## What broke / what confused me
- The SD card got wiped somewhere in the switches — qFlipper
  showed 5.0 MiB used and the databases missing. The animations
  I made on Dec 8 went with it. Back up the whole card before
  you switch firmware families. Learned that the expensive way.
- Four verdicts in one evening. Every flash costs setup time
  and whatever is on the card. The wheel was the mistake, not
  any single firmware.

## Result
**Verdict:** Settled. Unleashed Extra, unlshd-097e, decided on
evidence instead of vibes. That's what's on Finesse now.

## What's next
Back up the whole card so this stays the final flash. Then
infrared: the universal remote hunt. My dog ate the actual TV
remote, so the Flipper's built-in TV database gets the job.
