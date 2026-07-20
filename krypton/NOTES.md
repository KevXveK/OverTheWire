# Notes

## Level 0 → 1

Straight base64. Recognized it immediately from the padding `=` and the character set — didn't even need to think about it, just decode.

## Level 1 → 2

ROT13, same `tr` command as the Bandit ROT13 level. Nice confirmation that a handful of core techniques carry over between wargames instead of every challenge needing something brand new.

## Level 2 → 3

First level that wasn't a pure decode — had to actually set up an environment (temp dir, symlink the keyfile, fix permissions) before the provided `/encrypt` tool would run at all. Then it was a shift-3 Caesar cipher on the output, same rotation logic as ROT13 just with a different offset.

Takeaway: not every challenge is "here's ciphertext, decode it" — sometimes the challenge is getting the tooling to run in the first place.

## Level 3 → 4

In progress. This is the first one where I can't just apply a known shift — need actual frequency analysis against the ciphertext. Slower going, which is expected once you're past the "recognize the pattern" levels.

## Running status

- [x] Level 0 → 1
- [x] Level 1 → 2
- [x] Level 2 → 3
- [ ] Level 3 → 4 — in progress
