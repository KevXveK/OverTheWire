```
      ___                       ___           ___                 
     /  /\        ___          /  /\         /__/\          ___   
    /  /:/_      /  /\        /  /:/_        \  \:\        /  /\  
   /  /:/ /\    /  /:/       /  /:/ /\        \__\:\      /  /:/  
  /  /:/ /:/_  /__/::\      /  /:/_/::\   ___ /  /::\    /  /:/   
 /__/:/ /:/ /\ \__\/\:\__  /__/:/__\/\:\ /__/\  /:/\:\  /  /::\   
 \  \:\/:/ /:/    \  \:\/\ \  \:\ /~~/:/ \  \:\/:/__\/ /__/:/\:\  
  \  \::/ /:/      \__\::/  \  \:\  /:/   \  \::/      \__\/  \:\ 
   \  \:\/:/       /__/:/    \  \:\/:/     \  \:\           \  \:\
    \  \::/        \__\/      \  \::/       \  \:\           \__\/
     \__\/                     \__\/         \__\/                
```

# Level 8 → 9

**Goal:** `data.txt` has a ton of duplicate lines — the password is the one line that appears exactly once.

## What I did

```
sort data.txt | uniq -u
```

`uniq` only collapses duplicates that are *adjacent*, so the file has to be sorted first. `-u` then tells it to print only the lines with no duplicates at all.

## Takeaway

`sort | uniq` is a pattern worth having memorized — sort to group, then `uniq` (with `-c`, `-d`, or `-u` depending on what you actually need) to count or filter.

**Password for next level:** `4CKMh1JI91bUIZZPXDqGanal4xvAg0JM`
