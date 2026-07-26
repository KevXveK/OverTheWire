# Notes

Annotations as I go — less "here's the solution," more "here's what this taught me."

## Level 0 → 1

Just SSH in and look around. Obvious in hindsight, but it's the whole job in miniature: land on a box, don't touch anything you don't understand yet, `ls` before you do anything else.

## Level 1 → 2

Password lived in a file literally named `-`. My first instinct was `cat -`, which just hangs waiting on stdin — the shell reads `-` as a flag/stdin marker, not a filename. Fixed with `cat ./-`.

Small thing, but it's a good reminder: don't trust that a name means what it looks like it means. Same instinct applies later when files, processes, or domains are named to look like something they're not.

## Level 2 → 3

File named `spaces in this filename`. Unquoted, the shell splits it into separate arguments and `cat` goes looking for files that don't exist. Quoting (`"..."`) or escaping (`\ `) keeps it as one argument.

Nothing clever here, just a habit: when a command "can't find" something, check whether the shell parsed the name the way you did before assuming the file is missing.

## Level 3 → 4

Password was in a dotfile inside `inhere` — invisible to plain `ls`. `ls -a` showed it immediately.

Worth remembering operationally: hidden files aren't hidden for security, they're hidden by convention. Anyone who knows to add `-a` sees everything. Good early lesson that "hidden" and "protected" are not the same thing — a distinction that matters a lot more once you're looking at real targets instead of a training box.

## Level 4 → 5

A pile of decoy files, all named to look the same, all but one binary junk. `file ./*` cut through it instantly — checking the actual type beats guessing from the filename every time.

## Level 5 → 6

First time chaining `find` filters (`-size`, `! -executable`, `-type f`) instead of just one. Realized quickly that stacking filters is the difference between a one-liner and manually paging through a directory tree.

## Level 6 → 7

Same idea as level 5, but from `/` instead of home, plus `-user`/`-group`. Forgot `2>/dev/null` the first time and got buried in "permission denied" spam — that's now a reflex, not an afterthought.

## Level 7 → 8

Just `grep` for a marker word in a huge file. Simple, but a good reminder that most of the time you don't need to read a file, you need to search it.

## Level 8 → 9

`sort | uniq -u` to find the one non-repeating line. Small thing but it's a pattern I'll reuse constantly — `uniq` only works on adjacent lines, so sorting first isn't optional.

## Level 9 → 10

`strings` pulled the readable text out of a binary file I otherwise couldn't make sense of. Good one to keep close — half of "reading" a binary is just filtering out the noise.

## Level 10 → 11

Straightforward base64 decode. Worth remembering base64 is an *encoding*, not encryption — anyone can reverse it with one flag.

## Level 11 → 12

ROT13, same idea. Being able to do it two ways (`tr` and `sed`) mattered more than I expected — not every environment has every tool available.

## Level 12 → 13

The one that actually took effort. A hexdump wrapped in multiple layers of compression, and I had to check the file signature every single time rather than assume what came next. The habit I'm taking from this: never guess a file type, always verify, and expect to loop the same check when a puzzle is layered.

## Running status

- [x] Level 0 → 1
- [x] Level 1 → 2
- [x] Level 2 → 3
- [x] Level 3 → 4
- [x] Level 4 → 5
- [x] Level 5 → 6
- [x] Level 6 → 7
- [x] Level 7 → 8
- [x] Level 8 → 9
- [x] Level 9 → 10
- [x] Level 10 → 11
- [x] Level 11 → 12
- [x] Level 12 → 13
- [ ] Level 13 → 14 — up next


      ___         ___           ___           ___           ___           ___           ___          _____
     /  /\       /  /\         /  /\         /  /\         /__/\         /  /\         /  /\        /  /::\
    /  /::\     /  /::\       /  /:/_       /  /:/_       _\_ \:\       /  /::\       /  /::\      /  /:/\:\
   /  /:/\:\   /  /:/\:\     /  /:/ /\     /  /:/ /\     /__/\ \:\     /  /:/\:\     /  /:/\:\    /  /:/  \:\
  /  /:/~/:/  /  /:/~/::\   /  /:/ /::\   /  /:/ /::\   _\_ \:\ \:\   /  /:/  \:\   /  /:/~/:/   /__/:/ \__\:|
 /__/:/ /:/  /__/:/ /:/\:\ /__/:/ /:/\:\ /__/:/ /:/\:\ /__/\ \:\ \:\ /__/:/ \__\:\ /__/:/ /:/___ \  \:\ /  /:/
 \  \:\/:/   \  \:\/:/__\/ \  \:\/:/~/:/ \  \:\/:/~/:/ \  \:\ \:\/:/ \  \:\ /  /:/ \  \:\/:::::/  \  \:\  /:/
  \  \::/     \  \::/       \  \::/ /:/   \  \::/ /:/   \  \:\ \::/   \  \:\  /:/   \  \::/~~~~    \  \:\/:/
   \  \:\      \  \:\        \__\/ /:/     \__\/ /:/     \  \:\/:/     \  \:\/:/     \  \:\         \  \::/
    \  \:\      \  \:\         /__/:/        /__/:/       \  \::/       \  \::/       \  \:\         \__\/
     \__\/       \__\/         \__\/         \__\/         \__\/         \__\/         \__\/



## Flags encoded with Base64(Don't take the easy way out. Figure them out yourself trust me, it'wll be worth your time. :) ) 

Nnkya3dud0s2Z3Jndnd2cHZMYWEyVDFjcEZFS09oTlIK
UEs4ZllMWmcyaG5IU3o4M3BsQkwxaUVQS2REM1FUb0IK
N1paMkxGcnlrUDJ6RXl2Qmw0bTNjbGNMN3RHWUpQTUUK
eHpUWHExckRKUVZWQXpkdjVjSHExVFF5dFRXdWZBTXEK
NkM3aDlHRDhNNmFpNW5yN3dvMVJvbnJ6RmpqOXlJckcK
cFhhMjZ4aE1XYUMyU3ZEb3RBNHI5RWdaa3VsT2VTQlcK
Qm1ubnZmODJLelFsZnhnQUkyZDF6WWJyMXU5cHIzRTMK
VlIxbGpNYXljaUZ4Ym5Vb2t1UW1KRnc2UUM5Vkt0dWIK
RWptT1N2dUF1N3NHQUhxSFZjQkRQaXJSZTlUMDNreGwK
QjBzMmtobWJUOXUwZ2VLdU9vVkdXM0paS2huZEUzQkcK
cFlmT1k2SHdVc0RqNXJMOVV2eWhVN01DbXY4dk41Um8K
R1JPb3pXUE84UXlOMG1HcmpVa0lEMFdDWWtaaVF4ck4K

