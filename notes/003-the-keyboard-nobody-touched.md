# 003 — the keyboard nobody touched

**date:** 2026-12-08
**firmware:** momentum dev d3f89dfe (build 18.08.2026)
**tool:** bad kb (badusb over usb)
**target:** my own laptop (windows)

**in one line:** ran the bundled bad kb demo on my own laptop and watched it type by itself. then the laptop acted strange for half an hour, and i handled it wrong.

## why
bad kb is the feature everybody whispers about. i wanted to see
it with my own eyes, on my own machine, before i had an opinion.

## what i did
1. flipper into the laptop.
2. bad kb. the preloaded script: `demo_windows`.
3. sat back and watched it type.

## how it actually works
the flipper introduces itself to the computer as a keyboard.
the script is a plain text file of keystrokes — duckyscript.
the computer cannot tell the difference between the flipper
typing and me typing. that blind trust is the entire trick.
there is no magic in it. that's what makes it dangerous.

## the part nobody tells you
every computer on earth trusts a keyboard instantly. no
questions, no password, no warning. that's not a flipper
problem. it's a decision older than i am: whoever plugs in,
types. remember it the next time a random usb stick looks
harmless.

## what clicked
the script is just text. nothing hides inside it. read it first
and you know exactly what the machine is about to do, line by
line. run one unread and you've handed your keyboard to a
stranger — even a bundled one. even a "safe" one.

## what went wrong
thirty minutes of lag. wifi crawling. and here's the part i'm
keeping in, because it's the real lesson: i restarted the
laptop instead of opening task manager first. everything went
back to normal and i learned nothing, because the evidence
rebooted with the machine. the demo is a typing demo — the
slowdown was probably some process on the laptop, not the
script. i'll never know. that's the point.

## verdict
**works, with a lesson attached.** read the script first.
when a machine acts strange, look before you reboot.

## next
write my own. five lines, opens notepad, types one sentence.
every line read before it runs.
