# 004 — the wheel

**date:** 2026-12-08–09
**firmware:** unleashed (bare) → momentum dev d3f89dfe → unleashed extra unlshd-097 → momentum dev again → unleashed extra unlshd-097e (final)
**tool:** firmware — qFlipper / web updater
**target:** my own flipper zero

**in one line:** i flashed back and forth four times in one night, then stopped guessing and read the evidence instead.

## why
everyone online has an opinion about momentum vs unleashed.
i didn't want an opinion. i wanted to know. so i ran both.
then i ran both again. then i did the reading i should have
done first.

## what i did
1. unleashed, bare build. quick test. felt empty.
   verdict: momentum has more things.
2. back to momentum dev d3f89dfe. added animations.
   named her **finesse** — passport: mood happy, level 3.
3. got suspicious. momentum felt old, so i checked. last
   stable: december 2025. dev build's last heartbeat:
   august 2026. meanwhile unleashed dropped unlshd-097 on
   dec 6 and sits at ~23k stars to momentum's ~9.4k.
   the crowd is somewhere. it isn't on momentum.
4. unleashed again — the extra pack this time, the one with
   the extra base apps. booted it, used it. verdict: this
   has more stuff. an hour later the verdict flipped again.
   started reinstalling momentum.
5. dec 9: stopped flipping. asked for research instead —
   maintenance, stability, apps, protocols, future.
6. read it. formatted the card. installed unleashed extra
   unlshd-097e. final.

## how it actually works
unleashed is close to stock with the locks removed — stable,
fresh, strong on sub-ghz. momentum is the toybox: settings
app, asset packs, fonts, menu layouts, animations. the bare
unleashed build felt empty because it was bare. the extra
pack is the real unleashed. that one detail poisoned my
whole first test.

## the part nobody tells you
the research, since feelings weren't cutting it:

- unleashed shipped 8 stable releases between july and
  december 2026. momentum's last stable is december 31, 2025,
  and the project has barely moved in months.
- unleashed runs api 88.30, tracking official 1.5.1.
  momentum is stuck on api 87.1 — new apps built for the
  current catalog don't load on it. developers ship momentum
  as the legacy file now.
- unleashed with the extra pack: ~226 apps out of the box.
  momentum: ~183.
- sub-ghz isn't close. unleashed kept adding protocols all
  through fall 2026. momentum's set is mostly old unleashed
  work, frozen last december.
- momentum wins one thing. customization. how it feels to
  open. real, and not enough.

## what clicked
my own test gave me the wrong answer because i tested the
wrong build. and the question i kept asking — which feels
better tonight — was the wrong question. the right one:
which project is alive, and which apps still load in
six months.

## what went wrong
- the card got wiped somewhere in the switches. qFlipper
  showed 5.0 MiB used, databases missing. the animations i
  made on dec 8 went with it. back up the whole card before
  you switch firmware families. learned that the expensive way.
- four verdicts in one evening. every flash costs setup time
  and whatever is on the card. the wheel was the mistake,
  not any single firmware.

## verdict
**settled.** unleashed extra, unlshd-097e. decided on evidence
instead of vibes. that's what's on finesse now.

## next
back up the whole card so this stays the final flash.
then infrared: the universal remote hunt. my dog ate the
tv remote, so the database gets the job.
