# 001 — Setup and first power-on

**Date:** 2026-12-08
**Firmware:** Official 1.5.1
**Tool used:** Setup
**Target:** My own Flipper Zero

## What I was trying to do
Get the device running the right way, in the right order, on day one.

## What I did
1. Inserted the 32 GB microSD card before anything else — bottom slot,
   pins up, pushed until it clicked.
2. Powered the Flipper on.
3. Updated the firmware to official 1.5.1.
4. Checked Settings > About and confirmed the version: 1.5.1.

## What it actually does
The firmware update does not just change the system. It copies the
databases the device works from — infrared libraries, NFC data,
Sub-GHz data — onto the microSD card. No card, no databases.
That is why the card goes in before the update, not after.

## What clicked
Order matters more than speed. Card first, power second, update third.
Do it backwards and you redo it.

## What broke / what confused me
Nothing broke. The only fight was the delivery — the device sat at my
local post office overnight and landed a day late.

## Result
Flipper is live on official 1.5.1, card recognised, databases in place.
Stock firmware first, on purpose. Custom firmware comes later,
after the stock device makes sense.

## What's next
Infrared. Learn my own TV remote and save it.
