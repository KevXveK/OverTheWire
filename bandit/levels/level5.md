```
      ___                                  ___     
     /  /\      ___           ___         /  /\    
    /  /:/_    /  /\         /__/\       /  /:/_   
   /  /:/ /\  /  /:/         \  \:\     /  /:/ /\  
  /  /:/ /:/ /__/::\          \  \:\   /  /:/ /:/_ 
 /__/:/ /:/  \__\/\:\__   ___  \__\:\ /__/:/ /:/ /\
 \  \:\/:/      \  \:\/\ /__/\ |  |:| \  \:\/:/ /:/
  \  \::/        \__\::/ \  \:\|  |:|  \  \::/ /:/ 
   \  \:\        /__/:/   \  \:\__|:|   \  \:\/:/  
    \  \:\       \__\/     \__\::::/     \  \::/   
     \__\/                     ~~~~       \__\/    
```

# Level 5 → 6

**Goal:** find one specific file somewhere under the home directory tree — exactly 1033 bytes, and not executable.

## What I did

Combined two `find` filters instead of eyeballing a big tree by hand:

```
find . -size 1033c ! -executable -type f
```

- `-size 1033c` — exact size in bytes (`c` = bytes here, not KB)
- `! -executable` — negation, so only non-executable files match
- `-type f` — regular files only, skips directories

That narrowed a huge pile of decoy files down to exactly one match.

## Takeaway

Stacking `find` filters is way faster than scrolling through `ls -R`. Worth remembering the exact syntax instead of re-deriving it every time.

**Password for next level:** `HWasnPhtq9AVKe0dmk45nxy20cvUa6EG`
