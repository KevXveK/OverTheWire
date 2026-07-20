```
      ___           ___                       ___           ___     
     /__/\         /  /\          ___        /  /\         /  /\    
     \  \:\       /  /::\        /  /\      /  /::\       /  /:/_   
      \  \:\     /  /:/\:\      /  /:/     /  /:/\:\     /  /:/ /\  
  _____\__\:\   /  /:/~/::\    /  /:/     /  /:/~/::\   /  /:/ /::\ 
 /__/::::::::\ /__/:/ /:/\:\  /  /::\    /__/:/ /:/\:\ /__/:/ /:/\:\
 \  \:\~~\~~\/ \  \:\/:/__\/ /__/:/\:\   \  \:\/:/__\/ \  \:\/:/~/:/
  \  \:\  ~~~   \  \::/      \__\/  \:\   \  \::/       \  \::/ /:/ 
   \  \:\        \  \:\           \  \:\   \  \:\        \__\/ /:/  
    \  \:\        \  \:\           \__\/    \  \:\         /__/:/   
     \__\/         \__\/                     \__\/         \__\/    
```

# Natas — Levels 0–5

Personal notes from [OverTheWire's Natas wargame](https://overthewire.org/wargames/natas/) — basic web app pentesting. Each level is a small web app with one specific flaw to find: something leaked in the page source, an exposed directory, a header the server trusts too much.

## Skills demonstrated

- Reading page source and comments as a first, default step on any web target
- Recognizing that client-side restrictions (disabled right-click, etc.) don't actually block anything
- Finding exposed files/directories from small clues (an image path, `robots.txt`)
- Using `curl`/`wget` for authenticated requests, mirroring a site, and spoofing request headers
- Understanding that client-supplied data (headers like `Referer`) can't be trusted for access control

## Levels

| Level | Challenge | Core skill |
|-------|-----------|------------|
| [natas0 → 1](levels/level0.md) | Password hidden in an HTML comment | View page source |
| [natas1 → 2](levels/level1.md) | Same, but right-click is disabled | `view-source:` |
| [natas2 → 3](levels/level2.md) | An image path reveals a whole exposed directory | `curl -u` |
| [natas3 → 4](levels/level3.md) | `robots.txt` hints at a disallowed path | `wget --mirror` |
| [natas4 → 5](levels/level4.md) | Access gated on the `Referer` header | `curl -e` |

## Notes

See [NOTES.md](NOTES.md) for my running annotations.
