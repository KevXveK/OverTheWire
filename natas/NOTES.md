# Notes

## natas0 → 1

View source, find a comment, done. The baseline reflex for any web target from here on.

## natas1 → 2

Right-click disabled, but that's a JS trick blocking a menu, not the actual page content. `view-source:` in the address bar sidesteps it completely. Good reminder that a client-side restriction usually just means "someone made the normal way slightly less convenient," not "this is actually protected."

## natas2 → 3

Followed a referenced image to an open directory listing. The lesson that stuck: one exposed file path is a reason to check the rest of that directory, not just the file itself.

## natas3 → 4

`robots.txt` pointed straight at the interesting path. Used `wget --mirror` to pull the whole site down instead of poking at pages one at a time — feels like the right default for exploring an unfamiliar site rather than clicking around live.

## natas4 → 5

Access "control" that was really just a `Referer` header check. Spoofed it with `curl -e` in one line. Reinforced something obvious in hindsight: anything the client sends (headers included) is not proof of anything, it's just a claim.

## Running status

- [x] natas0 → 1
- [x] natas1 → 2
- [x] natas2 → 3
- [x] natas3 → 4
- [x] natas4 → 5
- [ ] natas5 → 6 — up next
