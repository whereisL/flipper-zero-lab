# Flipper Zero Lab Notes — Template

Copy this file for every session. Name it like this:
`notes/001-infrared-first-remote.md`
`notes/002-nfc-reading-my-own-card.md`
`notes/003-subghz-listening-at-home.md`

Rule: notes go public, captures never do. No NFC dumps, no card UIDs,
no RFID saves, no Sub-GHz capture files, no addresses or serial numbers.

---

## The blank template

```markdown
# 001 — [What you did, in plain words]

**Date:** YYYY-MM-DD
**Firmware:** Official 1.x / Momentum mntm-xxx
**Tool used:** Infrared / NFC / RFID / Sub-GHz / BadUSB / GPIO / Apps
**Target:** My own [device] — [brand/model if safe to share]

## What I was trying to do
One or two sentences. The goal, not the story.

## What I did
1. Step one, in the order you did it.
2. Step two.
3. Step three.

## What it actually does
Explain the protocol in your own words. How does it talk?
What is sent, what answers, what makes it secure or weak?

## What clicked
The one idea that landed. This is the line future-you is looking for.

## What broke / what confused me
The mistake, the dead end, the setting that was wrong. Honest, specific.

## Result
Did it work? What can the Flipper do now that it could not do before?

## What's next
One step. Only one.
```

---

## Filled example — this is what a good one looks like

```markdown
# 001 — Learning my TV remote with Infrared

**Date:** 2026-12-08
**Firmware:** Official
**Tool used:** Infrared
**Target:** My own TV and its remote

## What I was trying to do
Save my TV remote into the Flipper so the Flipper can replace it
as my daily remote.

## What I did
1. Opened Infrared > Learn New Remote.
2. Pointed my remote at the Flipper's IR window, about 10 cm away.
3. Pressed Power, Volume Up, Volume Down, Mute, and Input, one at a time,
   holding each button still while the Flipper read it.
4. Saved the remote as `TV_LivingRoom`.
5. Pointed the Flipper at the TV and tested every saved button.

## What it actually does
A remote does not send words. It sends timed flashes of infrared light,
invisible to the eye. Each button is a different pattern of flashes.
The Flipper records the pattern and plays it back exactly.
The TV cannot tell the difference between the remote and the Flipper,
because there is no identity check — the pattern *is* the permission.

## What clicked
Infrared has no security at all. If a device trusts an IR signal,
anyone who can record the signal can replay it. That is why IR is
fine for a TV and would be a terrible way to lock a door.

## What broke / what confused me
First attempt failed on Volume Down. I was moving the remote while
pressing it, so the Flipper got a broken pattern. Holding both
devices still fixed it. Distance matters less than movement.

## Result
Works. All five buttons control the TV from the Flipper.
The physical remote now lives in a drawer as a backup.

## What's next
Test the universal TV remote database and compare it with a learned
remote — exact copy vs. guessing from a list.
```

---

## Why this shape works

- A stranger can tell in 30 seconds what you did and what you learned.
- The "what it actually does" section proves understanding, not just clicking.
- The mistake stays in. Real lab notes have mistakes. Clean ones look copied.
- Every note ends with one next step, so the repo reads as a path, not a pile.
