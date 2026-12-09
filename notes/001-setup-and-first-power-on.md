# 001 — Day one: setup and first power-on

**Date:** 2026-12-08
**Firmware:** Official 1.5.1
**Tool used:** Setup
**Target:** My own Flipper Zero

**TL;DR:** Waited five years for this thing. It finally showed up, I set it up in the right order, and it worked.

## Why this one
I've wanted a Flipper Zero for five years. It was supposed to land
Dec 7, sat at the post office overnight instead, and got to me
Dec 8. Day one is not the day you get cute. Day one you set it up
right.

## What I did
1. Put the 32 GB microSD card in first — bottom slot, pins up,
   pushed until it clicked.
2. Powered it on.
3. Updated to official firmware 1.5.1.
4. Checked Settings > About. 1.5.1, confirmed with my own eyes.

## What it actually does
The update isn't just the system. It also loads the databases the
Flipper works from — infrared libraries, NFC data, Sub-GHz data —
onto the microSD card. No card, no databases. That's why the card
goes in before the update and not after.

## What clicked
Order matters more than speed. Card first, power second, update
third. Do it backwards and you do it twice.

## What broke / what confused me
Nothing broke. The only fight was the delivery truck's schedule,
not the device.

## Result
**Verdict:** Works. Live on official 1.5.1, card recognised,
databases in place. Stock firmware first, on purpose — I want to
know what the stock device is before I start changing what it is.

## What's next
Infrared. First protocol on the list.
