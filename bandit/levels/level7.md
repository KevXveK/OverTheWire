```
      ___           ___                        ___           ___     
     /  /\         /  /\          ___         /  /\         /__/\    
    /  /:/_       /  /:/_        /__/\       /  /:/_        \  \:\   
   /  /:/ /\     /  /:/ /\       \  \:\     /  /:/ /\        \  \:\  
  /  /:/ /::\   /  /:/ /:/_       \  \:\   /  /:/ /:/_   _____\__\:\ 
 /__/:/ /:/\:\ /__/:/ /:/ /\  ___  \__\:\ /__/:/ /:/ /\ /__/::::::::\
 \  \:\/:/~/:/ \  \:\/:/ /:/ /__/\ |  |:| \  \:\/:/ /:/ \  \:\~~\~~\/
  \  \::/ /:/   \  \::/ /:/  \  \:\|  |:|  \  \::/ /:/   \  \:\  ~~~ 
   \__\/ /:/     \  \:\/:/    \  \:\__|:|   \  \:\/:/     \  \:\     
     /__/:/       \  \::/      \__\::::/     \  \::/       \  \:\    
     \__\/         \__\/           ~~~~       \__\/         \__\/    
```

# Level 7 → 8

**Goal:** the password is somewhere inside a large `data.txt`, sitting next to a specific marker word (`millionth`).

## What I did

No need to read the whole file — just grep for the marker and let it show the surrounding text:

```
grep millionth data.txt
```

The password was right there on the same line.

## Takeaway

`cat`-ing a huge file to eyeball it doesn't scale. If you know *any* distinguishing word near what you're looking for, `grep` gets you there in one line.

**Password for next level:** `dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc`
