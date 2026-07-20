```
      ___                       ___           ___     
     /__/\        ___          /__/\         /  /\    
     \  \:\      /  /\         \  \:\       /  /:/_   
      \  \:\    /  /:/          \  \:\     /  /:/ /\  
  _____\__\:\  /__/::\      _____\__\:\   /  /:/ /:/_ 
 /__/::::::::\ \__\/\:\__  /__/::::::::\ /__/:/ /:/ /\
 \  \:\~~\~~\/    \  \:\/\ \  \:\~~\~~\/ \  \:\/:/ /:/
  \  \:\  ~~~      \__\::/  \  \:\  ~~~   \  \::/ /:/ 
   \  \:\          /__/:/    \  \:\        \  \:\/:/  
    \  \:\         \__\/      \  \:\        \  \::/   
     \__\/                     \__\/         \__\/    
```

# Level 9 → 10

**Goal:** `data.txt` is mostly binary garbage this time, with the password hidden somewhere among readable strings, marked by a run of `=` characters.

## What I did

```
strings data.txt | grep '=='
```

`strings` pulls out only the human-readable text chunks from a binary file, ignoring everything else. Grepping that output for `==` (the marker OverTheWire uses before the actual password) landed right on it.

## Takeaway

`strings` is the tool for "there's text hiding in this binary somewhere" — much better than trying to `cat` a binary file and squinting at the garbage.

**Password for next level:** `FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey`
