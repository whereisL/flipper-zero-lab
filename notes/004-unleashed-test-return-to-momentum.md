# 004 — The firmware wheel: Unleashed, Momentum, Unleashed Extra, Momentum, Unleashed Extra [DRAFT — do not push yet]

**Date:** 2026-12-08–09
**Firmware:** Unleashed (bare test) → Momentum Dev d3f89dfe → Unleashed Extra unlshd-097 → Momentum Dev reinstall → Unleashed Extra unlshd-097 (final — pending confirmation)
**Tool used:** Firmware — qFlipper / Web Updater
**Target:** My own Flipper Zero

> DRAFT — written from Lucas's Flipper chat reports on Dec 8–9, 2026.
> Final flash NOT yet confirmed: he said "gonna format and re up
> on unleashed extra" at 11:48 CT Dec 9. Do not push to
> whereisL/flipper-zero-lab until Settings > About shows 097,
> and fill in the backup unknown below first. This draft
> supersedes the Dec 9 morning version that ended on Momentum —
> that ending is no longer true.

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
   same night (Dec 8 ~22:32 CT).
7. Dec 9, asked for real research instead of another flip:
   Unleashed vs Momentum on maintenance, stability, apps,
   protocols, and where each project is heading.
8. Research verdict, Dec 9: Unleashed is genuinely better.
   Momentum wins exactly one category — customization.
   Unleashed shipped 8 stable releases July–December 2026;
   Momentum's last stable is mntm-012, December 31, 2025, with
   no commits in roughly four months. Unleashed runs API 88.30,
   tracking official 1.5.1; Momentum is stuck on API 87.1, and
   current apps built for the modern catalog do not load on it.
   Unleashed-[e] carries about 226 preinstalled apps to
   Momentum's 183. Unleashed kept adding Sub-GHz protocols
   through fall 2026; Momentum's set is mostly inherited
   Unleashed work, frozen last December.
9. Dec 9 ~11:48 CT: decided on the research, not the feeling —
   format the card and reinstall Unleashed Extra unlshd-097
   as the final flash.

## What it actually does
Unleashed is close to stock with the locks removed: stable, fresh
releases, strong on Sub-GHz (no region lock, extra protocols),
and the Extra pack is the real Unleashed — the bare build felt
empty because it was bare. Momentum is the bigger toybox for
personality: the Momentum settings app, asset packs, fonts,
menu layouts, deeper customization. Same hardware. Unleashed
wins on freshness, apps, protocols, and future. Momentum wins
on how it feels to open.

## What clicked
My own test confirmed the wrong thing, because the bare build
wasn't the real comparison. The wheel kept turning because the
question was wrong — "which feels better tonight" — and the
research answered the right one: which project is alive, which
apps will still load in six months. The answer is Unleashed.

## What broke / what confused me
- The SD card got cleaned during the firmware switches (updater
  showed 5.0 MiB used, databases missing). No dated backup of the
  card was confirmed before flashing, so the Momentum animations
  from Dec 8 are presumed gone. Lesson recorded: back up the
  whole card before switching firmware families — and this final
  format is the same risk again. Back it up BEFORE formatting,
  not after.
- I flipped verdicts four times in one evening. Each flash costs
  setup time and SD contents. The wheel is the mistake, not any
  single firmware.
- Settings > About showing unlshd-097 after the final reinstall:
  confirmed Dec 9 — running unlshd-097e.
- Still unconfirmed: whether the whole SD card was copied to a
  dated folder on my laptop before this format.

## Result
Decision made Dec 9 on the research, not the feeling: Unleashed
Extra unlshd-097, final flash. Confirmed running unlshd-097e
on Dec 9.

## What's next
Back up the whole card now that it boots —
that backup is what makes this the final flash. Then stop
flashing. First real infrared session: the universal remote
hunt — no physical TV remote to learn from (dog ate it), so use
the Flipper's built-in TV code database and test whether my TV
answers. Early win already on record Dec 9: powered on the
shared house TV from across the room with Infrared. TV brand
still to confirm before the session.
