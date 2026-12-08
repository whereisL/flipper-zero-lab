# 003 — First Bad KB run: demo_windows

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (build 18.08.2026)
**Tool used:** Bad KB (BadUSB over USB)
**Target:** My own laptop (Windows)

## What I was trying to do
First contact with Bad KB. Run the bundled Windows demo script on my
own laptop and watch what the Flipper can do as a keyboard.

## What I did
1. Connected the Flipper to my laptop.
2. Ran the preloaded `demo_windows` script from Bad KB.
3. Watched it type and execute on the laptop like a keyboard I wasn't
   touching.

## What it actually does
Bad KB makes the Flipper present itself to the computer as a USB
keyboard (HID). The script is a plain text file of keystrokes —
DuckyScript. The computer cannot tell the difference between the
Flipper typing and me typing. That trust is the entire mechanism.

## What clicked
The script is just text. Nothing inside it is hidden. Reading it
before running it tells you exactly what the machine is about to do,
line by line. Running one unread is handing your keyboard to a
stranger, even a bundled one.

## What broke / what confused me
For about 30 minutes after the run, the laptop lagged and the WiFi
ran very slow. I restarted the laptop and everything went back to
normal. I did not check Task Manager before restarting, so the actual
cause is unproven — the demo script itself is a typing demo, and the
slowdown was most likely a process on the laptop, not the script.
The mistake was restarting before looking: the evidence rebooted
with it.

## Result
First Bad KB run completed on my own machine. Lesson kept:
read the script first, and when the machine acts strange, look at
what's running before you restart.

## What's next
Write my own harmless script — open Notepad, type one line — and
read every line before it runs. Then infrared: my own TV remote.
