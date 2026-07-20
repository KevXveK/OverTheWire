```
                  ___           ___     
      ___        /__/\         /  /\    
     /  /\      _\_ \:\       /  /::\   
    /  /:/     /__/\ \:\     /  /:/\:\  
   /  /:/     _\_ \:\ \:\   /  /:/  \:\ 
  /  /::\    /__/\ \:\ \:\ /__/:/ \__\:\
 /__/:/\:\   \  \:\ \:\/:/ \  \:\ /  /:/
 \__\/  \:\   \  \:\ \::/   \  \:\  /:/ 
      \  \:\   \  \:\/:/     \  \:\/:/  
       \__\/    \  \::/       \  \::/   
                 \__\/         \__\/    
```

# Level 2 → 3

**Goal:** the password is in a file named `spaces in this filename`.

## What I did

Spaces in a filename split it into multiple arguments unless you tell the shell otherwise. Two ways that work:

```
cat "spaces in this filename"
```

or with backslash escapes:

```
cat spaces\ in\ this\ filename
```

Either one keeps the whole thing as a single argument so `cat` finds the actual file.

## Takeaway

Same theme as level 1: real-world filenames aren't always shell-friendly. Quoting or escaping is the fix, and tab-completion in the terminal actually does the escaping for you if you let it.

**Password for next level:** `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx`
