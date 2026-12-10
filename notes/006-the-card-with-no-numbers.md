# 006 — the card with no numbers

**date:** 2026-12-09
**firmware:** unleashed unlshd-097e
**tool:** nfc
**target:** my own european debit card

**in one line:** my card has no numbers printed on it. the only way to see them is the bank app. the flipper read them anyway.

## why
people say a flipper scan steals your card. i wanted to test
it on the hardest target i own — a card that shows nothing.

## what i did
1. nfc. read.
2. held my card to the back of the flipper.
3. read what came back, checked it against the bank app.

## how it actually works
it gave me all correct information. number, effective date,
expiry, country: ESP. the plastic hides the number from eyes.
the chip still carries it — it has to, that's how it pays.
no numbers on the card doesn't mean no numbers in the card.

## the part nobody tells you
no pin number. no cvv. and those are the two that matter.
no pin, no atm. no cvv, online checkout dies. and the chip
can't be copied — every payment signs a code that only works
once. readable is not clonable. that's the whole myth, dead.

## words i had to learn
- **emv** — the chip standard in basically every bank card.
  it's a tiny computer, not a stripe.
- **cvv** — the 3 digits on the back. not stored on the chip.
  that's not an accident.

## what clicked
the number was never the secret. the pin and the cvv are.

## what went wrong
nothing. it read first try.

## verdict
**safe.** no pin number and cvv, which makes the card safe.

## next
the universal remote hunt. the dog ate the tv remote.
finesse finds the tv on its own.
