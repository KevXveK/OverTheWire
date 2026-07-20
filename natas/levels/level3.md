```
                  ___           ___           ___           ___     
      ___        /__/\         /  /\         /  /\         /  /\    
     /  /\       \  \:\       /  /::\       /  /:/_       /  /:/_   
    /  /:/        \__\:\     /  /:/\:\     /  /:/ /\     /  /:/ /\  
   /  /:/     ___ /  /::\   /  /:/~/:/    /  /:/ /:/_   /  /:/ /:/_ 
  /  /::\    /__/\  /:/\:\ /__/:/ /:/___ /__/:/ /:/ /\ /__/:/ /:/ /\
 /__/:/\:\   \  \:\/:/__\/ \  \:\/:::::/ \  \:\/:/ /:/ \  \:\/:/ /:/
 \__\/  \:\   \  \::/       \  \::/~~~~   \  \::/ /:/   \  \::/ /:/ 
      \  \:\   \  \:\        \  \:\        \  \:\/:/     \  \:\/:/  
       \__\/    \  \:\        \  \:\        \  \::/       \  \::/   
                 \__\/         \__\/         \__\/         \__\/    
```

# natas3 → natas4

**Goal:** this time the page itself gives no obvious hint — need to check what's *not* meant to be crawled.

## What I did

Checked `robots.txt`, which listed a disallowed path search engines are told to skip — exactly where the interesting content was hiding. Rather than clicking through by hand, mirrored the whole site locally to explore it properly:

```
wget \
  --mirror \
  --page-requisites \
  --convert-links \
  --no-parent \
  --user=natas3 \
  --password=K30JrSRHzjxq3paUQuwozY4MNvmNFyhI \
  http://natas3.natas.labs.overthewire.org/
```

- `--mirror` — grab the full site, not just `index.html`
- `--page-requisites` — pull in the CSS/JS/etc it depends on
- `--convert-links` — rewrite links so the mirror browses correctly offline
- `--no-parent` — stay within this directory, don't wander upward

## Takeaway

`robots.txt` is meant for search engines, but it doubles as a map of "paths the owner doesn't want indexed" — which is often exactly where something sensitive lives. `wget --mirror` is a solid way to grab a whole site for offline poking instead of clicking page by page.

**Password for natas4:** `JDrPnuZAKyl6MkiqQGFIddrqpvgOASth`
