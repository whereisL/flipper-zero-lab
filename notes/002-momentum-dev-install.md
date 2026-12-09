# 002 — Momentum Dev: opening the locked room

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (build 18.08.2026)
**Tool used:** Firmware — Web Updater
**Target:** My own Flipper Zero

**TL;DR:** Stock firmware bored me inside of an hour, so I flashed Momentum's dev build the same day I unboxed the thing.

## Why this one
Stock ran fine. It also felt like a locked room — small app
catalog, fixed interface, nothing to open up. I didn't buy this
device to leave it locked.

## What I did
1. Plugged the Flipper into my laptop with a data USB-C cable.
2. Closed qFlipper, opened the Momentum Web Updater in Chrome.
3. Picked the Dev channel, build d3f89dfe.
4. Installed it and let the Flipper reboot itself.
5. Checked Settings > About: d3f89dfe. On it.

## What it actually does
Momentum is custom firmware built on top of the official one.
It adds a real settings app, asset packs, full interface
customization, a much bigger app set, and a wider Sub-GHz
protocol library. A dev build is the living code between tagged
releases — newer than the last stable, less tested than it.

## What clicked
A version number and a commit hash are not the same thing.
Momentum's last stable is from December 2025. This dev build is
from August 2026. Newer code, more risk. That was the actual
trade on the table, and I took it on purpose.

## What broke / what confused me
Nothing. Clean install, first try.

## Result
**Verdict:** Works. Running Momentum Dev d3f89dfe. The locked
room is open.

## What's next
Name the device, set a PIN, then start on infrared.
