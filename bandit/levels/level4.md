```
      ___         ___           ___           ___     
     /  /\       /  /\         /__/\         /  /\    
    /  /:/_     /  /::\        \  \:\       /  /::\   
   /  /:/ /\   /  /:/\:\        \  \:\     /  /:/\:\  
  /  /:/ /:/  /  /:/  \:\   ___  \  \:\   /  /:/~/:/  
 /__/:/ /:/  /__/:/ \__\:\ /__/\  \__\:\ /__/:/ /:/___
 \  \:\/:/   \  \:\ /  /:/ \  \:\ /  /:/ \  \:\/:::::/
  \  \::/     \  \:\  /:/   \  \:\  /:/   \  \::/~~~~ 
   \  \:\      \  \:\/:/     \  \:\/:/     \  \:\     
    \  \:\      \  \::/       \  \::/       \  \:\    
     \__\/       \__\/         \__\/         \__\/    
```

# Level 4 → 5

**Goal:** the password is in one of several files inside a directory (`inhere`), but only one of them is actually human-readable — the rest are junk/binary decoys.

## What I did

```
cd inhere
file ./*
```

`file` tells you the real type of each one regardless of its name. Almost all came back as "data"; only one was flagged as ASCII text (in my run it was `-file07`). Catted that one directly:

```
cat ./-file07
```

## Takeaway

Don't trust a file by its name or extension — check what it actually *is* before deciding it's noise. `file` is the quick way to do that instead of opening ten files by hand.

**Password for next level:** `4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw`
