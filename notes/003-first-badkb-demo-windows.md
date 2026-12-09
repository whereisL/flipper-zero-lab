# 003 — First Bad KB run: demo_windows

**Date:** 2026-12-08
**Firmware:** Momentum Dev d3f89dfe (build 18.08.2026)
**Tool used:** Bad KB (BadUSB over USB)
**Target:** My own laptop (Windows)

**TL;DR:** Ran the bundled Bad KB demo on my own laptop and watched the Flipper type like a ghost. Then my laptop acted weird for half an hour and I handled it wrong.

## Why this one
Bad KB is the feature everybody talks about. I wanted to see it
with my own eyes, on my own machine, before I formed an opinion.

## What I did
1. Plugged the Flipper into my laptop.
2. Ran the preloaded `demo_windows` script from Bad KB.
3. Watched it type and execute like a keyboard I wasn't touching.

## What it actually does
Bad KB makes the Flipper show up to the computer as a USB
keyboard — an HID device. The script is a plain text file of
keystrokes, DuckyScript. The computer can't tell the difference
between the Flipper typing and me typing. That blind trust is
the whole trick. Nothing about it is magic.

## The security angle
Every computer on earth trusts a keyboard instantly, no questions
asked. That's not a Flipper problem, that's a design decision
older than I am. Whoever plugs in, types. Remember that the next
time a random USB stick looks harmless.

## What clicked
The script is just text. There's nothing hidden inside it.
Read it first and you know exactly what the machine is about to
do, line by line. Run one unread and you've handed your keyboard
to a stranger — even a bundled, "safe" one.

## What broke / what confused me
About 30 minutes of lag and painfully slow WiFi after the run.
And here's the part I'm keeping in the note because it's the
actual lesson: I restarted the laptop instead of checking Task
Manager first. Everything went back to normal, and I learned
nothing, because the evidence rebooted with the machine. The
demo is a typing demo — the slowdown was most likely some process
on the laptop, not the script. I'll never know. That's the point.

## Result
**Verdict:** Works, with a lesson attached. First Bad KB run done
on my own machine. Read the script first. When a machine acts
strange, look before you reboot.

## What's next
Write my own script — five lines, opens Notepad, types one
sentence. Every line read before it ever runs.
