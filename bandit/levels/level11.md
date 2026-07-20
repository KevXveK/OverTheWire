```
      ___                         ___                        ___           ___     
     /  /\                       /  /\          ___         /  /\         /__/\    
    /  /:/_                     /  /:/_        /__/\       /  /:/_        \  \:\   
   /  /:/ /\    ___     ___    /  /:/ /\       \  \:\     /  /:/ /\        \  \:\  
  /  /:/ /:/_  /__/\   /  /\  /  /:/ /:/_       \  \:\   /  /:/ /:/_   _____\__\:\ 
 /__/:/ /:/ /\ \  \:\ /  /:/ /__/:/ /:/ /\  ___  \__\:\ /__/:/ /:/ /\ /__/::::::::\
 \  \:\/:/ /:/  \  \:\  /:/  \  \:\/:/ /:/ /__/\ |  |:| \  \:\/:/ /:/ \  \:\~~\~~\/
  \  \::/ /:/    \  \:\/:/    \  \::/ /:/  \  \:\|  |:|  \  \::/ /:/   \  \:\  ~~~ 
   \  \:\/:/      \  \::/      \  \:\/:/    \  \:\__|:|   \  \:\/:/     \  \:\     
    \  \::/        \__\/        \  \::/      \__\::::/     \  \::/       \  \:\    
     \__\/                       \__\/           ~~~~       \__\/         \__\/    
```

# Level 11 → 12

**Goal:** `data.txt` holds the password run through ROT13 (each letter shifted 13 places through the alphabet).

## What I did

`tr` does the character substitution directly:

```
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

`sed` can do the same swap with its `y///` transliteration command if `tr` isn't handy:

```
cat data.txt | sed 'y/abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ/nopqrstuvwxyzabcdefghijklmNOPQRSTUVWXYZABCDEFGHI/'
```

Either way, ROT13 is its own inverse — running the same shift again just undoes it.

## Takeaway

Worth keeping both the `tr` and `sed` versions in the back pocket — not every box has every tool, and knowing two ways to do the same substitution is cheap insurance.

**Password for next level:** `7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4`
