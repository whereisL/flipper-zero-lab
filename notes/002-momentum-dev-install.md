# 002 — Momentum Dev install

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (build 18.08.2026)
**Tool used:** Firmware — Web Updater
**Target:** My own Flipper Zero

## What I was trying to do
Stock firmware ran fine. It also felt locked down within the first
hour — small app catalog, fixed interface, nothing to open up.
I wanted the version of this device that has more inside it.

## What I did
1. Connected the Flipper to my computer with a data USB-C cable.
2. Closed qFlipper, opened the Momentum Web Updater in Chrome.
3. Picked the Dev channel and the d3f89dfe build.
4. Installed it and let the Flipper reboot on its own.
5. Verified it in Settings > About: d3f89dfe.

## What it actually does
Momentum is a custom firmware built on the official one. It adds a
settings app for deep configuration, asset packs, full interface
customization, a much larger app set, and a wider Sub-GHz protocol
library. A dev build is the current code between tagged releases —
newer than the last stable, less tested than it.

## What clicked
A release number and a commit hash are not the same thing.
Stable Momentum (mntm-012) is from December 2025. This dev build is
from August 2026. Newer code, more risk. That was the actual trade,
and I took it on purpose — toys and access over conservative.

## What broke / what confused me
Nothing broke. Install went clean, first try.

## Result
Flipper is running Momentum Dev d3f89dfe. The locked room is open.

## What's next
Set the device name and PIN inside Momentum settings.
Then infrared — my own TV remote, first real session.
