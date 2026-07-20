```
      ___           ___           ___     
     /  /\         /__/\         /  /\    
    /  /::\        \  \:\       /  /:/_   
   /  /:/\:\        \  \:\     /  /:/ /\  
  /  /:/  \:\   _____\__\:\   /  /:/ /:/_ 
 /__/:/ \__\:\ /__/::::::::\ /__/:/ /:/ /\
 \  \:\ /  /:/ \  \:\~~\~~\/ \  \:\/:/ /:/
  \  \:\  /:/   \  \:\  ~~~   \  \::/ /:/ 
   \  \:\/:/     \  \:\        \  \:\/:/  
    \  \::/       \  \:\        \  \::/   
     \__\/         \__\/         \__\/    
```

# Level 1 → 2

**Goal:** the password for the next level is in a file literally called `-`, in the home directory.

## What I did

`cat -` on its own doesn't work the way you'd expect — the shell (and `cat`) can interpret a bare `-` as "read from stdin," not as a filename. So I had to be explicit that I meant the file in the current directory:

```
cat ./-
```

Prefixing with `./` forces it to be treated as a path, not a flag/stdin marker, and `cat` prints the file contents normally.

## Takeaway

First real "gotcha" of the wargame: filenames that look like shell syntax. `./` in front of a filename is a cheap, reliable way to disambiguate.
